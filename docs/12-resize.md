# Image Resizing

`@adaptivestone/framework-module-resize` **0.8.1** stores originals privately and creates public previews from named profiles. A profile fixes the output geometry, formats and pipeline in application code. Controllers request names such as `card` and `gallery`; they never pass client-supplied dimensions to the renderer.

Use a `cover` profile for a card that fills its frame and an `inside` profile for a gallery that shows the whole photo. Reading URLs and producing files are separate operations:

```mermaid
flowchart LR
  Upload[Upload or adopt] --> Original[Private original + source revision]
  Original --> Save[Save media document]
  Save --> Ensure[ensure: inline or queue]
  Ensure --> Preview[Stored public previews]
  Snapshot[Loaded media snapshot] --> Read[read: synchronous]
  Preview --> Snapshot
  Read --> DTO[URLs + actual dimensions]
```

For an upgrade, start with the [0.7 migration steps](#migration-from-07), then read the earlier sections if needed. The package [README](https://github.com/adaptivestone/framework-module-resizer#readme), [upgrade guide](https://github.com/adaptivestone/framework-module-resizer/blob/main/UPGRADING.md) and installed `dist/index.d.ts` contain the complete reference.

## Choose a workflow

| Need | Call | Performs image work? |
|---|---|---|
| Read one stored URL | `resizer.url(file, 'card')` | Never; returns a URL or `undefined` |
| Read already stored URLs in a DTO or list | `resizer.read(file, ['card'])` | Never; synchronous and no database or queue I/O |
| Produce previews before returning from an upload handler | `await resizer.ensure(mediaId, ['card'], { mode: 'inline' })` | Yes; loads current media, renders and commits |
| Request background generation after upload | `await resizer.ensure(mediaId, ['card'], { mode: 'queue' })` | Enqueues; a worker renders |
| Read now and request missing previews lazily | `await resizer.readAndQueue(file, ['card'])` | Returns the snapshot's view and a bounded preview report |

Start with inline generation if there is no worker infrastructure. Add a queue when upload latency or render volume calls for it. All modes use the same profiles and stored rows. Persist the original before calling `ensure`.

## Set up

### 1. Install and scaffold

Use Node.js 24 or newer. The framework adapter needs `@adaptivestone/framework` 5.1 or newer and Mongoose 9; the core and non-Mongo custom drivers need neither framework nor Mongoose.

```bash
npm i @adaptivestone/framework-module-resize
npx --no -- resize-scaffold --inline
```

`--inline` emits `src/resizer.ts` and `src/config/resize.ts` with local storage and `queue: false`. Without it, the scaffold also emits a `ResizeTask` model and `ResizeWorker` command. `--no` prevents npm from fetching a different command package, and `--` passes options to the installed command.

The scaffold preserves existing files. Review changes before using `--force`. The task model extends the package model. Use `npx --no -- resize-scaffold --check --inline` in CI for an inline-only scaffold. Omit `--inline` for a worker setup.

The AWS SDKs are optional. Install `@aws-sdk/client-s3` for S3 storage, `@aws-sdk/client-sqs` for SQS, and `@aws-sdk/s3-request-presigner` only if your app calls S3 `signedUrl`. The package's peer ranges specify supported versions. Credentials come from the AWS credential provider chain.

### 2. Add the fields to your media model

```ts
// src/models/File.ts
import { BaseModel } from '@adaptivestone/framework/modules/BaseModel.js';
import { resizeMediaSchemaFragment } from '@adaptivestone/framework-module-resize/framework.js';

export default class File extends BaseModel {
  static get modelSchema() {
    return { name: { type: String }, ...resizeMediaSchemaFragment } as const;
  }
}
```

The current fragment persists four parts of the document:

| Field | Purpose |
|---|---|
| `original` | Storage locator, opaque `sourceRevision`, format, bytes and measured dimensions |
| `previews[]` | Profile identity, actual dimensions, format, locator and source/recipe/generation stamps |
| `resizeGenerations` | Invalidation counters that fence work already in flight |
| `resizeCleanup[]` | Persistent delayed file-deletion requests |

Keep `minimize: false`, already the framework `BaseModel` default, so empty objects inside storage locators survive saves. A new media has `previews: []`. Custom `MediaStore.loadMedia` implementations must also return an array for an empty cache. Normalize missing or null preview arrays when migrating existing media. A projection must include the module's fields, as shown under [Read URLs](#read-urls).

Use the shipped fragment rather than copying its old fields. `verify()` rejects strict schemas that would discard revision, identity, profile or cleanup fields. The module never creates the host's media document.

### 3. Configure

```ts
// src/config/resize.ts
import type { FrameworkResizeConfig } from '@adaptivestone/framework-module-resize/framework.js';

export default {
  mediaModelName: 'File',
  storage: {
    driver: 'local',
    rootDir: './var/media',
    privateRootDir: './var/media-private',
    publicBaseUrl: process.env['RESIZE_PUBLIC_BASE_URL'] || 'http://localhost:3300/media',
  },
  queue: false,
  cleanupRetentionMs: 24 * 60 * 60 * 1000,
} satisfies FrameworkResizeConfig;
```

The framework serves no static files. [Serve local files](#serve-local-files) separately, or select S3 storage. Set `RESIZE_PUBLIC_BASE_URL` in every environment; a frontend on another origin needs an absolute public URL.

Environment-specific overrides go in `resize.<NODE_ENV>.ts`, with `satisfies PartialFrameworkResizeConfig` or an appropriate partial type from the framework entry. The framework merges objects field by field. The module fills missing image settings from its defaults; arrays and `encode.formats` replace as a whole. An override of `encode.formats` must therefore include every format used by your profiles.

Profiles, pipeline steps, custom decoders and engines belong in code, shared by producers and workers. Pass custom driver registrations in the constructor’s `drivers` option.

### 4. Create the Resizer

Declare the catalog once. These profiles cover distinct uses of the same uploaded photo:

```ts
// src/resize-profiles.ts
import type { ProfileCatalog } from '@adaptivestone/framework-module-resize';

export const profiles = {
  card: { mode: 'cover', width: 360, height: 270, formats: ['webp', 'jpeg'] },
  gallery: { mode: 'inside', width: 1600, height: 1200, formats: ['webp', 'jpeg'] },
  avatar: { mode: 'cover', width: 160, height: 160 },
} as const satisfies ProfileCatalog;
```

```ts
// src/resizer.ts
import { FrameworkResizer } from '@adaptivestone/framework-module-resize/framework.js';
import { profiles } from './resize-profiles.ts';

export const resizer = new FrameworkResizer({
  profiles,
  pipelines: { default: { version: '1' } },
});
```

Import this construction site wherever it is needed. It is safe to import before framework initialization: the adapter reads configuration and models on first use. Construct each Resizer name only once per process. The worker shim imports this same file.

After framework initialization, verify at boot:

```ts
await server.init();
await resizer.verify();
```

Verification checks profiles, configuration, media schema, selected codecs, drivers and queue indexes. It makes no storage request and runs no pipeline steps. Invalid encoder options fail at startup. A synchronous `read` requires an initialized Resizer; `ensure` and `readAndQueue` initialize the adapter themselves, but boot verification exposes setup failures before traffic arrives.

Profiles use flat settings. A single WebP output is the default, as in `avatar`. Unknown profile keys are rejected during verification or first use. The imported `resizer` retains the catalog's name types, so an unknown literal profile name is a TypeScript error. `getResizer()` from the main entry also finds registered framework adapters, with runtime name validation.

### 5. Store the original at upload

In an upload handler, obtain the registered host media model after framework initialization:

```ts
import { appInstance } from '@adaptivestone/framework/helpers/appInstance.js';
import { resizer } from './resizer.ts';

const File = appInstance.getModel('File');
const original = await resizer.uploadOriginal({
  body: buffer,
  visibility: 'private',
  // Optional per-call narrowing of the upload policy:
  accept: { formats: ['jpeg', 'png', 'webp'], minWidth: 200 },
});
const file = await File.create({ original, previews: [] });

const report = await resizer.ensure(String(file._id), ['card', 'gallery'], {
  mode: 'inline',
});
if (!report.ok) console.warn('Preview issues', report.issues);
```

Store the returned original **in full**, including `sourceRevision` and `storageRef`. Each upload or adoption returns a new revision. Input bytes are stored unchanged. The module does not save `File`, undo the host's transaction, or remove an original if the host fails to save it; the host owns that failure path.

`upload.maxBytes` defaults to 25 MiB. `accept` can narrow accepted formats, bytes and minimum upright dimensions for this call; it cannot widen the configured policy. `upload.verify: 'decode'` additionally decodes raster input before storage to catch damage early. Rendering can still fail later, so inspect the per-variant results.

A namespace is inherited by previews and appears in public URLs. Use a non-sensitive application namespace, not a private user identifier. SVG originals must remain private; [SVG handling](#originals-svg-and-private-access) uses the same profile commands.

### Publish an avatar

Keep the current avatar visible while a replacement is being prepared. This example uses host-owned `User` fields `avatarCandidateId` and `avatarFileId`. The candidate is a new, immutable media document for an authorized user.

```ts
import { resizeMediaPaths } from '@adaptivestone/framework-module-resize/framework.js';
import { resizer } from './resizer.ts';

// File and User are the host's models. userId has already been authorized.
const original = await resizer.uploadOriginal({ body: buffer });
const candidate = await File.create({ original, previews: [] });
await User.updateOne({ _id: userId }, { $set: { avatarCandidateId: candidate._id } });

const report = await resizer.ensure(String(candidate._id), 'avatar', { mode: 'inline' });
if (report.ready) {
  const fresh = await File.findById(candidate._id).select([...resizeMediaPaths]);
  const avatar = fresh && resizer.read(fresh, 'avatar').find((entry) => entry.status === 'ready');
  if (avatar) {
    // Only the latest candidate may replace the currently published avatar.
    await User.updateOne(
      { _id: userId, avatarCandidateId: candidate._id },
      { $set: { avatarFileId: candidate._id }, $unset: { avatarCandidateId: 1 } },
    );
  }
}
```

Inspect `report.issues` when generation fails and keep the previous avatar until a fresh read is ready. With a queue, request generation first and run the same conditional publication after the worker has stored the preview. An accepted task alone does not publish the candidate. Handle abandoned candidate files through the host’s cleanup process.

### Serve local files {/* #serve-local-files */}

`LocalFsStorage` writes previews under `rootDir` and private originals under `privateRootDir`, defaulting to `rootDir + '-private'`. Serve exactly `rootDir`, never its parent. When overriding a scaffolded `rootDir`, move its explicit `privateRootDir` too.

For development on the framework's HTTP server:

```ts
// src/bootHttp.ts — pass as new Server({ folders, bootHttp })
import type { BootHttpHook } from '@adaptivestone/framework/server.js';

const bootHttp: BootHttpHook = async (app) => {
  if (process.env['NODE_ENV'] === 'production') return;
  const { default: express } = await import('express');
  app.httpServer?.express.use('/media', express.static('var/media', {
    dotfiles: 'ignore', index: false, immutable: true, maxAge: '1y',
  }));
};
export default bootHttp;
```

Install `express` and its development types if the host does not already have them. For production, use a static server or CDN over the public folder. For example:

```nginx
location /media/ {
  alias /srv/app/var/media/;
  expires 1y;
  add_header Cache-Control "public, immutable";
  add_header X-Content-Type-Options nosniff;
  try_files $uri =404;
}
```

Or inside a Caddy site block:

```text
handle_path /media/* {
  root * /srv/app/var/media
  header Cache-Control "public, max-age=31536000, immutable"
  header X-Content-Type-Options nosniff
  file_server
}
```

Every preview upload gets a new object name. Changing `publicBaseUrl` changes URLs at read time without regenerating images.

## Profiles, geometry and formats {/* #sizes-and-formats */}

`ProfileCatalog` maps application names to `ResizeProfile` definitions. Names contain letters, digits, `_` or `-`. A `ResizeProfile` has `mode`, `width`, `height` and optional `upscale` directly on the profile, with an optional non-empty `formats` list, `pipeline` (default `default`) and stale policy. Formats default to `['webp']`. Keep `geometry` for the variant metadata passed to steps. Unknown keys are rejected.

| `ProfileGeometry` | Result |
|---|---|
| `{ mode: 'cover', width, height, upscale? }` | Crops the centre to fill the requested aspect ratio |
| `{ mode: 'inside', width?, height?, upscale? }` | Keeps the entire photo inside the supplied bounds, preserving aspect ratio. Supply at least one bound. |

Both modes default to `upscale: false`. A width-only or height-only limit uses `inside` with just that bound. `encode.sharpen` defaults to `{ cover: true, inside: false }`. Set `inside: true` to sharpen downscaled inside previews, or set `encode.sharpen` to `false` to disable sharpening. A 600×800 portrait rendered for the 360×270 `card` fills that frame with a crop. The same portrait rendered for a 360×270 `inside` profile is 203×270 with no background added. A 100×80 source rendered for a 300×300 cover without enlargement produces 80×80. Set `upscale: true` when an exact larger crop is required. Result-dimension limits still apply.

Always use returned `width` and `height` as the image's actual dimensions. Profile bounds do not promise the same dimensions for every source. Adding a pipeline step does not change the geometry mode or add borders.

Profile `formats` select output codecs. Each needs a matching `encode.formats` entry. The defaults provide JPEG, WebP and AVIF. Verification checks the encoders selected by profiles. `upload.formats` controls accepted originals. Use decoder format IDs such as `jpeg`, not `jpg` or MIME types. Extra codecs can be supplied through custom engines and decoders.

With `animated: true`, supported GIF/WebP animations retain frames within `limits.animationFrames` and the raw pixel budget. Each output has an independent frame limit, so requesting a larger profile cannot shorten the smaller output. A pipeline with steps operates on one frame; a multi-page TIFF renders its first page. See the [rendering reference](https://github.com/adaptivestone/framework-module-resizer/blob/main/docs/render.md).

Select names from the catalog in host code. If clients choose a preset, validate it against an application allowlist; never construct a new profile from request dimensions. See the [profile reference](https://github.com/adaptivestone/framework-module-resizer#profiles) for the full contract.

## Produce previews inline {/* #generate-now-eager */}

After saving the original:

```ts
const report = await resizer.ensure(String(file._id), ['card', 'gallery'], {
  mode: 'inline',
});
for (const result of report.results) {
  if (result.status === 'failed' || result.status === 'superseded') {
    console.warn(result.profile, result.format, result.reason, result.retryable);
  }
}
const refreshed = await File.findById(file._id);
if (refreshed) {
  const view = resizer.read(refreshed, ['card', 'gallery']);
}
```

`ensure` loads authoritative media by ID. It only produces missing or outdated variants and atomically publishes their rows. It never changes the caller's document or snapshot. Reload after a write, and avoid saving an older in-memory `previews` array over the module's changes.

`ProfileResult` is one result per selected profile and format:

| Status | Meaning |
|---|---|
| `alreadyReady` | A fresh persisted preview exists; includes `preview` |
| `created` | This command committed a preview; includes `preview` |
| `accepted` | Background demand is confirmed; includes `taskId`, not a completed image |
| `unconfirmed` | Queue demand was not confirmed; includes `reason` and `retryable` |
| `superseded` | Source, generation or recipe changed, or the media was deleted; includes `reason` and `retryable` |
| `failed` | This variant could not be produced; includes `reason` and `retryable` |

The report has `ok`, `ready`, `issues` and `results`. `ok` means every requested variant was stored or accepted for processing. `ready` means the nonempty request is fully stored. A fulfilled promise is not a batch success verdict. Handle partial results and distinguish retryable infrastructure problems from a final input refusal. Setup mistakes can still throw; [Errors](#errors) explains both paths.

## Read URLs

Once the Resizer is ready, reading is synchronous. For one URL, `resizer.url(file, 'card')` returns the first ready format in profile order, then a permitted stale URL, or `undefined`. It never returns the original or queues work. For multiple entries, use `read`:

```ts
import { formatPictureUrls } from '@adaptivestone/framework-module-resize';
import { resizer } from './resizer.ts';

const view = resizer.read(file, ['card', 'gallery']);
const picture = formatPictureUrls(view, { id: String(file._id) });
const cardUrl = picture.sizes['card']?.['webp']?.url;
const galleryJpeg = picture.sizes['gallery']?.['jpeg'];
```

`read` only inspects the supplied snapshot and calls the storage driver's pure, synchronous `publicUrl`. It neither loads media nor queues nor decodes. To see worker writes, load a fresh snapshot.

`ProfileRead` contains `profile`, `format` and one of:

| Status | Fields and meaning |
|---|---|
| `ready` | `url`, `contentType`, optional actual `width`/`height`; matches the current recipe |
| `stale` | Same fields; explicitly permitted compatible older encoding |
| `missing` | No permitted stored preview for this variant |
| `unavailable` | `reason: 'no-original'`, `'projection'` or `'url'`; the snapshot or URL cannot be used |

`formatPictureUrls` groups ready and stale entries by **profile name**, then format. Its `sizes` property is the DTO's historical field name. A profile or format may be absent, so use optional access when looking up a URL. The function excludes missing and unavailable entries. Map the view yourself to retain status or reason in a custom DTO. Optional `id` and `mediaType` values are copied into the DTO when supplied.

Include the module projection paths in list queries:

```ts
import { resizeMediaPaths } from '@adaptivestone/framework-module-resize/framework.js';

const files = await File.find().select(['name', ...resizeMediaPaths]).lean();
const pictures = files.map((file) => formatPictureUrls(resizer.read(file, ['card'])));
```

Hydrated and lean documents are both accepted as `MediaInput`; frozen snapshots are supported. Missing `previews`, a missing source revision or incomplete original data cannot be interpreted as a usable empty cache. Load the fields and complete the migration rather than hiding the `projection` result.

### Freshness and stale URLs {/* #freshness */}

Profiles hide stale rows by default (`stale: 'never'`). An opt-in `stale: 'same-source-and-pipeline'` can serve a compatible older encoding while a quality change is regenerated. It still requires the same source revision, invalidation generation, geometry and pipeline revision. A pipeline's `serveStale: false` overrides this opt-in.

A new original, changed geometry, changed pipeline version or explicit invalidation hides the old row. Bump `pipeline.version` whenever step output changes. The API and workers must deploy the same catalog and versions; a queued recipe that differs from the worker's compiled profile is refused rather than rendered under new rules.

A pure read does not replace a stale row. Call `ensure`, or use `readAndQueue` for lazy replacement. When a sensitive transformation changes, use [revocation](#revocation) if old object URLs must stop working immediately.

## Generate in the background {/* #background */}

### Add the queue and the worker

Run the scaffold without `--inline` to add its package shims. Preserve your edited profile catalog and construction site. In the primary config replace `queue: false` with `queue: 'default'` and add the missing sections below.

```ts
// In src/config/resize.ts, alongside storage and mediaModelName:
queue: 'default',
queues: {
  default: { driver: 'database' },
},
worker: { enabled: true },
```

These are properties of the exported config object. `worker.enabled` permits the command to run; it does not launch a worker in the API process.

Create queue indexes **in a migration before starting producers or workers**. The module verifies indexes and does not create, synchronize or repair them at runtime. In a framework migration, obtain `ResizeTask` from the app and call `await ResizeTask.createIndexes()`. The gate index is unique on `{ resizer: 1, fileId: 1, pipeline: 1, queue: 1 }` with `partialFilterExpression: { active: true }`. The scaffolded model extends the package model. For a custom field or index, subclass it and keep the direct import for code generation.

Start a separate process:

```bash
npm run cli ResizeWorker
```

The generated command imports `src/resizer.ts`, so its profiles, decoders and pipelines match the API. A custom command can check host prerequisites before calling `super.run()`; keep that import.

### Queued generation and prewarming {/* #lazy-and-pre-warm */}

After an upload, explicitly request background work by ID:

```ts
const report = await resizer.ensure(String(file._id), ['card', 'gallery'], {
  mode: 'queue',
});
```

For lazy generation in a DTO builder:

```ts
const { view, results, issues } = await resizer.readAndQueue(file, 'card');
const picture = formatPictureUrls(view, { id: String(file._id) });
```

The view describes the snapshot passed to the call, even if the worker finishes meanwhile. Inspect `issues` and `results` when confirmation matters. `accepted` means confirmed queue demand and does not guarantee rendering success. `unconfirmed` may need retry, depending on `retryable`, and a timeout can have an unknown remote outcome. Load the complete projection, including `resizeGenerations`, to preserve invalidation fencing. When a configured queue has pending work and the snapshot lacks those counters, `readAndQueue` reloads the media before dispatch and checks that the source revision still matches. A changed source is reported as superseded. The returned view still describes the caller’s snapshot.

#### Before the worker has run

There is no original fallback: a missing `card` has no preview URL. Return your application's placeholder or legacy image until a fresh snapshot reads `ready`. Do not expose the private original to fill the gap.

Mongo retains additional demand in its active task. A pending task claims the union; demand arriving during processing is durably scheduled for another delivery after the current claim finishes. Confirmed new Mongo demand needs no later read to unblock it. On SQS, identical canonical payloads share a gate; a distinct recipe, revision, generation or profile set is sent separately. Overlapping requests can repeat work. Media commit fencing, rather than a queue gate, decides which output may publish.

### Queues and workers {/* #named-queues */}

Define named queues once in the process-wide `src/config/resize.ts`:

```ts
queues: {
  default: { driver: 'database', enqueueTimeoutMs: 250, operationTimeoutMs: 30_000 },
  bulk: { driver: 'database', maxAttempts: 3 },
},
```

Then choose a queue explicitly:

```ts
await resizer.ensure(String(file._id), ['gallery'], { mode: 'queue', queue: 'bulk' });
await resizer.readAndQueue(file, ['card'], 'default');
```

```bash
npm run cli ResizeWorker -- --queue=bulk
npm run cli ResizeWorker -- --queue=default --queue=bulk
```

Mongo has one active task per Resizer, media, pipeline and queue. Separate queues are independent. Task delivery is at least once. The default lease is 60 seconds, retry delay grows from 5 seconds to 5 minutes, and five attempts lead to a dead task. The default cooldown after dead-lettering is 10 minutes; a new read is not a bypass for a permanently bad input.

`enqueueTimeoutMs` defaults to 250 ms and bounds enqueue routing, locks and confirmation. `operationTimeoutMs` defaults to 30 seconds and bounds worker queue operations; configure it above the broker long poll. `RESIZE_QUEUE_TIMEOUT` means an uncertain operation, not proof that no message was sent. Custom queue and lock drivers should propagate the supplied abort signal while preserving their fencing conditions.

Heartbeats are serialized. Once a confirmed lease has expired, the worker stops finalizing that delivery. `taskTimeoutMs` defaults to 10 minutes and is a task deadline, distinct from the per-image-operation `limits.processingTimeoutSeconds`.

On SIGTERM/SIGINT, the worker normally waits for its current task. `worker.stopGraceMs` optionally bounds that wait; `0` detaches immediately. A detached task can finish application code already running, so versioned media writes and a storage sweep remain necessary. Pipeline `meta.signal` aborts on worker stop, not on a task timeout or lease loss. See [queue semantics](https://github.com/adaptivestone/framework-module-resizer/blob/main/docs/queue.md) and [stopping a worker](https://github.com/adaptivestone/framework-module-resizer#stopping-a-worker).

### SQS push delivery {/* #push-delivery */}

Use a polling worker for SQS. The experimental Lambda push entry was retired in 0.8. If you used it, stop producers, drain the old deliveries and switch to the polling worker before resuming. Configure the SQS queue and permissions for receive, delete, visibility changes and any dead-letter queue. Set `operationTimeoutMs` above the long-poll duration.

## More than one Resizer

Construct one instance per distinct rendering domain, with a unique name:

```ts
export const listings = new FrameworkResizer({
  name: 'listings',
  configName: 'resizeListings',
  profiles,
  pipelines: { default: { version: '1' } },
});
```

Its `resizeListings.ts` file holds that Resizer's storage, media model, image settings and selected queue. An explicit `FrameworkResizer({ config })` accepts the same per-Resizer settings and rejects `queues`, `worker` and `coordination`. Those sections are read from the primary `resize.ts` file even with explicit config. Framework adapters share the configured task queue. With several backends, it may be a `RoutingTaskQueue`; use `carrierOf` rather than assuming `resizer.tasks instanceof MongoTaskQueue`.

Rows and invalidation generations are scoped by Resizer name and pipeline. Renaming a Resizer or pipeline creates a different scope; retire the old rows and files deliberately. Register every required adapter before a worker starts. A worker does not discover instances constructed later.

## Pipelines and observers {/* #pipelines-filters-and-hooks */}

Profiles select a named `pipeline`. `beforeSteps` run once on the decoded source's first frame before resize. `steps` run per profile and format after geometry, before encoding. Both accept and return a one-frame `Raster`, never a Sharp instance or encoded buffer.

Put a watermark in `steps` so it is sized for the final pixels. For example, a step factory takes a trusted logo buffer:

```ts
import sharp from 'sharp';
import {
  rasterToSharp,
  sharpToRaster,
  type VariantStep,
} from '@adaptivestone/framework-module-resize/pipeline.js';

function watermark(logo: Buffer): VariantStep {
  return async (raster, { variant }) => {
    if (variant.profile !== 'card') return raster;
    const overlay = await sharp(logo)
      .resize(Math.ceil(raster.info.width / 4), Math.ceil(raster.info.height / 4), {
        fit: 'inside', withoutEnlargement: true,
      })
      .toBuffer();
    return sharpToRaster(rasterToSharp(raster).composite([
      { input: overlay, gravity: 'southeast' },
    ]));
  };
}
```

Supply it as `pipelines: { default: { version: '2', steps: [watermark(logo)] } }` at the existing construction site. Scale overlays on both sides: Sharp refuses a logo larger than the output. `variant` is a `ProfileVariant` with the profile name, format and geometry. The old request filters and size-resolution hooks are removed; define distinct named profiles when transformations differ.

Pipeline metadata contains a read-only media snapshot and source info. There is no request context argument. Read persisted media fields for metadata-dependent transforms. `beforeSteps` also receive `scale` for converting coordinates from source units, which matters when an SVG raster is larger than its measured source size.

With SVG `beforeSteps`, the decoder picks a stable scale from all profiles on the pipeline, subject to renderer limits. The same preview gets the same input whether requested alone or in a batch. A large upscaled profile can increase the cost of smaller requests. Put it on a separate pipeline if needed.

`rasterToSharp` applies the operation timeout to the supplied raster's chain. Arbitrary host code or a separate Sharp operation is not bounded by that helper. Keep steps short and honor `meta.signal` where useful. A step gets its own output raster; avoid mutating metadata or saving the media document from it.

Register observers through `hooks` at construction or `resizer.hook(name, fn)`. Import `HookSignatures` and `HookTaps` from `…/pipeline.js` for typed handlers. `onPreviewGenerated` and `onPreviewReplaced` receive a preview. `afterTaskComplete` receives a task. `onTaskFailed` and `onTaskDeadLettered` receive a task and an error. Observers have no empty context argument. Failures are isolated and logged; listeners are awaited, so slow listeners delay work. `onPreviewReplaced` reports replacement and cleanup scheduling, not immediate file removal. Do not delete the removed file there when the module owns cleanup.

## Drivers {/* #drivers */}

The main entry imports no framework or Mongoose. Drivers can be structural objects or extend the exported contracts. Framework adapters wrap the same shipped drivers.

| Contract / driver | Import |
|---|---|
| `ResizeStorage`, `MediaStore`, `LockStore`, `TaskQueue` | `@adaptivestone/framework-module-resize/drivers.js` |
| `LocalFsStorage` | `@adaptivestone/framework-module-resize/drivers/fs.js` |
| `S3Storage` | `@adaptivestone/framework-module-resize/drivers/s3.js` |
| `MongoMediaStore`, `MongoLockStore`, `MongoTaskQueue`, `MongoDatabase`, schema fragments | `@adaptivestone/framework-module-resize/drivers/mongo.js` |
| `SqsTaskQueue` | `@adaptivestone/framework-module-resize/drivers/sqs.js` |

S3 storage needs separate public-preview and private-original buckets. Use `publicBaseUrl` for a CDN. Its default public cache header is `public, max-age=31536000, immutable`. A private bucket must remain private; changing a config name does not change a bucket's policy. Local storage keeps private originals outside its public root. Neither driver makes originals part of a public read result.

A storage driver implements byte download, upload and synchronous `publicUrl`. It must keep JSON-compatible locators stable through persistence, enforce its locator scope and honor byte bounds when reading. Implement `delete` only when every upload gets a unique object address; deleting a missing object is success.

Every `MediaStore` must implement `loadMedia`, atomic `commit` and atomic `invalidatePreviews`. `loadMedia` must return the complete media record with a `previews` array, even when it is empty. A missing or null array is an incomplete projection. There is no append/replace fallback. `commit` checks the source revision, scope generations and previously observed signature pairs in the same update that publishes rows and optional dimension backfill. It returns `committed`, `superseded` or `gone`. An empty invalidation must still increment its scope's generation, so a renderer started earlier cannot publish afterward.

Persist all identity and rendering stamps unchanged. Persistent cleanup uses `pendingCleanup` and `acknowledgeCleanup`; implement both for `drainCleanup` and `revoke`. Custom driver `verify` should fail early when these storage guarantees cannot be met. The [storage contract](https://github.com/adaptivestone/framework-module-resizer/blob/main/docs/storage.md) gives the exact atomic and retention requirements.

Custom queues must preserve complete profile recipes, source revisions, generations and gate fencing through delivery. They must not silently truncate variants or treat a send timeout as proof of failure. The [queue contract](https://github.com/adaptivestone/framework-module-resizer/blob/main/docs/queue.md) describes demand merging, broker gates and cancellation. Driver overrides must forward every option to their superclass.

Custom decoder classes extend `SourceDecoder`; custom engines implement `ImageEngine`. Pass them in code in every rendering process and at verification, rather than serializing them in config. The [driver reference](https://github.com/adaptivestone/framework-module-resizer#drivers) covers factory registration and all method signatures.

## Originals, SVG and private access

The read APIs serve previews only. A host can hand a private original to its authorized owner by explicitly calling `storage.signedUrl?.(original.storageRef, ttlSeconds)`; S3 implements it and local storage does not. Authorize this separately from public image DTOs.

SVG is an input format, rendered to raster in a child process and never served as an original. The module does not sanitize uploaded SVG markup. Keep SVG private, allow the child process in your runtime and preserve its installed files. `RESIZE_SVG_RENDER_UNAVAILABLE` indicates a runtime that cannot start it.

For replacements, upload or adopt once and persist the new full `Original`, with a new `sourceRevision`. Prefer immutable object keys. Overwriting bytes at the same key without changing the revision is not detectable from a snapshot. A missing revision is a migration problem (`RESIZE_MEDIA_REVISION_MISSING`), not permission to render unfenced output. When other persisted metadata affects pixels, invalidate the affected scope after committing that change.

## Adopting on an app with existing media {/* #adopting */}

You can migrate entity types gradually. Add the current schema and projections before enabling profile commands. Use `hasOriginal(file)` from the main entry rather than `if (file.original)`: a hydrated unset subdocument can appear as `{}`. Read a complete snapshot first.

For an existing trusted storage object:

```ts
import { hasOriginal } from '@adaptivestone/framework-module-resize';

if (!hasOriginal(file)) {
  file.original = await resizer.adoptOriginal({
    storageRef: { bucket: PRIVATE_BUCKET, key: file.s3Key },
    maxBytes: 25 * 1024 * 1024,
  });
  await file.save();
}
// With a queue configured, inspect the report for any dispatch issues.
const report = await resizer.ensure(String(file._id), 'card', { mode: 'queue' });
if (!report.ok) console.warn(report.issues);
```

Build the ref from your server's own records, never a client-provided locator. `adoptOriginal` downloads and measures without uploading, saving or enqueuing. Its `maxBytes` lowers the general `limits.sourceBytes` cap for this call; `upload.maxBytes` does not apply to adoption. Set a per-call cap when a user action can trigger a large download.

The shipped locator shapes are `{ bucket, key, namespace? }` for S3 and `{ path, visibility, namespace? }` for local storage. S3 only accepts the configured buckets. Unsafe path components and unsupported local paths are refused; copy such an object to a new valid key before adopting it. Public SVG and public originals through decoders that do not permit them are refused. Adoption checks the bytes, not a filename extension.

Adopt each object once and save the returned revision. Calling adoption repeatedly creates new revisions and makes the prior previews outdated. An existing 0.5 original with complete locator data can instead receive a one-time persisted revision during the [migration](#migration-from-05).

During a gradual rollout, choose your legacy DTO when the new view is not ready:

```ts
const { view } = await resizer.readAndQueue(file, ['card']);
const picture = view.every((entry) => entry.status === 'ready')
  ? formatPictureUrls(view, { id: String(file._id) })
  : legacyPicture(file);
```

The application supplies `legacyPicture`. Adopting a preview's own file as an original is unsafe for cleanup; copy it to a new key first. A public legacy file does not become private merely because it was adopted.

## Without the framework

### `createResizer` {/* #create-resizer */}

Connect Mongo and apply schema/index migrations before awaiting the factory. Your `File` schema spreads `resizeMediaSchemaFragment` from the Mongo entry and uses `minimize: false`. Profiles can be the same `src/resize-profiles.ts` catalog used above:

```ts
import mongoose from 'mongoose';
import { createResizer } from '@adaptivestone/framework-module-resize';
import { profiles } from './resize-profiles.ts';
import File from './models/File.ts';

export const images = await createResizer({
  storage: {
    driver: 'local', rootDir: './var/media', publicBaseUrl: '/media',
  },
  database: {
    driver: 'mongo', connection: mongoose.connection, mediaModel: File,
  },
  queue: 'default',
  queues: { default: { driver: 'database' } },
}, {
  profiles,
  pipelines: { default: { version: '1' } },
});
```

The factory takes one config object and an options object. Pass `profiles` in the options. `storage`, `media` and `tasks` in the options can supply drivers in code. Set the config’s `queue` to a name in `queues`, or use `false` for inline-only work. Omit `queues` when no queue is needed. The async factory returns a verified, independent **unregistered** instance. Use it directly. Unlike framework adapters, it is not discovered by `getResizer` or a worker's default list. A worker receives it explicitly:

```ts
import { runWorker } from '@adaptivestone/framework-module-resize';

const stop = new AbortController();
process.once('SIGTERM', () => stop.abort());
process.once('SIGINT', () => stop.abort());
await runWorker({
  signal: stop.signal,
  resizers: [images],
  queue: 'default',
  sharp: { concurrency: 1, cache: false },
});
```

In a separate migration, use `createResizeModels(connection)` from the Mongo entry to obtain the package models, then create their indexes. Do not add index creation to HTTP startup. `createResizer` does not do it for you. Storage-only factories may omit profiles, but `read`, `ensure` and `readAndQueue` require a catalog.

### Wired by hand

For explicit inline-only wiring:

```ts
import { Resizer } from '@adaptivestone/framework-module-resize';
import { LocalFsStorage } from '@adaptivestone/framework-module-resize/drivers/fs.js';
import { MongoMediaStore } from '@adaptivestone/framework-module-resize/drivers/mongo.js';
import { profiles } from './resize-profiles.ts';

const images = new Resizer({
  profiles,
  media: new MongoMediaStore({ model: File }),
  storage: new LocalFsStorage({ rootDir: './var/media', publicBaseUrl: '/media' }),
});
await images.verify();
```

`new Resizer` is unregistered unless `register: true` is explicit. For several instances sharing a queue, create the parts once with `mongoParts` and pass those same parts to each Resizer. Mongo's task queue carries its own gate and needs no lock store; SQS and most custom brokers require a lock store. See the [manual-wiring reference](https://github.com/adaptivestone/framework-module-resizer#without-the-framework).

## Configuration

Framework storage, media model and image settings are per Resizer. Queues, coordination and worker settings come from the primary `resize.ts`. Code options override configured driver parts. Output formats belong to profiles. `upload.formats` controls accepted inputs and `encode.formats` configures encoders. A second Resizer's config selects an already declared queue name.

| Setting | Default / use |
|---|---|
| `upload.maxBytes` | 25 MiB |
| `upload.formats` | JPEG, PNG, WebP, AVIF, GIF, SVG input IDs |
| `upload.verify` | `'none'`; `'decode'` verifies raster pixels before storing |
| `encode.formats` | Codec settings; replacement maps must contain all profile output formats |
| `encode.sharpen` | `{ cover: true, inside: false }`; set to `false` to disable sharpening |
| `animated` | `false` |
| `concurrency` | 4 simultaneous variants, also constrained by raw pixel work |
| `limits.sourceBytes` | 256 MiB per original download |
| `limits.sourcePixels` | 50,000,000 total source pixels |
| `limits.inputPixels` | 268,402,689 decoder pixel cap |
| `limits.resultDimension` | 5000 maximum result side |
| `limits.animationFrames` | 64 |
| `limits.processingTimeoutSeconds` | 30 per decode, resize or encode operation |
| `limits.failOn` | `'error'` decode strictness |
| `cleanup` | `true`; disable for shared object references |
| `cleanupRetentionMs` | 86,400,000 (24 hours) before retired URLs can be deleted |

The scheduler bounds concurrent raw raster work by `min(limits.sourcePixels, limits.inputPixels)`. It does not bound arbitrary application allocations or native codec memory. Tune image concurrency and worker Sharp concurrency together, then size worker memory for the largest allowed source and outputs.

Queue timing belongs on each named queue. `coordination` controls broker gate TTL and dead-letter cooldown. `worker.sharpConcurrency` defaults to 1, `worker.sharpCache` to false, and `worker.stopGraceMs` is opt-in. See the [config reference](https://github.com/adaptivestone/framework-module-resizer#config-reference) for exact shapes and defaults.

## Errors

Every thrown module error extends `ResizeError` and has `code` and `retryable`. Use `ResizeError.isResizeError(error)` across package boundaries. Setup and invalid-profile calls can throw; `ensure` normally reports operational outcomes per variant. Read entries report unavailable snapshot/URL state without rendering.

```ts
import { ResizeError } from '@adaptivestone/framework-module-resize';

try {
  const report = await resizer.ensure(mediaId, ['card'], { mode: 'inline' });
  if (!report.ok) console.warn(report.issues);
} catch (error) {
  if (!ResizeError.isResizeError(error)) throw error;
  console.error(error.code, error.retryable);
}
```

| Code / result | Action |
|---|---|
| `RESIZE_CONFIG_INVALID`, unknown profile or pipeline | Fix the catalog/config and verify at boot |
| `RESIZE_NOT_READY` from `read` | Await initialization/verification before serving DTOs |
| `RESIZE_CONFIG_MEDIA_MODEL_UNKNOWN` | Match `mediaModelName` to the registered framework model |
| `RESIZE_MONGO_MEDIA_MODEL_OUTDATED` | Spread the current media schema, including revision and cleanup fields |
| `RESIZE_MEDIA_REVISION_MISSING` | Backfill original revisions before requesting profiles |
| `RESIZE_MONGO_MODEL_OUTDATED` | Extend the package task model and apply its index migration |
| `RESIZE_MONGO_INDEX_MISSING` | Apply the index migration before producers and workers |
| `RESIZE_SOURCE_DAMAGED` | Replace the input; a final refusal is not fixed by retries |
| `RESIZE_SOURCE_DECODE_FAILED` | Inspect the cause; unclassified failures can be retryable |
| `RESIZE_STORAGE_NOT_FOUND` | Restore or correct the original; the failure is retryable |
| `RESIZE_QUEUE_TIMEOUT` / `unconfirmed` | Remote outcome may be unknown; retry according to the result |
| `superseded` | Reload current media; do not blindly publish output from the old source |

Do not show raw SDK or engine messages to clients. The [error reference](https://github.com/adaptivestone/framework-module-resizer#error-codes) lists all codes and retry rules. Upload/adoption have their own input refusals; handle them independently from preview-command results.

## Testing your integration {/* #testing */}

Test the actual catalog and stored output. For a framework integration, initialize the framework [test harness](09-testsing.md) before first Resizer use and point it at your model/config folders. The harness disables automatic index creation, so create test queue indexes explicitly before worker verification. Use a temporary public storage directory and remove its private sibling during teardown.

A useful inline test uploads a small fixture, saves its original, ensures both `card` and `gallery`, reloads the media and asserts:

- Every requested format is `ready`, with a working public URL and actual dimensions.
- Cover output has the intended card ratio; inside output keeps the whole portrait without borders.
- A new source revision hides the previous source's rows.
- Empty invalidation fences a render already in flight.
- Failed cleanup stays persisted and a later drain retries it.

For background tests, request `mode: 'queue'`, run `runWorker` with an abort signal, wait for task completion, reload and call `read`. Wait on the terminal **task state**, not only `previews.length`: rows can be stored before task finalization. A dead task must fail the test rather than count as completed rendering. Stop and await the worker before deleting its storage folders.

Framework adapters register themselves; directly created instances must be passed as `resizers: [images]`. Use one construction site per name even if the runner evaluates setup twice. The [integration-testing reference](https://github.com/adaptivestone/framework-module-resizer#waiting-for-a-task-in-tests-and-monitors) explains task polling, and the [duplicate-import note](https://github.com/adaptivestone/framework-module-resizer#tests-that-evaluate-srcresizerts-twice) covers repeated module evaluation.

## Metrics {/* #metrics */}

Import `LogMetrics`, `NoopMetrics` and `ResizeMetrics` from `…/drivers.js`. The default `LogMetrics` writes one activity summary per minute and task/variant outcome lines. A framework adapter uses the app logger. Disable metric output by passing `metrics: new NoopMetrics()` at construction; task failure logs still remain.

A custom `ResizeMetrics` sink receives counters, timings, bounded labels and separate ID context. Group time series by labels, not per-media context. Worker stop flushes its open summary; standalone scripts can call `await images.metrics.flush?.()` before exiting. See [metric names and examples](https://github.com/adaptivestone/framework-module-resizer#metrics).

## Operations and troubleshooting {/* #operations */}

### Invalidation and late work {/* #invalidation */}

```ts
const removedRefs = await resizer.invalidate({
  mediaId: String(file._id),
  pipeline: 'default',
});
```

Omit `pipeline` to invalidate every pipeline of this Resizer. The operation removes rows and increments the scope generation atomically, including when there are no rows. A renderer that began before invalidation cannot write them back. Other Resizers' scopes remain intact. Invalidation performs no rendering and no immediate file deletion.

With cleanup enabled, the removed files are already scheduled for delayed deletion. Do not immediately delete the returned refs; doing so bypasses the retention window for cached pages. Reload the document, then `ensure` or `readAndQueue` when replacements are wanted.

Every commit also checks the original source revision and observed target-row signatures. A late renderer cannot overwrite a newer recipe or backfill dimensions onto a replaced original. Queue gates reduce duplicate work; they are not a substitute for this store-level atomic fence. Keep media reads authoritative when deciding file reachability; a lagging secondary is unsafe for cleanup.

### Delayed cleanup {/* #deleting-files */}

Replacing or invalidating a row persists its file's retirement in `resizeCleanup` in the same document update. Old URLs remain available for `cleanupRetentionMs`, default 24 hours, to cover cached pages and delayed image loading. There is no automatic background timer: schedule maintenance for media with due entries.

```ts
// In a host maintenance job, with an index on resizeCleanup.notBefore at scale:
const now = new Date();
const due = File.find({ 'resizeCleanup.notBefore': { $lte: now } })
  .select('_id').cursor();
for await (const file of due) {
  const result = await resizer.drainCleanup({ mediaId: String(file._id), now, limit: 100 });
  // result.deleted and result.failed describe storage deletion outcomes.
}
```

A drain reloads the media, protects objects still referenced by any current preview or the original, and acknowledges successful deletions only. Failures remain persisted for retry. A missing object is success. Repeat drains are safe; choose retention to cover your application's URL lifetime.

Keep `cleanup: false` and do not use document-local file deletion when objects can be shared across documents or databases, including a staging copy on production storage. A custom delete-capable storage must allocate unique object addresses for uploads. The reachability check sees one media document, not a global reference graph.

Keep a storage sweep for crashes, unknown upload outcomes and abandoned originals. Protect live originals, current previews and retained cleanup refs; apply an age margin. Never sweep solely by the current `previews` array while retention is active.

### Immediate revocation {/* #revocation */}

```ts
const result = await resizer.revoke({ mediaId: String(file._id), pipeline: 'default' });
```

Revocation increments the generation, removes current rows and immediately attempts deletion of both current and previously retired objects in the selected scope. Inspect failures and retry. It affects origin storage; purge CDN or other cached copies separately. Use it for withdrawn or security-sensitive output. Invalidation by itself retains old files for the delay.

Perform revocation and cleanup after the host database transaction commits. Deleting a file cannot be rolled back by a database abort. Inline work that can reclaim unpublished uploads also belongs outside a host transaction.

### Deleting a media {/* #deleting-a-media */}

Delete the document first and pass the database's returned snapshot, including retained cleanup entries:

```ts
const deleted = await File.findOneAndDelete({ _id: file._id });
if (deleted) {
  const result = await resizer.deleteMedia({ media: deleted });
  // Defaults to retaining the original. Use originals: 'delete' deliberately.
}
```

If the deletion happens in a transaction, wait for commit before deleting files. A copy loaded before document deletion can miss rows written in between. `deleteMedia` removes this Resizer's preview files and retained refs; `originals: 'delete'` additionally removes the original. Inspect returned `failed` refs and retry through host maintenance. Do not use it when files are shared across media or databases.

### Common symptoms

| Symptom | Check |
|---|---|
| Every read entry is `unavailable` / `projection` | Load `resizeMediaPaths`, persist a source revision, and keep preview arrays valid |
| Worker finishes but DTO remains missing | Reload the document; reads use their supplied snapshot |
| Card has borders or shows the whole portrait | Use a `cover` card profile and remove any step that adds padding; keep gallery `inside` |
| A small original has smaller output than the profile bounds | No-enlargement is the default; opt into `upscale` when required |
| Requests are `accepted` but images never appear | Check worker startup, current recipes, task state, dead letters and original availability |
| Enqueue returns `unconfirmed` | Check queue configuration, timeout, lock/backend failure and retryability |
| Previews keep being replaced | Deploy identical profiles, image settings and pipeline versions in all producers/workers |
| Storage keeps retired files | Schedule drains, check due dates, cleanup setting, delete support and permissions |
| URLs contain localhost | Set the public base URL in that environment |
| `RESIZE_NO_RESIZER` at worker startup | Import the common construction site, or pass direct instances explicitly |

### Updating from 0.8.0

Keep your profiles, queues and indexes. The built-in models require no data migration. Update the API and workers together and run `verify()` at startup.

- Custom MongoDB schemas must preserve `original.storageRef`, preview rows and cleanup records. Use `resizeMediaSchemaFragment` or verify a save and reload with your own storage references.
- Sharp rejects `force: false` and non-image outputs (`raw`, `dz` and `tile`). Fix the encoder settings and invalidate any affected previews that would otherwise remain cached.
- Existing SVG previews stay cached. To regenerate them at the new `beforeSteps` scale, invalidate the affected previews or bump the pipeline version.
- S3 bucket URLs use the configured `region`, then `AWS_REGION` at construction, then `us-east-1`. Set `region` or `publicBaseUrl` explicitly when only your SDK profile or injected client knows the region.

### Migration from 0.7 {/* #migration-from-07 */}

Version 0.8 changes profile declarations, reports and package entry points. Existing stored previews and queued recipes can be reused when names, geometry, formats, image settings and pipeline versions remain unchanged.

1. Flatten each profile. For example, `{ geometry: { mode: 'cover', width: 160, height: 160 } }` becomes `{ mode: 'cover', width: 160, height: 160 }`. Omit `formats` for a single WebP output. Keep other format lists in their original order. Pipeline steps still receive `meta.variant.geometry`. Unknown profile keys now fail validation.
2. Remove the import and spread of `defaultFrameworkResizeConfig`. Supply only the settings you override. Arrays and `encode.formats` replace their defaults as a whole. Pass custom driver registrations through the constructor’s `drivers` option. An explicit `FrameworkResizer({ config })` must omit the process-wide `queues`, `worker` and `coordination` sections. Keep those in the primary `src/config/resize.ts`.
3. Update callers to use the report returned by `ensure` and `readAndQueue`. Use `report.issues` for failures and `report.ready` to check that all requested previews are stored. An accepted task makes `ok` true while previews can remain pending. The old `demand` field is now `results`.
4. Move driver and worker contracts, storage reference types and metrics to `…/drivers.js`, raster helpers and hooks to `…/pipeline.js`, error subclasses to `…/errors.js` and test registry helpers to `…/testing.js`. `ResizeError` remains at the main entry.
5. Replace a copied task model with a subclass of `…/framework/ResizeTaskModel.js`. Preserve any host-specific fields, `fileRef` and indexes. Keep the direct import for framework code generation. Apply required indexes in a migration before starting workers.
6. If using the retired Lambda push entry, stop producers, drain old deliveries and move to a polling SQS worker before resuming. Database and SQS polling workers can retain the existing task and media schemas.

Use `resizeMediaPaths` in fresh queries. Custom `MediaStore.loadMedia` must return a `previews` array, even when empty. When `readAndQueue` needs to dispatch missing work from a snapshot without generation counters, it reloads the source and checks the revision before dispatch. Run TypeScript checks and `await resizer.verify()` at boot, then test an inline preview, an accepted queue task and a fresh read after the worker finishes. The scaffold check covers files and references only.

For the complete examples and rollout details, see the [0.8 upgrade guide](https://github.com/adaptivestone/framework-module-resizer/blob/main/UPGRADING.md#from-070-to-080).

### Migration from 0.6 {/* #migration-from-06 */}

Version 0.7 simplifies profile geometry, factory options and callback metadata. Plan the rollout in this order.

1. Stop producers that request width-only or height-only profiles and drain the affected work with the 0.6 workers. Keep old workers running until that work has drained. Queues and two-sided preview recipes are preserved when their settings stay the same.
2. Change `mode: 'width'` to `mode: 'inside'` with `width`, and `mode: 'height'` to `mode: 'inside'` with `height`. Keep both bounds for existing `inside` and `cover` profiles. Rename `encode.sharpen.fit` to `encode.sharpen.inside`. It defaults to `false`. Set it to `true` if you need the previous one-sided sharpening behavior. This also changes the output of other inside profiles.
3. Keep output `formats` on each profile. Remove the top-level `formats` setting and retain `upload.formats` and `encode.formats` as needed. Verification checks encoders selected by profiles.
4. Use `createResizer(config, { profiles, storage, media, tasks })` for the direct factory. The driver options are optional. Put the selected queue name or `false` in the config’s `queue` field. `new Resizer` and `new FrameworkResizer` remain available.
5. Remove `meta.ctx` from pipeline steps and the empty final `ctx` argument from observers. Step metadata includes `media`, `source` and `signal`, with `scale` for `beforeSteps` or `variant` for `steps`. `variant` exposes `profile`, `format` and `geometry`.
6. Replace `--eager` with `--inline` in scaffold commands and CI checks. Deploy workers with the matching catalog and versions before restarting producers.

Continue with the [0.7 migration steps](#migration-from-07) after reaching 0.7. The 0.6.1 release retries missing variants after a partial write conflict. A failed delivery that leaves new Mongo work pending emits `onTaskFailed`. Reserve `onTaskDeadLettered` for final failures. Keep API and worker versions aligned.

### Migration from 0.5 {/* #migration-from-05 */}

0.6 removes the size/filter API and requires revision-fenced storage. The examples in this section use the 0.6 API. Continue through the [0.7](#migration-from-06) and [0.8](#migration-from-07) steps before deploying 0.8. Plan a coordinated deployment:

1. Stop 0.5 workers and producers. Drain or discard old task payloads; do not run old workers against new profile tasks.
2. Apply the current media fragment and task schema. Update copied task models and create required indexes through a migration. Normalize invalid preview arrays while preserving existing arrays.
3. Give each existing original a unique opaque persisted `sourceRevision` once. Keep its locator and dimensions. Every future replacement saves a fresh full upload/adoption result. Prefer a new storage key too.
4. Implement atomic `commit` and `invalidatePreviews` in custom media stores, plus persistent cleanup methods where used. Remove append/replace overrides and immediate observer deletion. Schedule cleanup drains.
5. Move the application allowlist into named profiles. Use `cover` for cards and `inside` for a whole-photo gallery. Decide output formats and enlargement policy explicitly. Rename `variantSteps` to `steps` and bump pipeline versions for pixel changes.
6. Update controllers and DTOs with the table below. Await the direct factory; verify framework adapters at boot. Deploy the same profiles and versions to every worker and producer.
7. Retire old raw-size rows and files deliberately after the application's transition window. New profile identities use `@profile` and do not reuse legacy size identities.

| Old API | 0.6 replacement |
|---|---|
| `resolve` without enqueue | `read(file, names)` |
| `resolve` with lazy generation | `await readAndQueue(file, names)`; use `view` and inspect the report’s `results` in 0.8 |
| `generate` | `await ensure(mediaId, names, { mode: 'inline' })` |
| `prewarm` | `await ensure(mediaId, names, { mode: 'queue', queue })` |
| `invalidate({ media, pipeline })` | `invalidate({ mediaId, pipeline })` |
| Raw sizes, fit sizes and request filters | Fixed `ProfileCatalog` definitions selected by name |
| Pipeline `variantSteps` | Rename to `steps`; `beforeSteps` remains unchanged |
| `resolveSizes`, `beforeEnqueue`, `formatPublicUrls` hooks | Host selection, explicit commands and `formatPictureUrls(view)` |
| Synchronous `createResizer` | Await the verified factory and pass its instance explicitly to workers |
| Automatic registration of direct `new Resizer` | Opt into `register: true` for discovery; otherwise pass the instance explicitly |
| `appendPreviews` / `replacePreviews` | Required revisioned store commands |

There is no non-persisting rendering mode. Save the original before `ensure`, inspect individual results and reload after writes. If external DTO consumers expect old keys, translate profile names to those keys in your serializer. The [upgrade guide](https://github.com/adaptivestone/framework-module-resizer/blob/main/UPGRADING.md) and [storage migration details](https://github.com/adaptivestone/framework-module-resizer/blob/main/docs/storage.md) cover the full rollout contract.
