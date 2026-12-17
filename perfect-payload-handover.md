# perfect-payload --- Complete Project Handover for Future AI Assistants

> **Purpose:** This document is a portable project brief for continuing
> work on `perfect-payload` in any AI assistant. It captures the
> product, release history through v2.0.4, public APIs, validation
> semantics, architecture, tests, known implementation decisions,
> planned roadmap, and working conventions.
>
> **Last handover update:** 2026-10-29
> **Repository:** https://github.com/kiranpoojary/perfect-payload
> **Package:** https://www.npmjs.com/package/perfect-payload
> **Latest confirmed release:** `2.0.4` --- user reports it is released
> and all tests passed.

## 1. Instructions for the next AI assistant

Use this document as project context, but verify the current repository
before making code changes. The public `main` branch and package files
can change after this document was created.

1. **Work one step at a time.** The maintainer prefers focused
   instructions and often reports back with `p`, `passed`, `f`, or test
   output before moving to the next step.
2. **Do not claim tests passed unless the user reports that result or
   you run them in the available environment.**
3. **Inspect the current code before proposing edits.** This handover
   documents known structure and decisions, not a replacement for
   reading the current implementation.
4. **Preserve compatibility in v2.x.** Avoid breaking public APIs,
   changing error codes, changing transform precedence, or broad
   refactors without discussing the impact first.
5. **Keep validation behavior deterministic.** Rule execution must not
   depend on the order of keys in the schema object.
6. **Preserve custom error messages exactly as configured** unless the
   user explicitly approves a change.
7. **When fixing a bug, add or update a focused regression test
   first**, confirm it fails for the intended reason, implement the
   smallest safe fix, then run the relevant tests and the full suite.
8. **Do not conflate validation failures with configuration
   exceptions.** Invalid schema/configuration should throw a
   `PerfectPayloadError`; ordinary invalid payload data should return a
   validation result.
9. **Keep the legacy API separate.** `perfectPayloadV1()` is deprecated
   and has legacy behavior. New features should target
   `perfectPayload()` / `perfectPayloadAsync()` unless a compatibility
   fix is specifically required.
10. **Use the README and public types as contract surfaces.** If
    implementation changes, update documentation, error-code tables,
    type tests, and integration tests where relevant.

---

## 2. Product overview

`perfect-payload` is a lightweight TypeScript-first Node.js library for
validating, transforming, and sanitizing JSON/API payloads.

Core capabilities include:

- Rule-based payload validation.
- Structured errors containing `path`, `code`, and `message`.
- Nested object validation using `objectAttr`.
- Array element validation using `elementConstraints`.
- Nested/indexed error paths such as `products[1].quantity`.
- Array length constraints via `minItems` and `maxItems`.
- Built-in `trim`, `lowercase`, and `uppercase` transformations.
- Custom synchronous transforms.
- Array-element transforms receiving the element index.
- Custom synchronous and asynchronous validators.
- Field dependency rules.
- Configurable unknown-field handling (`strip`, `allow`, `reject`).
- Optional string-only `prettyErrors` output.
- Express and Fastify integrations that validate `headers`, `params`,
  `query`, and `body`.
- TypeScript declarations shipped with the package.
- A legacy `perfectPayloadV1()` API retained during the migration
  period.

The core package is intentionally lightweight. Express and Fastify are
adapter integrations, not core runtime dependencies.

## 3. Repository and package links

- GitHub repository: https://github.com/kiranpoojary/perfect-payload
- npm package: https://www.npmjs.com/package/perfect-payload
- README:
  https://github.com/kiranpoojary/perfect-payload/blob/main/README.md
- Issues: https://github.com/kiranpoojary/perfect-payload/issues

## 4. Release history and status

The following table captures the release history and plan as discussed
with the maintainer. Exact dates, tags, and npm publication timestamps
should be verified from GitHub Releases/npm before quoting them
externally.

---

Version Status Scope / purpose

---

`1.x` Legacy line Original JavaScript API
(`perfectPayloadV1`) and legacy
error/result conventions.

`2.0.0` Released TypeScript-first v2 baseline;
structured errors; deterministic
validation precedence; built-in
declarations; modern sync/async
APIs; unknown-field handling;
nested/indexed paths;
Express/Fastify adapters.

`2.0.1` Released Range validation hardening and
related validation edge cases.

`2.0.2` Released Standardized configuration errors
using Node-style error codes,
Jest migration, and CI/test
hardening.

`2.0.3` Released Dedicated
`INVALID_TRANSFORM_RESULT_TYPE`
handling when a custom transform
returns a value that violates the
declared type; regression tests.

`2.0.4` **Released / considered Array element validation
stable by maintainer** error-message path fix so indexed
paths are reflected consistently;
maintainer confirmed all tests
passed.

`2.1.0` Planned TypeScript developer experience
and public type ergonomics.

`2.2.0` Planned Conditional validation.

`2.3.0` Planned Advanced array validation.

`2.4.0` Planned Schema composition/reuse.

`2.5.0` Planned Error customization and
error-format improvements.

`2.6.0` Planned Express/Fastify
developer-experience
improvements.

`2.7.0` Planned Performance work backed by
benchmarks.

