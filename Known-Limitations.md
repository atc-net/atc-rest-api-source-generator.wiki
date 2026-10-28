# 🚧 Known Limitations

What the generator does not support today, what happens when a specification uses it, and what to do instead. Each
item is: **what** → **what happens** → **workaround**. Diagnostic ids are short for `ATC_API_...` - see
[[Analyzer Rules]]. *Strict* means the rule runs only under `"validateSpecificationStrategy": "Strict"`, which is the
default. The construct-by-construct view is the [[OpenAPI Support Matrix]].

## 📄 Specification

- **OpenAPI 2.0 (Swagger)** → `VAL002` error under every strategy, nothing is generated → convert the document to
  OpenAPI 3.x first.
- **`$ref` to another file or a URL** (`common.yaml#/components/schemas/Error`), a pointer into a component
  (`#/components/schemas/Pet/properties/name`), or a 3.1 `$dynamicRef` → `SCH027` error, every strategy → bundle the
  document into one file with a bundler (for example `redocly bundle`), or split it the generator's way, as a
  multi-part specification ([[Working with Multi-Part Specs]]).
- **Two independent specifications in one project** → `GEN021` error, nothing is generated → one specification per
  project; parts of one API go in `{Base}_{Part}.yaml` files.
- **Explicit part lists (`x-multipart`, `multiPartConfiguration`) in the build** → the build ignores them and finds
  parts by file name only; the CLI (`spec merge`, `generate client-typescript`) reads them → name the parts
  `{Base}_{Part}.yaml`.
- **`callbacks`** → ignored by the server and the C# clients, no diagnostic; the TypeScript client emits payload type
  aliases only → declare the receiving endpoint as an ordinary path (or as a 3.1 `webhooks` entry) in the receiver's
  specification.
- **`webhooks` on the sending side** → only the receiver is generated (server); no client sends webhooks → write the
  sender by hand. See [[Working with Webhooks]].
- **Response `links`** → `OPR035` info, nothing is generated → follow the link in client code.
- **Server `variables`** → each is replaced by its `default`; `enum` is not read → set the client's base address
  yourself where it varies.
- **`tags`** → by default the server groups endpoints and namespaces by the first path segment (`/pets/{id}` →
  `Pets`), not by tag → set `subFolderStrategy: "OpenApiTag"` in the server marker to group by the first tag
  ([[Marker Files]]).
- **Other tools' `x-` extensions** (`x-enum-descriptions`, `x-pattern-message`, `x-sunset`, ...) → ignored, no
  diagnostic. `x-enum-varnames` is read for C# enums but not by the TypeScript client.

## 🧬 Schemas

- **Ignored JSON Schema keywords**: `not`, `uniqueItems`, `multipleOf`, `minProperties`/`maxProperties`,
  `patternProperties`, `propertyNames`, `if`/`then`/`else`, `dependentRequired`, `dependentSchemas`, `contains`,
  `unevaluatedItems`, `contentMediaType` → silently ignored: the model is generated without them and nothing checks
  them (`uniqueItems: true` is still a `List<T>` / `T[]`) → check them in the handler, or with a hand-written
  validator next to the generated model ([[Working with Validations]]).
- **`unevaluatedProperties: false`** → `SCH017` warning (Strict), not enforced; **`additionalProperties: false`** →
  not enforced, no diagnostic. A member the schema does not declare is dropped when C# reads the body → reject unknown
  members in the handler if the API must.
- **`const`** → `SCH016` info (Strict); generated as its type, the value is not checked, and TypeScript gets no
  literal type → use a one-member `enum`, or check it in the handler.
- **`oneOf`/`anyOf` without `discriminator`** → C# auto-detects a discriminator only when each variant pins a
  property to a value of its own (`const`, a one-value `enum`) or the property is named `type`, `kind`,
  `discriminator` or `$type`; then a value it does not know is a `JsonException`. Otherwise the converter picks the
  variant the body fits (all its required members, no unknown member), and a body that fits none or several is a
  `JsonException` → declare an explicit `discriminator` (with a `mapping` when the wire values are not the schema
  names) when the variants cannot be told apart by their properties.
- **`discriminator.defaultMapping` (3.2)** → read by C#, not by the TypeScript client.
- **Inline object schemas** as a component property, an array item or a request body → `SCH010`, `SCH005`, `OPR017`
  errors (Strict) → move the object to `components/schemas` and `$ref` it. Inline objects in responses are generated.
- **A schema that contains itself** through `allOf`, a bare `$ref` or an array alias's `items` → `SCH023` error,
  every strategy → break the cycle; a self-reference through a property (a tree) is supported.
- **`readOnly` / `writeOnly` in C#** → one record serves both directions, so in a schema used in requests and
  responses such a property is `T? = null` even when it is `required` (`SCH029` warning); TypeScript generates a
  separate `{Name}Writable` request interface → the generated record binds a `readOnly` value a client sends, so the
  handler must ignore it. Split the request and response schemas: a required `readOnly` property of a schema only
  responses use (a `writeOnly` one only requests use) is generated required.
- **`nullable: true` with no `type` in a 3.0 document** → no effect (`VER001`, Strict) → wrap the `$ref` in
  `allOf`, or move to 3.1 type arrays ([[Working with Nullability]]).
