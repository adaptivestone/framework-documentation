# Models

The framework is based on the [Mongoose](https://mongoosejs.com/) library and provides direct access to it.

The model handles database connections.

:::note

Model files are part of the [framework inheritance process](03-files-inheritance.md).

:::

The model uses a class with static methods and properties, providing auto-typing for each model. TypeScript helpers are also available to extract types from the model class.

## Lifecycle

The framework can do the following:

1. Load model files
2. Initialize model files

There are internal options for this (see the Commands section), which are mostly used in commands where you can skip model initialization or load the model without initializing it. This is useful in a few use cases, primarily for type generation.

Under normal conditions, the framework scans the `model` folder and loads all models using the inheritance process.

This is primarily to avoid model 'circular dependencies.'

### Duplicate framework copies

Every model extends `BaseModel` from `@adaptivestone/framework`. If **two different copies** of the framework end up installed (a duplicate/undeduped install), a model can extend `BaseModel` from one copy while the loader runs from the other. `instanceof BaseModel` compares prototype identity, so it is `false` across that copy boundary — and boot used to silently misroute such a model into the legacy (`AbstractModel`) branch, surfacing only later as a confusing downstream failure.

Boot now recognizes the model by its static shape (a `BaseModel` subclass without the `instanceof`) and **fails fast**, naming the offending model:

```text
Model 'Article' extends BaseModel from a DIFFERENT copy of @adaptivestone/framework than the one loading models, so `instanceof BaseModel` is false and it cannot be initialized. This means @adaptivestone/framework is installed more than once (a duplicate/undeduped install). Fix the duplication so a single copy is shared: run `npm ls @adaptivestone/framework` to find the extra copy, then dedupe (align versions, delete node_modules and reinstall, and check your lockfile).
```

The model loader prefixes this with the model name and file (`Failed to initialize model '<Name>' (<file>): …`). The fix is to collapse the duplicate so a single copy is shared:

```bash
npm ls @adaptivestone/framework
```

then dedupe — align versions, delete `node_modules` and reinstall, and check your lockfile. Genuinely legacy (`AbstractModel`-based) models still route to the legacy branch unchanged.

:::tip Module authors

If you publish a package that defines framework models (or otherwise imports `@adaptivestone/framework`), declare the framework as a **peer dependency**, not a regular dependency — that way the host app supplies the single shared copy instead of your package pulling in a second one. `npm link` during local development is the most common trigger for a duplicate copy, since the linked package resolves the framework from its own `node_modules`.

:::

## Base Model

The base model is the core of your models. It handles their structure and initialization.
We have provided a TypeScript example, but you can ignore the types if you only want to use JavaScript.
Using types is fully optional.

```ts
import { BaseModel } from "@adaptivestone/framework/modules/BaseModel.js";

// in case you need to access appInstance - appInstance.getConfig('s3');
import { appInstance } from "@adaptivestone/framework/helpers/appInstance.js";

// These are TypeScript helpers.
import type {
  GetModelTypeFromClass, // `GetModelTypeFromClass` returns model types from the class.
  GetModelTypeLiteFromSchema, // Schema-derived authoring type that breaks class cycles.
} from "@adaptivestone/framework/modules/BaseModel.js";

import mongoose, {
  type Aggregate,
  type Query,
  type Schema,
} from "mongoose";

// Reduced authoring types for static methods, instance methods, virtuals,
// and hooks while the class is still being defined.
type SomeModelLite = GetModelTypeLiteFromSchema<
  typeof SomeModel.modelSchema,
  typeof SomeModel.schemaOptions
>;
type SomeDocument = InstanceType<SomeModelLite>;

class SomeModel extends BaseModel {
  static initHooks(schema: Schema): void {
    // A place to initialize plugins, indexes, and so on.
    // This happens after the class is loaded into Mongoose but before Mongoose initializes it.
    // schema.plugin(PLUGIN_NAME);
    schema.index({ name: "text" }); // or indexes.

    // For hooks, there are two types of `this`: model and queries.
    // https://mongoosejs.com/docs/middleware.html#types-of-middleware
    schema.pre(
      'save',
      async function (this: SomeDocument) {
        ...
      }
    );
    schema.pre('findOneAndDelete', async function (
      this: Query<unknown, SomeDocument>
    ) {
      const docToDelete = await this.model.findOne(this.getFilter());
      ...
    });
    schema.pre('aggregate', function (
      this: Aggregate<unknown>
    ) {
      this.pipeline().unshift({ $match: { archived: { $ne: true } } });
    });
  }

  // The Mongoose schema goes here.
  // This is a complete Mongoose schema.
  // Please refer to the Mongoose documentation: https://mongoosejs.com/docs/guide.html
  static get modelSchema() {
    return {
      someString: { type: String, required: true },
      firstName: String,
      lastName: String,
      email: String,
      orders: [{
        type: mongoose.Schema.Types.ObjectId, // Use Schema.Types.ObjectId for a stored reference.
        ref: "Order", // Models are resolved after the framework has loaded them.
      }],
    } as const; // This helps generate better types (TypeScript only).
  }

  // The Mongoose schema options go here.
  // Please refer to the Mongoose documentation: https://mongoosejs.com/docs/guide.html#options
  static get schemaOptions() {
    return {
      read: "primary",
    } as const; // This helps to generate better types. (TypeScript only)
  }

  /**
   *  Object with static methods.
   * this.app.getModel('SomeModel').findByEmail('email');
   * this.app.getModel('SomeModel').getInfoStatic();
   *
   */
  static get modelStatics() {
    return {
      findByEmail: async function findByEmail(
        this: SomeModelLite, // A type helper to map to the correct `this` context.
        email: string
      ) {
        const instance = await this.find({ email });
        return instance;
      },
      getInfoStatic: async function getInfoStatic(
        model: SomeDocument
      ) {
        await model.populate("orders");
        return {
          _id: model.id,
          email: model.email,
        };
      },
      getInfoStaticWithOrders: async function getInfoStatic(
        model: SomeDocument
      ) {
        const populated = await model.populate<{
          orders: Array<{ id: string; total: number }>;
        }>("orders");
        return {
          _id: populated.id,
          email: populated.email,
          orders: populated.orders,
        };
      },
    };
  }

  /**
   * We should also have instance methods for the model to interact with.
   * const SomeModel = appInstance.getModel('SomeModel');
   * const someModel = await SomeModel.findOne({email:"cfff"});
   * const data = await someModel.getInfo(); // call instance method
   */
  static get modelInstanceMethods() {
    return {
      getInfo: async function getInfo(this: SomeDocument) {
        return {
          _id: this._id,
          email: this.email,
        };
      },
            // anotherMethod,
    };
  }

  /**
   * We should also have virtual methods for the model to interact with.
   * const SomeModel = appInstance.getModel('SomeModel');
   * const someModel = await SomeModel.findOne({email:"cfff"});
   * const fullName = await someModel.fullName // virtual field
   * someModel.fullName = 'Jean-Luc Picard';
   */
  static get modelVirtuals() {
    return {
      fullName: {
        // virtual field
        options: {
          type: Object, // schema
        },
        get(this: SomeDocument) {
          // Getter
          return `${this.firstName} ${this.lastName}`;
        },
        async set(this: SomeDocument, v: string) {
          // Setter
          const firstName = v.substring(0, v.indexOf(" "));
          const lastName = v.substring(v.indexOf(" ") + 1);
          this.set({ firstName, lastName });
        },
      },
    }; // make sure that you not put it as a const
  }

}

export default SomeModel;

// It's good practice to return the type from the model.
export type TSomeModel = GetModelTypeFromClass<typeof SomeModel>;
```

## Authoring types and complete model handles

There is only one runtime schema: `SomeModel.modelSchema`. The two helpers show
that schema at different points in TypeScript's class evaluation:

| Type | Use it for | What it contains |
| --- | --- | --- |
| `GetModelTypeLiteFromSchema<typeof Model.modelSchema, typeof Model.schemaOptions>` | `this:` annotations inside the class while its members are still being inferred | Schema fields and native Mongoose model/document operations |
| `GetModelTypeFromClass<typeof Model>` | Generated types, exports, controllers, services, commands, and tests after the class is complete | Schema fields plus the class's statics, instance methods, and virtuals |

The reduced type cannot include a custom static, method, or virtual that
TypeScript is currently in the middle of inferring. Trying to use the complete
class-derived type inside that same member creates a circular type. This is a
TypeScript evaluation boundary, not a second schema and not a reduced runtime
model.

Keep the reduced alias beside the class-authoring context. Export the complete
class-derived handle:

```ts
type SomeModelLite = GetModelTypeLiteFromSchema<
  typeof SomeModel.modelSchema,
  typeof SomeModel.schemaOptions
>;
type SomeDocument = InstanceType<SomeModelLite>;

export type TSomeModel = GetModelTypeFromClass<typeof SomeModel>;
```

For two complete model classes that refer to each other, put one deliberate
annotation or deferred boundary at the cycle. Renaming the reduced helper or
wrapping the same circular inputs in another conditional type cannot make the
unfinished class available earlier.

## Type corrections in 5.4.1

:::info Requires framework 5.4.1 or newer

The corrections in this section are included in framework 5.4.1. Upgrade from
5.4.0 or earlier to use them.

:::

The schema remains the source of truth. The fixes cover these cases:

- **Nested IDs:** plain nested paths keep no generated `_id`, including inside
  arrays and other subdocuments. Explicit `_id` paths retain their declared
  type. Both inner and wrapper `_id: false` spellings are respected for nested
  documents and arrays. A disabled hydrated subdocument ID reads as `undefined`;
  its raw/lean counterpart has no generated ID field.
- **Schema options:** custom `typeKey` and top-level `_id: false` are carried
  through inference, including nested corrections and lean reads. Pass literal
  `schemaOptions` to `GetModelTypeLiteFromSchema` when they affect the result.
  Timestamp names and disabled timestamp fields follow those options too.
- **Wrapped field overrides:** `TsTypeOverride<TRaw, THydrated>` works inside
  both bare arrays and `{ type: [...] }` arrays. Loaded subdocuments use the
  hydrated override; their `toObject()` results retain the raw override.
- **Virtuals:** a getter's return type determines the exposed value. A
  setter-only virtual accepting `V` is writable and has type `V | undefined`
  when read; assigning it does not imply a readable value is stored. Setters
  remain writable when declared `as const`. A populate virtual without a
  getter or setter is `unknown` and needs narrowing.
- **The `id` virtual:** `schemaOptions: { id: false }` no longer promises an
  `id: string`, and an actual schema path named `id` retains its own type.

### Remaining Mongoose typing limits

A custom virtual named `id` can still intersect with Mongoose's default
`id: string`. A non-string result can therefore collapse to `never`; use a
schema path for a stored value or choose a different virtual name.

Mongoose can accept `null` array elements even where its inferred element type
omits `null`. Lean results also do not acquire hydration defaults. Treat these
as limits of the inferred types when handling such data; successful type
checking is not a replacement for runtime validation or null checks.

## Schema options that affect types

Pass `typeof Model.schemaOptions` as the second argument whenever schema options
affect a document or query result. Keep the options literal with `as const`.

Timestamp options are reflected exactly: either timestamp can be disabled or
renamed, and an omitted key in an object-form timestamp configuration keeps its
default name.

```ts
class AuditModel extends BaseModel {
  static get modelSchema() {
    return { event: { type: String, required: true } } as const;
  }

  static get schemaOptions() {
    return {
      timestamps: { createdAt: "created_on", updatedAt: false },
    } as const;
  }
}

type AuditModelLite = GetModelTypeLiteFromSchema<
  typeof AuditModel.modelSchema,
  typeof AuditModel.schemaOptions
>;
type AuditDocument = InstanceType<AuditModelLite>;

declare const audit: AuditDocument;
audit.created_on; // Date
// audit.createdAt; // Type error: renamed
// audit.updatedAt; // Type error: disabled
```

Mongoose can also make queries lean by default at schema level. With
`lean: true` (or an object-form lean configuration), ordinary reads return plain
objects. Opt out per query when document methods are required:

```ts
class LeanRecord extends BaseModel {
  static get modelSchema() {
    return { title: { type: String, required: true } } as const;
  }

  static get schemaOptions() {
    return { lean: true } as const;
  }
}

type LeanRecordModel = GetModelTypeFromClass<typeof LeanRecord>;
declare const LeanRecordHandle: LeanRecordModel;

const plain = await LeanRecordHandle.findOne();
// plain?.save(); // Type error: the result is a plain object

const document = await LeanRecordHandle.findOne({}, null, { lean: false });
await document?.save(); // Hydrated document
```

If `schemaOptions` is not passed to the schema-derived helper, TypeScript cannot
recover those options from `modelSchema` alone.

:::warning

Models are instantiated once per process, and their instances are then cached. Do not expect constructor or `init` hook calls on every model load.

:::

:::tip

Please do not use the plural form for model names.

**Bad** - Coin**s**

**Good** - Coin

:::

:::tip Annotating `this` on instance methods

An instance method may declare an explicit `this:` to type its body — handy when
the body assumes a narrower shape than the raw document (a populated ref, a
non-null [plugin-reshaped field](#typing-plugin-reshaped-fields), sibling
methods):

```ts
getInfo: async function (this: SomeDocument) {
  return { _id: this._id, email: this.email };
},
```

That annotation types the **body only**. You still call the method directly on
the document — `doc.getInfo()` — on any model handle; the framework drops the
authored `this` from the caller-facing type, since a method accessed on its own
document always has the right `this` at runtime. No `(schema.methods.x as …)
.call(doc, …)` cast is needed.

:::

:::tip Annotating `this` in middleware

Use the context for the middleware category, not one model type everywhere:

```ts
// Document middleware
schema.pre("save", function (this: SomeDocument) {
  this.email;
});

// Query middleware
schema.pre("findOneAndUpdate", function (
  this: Query<unknown, SomeDocument>
) {
  this.getFilter();
  this.getUpdate();
});

// Aggregate middleware
schema.pre("aggregate", function (this: Aggregate<unknown>) {
  this.pipeline();
});
```

The same annotations work when hooks are registered in a loop. A query's
`this` is a Mongoose `Query`; it is not the model and not a hydrated document.

:::

## Typing plugin-reshaped fields

Some Mongoose plugins reshape a field after the schema literal is declared. An
intl plugin may store a locale map behind a `String` path, an encryption plugin
may store a cipher object, and a custom getter may expose a different hydrated
value. The framework can only infer the declared `type:` unless you describe the
plugin's transformation.

Mark the field with `TsTypeOverride<TRaw, THydrated = TRaw>`:

- `TRaw` is the stored shape used by casting/create inputs and lean results;
- `THydrated` is the value exposed by loaded Mongoose documents and hydrated
  subdocuments;
- omitting `THydrated` preserves the original one-type behavior.

Both marker properties are phantom TypeScript fields and are never set at
runtime. The plugin remains responsible for the transformation.

:::info Version requirement

Distinct raw and hydrated overrides require framework **5.2.3 or newer**. The
one-argument `TsTypeOverride<T>` form works in earlier v5 releases and remains
source-compatible.

:::

### One value type on both surfaces

Use one type argument when the plugin exposes the same reshaped value on raw and
hydrated documents:

```ts title="/src/models/Event.ts"
import { BaseModel } from "@adaptivestone/framework/modules/BaseModel.js";
import type { TsTypeOverride } from "@adaptivestone/framework/modules/BaseModel.js";

type EncryptedValue = { ciphertext: string; keyId: string };

function encryptedString<C extends object>(field: C) {
  return field as C & TsTypeOverride<EncryptedValue>;
}

export default class Event extends BaseModel {
  static get modelSchema() {
    return {
      secret: encryptedString({ type: String, encrypted: true }),
      schedule: [{ secret: encryptedString({ type: String, encrypted: true }) }],
      plainField: { type: String }, // unmarked → still `string`
    } as const;
  }
}
```

The static type now follows the runtime value everywhere — no casts:

```ts
const Event = this.app.getModel("Event");
const event = await Event.findOne();
event?.secret?.ciphertext; // `secret` is EncryptedValue
event?.schedule?.[0]?.secret?.keyId; // any depth (nested + subdoc arrays)
event?.plainField; // unmarked field is still `string`
```

### Different raw and hydrated values

A virtual getter can expose a different value from the one stored in MongoDB.
Describe both surfaces once in an application-side schema factory. Include every
state the getter can return—for example, an intl getter may normally return the
selected string but expose the complete locale map after a document method
changes its mode:

```ts title="/src/models/Event.ts"
import { BaseModel } from "@adaptivestone/framework/modules/BaseModel.js";
import type { TsTypeOverride } from "@adaptivestone/framework/modules/BaseModel.js";

type Language = "en" | "fr";
type IntlText = Partial<Record<Language, string>>;
type IntlHydratedValue = string | IntlText;

function intlString<C extends object>(field: C) {
  return field as C & TsTypeOverride<IntlText, IntlHydratedValue>;
}

export default class Event extends BaseModel {
  static get modelSchema() {
    return {
      title: intlString({ type: String, required: true, intl: true }),
      schedule: [
        { title: intlString({ type: String, required: true, intl: true }) },
      ],
    } as const;
  }
}
```

The raw shape is accepted when creating the document. The returned document is
hydrated, while `.lean()` returns the raw locale map:

```ts
const Event = this.app.getModel("Event");

const event = await Event.create({
  title: { en: "Title", fr: "Titre" },
  schedule: [{ title: { en: "Session", fr: "Séance" } }],
});

if (typeof event.title === "string") {
  event.title.toUpperCase(); // selected-language getter state
} else {
  event.title.en; // full-languages getter state
}

const raw = await Event.findById(event._id).lean();
raw?.title.en; // IntlText

const item = event.schedule.create({
  title: { en: "Next", fr: "Suivante" },
});
event.schedule.push(item);
// `item.title` is IntlHydratedValue; its create input was IntlText.
```

Prefer the plugin's nested raw value (`title: { en, fr }`) when its setter
supports it. `TsTypeOverride` describes a field's values; it deliberately does
not synthesize plugin-specific dotted root keys such as `"title.en"` for every
model operation.

:::note

The override is **opt-in** and a strict **no-op** for any field without the
marker — existing models are unaffected. It recurses into nested objects and
subdocument arrays, so a reshaped field can appear at any depth. The same marker
works for any runtime-reshaping plugin (encrypted fields, custom getters, …), not
just intl plugins. The framework does not interpret plugin-specific options such
as `intl: true`; the small application-side factory is the explicit type/runtime
boundary.

:::

## Typing populated references

A reference field (`{ type: Schema.Types.ObjectId, ref: "User" }`) is typed as an
`ObjectId` — that is what is stored, and what you get back when the field is
**not** populated. After `.populate(...)` the runtime value is the referenced
document, but the inferred type stays `ObjectId` (Mongoose cannot know at the
schema level which queries populate it). There are two cast-free ways to type the
populated value, depending on how often you populate the field.

**Per call — `.populate<T>()`.** When you populate occasionally, pass the
populated shape as the type argument at the call site. The returned document is
typed with that field replaced:

```ts
const Boat = this.app.getModel("Boat");
const boat = await Boat.findOne();
const populated = await boat!.populate<{ owner: { email: string } }>("owner");
populated.owner.email; // typed — no cast
```

**Always — mark the field.** When a field is almost always read populated, mark it
with `TsTypeOverride` as the **union** of both states (`ObjectId` when not
populated, the document when it is). Reads then narrow without a cast:

```ts title="/src/models/Boat.ts"
import { BaseModel } from "@adaptivestone/framework/modules/BaseModel.js";
import type { TsTypeOverride } from "@adaptivestone/framework/modules/BaseModel.js";
import { Schema, type Types } from "mongoose";

type PopulatedOwner = { email: string; name: string };

function ref<C extends object, T>(field: C) {
  return field as C & TsTypeOverride<Types.ObjectId | T>;
}

export default class Boat extends BaseModel {
  static get modelSchema() {
    return {
      owner: ref<{ type: typeof Schema.Types.ObjectId; ref: "User" }, PopulatedOwner>({
        type: Schema.Types.ObjectId,
        ref: "User",
      }),
    } as const;
  }
}
```

```ts
const boat = await this.app.getModel("Boat").findOne();
// `owner` is `ObjectId | PopulatedOwner | undefined` — narrow before use:
if (boat?.owner && "email" in boat.owner) {
  boat.owner.email; // typed as PopulatedOwner
}
```

:::note

Refs that are not marked stay plain `ObjectId`, and `.populate<T>()` always works
regardless. Prefer the marker only for fields you consistently populate — the
union forces a narrowing check, which is the honest cost of a field that is
sometimes an id and sometimes a document.

:::

## Recovering a model from a document

Use Mongoose's typed `$model<T>()` method when document code needs its owning
model. Avoid casting `document.constructor`: Mongoose exposes that property as a
general constructor, so it does not preserve the framework model's statics.

```ts
declare const document: SomeDocument;

const SomeModelHandle = document.$model<TSomeModel>();
await SomeModelHandle.findByEmail(document.email ?? "");
```

On an existing document, prefer the no-argument `$model<T>()` overload. The
named overload (`$model<T>("SomeModel")`) passes through a broader Mongoose
constraint that can reject schema-specific model types. For a model selected by
a runtime string, use the application's generated model registry or define a
small local capability type for the operations that branch needs.

## Write inputs and query-local result types

A hydrated document type describes a document returned by Mongoose. It is not a
general create/insert DTO: hydrated subdocuments may contain generated `_id`
fields and document methods that are not present in a plain write payload.

Prefer inference for one-off writes:

```ts
declare const SomeModelHandle: TSomeModel;

await SomeModelHandle.create({
  someString: "required value",
  email: "reader@example.com",
  orders: [],
});
```

### Hydrated subdocuments and array writes

Raw write values and hydrated document properties intentionally have different
types. A plain value passed to `create()` has no generated fields yet. After
Mongoose hydrates it, a subdocument has its generated `_id` and an array of
subdocuments is a real `DocumentArray` with Mongoose's change tracking and
methods.

```ts
const Workflow = this.app.getModel("Workflow");

const workflow = await Workflow.create({
  entries: [{ label: "Initial" }], // no `_id` or defaulted fields required
});

workflow.entries[0]._id; // ObjectId: generated ids are required when read

workflow.entries.push({ label: "Review" }); // Mongoose casts the plain value

const approved = workflow.entries.create({ label: "Approved" });
workflow.entries.push(approved);
workflow.entries.id(approved._id); // hydrated DocumentArray method
```

The same distinction applies to defaulted subdocument fields: callers may omit
them from `Model.create()`, `DocumentArray.push()`, `DocumentArray.create()`, and
`DocumentArray.splice()` input, while the hydrated result exposes the value
Mongoose supplies. An inline `_id: false` removes the generated id instead; it
is not exposed as a usable field on the hydrated subdocument and is absent from
raw/lean results.

### Nested paths are not subdocuments

Only the `{ type: { … } }` spelling builds a subdocument, and only a subdocument
gets a generated `_id`. A plain nested object is a *path grouping*: Mongoose
stores `name.first` and `name.last`, and there is no `name._id` at any point.
The types follow that distinction on every surface, so the runtime shape
assigns without a cast or an `Omit<…>` bridge:

```ts
name: {
  first: { type: String }, // plain nested path — never an `_id`
  last: { type: String },
},
badge: {
  type: { label: { type: String } }, // subdocument — generated `_id`
},
```

```ts
user.name = { first: "Ada" }; // nothing to supply beyond the real fields
user.badge?._id; // ObjectId — a real subdocument
```

Use the `{ type: … }` form when you want a subdocument's own identity and
document methods; keep the plain form when you only want to group related fields
under one prefix.

Replacing a hydrated array with a native JavaScript array by direct property
assignment is intentionally rejected. A native array does not have
`DocumentArray.create()`, `id()`, casting, or change tracking, so accepting it as
the property's read type would make those APIs unsafe. Mutate the existing array
or use Mongoose's setter:

```ts
const replacement = [{ label: "Rebuilt" }];

workflow.entries.splice(
  0,
  workflow.entries.length,
  ...replacement,
);

// Alternatively, replace the whole path through Mongoose's casting setter.
workflow.set("entries", replacement);

// Type error: a native array is not a hydrated DocumentArray.
// workflow.entries = replacement;
```

For filtered hydrated values, keep the `DocumentArray` instance and replace its
contents:

```ts
const remaining = workflow.entries.filter((entry) => entry.label !== "Review");
workflow.entries.splice(0, workflow.entries.length, ...remaining);
```

A lean query returns raw values, so its array fields are ordinary JavaScript
arrays rather than `DocumentArray`s. This raw/hydrated split follows
[Mongoose's TypeScript subdocument model](https://mongoosejs.com/docs/typescript/subdocuments.html)
and does not require a second runtime schema or a separately maintained document
interface.

Primitive schema arrays similarly hydrate as Mongoose arrays rather than native
arrays. Mutate them in place or use `set()` for a whole-path replacement.

When an input crosses a service or command boundary, declare a local input type
containing the writable fields instead of reusing `SomeDocument`:

```ts
type CreateSomeModelInput = {
  someString: string;
  email?: string;
  orders?: mongoose.Types.ObjectId[];
};

const rows: CreateSomeModelInput[] = getRows();
await SomeModelHandle.insertMany(rows);
```

Population and aggregation are also query-local runtime choices. Use
`.populate<T>()` for the populated result and supply an explicit aggregation
result type:

```ts
const totals = await SomeModelHandle.aggregate<{
  _id: string;
  count: number;
}>([
  { $match: { email: { $ne: null } } },
  { $group: { _id: "$email", count: { $sum: 1 } } },
]);
```

Keep these contracts beside the operation that creates the shape. The framework
cannot infer an aggregation projection or a runtime-selected population state
from the static schema alone.

## Looking up models

Run type generation before type-checking. The generated `AppModelTypes` map
contains every resolved application model, including application overrides of
framework models. `getModel()` therefore accepts application models as well as
the built-in models—it is not limited to the framework's model names.

```ts
const User = this.app.getModel("User");
const user = await User.findOne({ email: "user@email.com" });

// A union of valid generated names produces the corresponding model union.
const modelName: "Article" | "Comment" = chooseModelName();
const Content = this.app.getModel(modelName);

// @ts-expect-error — no model with this generated name
this.app.getModel("Artcle");
```

Use the two lookup methods according to where the name comes from:

| Name source | Method | Return type | Missing model |
|---|---|---|---|
| Generated literal or union | `getModel(name)` | Exact model or model union | Rejected by TypeScript |
| Runtime `string` | `getModelOrThrow(name)` | Broad Mongoose model, never `false` | Throws an `Error` |

For example, a command may receive a model name only at runtime:

```ts
const modelName = process.env.MODEL_NAME;
if (!modelName) throw new Error("MODEL_NAME is required");

const Model = this.app.getModelOrThrow(modelName);
await Model.collection.dropIndexes();
```

`getModelOrThrow()` also has access to the generated map. Passing a known
literal or a valid-name union therefore keeps the same precise return type as
`getModel()`; only an unrestricted `string` widens to the common model type.

An unknown name, or a lookup before `Server.init()` completes, is logged and
then throws. If a model name comes directly from an HTTP request, validate it
against an allowed-name set first so the application can return an appropriate
client error rather than exposing an internal lookup failure.

## Configuration

The main configuration variable is the `MONGO_DSN` environment variable, which the model uses to connect to the database.

`config/mongo.ts` reads it as `connectionString`. Since 5.7.2 the same file also takes MongoDB driver options for `mongoose.connect`:

```ts title="/src/config/mongo.ts"
export default {
  connectionString: process.env.MONGO_DSN,
  // Every entry point: the HTTP server and CLI commands.
  options: { socketTimeoutMS: 30_000 },
  // CLI commands only, merged over `options`: no socket timeout for long migrations.
  cliOptions: { socketTimeoutMS: 0 },
};
```

- `options` is passed to `mongoose.connect` for every entry point. When the process runs a [CLI command](10-cli.md), `cliOptions` is merged over it key by key. The merge is not deep: a nested object in `cliOptions` replaces the one in `options`.
- Values are passed as given, `0` and `false` included. A key set to `undefined` in `cliOptions` removes that option, so the connection string decides.
- When the connection string and the options set the same option, the MongoDB driver resolves it.
- An `appName` in the options wins over the `MONGO_APP_NAME` environment variable, which the CLI sets for each command unless you set it yourself. Without one, `MONGO_APP_NAME` is used as before.

If your app has its own `config/mongo.ts`, add the keys there: your file replaces the framework's (see [File Inheritance](03-files-inheritance.md)).

## Built-in Models

The framework comes with a few built-in models.

### User

It is part of the authorization system and handles user storage, password hashing, and provides basic functions for token generation and user retrieval.

If you want to create your own user implementation, you should override or disable this one.

The authentication controller depends on this model.

#### API

```js
const UserModel = this.app.getModel("User");
const user = await UserModel.getUserByEmailAndPassword("email", "password");
// Stores a new 30-day session (its hash only) and returns { token, valid }.
// Since 5.5.1, if the password changed after `user` was loaded, it rejects with
// the same 400 `BadRequestError` as a wrong password: a custom login needs no catch.
const userToken = await user.generateToken();
const userPublic = await user.getPublic();
// `hashPassword` is a standalone helper, not a model static:
// import { hashPassword } from "@adaptivestone/framework/helpers/crypto.js";
const hashedPassword = await hashPassword("password");
const sameUser = await UserModel.getUserByToken(userToken.token);
const sameUserAgain = await UserModel.getUserByEmail(user.email);
// The token generators live in `userHelpers`, not on the model:
// import { userHelpers } from "@adaptivestone/framework/models/User.js";
const recoveryToken = await userHelpers.generateUserPasswordRecoveryToken(user);
const sameUserAgain2 = await UserModel.getUserByPasswordRecoveryToken(
  recoveryToken
);
// Both token lookups consume the token and save. Pass `{ save: false }` to
// only remove it from the returned document and persist it with your own
// changes in one `save()` (what the built-in reset and verify routes do).
const isSuccess = await user.sendPasswordRecoveryEmail(i18n);
const verificationToken = await userHelpers.generateUserVerificationToken(user);
const sameUserAgain3 = await UserModel.getUserByVerificationToken(
  verificationToken
);
const isSuccess2 = await user.sendVerificationEmail(i18n);
```

#### Customizing the User model

To replace the framework's `User`, drop your own `User.ts` into your project's
`models/` folder. The [inheritance process](03-files-inheritance.md) makes it win
over the framework's, and `getModel("User")` / `req.appInfo.user` are typed
against **your** model automatically (run `generatetypes` after adding it).

There are two ways to customize it.

**Add fields** — extend the framework's `User` and spread its schema:

```ts title="/src/models/User.ts"
import FrameworkUser from "@adaptivestone/framework/models/User.js";

export default class User extends FrameworkUser {
  static get modelSchema() {
    return {
      ...FrameworkUser.modelSchema,
      company: { type: String },
    } as const;
  }
}
```

The inherited auth statics and instance methods (`getUserByEmailAndPassword`,
`generateToken`, `getPublic`, …) keep working on your model with no casts.

**Reshape fields** — when you need to change a field's _shape_ (for example an
i18n `name`, or a singular `role` instead of `roles[]`), TypeScript can't express
a type _replacement_ through `extends` (the static-getter override is checked
covariantly, so it fails with `TS2417`). Compose instead: extend `BaseModel` and
reuse the framework's auth logic by spreading it in.

```ts title="/src/models/User.ts"
import { BaseModel } from "@adaptivestone/framework/modules/BaseModel.js";
import FrameworkUser from "@adaptivestone/framework/models/User.js";
import type { Schema } from "mongoose";

export default class User extends BaseModel {
  static get modelSchema() {
    return {
      name: { native: { type: String }, machine: { type: String } },
      email: { type: String },
      password: String,
      sessionTokens: [{ token: String, valid: Date }],
      role: { type: String },
      // …the rest of your schema
    } as const;
  }

  static get modelStatics() {
    return { ...FrameworkUser.modelStatics } as const;
  }

  static get modelInstanceMethods() {
    return { ...FrameworkUser.modelInstanceMethods } as const;
  }

  static initHooks(schema: Schema) {
    FrameworkUser.initHooks(schema); // keeps the password-hashing pre-save hook
  }
}
```

The shipped auth helpers are typed against small structural contracts
(`UserAuthDoc` / `UserAuthInstance` / `UserAuthModel`), so they stay callable on
your reshaped model without casts.

:::note

The auth statics (`getUserByEmailAndPassword`, `getUserByToken`, …) only read a
few fields — `email`, `password`, and the token arrays. Any model that keeps
those reuses them as-is. `getPublic` returns the framework's public shape, so
override it if your model reshapes the fields it reads (such as `name`).

:::

### Migration

The migration model is a helper for the migration subsystem. It stores the names of migrated files to ensure that each migration is only executed once.

Please refer to the `CLI/migrations` section for more details.

You should probably not use this model directly.

### Sequence

The Sequence model allows you to generate sequences by name. This is a cross-server-safe method for generating sequences in a distributed environment.

```javascript
const SequenceModel = this.app.getModel("Sequence");
// Will be 1.
const someTypeSequence = await SequenceModel.getSequence("someType");
// Will be 2.
const someTypeSequence2 = await SequenceModel.getSequence("someType");
// Will be 1, as the type is different.
const someAnotherTypeSequence = await SequenceModel.getSequence(
  "someAnotherType"
);
```

### Lock

The Lock model provides the ability to lock resources in a distributed environment.

This can be used for external requests, system actions, etc.

Imagine you have a high volume of traffic requesting data from an external system. You also have a cache for this data, but you must initially query the internal API to retrieve it. To prevent overwhelming the API, you want to ensure that you only request the data once and that other simultaneous requests wait for the result instead of making redundant calls. This is where the Lock model can help.

```javascript

const LockModel = this.app.getModel("Lock");

  /**
   * Acquires a lock based on the lock name.
   * @param {string} name
   * @param {number} [ttlSeconds=30]
   * @returns {Promise<boolean>}
   */
  async acquireLock(name, ttlSeconds = 30)

  /**
   * Releases a lock based on the lock name.
   * @param {string} name
   * @returns {Promise<boolean>}
   */
  async releaseLock(name)

  /**
   * Waits for a lock based on the lock name.
   * @param {string} name
   * @returns {Promise}
   */
  async waitForUnlock(name)

  /**
   * Gets the lock's remaining time based on the lock name.
   * @param {string} name
   * @returns {Promise<{ttl: number}>}
   */
  async getLockData(name)


  /**
   * Gets the locks' remaining time based on the lock names.
   * @param {string[]} names
   * @returns {Promise<{name: string, ttl: number}[]>}
   */
  static async getLocksData(names)

```

Example of usage:

```javascript

async someHTTPRequestWithExpensiveExternalAPI(req, res) {
  // We have some external requests, which can be simultaneous requests from different users.
  const LockModel = this.app.getModel("Lock");
  // Let's say it's AI processing of a video, for example.
  const { videoId } = req.appInfo.request;

  // Check if we already have it.
  const VideoAIModel = this.app.getModel("VideoAIModel");
  const videoAI = await VideoAIModel.findOne({ videoId });
  if (videoAI) {
    return res.json(videoAI.getPublic());
  }

  const lockName = `video-ai-processing-${videoId}`;

  // We don't have that video, so let's send it for processing using a lock.
  const isLockAcquired = await LockModel.acquireLock(lockName);
  if (isLockAcquired) {
    const result = await videoAIService.processVideo(videoId);
    const videoModel = await VideoAIModel.create({ videoId, result });
    // Release the lock.
    await LockModel.releaseLock(lockName);
    // Return the result.
    return res.json(videoModel.getPublic());
  }

  // We don't have a lock, so let's wait for one.
  await LockModel.waitForUnlock(lockName);
  // It looks like the external process is finished, so let's check for the result.
  const videoAI2 = await VideoAIModel.findOne({ videoId });
  if (videoAI2) {
    return res.json(videoAI.getPublic());
  }

  // If there's no result, we'll return an error.
  return res.status(500).json({ error: "Something went wrong" });
}
```

### KeyValue

A minimal persistent key/value store backed by MongoDB. Think of it as a tiny, shared "settings drawer" for your app: a place to keep small pieces of state that should survive restarts and be readable by every process — a lightweight cache, runtime configuration, feature flags, the cursor of a background job, and so on.

The model is intentionally schema-only — it adds no custom methods. The key is the document `_id` (a string), and the value is a `Mixed` field, so it can hold anything Mongoose can serialise (string, number, boolean, array, or nested object). You interact with it through the standard Mongoose API that every model already exposes.

```ts
static get modelSchema() {
  return {
    _id: { type: String, required: true },
    value: { type: Schema.Types.Mixed, required: true },
  } as const;
}
```

#### Usage

```js
const KeyValue = this.app.getModel("KeyValue");

// Set (create or overwrite). `upsert: true` makes it idempotent.
await KeyValue.findByIdAndUpdate(
  "config:theme",
  { value: "dark" },
  { upsert: true },
);

// Get. Returns the document or `null` when the key is missing.
const doc = await KeyValue.findById("config:theme");
const theme = doc?.value ?? "light"; // fall back to a default

// Any serialisable value works.
await KeyValue.findByIdAndUpdate(
  "config:features",
  { value: { newDashboard: true, limits: [10, 50, 100] } },
  { upsert: true },
);

// Read many keys at once.
const docs = await KeyValue.find({ _id: { $in: ["config:theme", "config:features"] } });
const map = new Map(docs.map((d) => [d._id, d.value]));

// Delete.
await KeyValue.deleteOne({ _id: "config:theme" });
```

:::tip

Use a `namespace:key` convention for the `_id` (for example `config:theme`, `cache:user-42`, `flag:beta-signup`). It keeps keys readable and makes prefix queries with a regular expression easy:

```js
const allConfig = await KeyValue.find({ _id: /^config:/ });
```

:::

#### Caching pattern

Because every process reads the same collection, `KeyValue` is a convenient cross-server cache for values that are expensive to compute but cheap to store.

```js
async function getExchangeRates(app) {
  const KeyValue = app.getModel("KeyValue");
  const cached = await KeyValue.findById("cache:exchange-rates");
  if (cached) {
    return cached.value;
  }

  const rates = await fetchExpensiveRatesFromExternalApi();
  await KeyValue.findByIdAndUpdate(
    "cache:exchange-rates",
    { value: rates },
    { upsert: true },
  );
  return rates;
}
```

Pair it with the [`Lock`](#lock) model when several requests might try to populate the same cache key at once, so the expensive work runs only once.

:::note

`KeyValue` is **persistent storage**, not an expiring cache — entries live until you delete them. There is no built-in time-to-live. If you need automatic expiration, add an `expireAt` date field and a TTL index in `initHooks`, the same way the `Lock` model does:

```ts
static initHooks(schema: Schema) {
  schema.index({ expireAt: 1 }, { expireAfterSeconds: 0 });
}
```

For request-scoped or in-memory caching, see the [Cache](11-cache.md) section instead.

:::

#### Concurrency

`value` is a `Mixed` field, so it is replaced as a whole — concurrent writers are last-write-wins. Do not read a value, mutate it in your code, and write it back if multiple processes update the same key; you may lose updates. For counters or fields that must change atomically, use MongoDB update operators directly (`$inc`, `$set` on a sub-path) or reach for the [`Sequence`](#sequence) model.