`2.8.0` Planned Stabilization, edge-case
hardening, security review,
documentation/compatibility
review.

`3.0.0` Future major release Intentional breaking-change
cleanup, deprecated API removal,
and public API simplification.

---

### Release-status interpretation

- The maintainer explicitly stated that **v2.0.4 is released** and
  later confirmed **all tests passed**.
- Based on that confirmation, treat v2.0.4 as stable for the tested
  scenarios.
- A published package and a green test suite are not a guarantee of
  zero defects. When continuing work, verify that the published npm
  artifact corresponds to the intended release commit.
- `perfectPayloadV1()` is documented in the current README as
  deprecated and planned to lose support after **March 31, 2027**.
  Verify that date before changing it.

---

## 5. Technical stack and package configuration

### Package metadata observed in the repository

- Package name: `perfect-payload`
- Package version in the current `main` `package.json`: `2.0.4`
- Module type: ESM (`"type": "module"`)
- Main entry: `./dist/index.js`
- Type declarations: `./dist/index.d.ts`
- Package exports:
  - `.` → `dist/index.js` / `dist/index.d.ts`
  - `./express` → `dist/express.js` / `dist/express.d.ts`
  - `./fastify` → `dist/fastify.js` / `dist/fastify.d.ts`
- Build: `npm run build` → `tsc`
- Tests: `npm test` builds first through `pretest`, then runs Jest
  in-band with Node's experimental VM modules.
- Type tests: `npm run test:types`
- Framework dependencies are development/test dependencies;
  Express/Fastify are not runtime dependencies of the core package.

### Relevant package scripts

```json
{
  "build": "tsc",
  "pretest": "npm run build",
  "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js --runInBand --verbose",
  "test:types": "tsc type-test.ts --noEmit --strict --module NodeNext --moduleResolution NodeNext --target ES2022 --ignoreConfig --skipLibCheck"
}
```

Use the actual checked-out `package.json` as the source of truth if
scripts change.

---

## 6. Source-code structure

The current source imports and public entry points establish the
following important files.

```text
perfect-payload/
├── src/
│   ├── index.ts
│   ├── express.ts
│   ├── fastify.ts
│   ├── framework.ts
│   ├── errors.ts
│   └── types/
│       ├── rules.ts
│       ├── options.ts
│       ├── results.ts
│       ├── errors.ts
│       └── framework.ts
├── tests/
│   ├── core/
│   │   └── transforms.test.js              # known from development context
│   ├── express/
│   │   └── sync.test.js                    # known from development context
│   └── fastify/
│       └── sync.test.js                    # known from development context
├── dist/                                   # generated build output; do not hand-edit
├── README.md
├── package.json
├── tsconfig.json
└── type-test.ts                             # referenced by package script
```

This is a **working map of the known structure**, not a guaranteed
exhaustive directory listing. Check the actual repository for additional
tests, helper files, workflows, and configuration.

### Responsibilities

---

File Responsibility

---

`src/index.ts` Main implementation; legacy API,
modern sync API, async API,
structured validation, validation
precedence, transformations, nested
objects/arrays, paths, and async
custom-validator traversal.

`src/errors.ts` `PerfectPayloadError` class and
configuration-error code union.

`src/framework.ts` Shared framework configuration
validation and sync/async
validation of request sources;
aggregates results from `headers`,
`params`, `query`, and `body`.

`src/express.ts` Express middleware factories
`validatePayload()` and
`validatePayloadAsync()`.

`src/fastify.ts` Fastify hook factories
`validatePayload()` and
`validatePayloadAsync()`.

`src/types/rules.ts` Public validation rule types,
transform signatures, custom
validator/dependency types.

`src/types/options.ts` `ValidationOptions`, error-mode
option types, unknown-field mode.

`src/types/results.ts` Success/failure/result union types
and response-object types.

`src/types/errors.ts` Structured `ValidationError` type.

`src/types/framework.ts` Request-source and framework
config/result types.

`README.md` User-facing contract, examples,
precedence, supported rules, error
codes, and migration notes.

---

### Internal architecture

At a high level:

```text
Public core API
  ├── perfectPayload()
  │     └── perfectPayloadStructured()
  ├── perfectPayloadAsync()
  │     ├── perfectPayloadStructured()  [sync validation phase]
  │     └── runAsyncCustomValidators()  [only if sync phase succeeds]
  └── perfectPayloadV1()               [legacy implementation]

Framework subpaths
  ├── perfect-payload/express
  │     ├── validatePayload()
  │     └── validatePayloadAsync()
  └── perfect-payload/fastify
        ├── validatePayload()
        └── validatePayloadAsync()

Shared adapter flow
  └── framework.ts
        ├── validateFrameworkConfig()
        ├── validateFrameworkSources()
        └── validateFrameworkSourcesAsync()
```

Keep the shared validation engine as the source of truth. Framework
adapters should remain thin wrappers and should not duplicate the core
validation rules.

---

## 7. Public API reference

### 7.1 `perfectPayload(data?, validationRules?, options?)`

Import:

```ts
import { perfectPayload } from "perfect-payload";
```

