# CLI

The CLI (Command Line Interface) is a part of the framework system that allows you to use the full power of the framework on the command line - manipulate data, import, export, etc.

The framework scans the directory for a list of commands and provides you with the ability to see what commands are available to run.

:::note

CLI commands are part of the [framework inheritance process](03-files-inheritance.md).

:::

## Run Command

Your project's CLI entry must forward the command result to the process exit
code. This makes failed migrations, code generation, and other commands fail CI
and deployment steps instead of appearing successful:

```ts
import Cli from "@adaptivestone/framework/Cli.js";
import folderConfig from "./folderConfig.ts";

const cli = new Cli(folderConfig);
const result = await cli.run();

process.exit(result ? 0 : 1);
```

`run()` resolves `false` when the command is not found, gets invalid arguments, returns `false` or throws. Since 5.7.2 it also resolves `false` when startup fails (the config, loading the command, the models or the MongoDB connection). The CLI logs a startup failure once, so the entry above needs no `catch` and does not print it again. While `run()` is in progress, the CLI also handles SIGTERM and SIGINT (see [Stopping a command](#stopping-a-command)).

You are able to create a group of commands by putting files in a directory. You can see ‘migration’ as an example of grouping commands.

```bash
# On the project level
node src/cli.ts {command}

# OR
npm run cli
```

The command path works the same way as in controllers. Any file will be parsed as a command, and folders will group commands together.
But unlike at the controller level, you are not able to change that behavior.

You are able to create a group of commands by putting files in a directory. You can see ‘migration’ as an example of grouping commands.

```js
commands / migration / create.ts; // migration/create command
commands / migration / migrate.ts; // migration/migrate command
```

### Code before the command runs

To run code after the config is loaded but before the command starts, for example to add a log filter that needs setup in code, call `server.init()` yourself before `run()`. `init()` runs only once, so `run()` reuses it. The logger is created on first use, from the loaded `config/log.ts`, and command loggers are created from it later, so what you add reaches them too:

```ts
import Cli from "@adaptivestone/framework/Cli.js";
import folderConfig from "./folderConfig.ts";
import { addLogFilters } from "./helpers/logging.ts"; // your own code

const cli = new Cli(folderConfig);
// The options run() uses: load the config only, leave the models to the command.
await cli.server.init({ isSkipModelInit: true, isSkipModelLoading: true });

addLogFilters(cli.server.getLogger());

const result = await cli.run();
process.exit(result ? 0 : 1);
```

Pass both options as shown. Without them, `init()` loads the models and connects to MongoDB before the command runs, even for a command that does not use the database, and the connection does not get `cliOptions` (see [Models › Configuration](05-models.md#configuration)). Signal handling and the single startup-failure report start with `run()`: an error in `init()` or in your own code before `run()` reaches your entry point.

A transport that needs no code goes in `config/log.ts` (see [Logging › Add Your Own Transport](07-logging.md#add-your-own-transport)).

## API

You are able to run a command from any place in the framework.

```js
this.app.runCliCommand(commandName: string): Promise<boolean | undefined>;
```

`commandName` is the name of the command to run. There is no way to pass arguments: the command parses the process's own command line, so use this for commands without required arguments.

A command run this way runs inside your server's process, so the [stop handling](#stopping-a-command) of the standalone CLI does not apply: its `this.signal` is never aborted, and SIGTERM and SIGINT follow the server's [graceful shutdown](13-deploy.md#graceful-shutdown).

## Creating Your Own Command

All passed arguments on the command line are parsed with the help of the `parseArgs` module.

```ts
import AbstractCommand from "@adaptivestone/framework/modules/AbstractCommand.js";
import type { CommandArgumentToTypes } from "@adaptivestone/framework/modules/AbstractCommand.js";

class CommandName extends AbstractCommand {
  static get description() {
    return "Some nice description of the command";
  }

  /**
   * You are able to add command arguments for parsing here.
   * https://nodejs.org/api/util.html#utilparseargsconfig
   */
  static get commandArguments() {
    return {
      id: {
        type: "string",
        description: "User ID to find the user",
      },
      email: {
        type: "string",
        description: "User email to find/create the user",
      },
      password: {
        type: "string",
        description: "New password for the user",
      },
      roles: {
        type: "string",
        required: true, // make sure that command will ask this from user
        description:
          "User roles as a comma-separated string (--roles=user,admin,someOtherRoles)",
      },
      update: {
        type: "boolean",
        default: false,
        description: "Update the user if they exist",
      },
    } as const; // <- this is important for type generation
  }

  static isShouldInitModels = true; // Default value. Can be omitted.

  /**
   * If true, then this command will get model paths with inheritance.
   */
  static isShouldGetModelPaths = true;

  /**
   * Return the name of the connection that you want to use.
   */
  static getMongoConnectionName(commandName, args) {
    return `CLI: ${commandName} ${JSON.stringify(args)}`;
  }

  async run() {
    // CommandArgumentToTypes will generate types from  commandArguments description
    const { id, email, password, roles, update } = this
      .args as CommandArgumentToTypes<typeof CommandName.commandArguments>;

    return new Promise((resolve, reject) => {});
  }
}

export default CommandName;
```

:::note Model commands wait for the database connection

`static isShouldInitModels = true` (the default) makes the framework load and initialize your models before the command runs **and wait for the MongoDB connection to be ready** — so your command's first query never races a not-yet-established connection (the cause of intermittent "buffering timed out" errors). You don't need to add your own connection-readiness check.

Set it to `false` for commands that don't touch the database (e.g. code generation, crypto helpers) so they start instantly without connecting. `static isShouldGetModelPaths` loads model _paths_ only (for type/path resolution) — it does not initialize models or open a connection.

:::

:::tip

For boolean types, we also support negative values (without a prefix).

```js
      update: {
        type: "boolean",
      },
```
```bash
node src/cli.ts ourCommand --update
```
Update Argument will by true

```bash
node src/cli.ts ourCommand --no-update
```
update argumant will be false 

:::

### Stopping a command

The standalone CLI (`node src/cli.ts {command}`) handles SIGTERM and SIGINT for its whole run, startup included. By default a signal emits `'shutdown'` and the process exits at once with 128 + the signal number: **143** for SIGTERM, **130** for SIGINT.

A command that needs time to finish its current unit of work sets `static stopGracePeriodMs`. The first signal then aborts `this.signal`, an `AbortSignal` every command has. Check it between units and return at a safe point:

```ts
import AbstractCommand from "@adaptivestone/framework/modules/AbstractCommand.js";

class ProcessUsers extends AbstractCommand {
  static get description() {
    return "Processes every user, one at a time";
  }

  /** Time to finish the current user after SIGTERM or SIGINT. */
  static stopGracePeriodMs = 8_000;

  async run() {
    const User = this.app.getModel("User");
    for await (const user of User.find().cursor()) {
      if (this.signal.aborted) {
        // A safe point: the last user is done, the next one has not started.
        this.logger.info("Stop requested, the rest runs next time");
        break;
      }
      await this.processUser(user); // your own work for one user
    }
    return true; // exit code 0, after a stop too
  }
}

export default ProcessUsers;
```

- The return value sets the exit code as usual: `true` exits with 0, `false` with 1.
- If the command is still running when the period ends, or a second signal arrives, the CLI exits with 143 or 130.
- You can also pass `this.signal` to calls that accept one, such as `fetch(url, { signal: this.signal })`. Such a call rejects when the signal aborts; catch it if the command should still return `true`.
- If your app or the command adds its own listener for a signal (`process.on("SIGTERM", …)`), the CLI leaves that signal to your listener. This is checked when the signal arrives, so a command can add its listener after it starts.
- With `this.app.runCliCommand()` inside a server, `this.signal` is never aborted.

In a container, keep the grace period below the stop timeout, 10 seconds by default for `docker stop` and `podman stop` (see [Deployment › CLI commands](13-deploy.md#cli-commands)).

:::info Upgrading to 5.7.2

- Before, the CLI had no signal handlers. A command stopped by a signal died without `'shutdown'`, and in a container where Node runs as PID 1 it ignored `docker stop` or `podman stop` until it was killed. Now it stops at once, with exit code 143 or 130. A command that must finish its work sets `stopGracePeriodMs` and returns when `this.signal` aborts. Signal listeners your app or command adds keep working: the CLI leaves the signal to them.
- `Cli.run()` no longer rejects when startup fails (config, command loading, models, the MongoDB connection): it logs the error once and resolves `false`. An entry point that handled the rejection itself no longer receives it; with the entry shown in [Run Command](#run-command), the process still exits 1.
- `initAllModels({ waitForConnection: true })` no longer logs a failed connection: it rejects. If you call it outside the CLI, log the rejection yourself.

:::

## Framework Commands

The framework comes with a few built-in commands.

### Migration

Each migration is a file with an `up()` method. The [migration journal](05-models.md#migration)
records the files that finished successfully.

#### Creating a Migration

```sh
node src/cli.ts migration/create --name=backfillRegion
```

Implement `up()` in the generated file. Keep the numeric timestamp and underscore
at the start of its name. The runner orders pending files by that timestamp,
including files added later from another branch.

#### Applying a Migration

```sh
node src/cli.ts migration/migrate
```

By default a second replica skips the run if another process holds the lock.
For a [deployment job](13-deploy.md#run-migrations-before-rollout), use
`migration/migrate --fail-on-lock` with **5.7.6 or later**.

| Result | Default exit code | With `--fail-on-lock` |
| --- | --- | --- |
| All pending files applied or nothing pending | 0 | 0 |
| Another runner holds the lock | 0 | 1 |
| Migration failed or the runner detected a lost lock | 1 | 1 |

These codes assume the [CLI entry point](#run-command) forwards the command result.
The flag returns immediately on contention. It does not wait for the other runner.

In 5.7.6 and later the runner renews its ten-minute [lease](05-models.md#lock)
every 200 seconds and checks ownership before and after each `up()`. If a renewal
fails, the run fails and no further migrations start.

**Make `up()` safe to retry.** A running call can still write data after the lock
expires. A crash can also occur between a database change and its journal entry.
For example, a backfill can update only documents where the target field is missing.

### DropIndex

Sometimes it is very useful to drop indexes on already created models. For example, you created a unique index for non-required fields and missed that `null` values also should be unique per collection.

The framework will take care of creating indexes based on your model on the next start, so you can drop an index and be sure that it will be recreated after.

#### Run dropindex

```js
node src/cli.ts dropindex --model={modelName}
```

### SyncIndexes

Synchronizes the indexes defined in the models with the real ones indexed in the database. The command will remove all indexes from the database that do not exist in the model OR have different parameters. Then it will create new indexes.

:::warning

This can be a dangerous command in case you have some unique index features.

:::

#### Run SyncIndexes

```js
node src/cli.ts SyncIndexes
```

### CreateUser

The `createuser` command creates a new user.

#### Run CreateUser

```js
node src/cli.ts createuser --email=somemail@gmail.com --password=somePassword --roles=user,admin,someOtherRoles
```

Only email and password are required.

You are able to update a user as well. You need to specify the email or user ID to find the user and the '--update' flag to allow user updates.

Add `--token` (framework 5.4.2 or newer) to also log the user in: the command creates a 30-day session and prints its token once.

```bash
node src/cli.ts createuser --email=somemail@gmail.com --password=somePassword --token
# Session token (valid until 2026-10-31T12:00:00.000Z): aB3x…
```

The token is printed to standard output only — never to the logger, so it does not reach log files or Sentry. The database keeps only its hash, so this line is the only copy. Without `--token`, no session is created.

### Create .env

Creates a `.env` for a fresh clone: it copies `.env.example` and replaces its `AUTH_SALT` line with a newly generated secret (32 random bytes, hex). Without `.env.example`, the new `.env` contains only `AUTH_SALT`. If `.env` already exists, the command changes nothing, so it never overwrites your secrets. The secret is written to the file only, never printed or logged.

```bash
npm run cli createEnv
```

The command is safe to run every time, so a project can call it before starting in development:

```json
{
  "scripts": {
    "dev": "npm run cli createEnv && node --watch src/index.ts"
  }
}
```

Keep `AUTH_SALT` stable once real data exists: password and code hashes depend on it.

### Generate Random Bytes

In some cases, you need a random byte string. This command helps you to generate a random byte string.

#### Run Generate Random Bytes

```js
node src/cli.ts generateRandomBytes
```

or

```js
npm run cli generateRandomBytes
```

### Generate TypeScript Types

Generates two kinds of TS source from the framework's introspection:

1. **`genTypes.d.ts`** at the project root — augments `IApp` and its `AppModelTypes` map so `getConfig('foo')`, `getModel('Bar')`, and known-name `getModelOrThrow('Bar')` calls are typed. Config inference widens homogeneous arrays to `T[]`, preserves heterogeneous tuples, and keeps finite object keys exact; see [Typed config](02-configs.md#typed-config).
2. **`<File>.routes.gen.ts`** next to every controller — typed `<MethodName>Request` aliases for handler signatures (per-route schema output, middleware-provided `appInfo` fields, etc.). The middleware chain comes from `RouteRegistry.flatten()` — same matcher the runtime uses, so types match runtime behavior. See [Routes → Typed handler signatures (codegen)](06-Controllers/02-routes.md#typed-handler-signatures-codegen) for usage.

#### Run Generate TypeScript Types

:::note Requires `oxc-parser`
Since 5.6.1 the optional peer range is `>=0.156.0 <1`, so newer weekly `0.x` releases install without an `ERESOLVE` error. Framework 5.6.0 required `^0.156.0`, which for a `0.x` package means `0.156.x` only (5.5.1 required `^0.153.0`). Existing projects can update it with `npm i -D oxc-parser@0`.

Code generation parses your controller sources with [`oxc-parser`](https://www.npmjs.com/package/oxc-parser), an **optional peer dependency**. Install it as a devDependency — `npm i -D oxc-parser`. It is never loaded at runtime, so it stays out of production installs; the command fails with that instruction if it is missing.
:::

```bash
node src/cli.ts generatetypes
# or
npm run cli generatetypes
```

#### Recommended setup

Add to `package.json`:

```json
"gen": "node src/cli.ts generatetypes",
"check:types": "npm run gen && tsc --noEmit"
```

Add to `.gitignore`:

```
genTypes.d.ts
**/*.routes.gen.ts
```

Gen files regenerate on every type-check — no postinstall hook needed.

#### TypeScript 7 memory and checking time

For local checks with the Go-based TypeScript 7 compiler, try one checker and
incremental caching when memory is limited. With the script above:

```bash
npm run check:types -- --checkers 1 --incremental --tsBuildInfoFile node_modules/.cache/tsc/app.tsbuildinfo
```

This still runs codegen and checks types. Keep the cache between local checks;
unchanged inputs can reuse earlier results, while edits may require substantial
rechecking. Use a different cache file for each TypeScript configuration, such
as `tests.tsbuildinfo` for a separate test-suite check. The cache is disposable
and should stay out of version control; the path above is inside `node_modules`.

`--checkers 1` selects one checker per project, not one Go thread. It does not
require `GOMAXPROCS=1`. Lower checker concurrency can reduce repeated generic
instantiations and memory use, but the fastest setting depends on the project
and available memory. Measure CI separately, and run independent local compiler
commands sequentially when memory is scarce. This flag requires TypeScript 7;
check the installed compiler's help before using it with another version.

To measure a cold check with the script above, disable incremental reuse and
request diagnostics:

```bash
npm run check:types -- --checkers 1 --incremental false --extendedDiagnostics
```

Compare `Types`, `Instantiations`, `Memory used`, and `Check time` on the same
source and compiler version. Instantiations count evaluations of generic types,
not the number of models or interfaces you wrote. Compiler-reported memory is
not peak process memory. These flags tune checking; keep the project's normal
test, lint and packaging checks as well.

#### When to run codegen

Codegen only affects **types**, never runtime — so you run it whenever something that changes a handler's or `IApp`'s type shape changes, then type-check. In practice you wire it into `check:types` and forget it's there. The decision matrix:

| You changed… | Run `gen`? | Why |
|---|---|---|
| A route's `request:` / `query:` schema | **Yes** | `req.appInfo.request` / `.query` types change |
| A route path (added `:param` / `{*splat}`, renamed) | **Yes** | `req.params` and the `<Method>Request` alias change |
| A controller's `static get middleware()` chain | **Yes** | which `provides` fields land on `req.appInfo` changes |
| A middleware's `static get provides()` | **Yes** | downstream `req.appInfo` types change |
| A middleware's `relatedRequestParameters` / `relatedQueryParameters` schema | **Yes** | generated validated request/query output types change |
| Added / renamed a model or config | **Yes** | `getModel('X')` / `getConfig('Y')` typings change |
| Only handler body logic (no signature/schema change) | No | the generated types are unchanged |
| Prose, comments, formatting | No | nothing type-bearing changed |

When in doubt, just run it — it's idempotent and cheap. The standard wiring (`"check:types": "npm run gen && tsc --noEmit"`) regenerates before every type-check, so you never run it by hand in CI. See [Routes → Typed handler signatures](06-Controllers/02-routes.md#typed-handler-signatures-codegen).

### Generate OpenAPI

Generates an OpenAPI 3.1 document from your controllers (paths, parameters, request bodies, security, tags) — derived from the route definitions you already write. Opens no database/network connection and binds no port, so it's safe in CI.

```bash
node src/cli.ts openapi                       # print to stdout
node src/cli.ts openapi --output openapi.json # write to a file
```

See the [OpenAPI chapter](17-openapi.md) for what's documented, how schemas are introspected, and how middlewares contribute security schemes.

### List Routes

Prints your project's route tree — every mounted method, full path, path/splat parameters, and the middleware chain that runs for each route — by walking the same route registry the server logs at boot. Like `openapi`, it opens no database/network connection and binds no port.

```bash
node src/cli.ts routes
```

Example output:

```text
Registered routes:
/
├── GET     /
└── auth  (mw: GetUserByToken, RateLimiter)
    ├── login
    │   └── POST    /auth/login  [request]
    └── verify
        └── POST    /auth/verify  [request]

3 route(s) across 5 node(s) in the tree.
```

Reading the annotations:

- **`(mw: A, B)`** — middleware newly attached at this node. Inherited middleware from parent nodes is shown as `pmw:` so each route line is self-contained about what runs before it.
- **`[request]` / `[query]`** — this route **validates** a request body / query string. They are presence flags, not the schema itself: a route either declares a validator or it doesn't. To see the actual field shapes, run `openapi` — it resolves each schema to JSON Schema (where the validator supports introspection). Imperative validators such as `defineSchema` can supply an explicit `jsonSchema`; without one they appear here as `[request]` and degrade to a placeholder in the OpenAPI document.

Useful for answering "what's actually mounted in my app?" without starting the server. For the full request/response contract, use [`openapi`](#generate-openapi).
