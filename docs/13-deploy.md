# Deployment and process lifecycle

Run each application process through exactly one supervisor. Docker,
Kubernetes, systemd, and PM2 already manage replica count and restarts, so they
should normally run the framework's single-process server entry. Use the
framework cluster runner only when one Node primary should supervise multiple
workers on the same host.

Do not nest supervisors. For example, do not run `runCluster()` inside PM2
cluster mode or start several clustered processes in one Kubernetes pod.

:::note HTTP/1.1 only — terminate TLS and HTTP/2 at your proxy
The framework serves **plain HTTP/1.1** (`http.createServer`); it does not implement TLS or HTTP/2.
That is the normal shape for a Node service: your load balancer, ingress, or CDN speaks HTTPS and
HTTP/2 to clients and forwards HTTP/1.1 to the app. Configure certificates there, not here.
:::

## Run migrations before rollout

With **5.7.6 or later**, run migrations once in the deployment job before starting
the new replicas. During the upgrade, let any older migration processes finish first.

```sh
node src/cli.ts migration/migrate --fail-on-lock
```

Continue only on exit code `0`. A busy lock and a failed migration both return
`1`, even with warnings muted. Check the job logs before retrying. If another
job is running migrations, wait for it to finish and rerun the command to pick
up any files unique to this release.