Synchronous validation. It returns a result immediately. A
Promise-returning `customValidator` is not supported by this synchronous
API and should be handled through the async API.

```ts
const result = perfectPayload(payload, rules);

if (result.valid) {
  console.log(result.validatedPayload);
} else {
  console.log(result.errors);
}
```

Default success response:

```ts
{
  statusCode: 200,
  valid: true,
  validatedPayload: { /* schema-validated/transformed fields */ }
}
```

Default failure response:

```ts
{
  statusCode: 400,
  valid: false,
  message: "One or more attribute values are invalid",
  errors: [
    {
      path: "email",
      code: "INVALID_EMAIL",
      message: "Invalid email format for attribute email"
    }
  ]
}
```

Default behavior: - Missing function arguments default to empty
objects. - Extra input fields are stripped by default. - Input data is
not mutated. - Only schema-defined fields are included in
`validatedPayload` under the default `unknownFields: "strip"`
behavior. - Structured errors are the default.

### 7.2 `perfectPayloadAsync(data?, validationRules?, options?)`

Import:

```ts
import { perfectPayloadAsync } from "perfect-payload";

const result = await perfectPayloadAsync(payload, rules);
```

The async API runs the normal synchronous validation/transformation
pipeline first. If synchronous validation fails, it returns those errors
and skips async custom validators. If synchronous validation succeeds,
it awaits async `customValidator` functions.

Important: - `transform` remains synchronous, even when using
`perfectPayloadAsync()`. - Async transforms are not supported. - A
Promise returned from a transform is invalid and should throw the
relevant configuration/runtime error.

### 7.3 `perfectPayloadV1(...)` --- legacy API

Import:

```ts
import { perfectPayloadV1 } from "perfect-payload";
```

This API retains its legacy positional response arguments and legacy
result/error conventions. It is deprecated; use `perfectPayload()` for
new code and `perfectPayloadAsync()` for asynchronous custom validation.

Do not casually port v2 features into v1 unless required for
compatibility.

### 7.4 `prettyErrors`

```ts
const result = perfectPayload(payload, rules, {
  prettyErrors: true,
});
```

When enabled, `errors` is an array of human-readable strings rather than
structured objects. The normal structured error mode returns objects
with `path`, `code`, and `message`.

### 7.5 Options

The public `ValidationOptions` shape currently includes:

```ts
interface ValidationOptions {
  unknownFields?: "strip" | "allow" | "reject";
  prettyErrors?: boolean;
  validPayloadResponse?: ValidPayloadResponse;
  inValidPayloadResponse?: InvalidPayloadResponse;
}
```

`unknownFields`: - `"strip"` --- default; remove fields not declared by
the schema from the returned validated payload. - `"allow"` --- permit
unknown fields. - `"reject"` --- return validation errors for unknown
fields.

Custom response objects: - `validPayloadResponse` customizes the base
success response. `validatedPayload` is added by the library. -
`inValidPayloadResponse` customizes the base failure response. `errors`
is added by the library. - Do not put your own `errors` property in the
invalid response config; the library supplies it.

### 7.6 Express integration

Import from the subpath, not the root:

```ts
import { validatePayload, validatePayloadAsync } from "perfect-payload/express";
```

Example:

```ts
app.post(
  "/users",
  validatePayload({
    rule: {
      body: {
        email: {
          mandatory: true,
          type: "email",
          trim: true,
          lowercase: true,
        },
        age: {
          mandatory: true,
          type: "number",
          min: 18,
        },
      },
    },
  }),
  (req, res) => {
    const user = req.validatedPayload.body;
    res.json({ user });
  },
);
```

- Use `validatePayload()` for synchronous custom validation.
- Use `validatePayloadAsync()` when `customValidator` needs
  asynchronous work.
- `req.validatedPayload` contains only configured request sources.
- The original `req.body` is not mutated.
- On ordinary validation failure, the adapter sends the validation
  result with its configured status code.
- Unexpected errors are passed to Express via `next(error)`.

### 7.7 Fastify integration

Import:

```ts
import { validatePayload, validatePayloadAsync } from "perfect-payload/fastify";
```

Example:

```ts
fastify.post(
  "/users",
  {
    preValidation: validatePayload({
      rule: {
        body: {
          email: {
            mandatory: true,
            type: "email",
            trim: true,
            lowercase: true,
          },
        },
      },
    }),
  },
  async (request, reply) => {
    return request.validatedPayload.body;
  },
);
```

- Use the hook in `preValidation`.
- Use `validatePayloadAsync()` when asynchronous custom validators are
  needed.
- Processed data is available on `request.validatedPayload`.
- Ordinary validation failures are sent through Fastify's reply
  lifecycle.
- Unexpected errors propagate through normal Fastify error handling.

### 7.8 Framework request sources

Both framework adapters support:

```ts
type RequestSource = "headers" | "params" | "query" | "body";
```

Configuration shape:

```ts
validatePayload({
  rule: {
    headers: {
      /* ValidationRules */
    },
    params: {
      /* ValidationRules */
    },
    query: {
      /* ValidationRules */
    },
    body: {
      /* ValidationRules */
    },
  },
  options: {
    unknownFields: "strip",
    prettyErrors: false,
  },
});
```

