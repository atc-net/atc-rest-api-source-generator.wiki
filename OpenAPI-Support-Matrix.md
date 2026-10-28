# 🧭 OpenAPI Support Matrix

Which OpenAPI constructs each generator turns into code, and what happens to the ones it does not. The three generator
columns are the ASP.NET Core Minimal API server (`.atc-rest-api-server`), the C# clients (`.atc-rest-api-client`,
TypedClient and EndpointPerOperation) and the TypeScript client (`atc-rest-api-gen generate client-typescript`). What does not work
is collected on [[Known Limitations]].

## 📖 How to read it

| Mark | Meaning |
|---|---|
| ✅ | Generated. A scenario specification under `test/Scenarios` uses the construct, and the verified snapshots of that generator show the output |
| ✅† | Generated. Covered by unit tests (or, for TypeScript, by the strict `tsc` run over every scenario), not by a scenario snapshot |
| ✅‡ | Generated, read from the code; no test found that covers it |
| ⚠️ | Generated with a restriction or a diagnostic - the notes say which |
| ❌ | Not generated - the notes say whether that is an error, a warning or silent |
| — | Does not apply to this generator |

- **Diagnostics** are named by their short id: `OPR018` is `ATC_API_OPR018` - see [[Analyzer Rules]].
- **Validation strategy matters.** The marker files default to `"validateSpecificationStrategy": "Strict"`. Some
  rules run only under `Strict` (marked *Strict* below), others under every strategy, `None` included. The scenario
  snapshots are generated under `Standard`, so where a Strict rule rejects a construct, the snapshot shows what
  `Standard` generates.
- **TypeScript.** The CLI generates it; the build does not. Every scenario's TypeScript output (Fetch and Axios, with
  no hooks, React Query and SWR) is compiled with strict `tsc` in the test suite, with no known exception. The snapshots are verified for the
  scenarios that have a `TS-*` folder.

---

## 📄 Documents

| Construct | Server | C# client | TypeScript | Notes / diagnostic |
|---|---|---|---|---|
| OpenAPI 3.0.x | ✅ | ✅ | ✅ | |
| OpenAPI 3.1.x | ✅ | ✅ | ✅ | type arrays, `webhooks`, `prefixItems`, `contentEncoding`, `$ref` siblings |
| OpenAPI 3.2.x | ✅ | ✅ | ✅ | `query:`, `additionalOperations`, `in: querystring`, `itemSchema`, `discriminator.defaultMapping`, optional `discriminator.propertyName` |
| OpenAPI 2.0 (Swagger) | ❌ | ❌ | ❌ | `VAL002` error, every strategy; nothing is generated. Convert to 3.x first |
| YAML (`.yaml`, `.yml`) | ✅ | ✅ | ✅ | |
| JSON (`.json`) | ✅† | ✅† | ✅† | |
| One specification per project | ⚠️ | ⚠️ | — | Two base files in one project: `GEN021` error, nothing is generated |
| Multi-part specification (`{Base}_{Part}.yaml`) | ✅ | ✅ | ✅‡ | Parts are found by name and merged; conflicts are `MPT001`-`MPT013`. An explicit part list (`x-multipart`) is read by the CLI only - see [[Working with Multi-Part Specs]] |
| Overlays 1.0 / 1.1 / 1.2 | ✅ | ✅ | ✅ | Listed in the marker's `overlays`; `GEN015`-`GEN018` - see [[Working with Overlays]] |
| `$ref` to `#/components/{section}/{name}` | ✅ | ✅ | ✅ | |
| `$ref` to another file or a URL, a pointer into a component, `$dynamicRef` | ❌ | ❌ | ❌ | `SCH027` error, every strategy. Bundle the document first |
| `$ref` to a component that does not exist | ❌ | ❌ | ❌ | `SCH013` error |
| `$ref` with sibling keywords (3.1) | ✅† | ✅† | ✅† | `SCH015` info: `description`, `deprecated` and `default` next to the `$ref` apply to the referencing property |

---

## 📄 Schemas