- **`exclusiveMinimum`/`exclusiveMaximum` in Zod** → not read by the Zod schemas (the C# `[Range]` honours them).
- **String enums on the server** are strict C# enums (an unknown value is a 400); the clients accept unknown values
  → set `"extensibleEnums": true` on the server marker if the server must accept them too
  ([[Working with Extensible Enums]]).

## 🔣 Parameters and bodies

- **Path parameters in `label` (`.5`) or `matrix` (`;id=5`) style** → `OPR037` error, every strategy → use
  `simple`.
- **An object in the query as `form` with `explode: false`**, an object with a nested object or array property, an
  inline object, an array of objects, or an object in a header or cookie → `OPR037`: the server generator reports an
  error, the client generators warn and leave the parameter out → send a flat model as `deepObject` or `form` +
  `explode: true`, declare its properties as separate parameters, or move it to the body.
- **Other unsupported `style`/`explode` combinations** → `OPR026` warning (Strict), sent with the default
  serialization.
- **A comma inside an item of a path or header array** cannot be told apart from the delimiter.
- **Cookie parameters and cookie API keys in the TypeScript client** → sent as a `Cookie` header, which browsers do
  not let scripts set: they work in Node only → in a browser rely on the browser's own cookies.
- **Several 2xx responses on one operation** → `OPR018` error (Strict). Under `Standard` the TypedClient reads one
  success body (200, else 201, else the other 2xx) → declare one success status per operation.
- **Status ranges (`2XX`, `4XX`, `5XX`)** → `OPR034` warning, every strategy; a range is generated as its first
  status (`2XX` as 200) unless that status is declared → declare each status.
- **`1xx` responses** → `OPR030` warning (Strict), nothing generated. **Content on a `HEAD` response** → `OPR039`
  warning, the content is dropped.
- **A model or a file on a status other than 200**, an XML body with an inline or polymorphic schema → `OPR031`
  warning (Strict), not generated as declared → use a component model; see [[Working with Files]] and
  [[Working with XML]].
- **The same media type declared twice with different schemas** (`application/json` and
  `application/json; charset=utf-8`) → `OPR040` warning, the first is generated.
- **`text/event-stream` or `multipart/mixed` as a request body** → `STREAM002` error, every strategy → send JSON Lines
  or a JSON Text Sequence. **A streamed request body without a record schema** → `STREAM003` error.
- **`prefixEncoding` on a streaming media type** → `STREAM001` info, ignored.
- **The Axios TypeScript client buffers streamed request bodies**; the Fetch client streams outside a browser
  ([[Working with JSON Lines]]).
- **`x-return-stream`** (open-stream downloads) is for the C# clients; the TypeScript client reads the file into a
  `Blob`.

## 🖥️ Runtime and hosting

- **Minimal API only** → no MVC controllers are generated ([[Roadmap]]).
- **Native AOT** → the C# clients run as Native AOT. The server does not yet: with the Request Delegate Generator on,
  `AOT001` warns that the generated endpoints are bound by reflection. A Native AOT server is planned for 4.0.
- **`QUERY` operations are missing from ASP.NET Core's runtime `/openapi` document** (it emits 3.1.1, which has no
  `query:`), as are `additionalOperations` verbs → publish the source YAML as the contract
  ([[Working with OpenAPI]]).
- **A streamed response over `QUERY`** (`x-return-async-enumerable`) is buffered, not streamed.
- **Output caching does not apply to `QUERY`** (the middleware caches `GET`/`HEAD` only, keyed on the URL) →
  `CACHE001` warning (Strict) → use `x-cache-type: hybrid` and key on the body ([[Working with Caching]]).
- **No CORS configuration is generated** → configure CORS in the host; a browser sends a preflight for `QUERY` and
  custom verbs.
- **Security handlers are not generated on the server** → the endpoints carry authorization policies; the host
  registers the authentication handlers (`AddJwtBearer`, an API key handler, ...). ASP.NET Core has no `http basic`
  handler of its own. The generated webhook receivers carry no authorization or signature check
  ([[Working with Security]]).
- **`mutualTLS`** → `SEC011` info: a policy constant is generated; no client certificate is attached by any client.

## 🔌 Clients

- **C# client credentials for `http basic`** → `AddApiCredentials` sends bearer tokens and API keys per operation;
  for a basic scheme add your own `DelegatingHandler` ([Adding Authentication](Working-with-CSharp-Client#-adding-authentication)).
- **TypeScript and `http basic`** → no credentials are sent for a basic (or other non-bearer `http`) scheme → add the
  `Authorization` header with a request interceptor (`requestInterceptors` in `ApiClientOptions`) or
  `defaultHeaders` ([[Working with TypeScript Client]]).
- **Webhooks** → neither client generates a sender (the payload models are generated).
- **Only the C# EndpointPerOperation client reconnects a stream** (`ReadResumingAsync`, for an SSE operation that
  declares `Last-Event-ID`) → elsewhere the caller calls again with the last event id
  ([[Working with Server Push]]).
- **SignalR hub streaming members, groups and users** are not described in `x-signalr-hubs`; the TypeScript hub
  connection takes no access token → build the `HubConnection` yourself where one is needed
  ([[Working with SignalR Hubs]]).

## 🧰 Tooling

- **The TypeScript client is generated by the CLI** (`atc-rest-api-gen generate client-typescript`), not by the build
  ([[Working with TypeScript Client]]).
- **The build finds multi-part parts by file name only**; explicit part lists are honoured by the CLI.
- **Rules can be switched off per scope** with `x-atc-suppress`, but an error cannot be suppressed that way
  ([[Analyzer Rules]]). A rule about the specification takes its severity from the marker's `ruleSeverities`, not
  from `.editorconfig`: the compiler gives an `.editorconfig` severity to C# files only.

## 📮 Where to report

Found a construct that is missing here, or a limitation that is wrong? Open an issue at
https://github.com/atc-net/atc-rest-api-source-generator/issues with the smallest specification that shows it.