Only configured sources appear in `validatedPayload`. Errors aggregate
across configured sources. Generated error paths include the source,
e.g. `body.email`, `params.userId`, or `query.page`. Custom
developer-supplied messages must be preserved exactly; the adapter must
not prefix or rewrite them.

---

## 8. Public TypeScript types

### 8.1 Rule types

`src/types/rules.ts` defines the core types.

```ts
type ValidationValueType =
  | "number"
  | "string"
  | "boolean"
  | "email"
  | "url"
  | "enum"
  | "uuid"
  | "uuidv1"
  | "uuidv3"
  | "uuidv4"
  | "uuidv5"
  | "objectId"
  | "array"
  | "object";

type TransformFunction = (
  value: unknown,
  payload: Record<string, unknown>,
) => unknown;

type ArrayElementTransformFunction = (
  value: unknown,
  index: number,
  payload: Record<string, unknown>,
) => unknown;

type CustomValidator = (
  value: unknown,
  payload: Record<string, unknown>,
) => boolean | Promise<boolean>;

interface DependencyRule {
  setDependencyRule: (
    value: unknown,
    dependencyValue: unknown,
  ) => AttributeValidationRules;
}

type DependencyRules = Record<string, DependencyRule>;

type ValidationRules = Record<string, AttributeValidationRules>;
```

`AttributeValidationRules` includes the properties summarized in the
next section. See `src/types/rules.ts` for the exact generics and
current declarations.

### 8.2 Result and error types

```ts
interface ValidationError {
  path: string;
  code: string;
  message: string;
}

interface ValidPayloadResponse {
  statusCode: number;
  valid: true;
  [key: string]: unknown;
}

interface InvalidPayloadResponse {
  statusCode: number;
  valid: false;
  message: string;
  [key: string]: unknown;
}

interface ValidationSuccess<
  T = Record<string, unknown>,
> extends ValidPayloadResponse {
  validatedPayload: T;
}

interface ValidationFailure<
  E = ValidationError,
> extends InvalidPayloadResponse {
  errors: E[];
}

type ValidationResult<T = Record<string, unknown>, E = ValidationError> =
  | ValidationSuccess<T>
  | ValidationFailure<E>;
```

The success/failure union should be narrowed using
`if (result.valid === true)` or `if (result.valid === false)`.

### 8.3 Public-export verification item

The current README's TypeScript example lists
`ArrayElementTransformFunction` as a type import from
`"perfect-payload"`. The current `src/index.ts` export-type block
observed on `main` includes `AttributeValidationRules`,
`ValidationRules`, `ValidationValueType`, `TransformFunction`,
`CustomValidator`, `DependencyRule`, and `DependencyRules`, but appears
to omit `ArrayElementTransformFunction`. Before relying on this type as
a root public export, verify the checked-out version and add a
compile-time export test or export it intentionally. Also verify which
result/error types are intended to be root exports versus internal
types.

This is a documentation/API-surface consistency check, not a confirmed
runtime defect.

---

## 9. Validation rules reference

The current `AttributeValidationRules` interface contains the following
rule groups. Consult `src/types/rules.ts` and README for exact behavior
and examples.

---

Rule / property Purpose / notes

---

`mandatory` Require a field to exist. Empty
string is also treated as missing
by the modern API.

`allowNull` Allow/disallow `null`; defaults to
`true`.

`allowEmptyObject` Control acceptance of `{}`; default
allows empty objects.

`allowEmptyArray` Control acceptance of `[]`; default
allows empty arrays.

`type` Validate
primitive/special/container type.

`enumValues` Values accepted for `type: "enum"`.

`path` Custom path prefix/override
support; inspect exact current path
rules before changing it.

`objectAttr` Nested object schema.

`elementConstraints` Schema applied to each array
element; can nest `objectAttr` and
further arrays.

`minItems` / `maxItems` Minimum/maximum array length.

`minLength` / `maxLength` Minimum/maximum string length.

`regex` Regular-expression constraint.

`min` / `max` Numeric minimum/maximum.

`range` Numeric range expressed as a string
according to the current parser's
supported format. **Use
README/current tests as source of
truth; an array such as `[10, 100]`
was rejected as invalid config in
prior work.**

`preventDecimal` Reject decimal/fractional numbers.

`dependency` Apply rules based on a related
field's value.

`customValidator` Custom predicate; can be async only
through `perfectPayloadAsync()` /
async adapters.

`trim` Trim string values before
validation.

`lowercase` Lowercase string values before
validation.

`uppercase` Uppercase string values before
validation.

## `transform` Custom synchronous transformation.

### Custom error-message properties

Validation rule Custom message property

---

`mandatory` `mandatoryError`
`allowNull` `allowNullError`
`allowEmptyObject` `emptyObjectError`
`allowEmptyArray` `emptyArrayError`
`elementConstraints` `elementConstraintsError`
`regex` `regexError`
`type` `typeError`
`minLength` `minLengthError`
`maxLength` `maxLengthError`
`preventDecimal` `preventDecimalError`
`min` `minError`
`max` `maxError`
`range` `rangeError`
`customValidator` `customValidatorError`
`customValidator` custom code `customValidatorCode`