The type and format mapping (C# and TypeScript) is the [Schema Type Mapping](Working-with-OpenAPI#️-schema-type-mapping)
table. `format: decimal` is `decimal`; a format the table does not name stays `string`.

| Construct | Server | C# client | TypeScript | Notes / diagnostic |
|---|---|---|---|---|
| Object with `properties` (component) | ✅ | ✅ | ✅ | C# `record`, TypeScript `interface` |
| Inline object in a response | ✅ | ✅ | ✅ | Named after the operation (`{Operation}Response`, `...ResponseItem`) |
| Inline object as a component property or array item | ⚠️ | ⚠️ | ⚠️ | `SCH010` / `SCH005` error (Strict). Declare it as a component |
| Inline object as a request body | ⚠️ | ⚠️ | ⚠️ | `OPR017` error (Strict). Use a `$ref` |
| Array (`items`) | ✅ | ✅ | ✅ | `List<T>` / `T[]`. No `items`: `SCH011` error (Strict) |
| Dictionary (`additionalProperties: T`) | ✅ | ✅ | ✅ | `Dictionary<string, T>` / `Record<string, T>` |
| `additionalProperties: false` | ⚠️ | ⚠️ | ⚠️ | Not enforced, no diagnostic. C#: a member the schema does not declare is dropped on read |
| String enum | ✅ | ✅ | ✅ | Server: a strict C# `enum`. Clients: extensible by default - see [[Working with Extensible Enums]] |
| Integer enum | ✅ | ✅ | ✅ | |
| `x-enum-varnames` | ✅ | ✅ | ❌ | C# member names by position. TypeScript does not read it |
| Nullable, 3.0 `nullable: true` | ✅ | ✅ | ✅ | No effect without a `type` next to it (`VER001`, Strict) - see [[Working with Nullability]] |
| Nullable, 3.1 `type: [X, 'null']` | ✅ | ✅ | ✅ | Two non-null types in the array: `SCH014` warning (Strict) |
| Nullable reference, `oneOf: [$ref, {type: 'null'}]` | ✅ | ✅ | ✅ | |
| `required` | ✅ | ✅ | ✅ | `[Required]` (and `[JsonRequired]` where no validation filter runs, and in clients with `strictRequiredProperties`). A property not listed is nullable with a `null` default, TypeScript `?:` |
| `required` + nullable | ✅ | ✅ | ✅‡ | C#: the key must be present, `null` is a value: `[JsonRequired]` on a nullable type with no default (`string? Name`), no `[Required]`. A C# client without `strictRequiredProperties` reads a response without it |
| `allOf` (`$ref` + own properties) | ✅ | ✅ | ✅ | C# record inheritance, over several levels |
| `allOf` generic page (pagination) | ✅ | ✅ | ✅ | `PaginatedResult<T>` - see `x-pagination` below |
| `oneOf` / `anyOf` + `discriminator` | ✅ | ✅ | ✅ | C# abstract base, variants derive from it; TypeScript discriminated union |
| `discriminator.mapping` | ✅ | ✅ | ✅ | Unknown value: `JsonException` (a 400 on the server) |
| `discriminator.defaultMapping` (3.2) | ✅ | ✅ | ❌ | C#: unknown value reads as the default variant. TypeScript does not read it |
| `oneOf` / `anyOf` without `discriminator`, variants share a string property | ✅ | ✅ | ✅† | C#: auto-detected only when each variant pins the property to a value of its own (`const`, a one-value `enum`: that value), or when it is named `type`, `kind`, `discriminator` or `$type` (the schema names are the values); an unknown value is a `JsonException`. Any other shared property (a `color` on every shape) is data: the variants are told apart by their properties (next row). TypeScript: a plain union |
| `oneOf` / `anyOf` without `discriminator`, no shared string property | ✅ | ✅ | ✅† | C#: a wrapper with a converter that takes the variant the body fits (all required members, no unknown member); none or several is a `JsonException` |
| `discriminator` without `propertyName` (3.0 / 3.1) | ⚠️ | ⚠️ | ⚠️ | `SCH020` warning (Standard and Strict) |
| `prefixItems` (tuples, 3.1) | ✅ | ✅ | ✅ | C# record with a converter; TypeScript tuple type |
| `const` | ⚠️ | ⚠️ | ⚠️ | Generated as its type; the value is not enforced. `SCH016` info (Strict) |
| `readOnly` / `writeOnly` | ✅ | ✅ | ✅ | C#: one record; a `required` readOnly property stays required in a schema only responses use (writeOnly: only requests), else it is `T? = null` (`SCH029` warning). TypeScript: the response interface drops `writeOnly`, a `{Name}Writable` request interface drops `readOnly` |
| `default` | ✅ | ✅ | ✅ | C# parameter default |
| `deprecated` (schema, property) | ✅ | ✅ | ✅† | Deprecated schemas are left out unless `includeDeprecated: true`; what is generated is `[Obsolete]` / `@deprecated` |
| Recursive and mutually recursive schemas | ✅ | ✅ | ✅† | Zod uses `z.lazy()` |
| Schema that contains itself through `allOf`, a bare `$ref` or an array alias | ❌ | ❌ | ❌ | `SCH023` error, every strategy |
| `type: 'null'` only | ❌ | ❌ | ❌ | `SCH024` error |
| `contentEncoding: base64` / `format: byte` | ✅ | ✅ | ✅ | `byte[]` / `string` |

### Validation keywords

| Keyword | Server | C# client | TypeScript (Zod) | Notes / diagnostic |
|---|---|---|---|---|
| `minLength` / `maxLength` | ✅ | ✅ | ✅ | `[ApiMinLength]` / `[ApiMaxLength]` |
| `minimum` / `maximum` | ✅ | ✅ | ✅ | `[Range]` |
| `exclusiveMinimum` / `exclusiveMaximum` | ✅ | ✅ | ⚠️ | `[Range(..., MinimumIsExclusive = true)]`. Zod does not read the exclusive bounds. 3.0 boolean form in a 3.1 document: `VER003` (Strict) |
| `pattern` | ✅ | ✅ | ✅ | `[ApiRegularExpression]`, matched against the whole value; unanchored pattern: `SCH028` info |
| `minItems` / `maxItems` | ✅ | ✅ | ✅ | `[ApiMinLength]` / `[ApiMaxLength]` |
| `format: email` / `uri` | ✅ | ✅ | ✅ | `[EmailAddress]` / `[ApiAbsoluteUri]` |
| Contradictory or invalid bounds | ❌ | ❌ | ❌ | `SCH025` error, every strategy |
| `uniqueItems` | ❌ | ❌ | ❌ | Ignored: a `List<T>` / `T[]`, duplicates accepted |
| `multipleOf` | ❌ | ❌ | ❌ | Ignored |
| `minProperties` / `maxProperties` | ❌ | ❌ | ❌ | Ignored |
| `patternProperties`, `propertyNames` | ❌ | ❌ | ❌ | Ignored |
| `not` | ❌ | ❌ | ❌ | Ignored (only its `$ref`s are checked) |
| `if` / `then` / `else`, `dependentRequired`, `dependentSchemas` | ❌ | ❌ | ❌ | Ignored |
| `contains`, `unevaluatedItems`, `contentMediaType` | ❌ | ❌ | ❌ | Ignored |
| `unevaluatedProperties: false` | ⚠️ | ⚠️ | ⚠️ | `SCH017` warning (Strict); not enforced |

On the server the attributes are checked by the validation filter - see [[Working with Validations]]. In TypeScript the
constraints are in the Zod schemas (`--zod`).

---

## 🔣 Parameters

| Construct | Server | C# client | TypeScript | Notes / diagnostic |
|---|---|---|---|---|
| `in: path`, primitive (`simple`) | ✅ | ✅ | ✅ | |
| `in: path`, array (`simple`) | ✅† | ✅† | ✅† | `/things/1,2,3` |
| `in: path`, `label` / `matrix` style | ❌ | ❌ | ❌ | `OPR037` error, every strategy. Declare it `simple` |
| `in: query`, primitive | ✅ | ✅ | ✅ | `allowReserved` honoured |
| `in: query`, array, `form` + `explode: true` | ✅ | ✅ | ✅ | `?tags=a&tags=b` |
| `in: query`, array, `form` + `explode: false` | ✅† | ✅† | ✅† | `?tags=a,b` |
| `in: query`, array, `spaceDelimited` | ✅ | ✅ | ✅ | |
| `in: query`, array, `pipeDelimited` | ✅† | ✅† | ✅† | |
| `in: query`, flat object, `deepObject` | ✅ | ✅ | ✅ | `?filter[name]=a` |
| `in: query`, flat object, `form` + `explode: true` | ✅ | ✅ | ✅ | `?page=3&perPage=10`. A property named like another query parameter: `OPR038` error |
| `in: query`, object, `form` + `explode: false` | ❌ | ❌ | ❌ | `OPR037`: the server reports an error, the clients warn and leave the parameter out |
| Object with a nested object or array, an inline object, an array of objects | ❌ | ❌ | ❌ | `OPR037`, as above |
| `in: header`, primitive / array (`simple`) | ✅ | ✅ | ✅ | An object header is `OPR037` |
| `in: cookie` | ✅ | ✅ | ⚠️ | TypeScript sends a `Cookie` header, which a browser does not let a script set: Node only |
| `in: querystring` (3.2) | ✅ | ✅ | ✅ | The raw query string, as a `string`. Twice, or next to `in: query`: `OPR036` error |
| Parameter with a `content` map | ✅‡ | ✅‡ | ✅‡ | The `querystring` row above is one, with snapshots |
| Parameter with neither `schema` nor `content` | ❌ | ❌ | ❌ | `OPR033` error |
| Path-item level parameters, `$ref` parameters | ✅ | ✅ | ✅ | |
| Placeholder no parameter declares | ❌ | ❌ | ❌ | `OPR012` error; a bad template is `PTH001` |
| Another `style` / `explode` combination | ⚠️ | ⚠️ | ⚠️ | `OPR026` warning (Strict): the default serialization is used |

See [Parameter Location Mapping](Working-with-OpenAPI#-parameter-location-mapping) and
[Objects in the query](Working-with-OpenAPI#-objects-in-the-query).

---

## 📥 Request bodies

| Construct | Server | C# client | TypeScript | Notes / diagnostic |
|---|---|---|---|---|
| `application/json` (component model, list) | ✅ | ✅ | ✅ | |
| `+json` and media types with parameters (`; charset=utf-8`) | ✅ | ✅ | ✅† | Two spellings of one media type with different schemas: `OPR040` warning. A success body only under a `+json` type is answered and advertised with it |
| `application/x-www-form-urlencoded` | ✅ | ✅ | ✅ | A component model whose properties are each one value; an object field: `OPR037` |
| `multipart/form-data` (files + fields) | ✅ | ✅ | ✅ | `IFormFile` on the server - see [[Working with Files]] |
| `multipart/form-data` with `encoding` (JSON / XML parts) | ✅† | ✅† | ✅† | An object field whose `encoding` cannot carry it: `OPR037` |
| `application/octet-stream` / binary | ✅ | ✅ | ✅ | |
| XML (`application/xml`, `text/xml`, `+xml`), component model | ✅ | ✅ | ✅ | An inline or polymorphic XML schema: `OPR031` warning (Strict) - see [[Working with XML]] |
| `text/plain` (any `text/*`, XML as a string) | ✅ | ✅ | ✅ | The server reads it by its charset into `TextRequestBody` (a string to the handler); `minLength`/`maxLength`/`pattern` are checked on the text - see [[Working with OpenAPI|Working-with-OpenAPI#-a-plain-text-request-body]] |
| JSON Lines, JSON Text Sequence (streamed) | ✅ | ✅ | ✅ | No record schema: `STREAM003` error. The Axios client buffers - see [[Working with JSON Lines]] |
| `text/event-stream` or `multipart/mixed` as the only request media type | ❌ | ❌ | ❌ | `STREAM002` error, every strategy |

---

## 📤 Responses

| Construct | Server | C# client | TypeScript | Notes / diagnostic |
|---|---|---|---|---|
| Explicit status codes (2xx, 3xx, 4xx, 5xx) | ✅ | ✅ | ✅ | A result factory and a client accessor per declared status - see [[Working with Error Responses]] |
| Several 2xx on one operation | ⚠️ | ⚠️ | ⚠️ | `OPR018` error (Strict). Under `Standard` the TypedClient reads one success body (200, else 201, else the other 2xx) |
| `204 No Content` | ✅ | ✅ | ✅ | |
| `1xx` | ❌ | ❌ | ❌ | `OPR030` warning (Strict): nothing is generated for it |
| Status range (`2XX`, `4XX`, `5XX`) | ⚠️ | ⚠️ | ⚠️ | `OPR034` warning, every strategy: generated as its first status (`2XX` as 200) unless that status is declared |
| `default` | ✅ | ✅ | ✅ | Typed from its schema for every undeclared error status |
| Response headers | ✅ | ✅ | ✅ | |
| `links` | ❌ | ❌ | ❌ | `OPR035` info: nothing is generated |
| ProblemDetails (`application/problem+json`, `+xml`) | ✅ | ✅ | ✅ | |
| Content on a `HEAD` response | ⚠️ | ⚠️ | ⚠️ | `OPR039` warning: the content is dropped, the headers kept |
| File download (`format: binary`, `application/octet-stream`) | ✅ | ✅ | ✅ | TypeScript: a `Blob` - see [[Working with Files]] |
| Streamed file download (`x-return-stream`) | ✅ | ✅ | ⚠️ | TypeScript reads the file into memory |
| A model or a file on one status | ⚠️ | ⚠️ | ⚠️ | On `200` only; elsewhere `OPR031` warning (Strict) |
| `text/plain`, `text/csv`, XML | ✅ | ✅ | ✅ | |
| Server-Sent Events (`text/event-stream`) | ✅ | ✅ | ✅ | `x-sse-item-events` names the item events - see [[Working with Server Push]] |
| JSON Lines, JSON Text Sequence | ✅ | ✅ | ✅ | |
| Streamed JSON array (`x-return-async-enumerable`) | ✅ | ✅ | ✅ | `IAsyncEnumerable<T>` / `AsyncGenerator`. Over `QUERY` it is buffered, not streamed |
| `multipart/mixed` stream (3.2 `itemSchema`) | ✅ | ✅ | ✅ | |
| `prefixEncoding` on a streaming media type | ❌ | ❌ | ❌ | `STREAM001` info: ignored |
| Two spellings of one media type with different schemas | ⚠️ | ⚠️ | ⚠️ | `OPR040` warning: the first is generated |

---

## 🎯 Operations

| Construct | Server | C# client | TypeScript | Notes / diagnostic |
|---|---|---|---|---|
| `get`, `put`, `post`, `delete`, `patch`, `head`, `options`, `trace` | ✅ | ✅ | ✅ | |
| `query` (3.2) | ✅ | ✅ | ✅ | Dropped from ASP.NET Core's runtime `/openapi` document - publish the source YAML. No body: `OPR028` warning (Strict) |
| `additionalOperations` (3.2, `LINK`, `UNLINK`, ...) | ✅ | ✅ | ✅ | `MapMethods` |
| Missing `operationId` | ⚠️ | ⚠️ | ⚠️ | `OPR001`: error under Strict; under `Standard` a warning and the name is built from method and path |
| Two `operationId`s that give one C# name | ❌ | ❌ | ❌ | `OPR032` error |
| `deprecated` | ✅ | ✅ | ✅† | Left out unless `includeDeprecated: true`; then `[Obsolete]` / `@deprecated` |
| `tags` | ✅‡ | — | — | Server: endpoint groups and namespaces follow the first path segment (`/pets/{id}` → `Pets`) by default; `subFolderStrategy: "OpenApiTag"` groups by the first tag ([[Marker Files]]). The route group's `WithTags` is the path segment |
| `webhooks` (3.1+) | ✅ | ❌ | ❌ | Server: the receiving endpoints and handlers. Clients: nothing (the payload models are generated). `WBH001`-`WBH003` - see [[Working with Webhooks]] |
| `callbacks` | ❌ | ❌ | ✅† | Server and C# client: ignored, no diagnostic. TypeScript: type aliases for the callback payloads only (`webhooks/Webhooks.ts`) |
| SignalR hubs (`x-signalr-hubs`) | ✅ | ✅ | ✅ | See [[Working with SignalR Hubs]] |

---

## 🔐 Servers and security

| Construct | Server | C# client | TypeScript | Notes / diagnostic |
|---|---|---|---|---|
| `servers[0].url` path as base path | ✅ | ✅ | ✅ | `useServersBasePath` (default `true`) |
| Several `servers` | ✅ | ✅ | ✅† | The first one's path is the base path; TypeScript lists them all |
| Server `variables` | ✅† | ✅† | ✅† | Replaced by their `default`; `enum` is not read. Undefined variable: `SRV001` (Strict) |
| `security` / `securitySchemes` | ✅ | ✅ | ✅ | Server: an authorization policy per requirement; the host registers the authentication handlers. Clients: the credentials go only to the operations whose security asks for them (C#: `AddApiCredentials`). Unknown scheme: `SEC012` error |
| `http` `bearer` | ✅ | ✅ | ✅ | C#: `AddApiCredentials(c => c.AccessToken = …)`, with an optional renewal after a 401 |
| `apiKey` (header, query, cookie) | ✅ | ✅ | ✅ | C#: `AddApiCredentials(c => c.ApiKeys["{scheme}"] = …)`. TypeScript: a cookie key is Node only |
| `oauth2` | ✅ | ✅ | ✅ | C#: a generated token provider and `DelegatingHandler` (client credentials, authorization code). Scopes become policies |
| `openIdConnect` | ✅ | ✅ | ✅ | C#: the access token of `AddApiCredentials` |
| `http` `basic` (and other `http` schemes) | ⚠️ | ⚠️ | ❌ | Server: the scheme key is the authentication scheme name; ASP.NET Core has no basic handler of its own. `x-authentication-scheme` names a registered scheme instead. C#: your own `DelegatingHandler`. TypeScript: no credentials are sent |
| `mutualTLS` | ✅† | ❌ | ❌ | `SEC011` info: a policy constant; no client certificate is attached |
| `security: []` (anonymous) | ✅ | ✅ | ✅ | |
| `x-authentication-*`, `x-authorize-roles` | ✅ | — | — | See [[Working with Security]] |

---

## 🔌 Atc extensions

The `x-` extensions the generator reads. Every other `x-` extension is ignored without a diagnostic.

| Extension | Level | Read by | Documented in |
|---|---|---|---|
| `x-ratelimit-enabled`, `-policy`, `-algorithm`, `-permit-limit`, `-window-seconds`, `-queue-limit`, `-partition`, `-partition-claim`, `-emit-retry-after` | Document, path, operation | Server | [[Working with Rate Limiting]] |
| `x-cache-type`, `-enabled`, `-policy`, `-mode`, `-expiration-seconds`, `-sliding-expiration-seconds`, `-key-prefix`, `-tags`, `-vary-by-query`, `-vary-by-header`, `-vary-by-route`, `-shared` | Document, path, operation | Server | [[Working with Caching]] |
| `x-retry-enabled`, `-policy`, `-max-attempts`, `-delay-seconds`, `-backoff`, `-use-jitter`, `-timeout-seconds`, `-total-timeout-seconds`, `-handle-429`, `-circuit-breaker`, `-cb-*` | Document, path, operation | C# and TypeScript clients | [[Working with Resilience]] |
| `x-authentication-required`, `x-authentication-schemes`, `x-authorize-roles` | Document, path, operation (on the document, the schemes and roles are the list of names there are, and apply to no operation) | Server | [[Working with Security]] |
| `x-authentication-scheme` | Security scheme | Server | [[Working with Security]] |
| `x-signalr-hubs` | Document | Server, C# and TypeScript clients | [[Working with SignalR Hubs]] |
| `x-return-async-enumerable` | Operation | All | [[Working with Server Push]] |
| `x-sse-item-events` | Operation | C# and TypeScript clients | [[Working with Server Push]] |
| `x-return-stream` | Operation | C# clients | [[Working with Files]] |
| `x-pagination` | Schema | All | [[Working with OpenAPI]] |
| `x-operation-response-cardinality` | Operation | Rules `OPR008` / `OPR009` | [[Working with OpenAPI]] |
| `x-implements` | Schema | C# models | [[Working with OpenAPI]] |
| `x-enum-varnames` | Schema | C# enums | this page |
| `x-atc-suppress` | Document, path, operation, schema | Rules (not errors), under every strategy; the marker's `ruleSeverities` sets their severity | [[Analyzer Rules]] |
| `x-multipart` | Document (base file) | CLI only (`spec merge`, `generate client-typescript`) | [[Working with Multi-Part Specs]] |

---

## 🔗 See also

- [[Known Limitations]] - what is not supported, and the workaround
- [[Working with OpenAPI]] - the patterns in detail
- [[Analyzer Rules]] - every diagnostic and its severity
- [[Roadmap]] - what is planned