Without the flag, replicas can skip a busy lock and still exit successfully.
See [Applying a Migration](10-cli.md#applying-a-migration) for the exit codes
and how to make interrupted migrations safe to retry.

## Single process under an external supervisor (recommended)

Keep server construction in a dedicated module:

```ts title="src/server.ts"
import Server from '@adaptivestone/framework/server.js';
import folderConfig from './folderConfig.ts';

const server = new Server(folderConfig);
await server.startServer();
```

Run that entry directly:

```bash
NODE_ENV=production node src/server.ts
```

Since 5.4.2 the port opens only once every route, `bootHttp` hook and error handler is mounted, so a TCP readiness probe never reaches a half-booted server.

### PM2

Install PM2 and configure it to start with the host:

```bash
npm install pm2@latest -g
pm2 startup
```

Start one application process. PM2 owns its restart lifecycle:

```bash
NODE_ENV=production pm2 start src/server.ts --name YOUR_APP_NAME
pm2 save
```

If you choose PM2's own cluster mode, continue to run `src/server.ts`; do not
also use the framework cluster runner.

## Framework cluster runner

For a standalone Node deployment on one host, use the public Node-only
`runCluster()` helper:

```ts title="src/index.ts"
import { runCluster } from '@adaptivestone/framework/cluster.js';

await runCluster(
  async () => {
    // Dynamic import is important: this callback runs only in workers, so the
    // primary never constructs a Server or opens application connections.
    await import('./server.ts');
  },
  {
    workers: 'auto',
    shutdownTimeoutMs: 30_000,
  },
);
```

Start it without file watching:

```bash
NODE_ENV=production node src/index.ts
```

The primary forks the configured workers and the callback executes only in
those workers. An abnormal worker exit is restarted after a fixed safety delay;
exceeding the framework's fixed rolling crash limit shuts down the cluster with
a non-zero exit status. A clean worker exit is not restarted; since 5.7 it is
logged as a warning with the number of workers left. Backoff, jitter,
and rolling-deployment policy belong to an external process supervisor and are
deliberately not part of this API.

On `SIGTERM` or `SIGINT`, the primary stops scheduling restarts and forwards the
signal to every worker. Each framework server stops accepting requests and
drains its open connections (see [Graceful shutdown](#graceful-shutdown)),
then finishes its `'shutdown'` teardown before it exits (since 5.7; before, a
worker exited as soon as `'shutdown'` was emitted, cutting off closing Redis
and Mongo and flushing the logger).
Workers still alive after `shutdownTimeoutMs` are force-terminated and the
primary exits non-zero.

`workers: 'auto'` uses Node's available parallelism. A positive integer pins
the worker count. Early lifecycle messages use `console` by default. Pass an
`onEvent` callback to send structured primary, worker-exit, shutdown, and error
events to an observability provider before the application itself exists.

### Which entry should I run?

| Deployment | Entry | Process-count owner |
|---|---|---|
| Docker/Kubernetes | `src/server.ts` | Orchestrator |
| systemd | `src/server.ts` | systemd/unit replicas |
| PM2 fork or cluster mode | `src/server.ts` | PM2 |
| Standalone multi-core host | `src/index.ts` with `runCluster()` | Framework cluster primary |

## Graceful shutdown

On `SIGTERM` or `SIGINT`, a server started with `startServer()` shuts down in
this order:

1. **Stop accepting.** The server stops accepting new connections and closes
   idle keep-alive connections. Requests in flight and long-lived connections,
   such as WebSockets, stay open.
2. **`'beforeShutdown'`** (since 5.7). The framework calls the
   `app.events.on('beforeShutdown', …)` listeners the way `emit` does: with no
   arguments, with `app.events` as `this`, and with a `once` listener removed.
   It waits for them, async ones included, for at most 3 seconds. A listener
   that throws or rejects is logged and does not stop the shutdown.
3. **HTTP drain.** The server waits for in-flight requests and the remaining
   connections to finish.
4. **`'shutdown'`.** The framework's listeners close the Mongo and Redis
   connections and the logger. The process then exits with code 0 once nothing else keeps it
   running.

If the process is still running 10 seconds after the signal, it is forced to
exit with code 1.

Close WebSocket and other long-lived connections (such as server-sent events)
in `'beforeShutdown'`. They are not idle, so the drain waits for them until the
10-second forced exit, and `'shutdown'` never runs. New connections are already
refused while the listener runs, so a client that reconnects cannot slip in and
hold the drain open. For example, with the `ws` package attached in
[`bootHttp`](06-Controllers/01-intro.md#project-boot-hook-boothttp):

```ts title="src/server.ts"
import Server from '@adaptivestone/framework/server.js';
import { WebSocketServer } from 'ws';
import folderConfig from './folderConfig.ts';

const server = new Server({
  ...folderConfig,
  bootHttp: async (app) => {
    if (!app.httpServer) {
      throw new Error('bootHttp ran without a live httpServer');
    }
    const wss = new WebSocketServer({ server: app.httpServer.httpServer });

    app.events.on('beforeShutdown', async () => {
      for (const socket of wss.clients) {
        socket.close(1001, 'Server is shutting down'); // 1001: going away
      }
      // Give clients a second to answer (the limit is 3 s), then drop the rest.
      await new Promise((resolve) => setTimeout(resolve, 1000));
      for (const socket of wss.clients) {
        socket.terminate();
      }
    });
  },
});
await server.startServer();
```

### CLI commands

Since 5.7.2 the standalone CLI (`node src/cli.ts {command}`) stops on SIGTERM and SIGINT too: it emits `'shutdown'` and exits with 143 or 130. Before, a command running as PID 1 in a container, for example from `CMD ["node", "src/cli.ts", "migration/migrate"]`, ignored `docker stop` and `podman stop`. The kernel ignores a signal sent to PID 1 unless the process handles it, so the command ran on until the runtime killed it.

A command that should finish its current unit of work sets `stopGracePeriodMs` (see [CLI › Stopping a command](10-cli.md#stopping-a-command)). Keep it below the time the runtime waits before it kills the process: 10 seconds by default for `docker stop` and `podman stop`, and the pod's `terminationGracePeriodSeconds` (30 seconds by default) in Kubernetes.

## Health checks

The framework ships two probe endpoints:

| Endpoint | Checks | Answers |
|---|---|---|
| `GET /health/live` | Nothing beyond the process serving requests | `200 {"status": "ok"}` |
| `GET /health/ready` | Also pings MongoDB (1 s timeout) | `200 {"status": "ok", "checks": {"mongo": "ok"}}`, or `503` with `"error"` |

Use `/health/live` for **liveness** probes and `/health/ready` for **readiness** probes and post-deploy checks. Keep dependencies out of liveness: if a liveness probe pinged the database, a short database outage would make the orchestrator restart every instance at once. A failed `ready` check returns no error details (the endpoint may be public) and is logged at `warn`.

```yaml
# Kubernetes
livenessProbe:
  httpGet: { path: /health/live, port: 3300 }
readinessProbe:
  httpGet: { path: /health/ready, port: 3300 }
```

```sh
# Post-deploy check
curl -fsS http://127.0.0.1:3300/health/ready
```

### Protecting the endpoints

By default the endpoints are open. To limit them to your own systems, set a token:

```sh
HEALTH_TOKEN=some-long-random-string
```

Probes then send it as the `X-Health-Token` header, or as `?token=` for load balancers that cannot send custom headers (for example, AWS ALB health checks). A missing or wrong token gets `401`. Prefer the header: query strings can end up in proxy logs.

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 3300
    httpHeaders: [{ name: X-Health-Token, value: some-long-random-string }]
```

Successful probe requests are not written to the request log, so frequent probes don't flood it; failed ones are logged at `warn`.

### Custom checks

The endpoints come from a built-in `Health` controller. To add checks (Redis, an external API), middleware, or a different mount path, add your own `controllers/Health.ts`: it replaces the built-in one, and can extend it. `GET /health` itself is left free, so an existing app route there keeps working. If your app already has a `controllers/Health.ts` from before 5.5.0, it replaces the built-in controller too: `/health/live` and `/health/ready` are not served until that class extends the built-in `Health` and declares those routes.

## Nginx

The Node process listens on localhost port 3300 in the default configuration.
Proxy requests to it from Nginx:

```nginx
server {

	root /var/www/YOUR_FOLDER/src/public;

	server_name YOUR_SERVER_NAME;

	location / {
		# First attempt to serve request as file, then
		# as directory, then fall back to displaying a 404.
		try_files $uri $uri/ @backend;
	}

	location @backend {
		proxy_pass http://localhost:3300;
		proxy_http_version 1.1;
		proxy_set_header Upgrade $http_upgrade;
		proxy_set_header Connection 'upgrade';
		proxy_set_header Host $host;
		proxy_set_header  X-Forwarded-For $remote_addr;
		proxy_cache_bypass $http_upgrade;
	}

}
```

## Docker

You can create a Docker image with all your data and run it on any server, including Kubernetes.

Run one Node process per container and let the orchestrator scale replicas. The
Dockerfile can look like this:

```dockerfile
FROM node:24
RUN mkdir -p /opt/app && chown -R node:node /opt/app
WORKDIR /opt/app
COPY --chown=node:node package.json package-lock.json ./
USER node
# npm install tolerates optional dependency records omitted on another CPU architecture.
RUN npm install
COPY --chown=node:node src/ ./src/
EXPOSE 3300
CMD ["node", "src/server.ts"]
```

To build it, use:

```bash
docker build --platform linux/amd64 -t YOUR_REPO_NAME:TAG .
```

You can also use `buildx`:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t YOUR_REPO_NAME:TAG . --push
```

Then you can run it:

```bash
docker run -it -p 3300:3300 YOUR_REPO_NAME:TAG
```