Custom messages replace only the human-readable message, not the stable
machine-readable code. Framework adapters must preserve custom messages
exactly as supplied.

---

## 10. Validation precedence --- core behavioral contract

The v2 core uses a fixed validation order independent of the property
order in a rule object:

1. `mandatory` / presence
2. Transformations, in this order:
   - `trim`
   - `lowercase`
   - `uppercase`
   - `transform`
3. `allowNull`
4. `type`
5. Empty-container checks:
   - `allowEmptyObject`
   - `allowEmptyArray`
6. Structural rules:
   - `objectAttr`
   - `elementConstraints`
   - `minItems`
   - `maxItems`
7. Value constraints:
   - `regex`
   - `minLength`
   - `maxLength`
   - `preventDecimal`
   - `min`
   - `max`
   - `range`
8. `dependency`
9. `customValidator`

For a given field, an earlier failure prunes later checks for that
field. Examples: - If `mandatory` fails, transforms and later rules are
skipped. - If `type` fails, structural checks and value constraints are
skipped. - If `regex` fails, the custom validator is skipped. -
`perfectPayloadAsync()` first runs the synchronous pipeline;
asynchronous custom validators only run if that phase succeeds. -
`perfectPayloadV1()` retains its legacy behavior and should not be
assumed to share every v2 precedence detail.

### Transform behavior --- important agreed design decision

**Transforms execute before validation. All later validation rules apply
to the transformed value, not the original input.** Transformed values
are returned in `validatedPayload`; the original input object is not
mutated.

Do not change this behavior in v2.x without an explicit breaking-change
discussion. Existing tests establish that regex, length constraints,
numeric constraints, and `customValidator` observe the transformed
value.

### `INVALID_TRANSFORM_RESULT_TYPE` versus `INVALID_TYPE`

The maintainer's agreed behavior:

- Use `INVALID_TRANSFORM_RESULT_TYPE` only when the result returned by
  a custom transform violates the declared `type` at that same
  validation level.
- Keep existing codes for other validation failures:
  e.g. `INVALID_TYPE`, `MIN_VALUE`, `MIN_LENGTH`, `REGEX_MISMATCH`,
  `OUT_OF_RANGE`, etc.
- Do not introduce transform-specific error codes for every validation
  rule.
- The code distinguishes a transform output violating the declared
  type from an ordinary nested validation error.

Example:

```ts
const rules = {
  products: {
    type: "array",
    elementConstraints: {
      type: "object",
      transform: (product, index, payload) =>
        product.price % 2 === 0
          ? { ...product, price: String(product.price) }
          : product,
      objectAttr: {
        name: { type: "string" },
        price: { type: "number" },
      },
    },
  },
};
```

If the element transform returns an object but its nested `price` field
is a string, the element's own `type: "object"` still succeeds. The
nested `price` field then fails its `type: "number"` rule and should
report `INVALID_TYPE`, not `INVALID_TRANSFORM_RESULT_TYPE`. The
array-index message/path issue that was being worked on in v2.0.4 was
separate from this decision.

### Documentation action item

Ensure the README's transformations/precedence section explains this
contract. Also verify that the error-code list documents
`INVALID_TRANSFORM_RESULT_TYPE`; the observed README error-code list
appeared not to include it even though the v2.0.3 implementation was
added.

---

## 11. Transform API details

Built-in transforms: - `trim: true` - `lowercase: true` -
`uppercase: true`

Custom transform signatures: - Normal field transform:
`transform(value, payload)` - Array-element transform:
`transform(value, index, payload)` when the transform is used at the
`elementConstraints` level.

Transform requirements: - Transform must be synchronous. - A
Promise-returning transform is not supported. - A transform returning
`undefined` is not supported and is handled as a configuration/runtime
error according to the current implementation. - Conflicting built-in
transforms (e.g. `lowercase` and `uppercase` together) are rejected by
configuration validation. - Transforms must be tested alongside type
checks, nested rules, array rules, and custom validators. - The input
payload should remain unmutated.

Configuration error codes relevant to transforms include: -
`ERR_CONFLICTING_TRANSFORMS` - `ERR_INVALID_TRANSFORM` -
`ERR_ASYNC_TRANSFORM` - `ERR_UNDEFINED_TRANSFORM_RESULT`

Verify exact conditions/messages in `src/index.ts` and `src/errors.ts`
before altering behavior.

---

## 12. Error model

### Structured validation errors

Each structured validation error has this shape:

```ts
{
  path: string;
  code: string;
  message: string;
}
```

- `path`: field path, including nested keys and array indices.
- `code`: stable machine-readable validation code.
- `message`: human-readable default or custom message.

The library's default messages avoid echoing submitted payload values.
Schema constraints such as allowed values, limits, and ranges may be
mentioned.

### Documented validation codes

The README's error-code list includes:

```text
REQUIRED
NULL_NOT_ALLOWED
EMPTY_OBJECT_NOT_ALLOWED
EMPTY_ARRAY_NOT_ALLOWED
MIN_ITEMS
MAX_ITEMS
INVALID_ARRAY_ELEMENT
REGEX_MISMATCH
INVALID_TYPE
INVALID_EMAIL
INVALID_URL
INVALID_ENUM
INVALID_UUID
INVALID_UUID_V1
INVALID_UUID_V3
INVALID_UUID_V4
INVALID_UUID_V5
INVALID_OBJECT_ID
MIN_LENGTH
MAX_LENGTH
DECIMAL_NOT_ALLOWED
MIN_VALUE
MAX_VALUE
OUT_OF_RANGE
CUSTOM_VALIDATION_FAILED
UNKNOWN_FIELD
```

`INVALID_TRANSFORM_RESULT_TYPE` was introduced for v2.0.3 and should
also be documented in the README if it is not already present.

### Configuration exceptions

`PerfectPayloadError` extends `TypeError` and carries a machine-readable
`code`. The current `PerfectPayloadErrorCode` union in `src/errors.ts`
includes:

```text
ERR_INVALID_FRAMEWORK_RULE
ERR_UNSUPPORTED_REQUEST_SOURCE
ERR_INVALID_REQUEST_SOURCE_RULE
ERR_INVALID_FRAMEWORK_OPTIONS
ERR_INVALID_DEPENDENCY_RULE
ERR_INVALID_UNKNOWN_FIELDS
ERR_INVALID_PRETTY_ERRORS
ERR_CONFLICTING_TRANSFORMS
ERR_INVALID_TRANSFORM
ERR_ASYNC_TRANSFORM
ERR_UNDEFINED_TRANSFORM_RESULT
ERR_INVALID_RANGE
ERR_INVALID_CUSTOM_VALIDATOR
ERR_ASYNC_CUSTOM_VALIDATOR
```

These codes represent invalid developer configuration or unsupported
rule definitions, rather than ordinary payload-validation failures. The
exact union should be checked before adding or renaming codes.

### Error path rules

- Nested object paths should use dot notation,
  e.g. `address.location.latitude`.
- Array indices should be included, e.g. `products[1].quantity`.
- Deep combinations should preserve every level,
  e.g. `orders[1].items[2].quantity`.
- Framework paths include the request source, e.g. `body.email`.
- Generated messages should use the final path when the message is
  generated by the library.
- Custom error messages should remain exactly as configured.
- `prettyErrors: true` returns messages as strings, not structured
  error objects.

---

## 13. Array validation and v2.0.4 fix

`elementConstraints` validates each array element using a nested schema.
It can combine with `objectAttr` and nested arrays.

Example:

```ts
const rules = {
  products: {
    type: "array",
    minItems: 1,
    maxItems: 10,
    elementConstraints: {
      type: "object",
      objectAttr: {
        productId: { mandatory: true, type: "string" },
        quantity: { mandatory: true, type: "number", min: 1 },
      },
    },
  },
};
```

### v2.0.4 objective

The work addressed the discrepancy where a structured error's `path` was
indexed correctly but its generated `message` still contained the
unindexed path. For example, the intended result should consistently
reference `products[0].price` rather than using `products.price` in the
message.

The maintainer confirmed that v2.0.4 was released and all tests passed.

### Regression coverage discussed during development

Six tests were added to verify indexed paths in messages for: 1.
mandatory/required errors, 2. null-not-allowed errors, 3. minimum-length
errors, 4. minimum-value errors, 5. regex errors, 6. range errors.

Other relevant tests covered: - Transform-result type mismatch
preserving indexed paths. - Custom type-error messages. - Nested array
paths preserving multiple indices.

The range test uses the current parser's valid string representation
(the earlier attempt to pass `range: [10, 100]` threw
`ERR_INVALID_RANGE`; verify the exact supported syntax in README/current
code).

When working on this area in the future, preserve error codes, custom
messages, nested path correctness, and configuration exception wording.

---

## 14. Dependency rules

A dependency can derive validation rules for another field based on the
current field and dependency value.

Shape:

```ts
dependency: {
  otherField: {
    setDependencyRule: (value, dependencyValue) => ({
      type: "number",
      min: /* derived value */,
    }),
  },
}
```

The current public type is `DependencyRule` with a
`setDependencyRule(value, dependencyValue)` function that returns
`AttributeValidationRules`. Keep dependency behavior deterministic and
test both success and failure paths.

---

## 15. Async custom validation

Use `perfectPayloadAsync()` or the async framework adapters for async
custom validators.

Example:

```ts
const rules = {
  profile: {
    type: "object",
    objectAttr: {
      username: {
        type: "string",
        trim: true,
        customValidator: async (value) => {
          return await isUsernameAvailable(value);
        },
        customValidatorCode: "USERNAME_TAKEN",
        customValidatorError: "Username is already taken",
      },
    },
  },
};
```

Semantics: - Sync transformations and validation happen first. - If sync
validation fails, async custom validators are skipped. - If sync
validation succeeds, async custom validators run. - Async validators can
be nested in `objectAttr` and `elementConstraints`. - The custom
validator should return `true` to pass; a non-true result produces a
custom validation failure. - `customValidatorCode` customizes the code,
while `customValidatorError` customizes the message. - Async transforms
are not supported.

---

## 16. Unknown fields

The modern API supports three modes:

---

Mode Behavior

---

`strip` Default. Exclude fields not
declared by the schema from
validated output.

`allow` Preserve/allow unknown fields
according to current
implementation.

`reject` Reject unknown fields with
`UNKNOWN_FIELD` errors.

---

Unknown-field behavior is recursive in v2. Preserve existing semantics
when changing nested objects or array elements.

---

## 17. Test strategy and commands

### Known test setup

- Jest is used for runtime tests.
- `npm test` runs the TypeScript build first via `pretest`.
- `npm run test:types` checks TypeScript API/type usage.
- Tests import the built `dist` package in relevant suites, so
  source-only changes must be built before interpreting results.
- Known test paths from development context:
  - `tests/core/transforms.test.js`
  - `tests/express/sync.test.js`
  - `tests/fastify/sync.test.js`
- Verify the full test tree in the current checkout; the paths above
  are not guaranteed to be exhaustive.

### Recommended verification sequence

```bash
npm run build
npm run test:types
npm test
```

For focused iteration, use the project's supported Jest invocation for
the affected test file, but finish with the full suite before release.

### Test categories to preserve

- Core validation rules and fixed precedence.
- Built-in transforms and custom transform behavior.
- Transform result type mismatch.
- Synchronous vs asynchronous custom validators.
- Nested object and array validation.
- Unknown-field modes.
- Configuration errors and exact error codes/messages.
- Custom error messages remain unchanged.
- Express sync/async middleware.
- Fastify sync/async hooks.
- TypeScript imports, narrowing, and rule callback signatures.
- Error paths/messages with nested arrays and request-source prefixes.

### Release checklist

1. Confirm issue scope and acceptance criteria.
2. Add regression tests.
3. Verify the regression test fails for the expected reason.
4. Implement the smallest safe change.
5. Run build, type tests, focused tests, and full suite.
6. Review README/error-code table/types and examples.
7. Review `git diff` and ensure generated `dist` files are handled
   according to repository policy.
8. Confirm changelog/release notes and version bump.
9. Publish the intended tag/package only after QA.
10. Confirm npm version and tested commit match.

---

## 18. Roadmap after v2.0.5

This roadmap is the plan discussed so far, not a commitment that every
item must ship exactly as a minor version. Re-scope based on user demand
and compatibility impact.

### v2.1.0 --- TypeScript developer experience

- Review type inference for `validatedPayload`.
- Improve public type exports and transform callback typing.
- Strengthen `type-test.ts` and API-level compile tests.
- Improve type documentation and examples.
- Resolve the README/root-export discrepancy noted above.

### v2.2.0 --- Conditional validation

- Conditional required fields.
- Rules that depend on other field values.
- Clearly defined evaluation order and predictable errors.
- Test interactions with transforms, nested objects, arrays, and
  dependencies.

### v2.3.0 --- Advanced array validation

- Richer element constraints and array validation use cases.
- Nested array/object validation hardening.
- Clear indexed path/message behavior.
- Consider additional array-level constraints only after API design
  and compatibility review.

### v2.4.0 --- Schema composition

- Reuse shared schemas.
- Extend/compose schemas.
- Controlled rule overrides.
- Define how nested schemas and custom messages merge.
- Avoid ambiguous precedence when composing rules.

### v2.5.0 --- Error customization

- Improve customization ergonomics.
- Keep machine-readable codes stable.
- Preserve custom messages.
- Consider structured error formatting and localization only after
  clear use cases are established.

### v2.6.0 --- Express/Fastify DX

- Improve middleware/hook ergonomics.
- Improve typing of validated request data if feasible.
- Document async flows and request-source validation.
- Keep adapters thin and framework packages optional.

### v2.7.0 --- Performance optimization

- Establish repeatable benchmarks first.
- Profile deeply nested and large-array payloads.
- Optimize only measured hot paths.
- Verify output and error behavior remain unchanged.

### v2.8.0 --- Stabilization

- Regression hardening.
- Security review of input handling.
- Documentation cleanup.
- API and compatibility review.
- Confirm which deprecations should remain until v3.

### v3.0.0 --- Major cleanup

- Remove deprecated API(s) only after migration guidance and release
  timing are agreed.
- Introduce approved breaking changes.
- Simplify the public API.
- Publish migration guide and clear release notes.
- Do not move breaking changes into v2.x silently.

---

## 19. Product and monetization ideas

The maintainer also wants `perfect-payload` to potentially become an
income-generating software product. The recommendation was to keep the
core validation engine free/open for adoption and charge for
higher-value developer tooling rather than basic validators.

Possible future products/features:

1. **Schema compatibility CLI**
   - Compare schemas between branches/releases.
   - Detect removed fields, tightened constraints, and type changes.
   - Return human-readable reports.
2. **GitHub pull request checks**
   - Run schema compatibility checks in CI.
   - Report breaking changes directly on PRs.
   - Enforce team compatibility policies.
3. **Schema-to-TypeScript/OpenAPI tooling**
   - Generate API docs/types from schemas.
   - Keep schema and API contract documentation synchronized.
4. **Hosted schema registry**
   - Store/version shared schemas.
   - Team collaboration and approvals.
   - Schema history and governance.
5. **Validation analytics**
   - Aggregate validation failure counts, paths, and error codes.
   - Track failure rates and validation latency.
   - Avoid collecting sensitive raw payload data by default.
6. **Enterprise governance**
   - Team access controls.
   - Audit history.
   - Approval workflows.
   - SSO/self-hosting/priority support if customer demand justifies
     them.

Suggested first product path: 1. Build a useful free schema-diff CLI. 2.
Add GitHub PR integration. 3. Validate demand with real users. 4.
Monetize advanced compatibility policies/team workflows. 5. Build hosted
registry/analytics only after evidence of demand.

Indicative pricing discussed earlier (unvalidated hypotheses only): -
Community: free. - Pro: roughly US\$9--19 per developer/month. - Team:
roughly US\$49--149 per team/month. - Enterprise: custom pricing.

Do not implement premium gates before deciding licensing, package
boundaries, user authentication, support commitments, and whether the
product will be local CLI or hosted service.

---

## 20. Open documentation / API follow-ups

These are items to verify, not necessarily confirmed defects:

- [ ] Verify that `INVALID_TRANSFORM_RESULT_TYPE` is included in
      README's error-code list.
- [ ] Verify the README's `ArrayElementTransformFunction` import
      against actual root type exports.
- [ ] Decide which result/error/framework types should be public root
      exports.
- [ ] Keep transform-before-validation semantics documented clearly.
- [ ] Explain that only transform result type mismatch receives
      `INVALID_TRANSFORM_RESULT_TYPE`; other failures keep their existing
      codes.
- [ ] Ensure README examples use valid `range` syntax.
- [ ] Verify `perfectPayloadV1()` deprecation date and migration
      guidance.
- [ ] Ensure published npm package corresponds to tested v2.0.4
      source/tag.
- [ ] Check if release notes/changelog are maintained in the
      repository; if not, decide whether to add one.

---

## 21. Current technical decisions that should not be forgotten

1. **Transforms precede validation.** Validate the transformed value,
   not the original input.
2. **Dedicated transform type error only.**
   `INVALID_TRANSFORM_RESULT_TYPE` applies when the transform output
   violates the declared type at the same level. Other rules keep their
   usual codes.
3. **Nested errors are ordinary validation errors.** If an array
   element transform returns an object with an invalid nested field,
   the nested field can report `INVALID_TYPE` even if the element
   object itself has the correct type.
4. **Array paths and messages are a separate concern.** The v2.0.4
   indexed error-message fix is separate from the transform error
   behavior.
5. **Custom messages must remain unchanged.** Do not rewrite
   user-provided message strings while fixing generated path messages.
6. **Sync and async APIs are distinct.** `perfectPayload()` is
   synchronous; `perfectPayloadAsync()` permits async custom
   validators, not async transforms.
7. **Framework adapters share the same engine.** Do not duplicate core
   rules in Express/Fastify.
8. **Legacy API remains deprecated.** New work should target the modern
   API.
9. **Keep v2.x backward compatible.** A change to whether transforms
   run before validation would be a breaking behavior change and should
   not be slipped into a patch/minor release.
10. **Keep changes incremental.** One focused task, regression test,
    implementation, then verification.

---

## 22. Suggested first task when development resumes

Start with a small **v2.1.0 TypeScript API audit**:

1. Inspect `src/index.ts` root exports and `src/types/*.ts`.
2. Compare all documented type imports in README against actual root
   exports.
3. Add compile-time tests for intended public imports and return-type
   narrowing.
4. Fix missing exports or docs mismatches with the smallest compatible
   change.
5. Run `npm run build`, `npm run test:types`, and `npm test`.
6. Only then decide whether additional type improvements belong in
   v2.1.0.

This is a good first task because it is low-risk, aligns with the
planned roadmap, and improves the usability of the package without
changing runtime validation semantics.

---

## 23. Quick context prompt for a future AI

Paste this section along with the full handover if the AI needs a short
kickoff:

> You are helping maintain `perfect-payload`, a TypeScript-first ESM
> Node.js validation library at
> https://github.com/kiranpoojary/perfect-payload. The latest confirmed
> release is v2.0.4, which the maintainer says is released and all tests
> passed. The project has core APIs `perfectPayload()` (sync),
> `perfectPayloadAsync()` (async custom validators), deprecated
> `perfectPayloadV1()`, and Express/Fastify adapters imported from
> `perfect-payload/express` and `perfect-payload/fastify`. Preserve
> fixed validation precedence, no input mutation, structured error
> codes/paths, and custom messages. Transforms run before validation;
> all later rules validate the transformed value. Use
> `INVALID_TRANSFORM_RESULT_TYPE` only when a transform result violates
> the declared type at that validation level; other failures keep
> existing codes. Async transforms are unsupported. Next planned release
> is v2.1.0 focused on TypeScript DX/public types, followed by
> conditional validation, advanced arrays, schema composition, error
> customization, framework DX, performance, stabilization, then v3.0.0
> breaking cleanup. Work one step at a time, inspect current source
> before editing, add regression tests, and never claim tests passed
> unless verified. See this handover for full API, source structure,
> release table, and roadmap.
