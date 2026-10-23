# 🟦 Working with TypeScript Client

The CLI can generate a fully typed TypeScript client from your OpenAPI specification. The generated code supports both the native `fetch` API (zero dependencies) and `Axios`, making it compatible with any framework — React, Vue, Angular, Svelte, or plain TypeScript.

## ⚡ Quick Start

```bash
# Install the CLI tool
dotnet tool install -g atc-rest-api-gen

# Generate TypeScript client from your OpenAPI spec
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api
```

### Command Options

| Option                 | Description                                                       | Default     |
|------------------------|-------------------------------------------------------------------|-------------|
| `-s`, `--specification` | Path to the OpenAPI specification file (YAML or JSON)            | Required    |
| `-o`, `--output`        | Output directory for generated TypeScript files                  | Required    |
| `--enum-style`           | Enum generation style: `Union` or `Enum`                         | `Union`     |
| `--enum-runtime-values`  | For Union enums, also emit a runtime `{EnumName}Values` const array (`as const`) | |
| `--no-extensible-enums`  | Close the Union enums and Zod enum schemas to the listed values (by default they also accept a value the server adds later - see [Working with Extensible Enums](Working-with-Extensible-Enums)) | |
| `--overlay`            | An OpenAPI Overlay applied to the specification first; repeat for several (see [Working with Overlays](Working-with-Overlays)) | |
| `--client-type`          | HTTP client library: `Fetch` or `Axios`                          | `Fetch`     |
| `--hooks`                | Hook generation: `None`, `ReactQuery`, or `Swr`                  | `None`      |
| `--hooks-mode`           | React Query variant: `Standard`, `Suspense`, or `Both` (only with `--hooks ReactQuery`; an error otherwise) | `Standard`  |
| `--msw`                  | Generate Mock Service Worker handlers for testing                |             |
| `--naming-strategy`      | Property casing: `CamelCase`, `Original`, or `PascalCase`        | `CamelCase` |
| `--convert-dates`        | Map `date`/`date-time` to native `Date` type                     |             |
| `--prefer-xml`           | For an operation that offers JSON and XML, ask for XML first and send the body as XML (like `preferXml` in the C# client marker) | `false` |
| `--no-readonly`          | Omit `readonly` modifier from model properties                   |             |
| `--zod`                  | Generate Zod validation schemas alongside models                 |             |
| `--zod-runtime-validate` | Validate responses against Zod at runtime; adds `schemaMismatch` arm. Implies `--zod` |             |
| `--branded-ids`          | Emit nominal types for `string + format: uuid` properties ending in `Id` |             |
| `--scaffold`             | Generate `package.json` and `tsconfig.json` (dual ESM/CJS)       |             |
| `--package-name`         | Override package name (default: derived from OpenAPI title)      |             |
| `--package-version`      | Override package version                                          | `0.1.0`     |
| `--no-strict`            | Only the OpenAPI parser's checks, not the ATC rules           |             |
| `--include-deprecated`   | Include deprecated operations and schemas                        |             |
| `--dry-run`              | Preview what would be generated without writing any files        |             |
| `--watch`                | Watch the spec file for changes and re-generate automatically    |             |

### Examples

```bash
# Basic — fetch client with union enums
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api

# Axios client with React Query hooks
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --client-type Axios --hooks ReactQuery

# Full-featured — Zod, dates, scaffold, hooks
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --hooks ReactQuery --zod --convert-dates --scaffold

# Ready-to-publish npm package
atc-rest-api-gen generate client-typescript -s api.yaml -o ./my-api-client \
  --scaffold --package-name @myorg/api-client --package-version 1.0.0

# Suspense-boundary friendly — useSuspenseQuery only
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --hooks ReactQuery --hooks-mode Suspense

# Branded IDs + runtime Zod validation — catch caller mistakes and spec drift
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --branded-ids --zod-runtime-validate --hooks ReactQuery

# MSW handlers for tests and storybook
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --msw --hooks ReactQuery

# Dry run — preview generation counts without writing files
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --dry-run

# Watch mode — re-generate automatically on spec changes (Ctrl+C to stop)
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --watch
```

## 🗺️ Type Mapping

The generator maps OpenAPI types to TypeScript as follows:

| OpenAPI Type | OpenAPI Format    | TypeScript Type                    |
|-------------|-------------------|------------------------------------|
| `string`    | —                 | `string`                           |
| `string`    | `date`            | `string` (or `Date` with `--convert-dates`) |
| `string`    | `date-time`       | `string` (or `Date` with `--convert-dates`) |
| `string`    | `uuid`            | `string`                           |
| `string`    | `email`           | `string`                           |
| `string`    | `uri`             | `string`                           |
| `string`    | `binary`          | `Blob \| File`                     |
| `string`    | `enum`            | Union type or `enum`               |
| `integer`   | `int32` / `int64` | `number` (an `int64` above 2^53 loses precision - see below) |
| `number`    | `float` / `double`| `number`                           |
| `boolean`   | —                 | `boolean`                          |
| `array`     | —                 | `T[]`                              |
| `object`    | —                 | `interface`; with `additionalProperties` an index signature or `Record<string, V>` (see below) |
| nullable    | —                 | `T \| null`                        |
| not in `required` | —           | `prop?: T \| null` - a .NET server writes `null` for a property without a value, so the type says so; narrow with `!= null` |

**`int64` is a `number`.** JSON carries an integer as a number and `JSON.parse` yields a `number`, so a `bigint` or
`string` type would describe a value the client never receives. A value above 2^53 (9,007,199,254,740,991) loses
precision in every JavaScript client - an API whose ids need the full 64 bits should declare them `type: string`.

**Dictionaries (`additionalProperties`)** follow JSON Schema:

| Schema | TypeScript | Zod |
|--------|------------|-----|
| `type: object` + `additionalProperties: V`, no `properties` | `export type Labels = Record<string, V>;` | `z.record(z.string(), VSchema)` |
| `properties` + `additionalProperties: V` | an index signature: `readonly [key: string]: V` when every declared property is required and of type `V` (localized strings: `{ default: string; [key: string]: string }`), otherwise `unknown` - an index signature must admit every declared property | `.catchall(VSchema)` |
| `properties` + `additionalProperties: {}` | `readonly [key: string]: unknown` | `.passthrough()` |
| `additionalProperties: true` or absent | nothing - JSON Schema allows extra keys by default, and the parser reports both the same way | `z.object` strips unknown keys |

## 📂 Generated Output Structure

Running the generator produces a self-contained `api/` directory:

```
src/api/
├── client/
│   ├── ApiClient.ts          # Base HTTP client (fetch or Axios wrapper)
│   ├── ApiService.ts         # Root orchestrator — aggregates all segment clients
│   ├── AccountsClient.ts     # Typed client for /accounts endpoints
│   ├── UsersClient.ts        # Typed client for /users endpoints
│   ├── FilesClient.ts        # Typed client for /files endpoints
│   └── index.ts              # Barrel export
├── models/
│   ├── Account.ts            # Interface per OpenAPI schema
│   ├── Account.zod.ts        # Zod schema (with --zod)
│   ├── User.ts
│   ├── UserWritable.ts       # Request-side variant (with readOnly/writeOnly split)
│   ├── User.zod.ts
│   └── index.ts
├── enums/
│   ├── UserRole.ts           # Union type or TS enum (configurable)
│   ├── UserRole.zod.ts       # Zod enum schema (with --zod)
│   └── index.ts
├── errors/
│   ├── ApiError.ts           # Base error class
│   ├── ValidationError.ts    # 400 response with field errors
│   └── index.ts
├── types/
│   ├── ApiResult.ts          # Discriminated union for all responses
│   ├── BrandedIds.ts         # (with --branded-ids) Nominal ID types
│   └── index.ts
├── helpers/                  # (when one is needed) exported from the root barrel too
│   ├── wireNames.ts          # (when a wire name differs from its model name) fromWire / toWire
│   ├── paginate.ts           # (when the spec has a page schema) Page iteration
│   ├── retryConfig.ts        # (when x-retry-* present) Per-op retry policies
│   ├── retryInterceptor.ts
│   ├── download.ts           # (when an operation downloads a file) getDownloadFileName
│   ├── xml.ts                # (when a body is XML) The models' XML mapping
│   └── index.ts
├── hooks/                    # (with --hooks ReactQuery or Swr)
│   ├── ApiProvider.ts        # React context provider
│   ├── useApiService.ts      # Hook to access ApiService from context
│   ├── useAccounts.ts        # Per-segment hooks with query key factories
│   ├── useUsers.ts
│   └── index.ts
├── hubs/                     # (when x-signalr-hubs vendor extension present)
│   ├── notificationsHub.ts    # Typed SignalR connection per declared hub (no React)
│   ├── useNotificationsHub.ts # Its React hook (with --hooks ReactQuery or Swr)
│   └── index.ts
├── servers/                  # (when 2+ servers declared)
│   ├── Servers.ts            # Typed const + ServerName keyof union
│   └── index.ts
├── webhooks/                 # (when operation callbacks: present)
│   ├── Webhooks.ts           # Typed callback payload aliases
│   └── index.ts
├── mocks/                    # (with --msw)
│   ├── accounts.ts           # Per-segment MSW handlers
│   ├── users.ts
│   ├── handlers.ts           # Combined handler array — `import { handlers }`
│   └── index.ts              # Barrel — `import * from './mocks'` resolves here
├── README.md                 # (with --scaffold) Auto-generated quick-start
├── package.json              # (with --scaffold) Dual ESM/CJS exports map
├── tsconfig.json             # (with --scaffold)
├── tsconfig.cjs.json         # (with --scaffold) CJS build profile
└── index.ts                  # Root barrel export
```

Clients are organized by the **first path segment** of each endpoint — the same grouping used for C# server code.

### Why the runtime is generated, not a package

`client/ApiClient.ts` (the request pipeline, the error decoding, the stream readers) and `helpers/wireNames.ts` (the
conversion between the wire and the models) are a runtime of several hundred lines, written into every client the
tool generates rather than shipped as an npm package. That is deliberate:

- **No dependency of its own.** The generated client needs only what it is built on (`axios` when you chose it,
  `@tanstack/react-query` or `swr` for the hooks). An app can commit the output and build without access to a
  package feed, and nothing in it goes stale on its own.
- **One version to reason about.** A package would add a second version axis - the tool that wrote the client and
  the runtime it runs on - and a runtime API that has to stay stable across both. With the runtime inside the output,
  the client is exactly what one tool version produces, and `tsc` checks all of it together.
- **A fix is one regeneration.** Bumping `atc-rest-api-gen` and running `generate client-typescript` again is the
  same workflow the C# side has (a NuGet bump and a rebuild). Every generated file names the tool version on its
  second line (`// atc-rest-api-gen 3.0.0`), so a bug report or a diff says which runtime an app has.

If the runtime stops changing between releases, extracting it into a package is a change the output can take later;
the generated files would then import what they now contain.

## 🔌 Using the Client

### ApiService — Root Orchestrator

The generated `ApiService` class aggregates all segment clients into a single entry point:

```typescript
import { ApiService } from './api/client/ApiService';

const api = new ApiService('https://localhost:7100/api/v1', {
  getAccessToken: () => localStorage.getItem('token') ?? '',
  defaultHeaders: { 'X-Request-Source': 'web' },
});

// Access any segment through the service
const accounts = await api.accounts.listAccounts();
const user = await api.users.getUserById('abc-123');
await api.files.uploadSingleFile(file);
```

### Individual Clients

You can also instantiate segment clients directly:

```typescript
import { ApiClient } from './api/client/ApiClient';
import { AccountsClient } from './api/client/AccountsClient';

const apiClient = new ApiClient('https://localhost:7100/api/v1', {
  getAccessToken: () => localStorage.getItem('token') ?? '',
});

const accountsClient = new AccountsClient(apiClient);
const result = await accountsClient.listAccounts({ limit: 10 });
```

### Calling Endpoints

```typescript
const result = await api.accounts.listAccounts({ limit: 10 });

if (result.status === 'ok') {
  console.log(result.data); // Account[] — fully typed
}
```

Every method returns `Promise<ApiResult<T>>` — a discriminated union that makes response handling type-safe.

**Required parameters are required.** Query parameters are passed as one `query` object and header parameters as
one `headers` object. A parameter the specification marks `required` has no `?`, and the object that holds it
cannot be left out — in the client methods and in the React Query and SWR hooks:

```typescript
// customerId: required, status: optional
listOrders(query: { customerId: string; status?: string })

listOrders();                          // does not compile
listOrders({ customerId: 'c-1' });     // ok
```

A required parameter with a `default` stays optional (`pageSize?: number /* default: 10 */`): the default is what a
missing value means, as in the C# clients. When an optional argument comes before a required one, it keeps its
position and takes `undefined` explicitly — `listItems(query: { limit?: number } | undefined, headers: { 'x-tenant': string })`
is called as `listItems(undefined, { 'x-tenant': 't-1' })`.

**Cancellation.** Every method takes an `AbortSignal` as its last argument. Aborting it cancels the request, so the
server sees the cancellation too, not just the caller:

```typescript
const controller = new AbortController();
const pending = api.accounts.getAccount('abc-123', controller.signal);
controller.abort(); // pending rejects with an AbortError (a CanceledError with Axios)
```

Aborting also cancels a body that is being read, and with a retry policy the per-attempt timeout (`x-retry-timeout-seconds`) covers the body read as well: a response whose headers arrived but whose body stalls does not hang the call.

The React Query hooks pass React Query's own signal, so you don't have to. If an operation has a parameter called
`signal`, the cancellation parameter is named `abortSignal` instead.

**Failures without a response.** The result union describes responses; when none arrives, the method rejects:

| What happened | Fetch client | Axios client |
|---|---|---|
| The connection breaks (reset, a body cut off) | `TypeError` (`cause.code`, e.g. `ECONNRESET`) | `AxiosError` (`isAxiosError`, `code`, e.g. `ECONNRESET`) |
| No server listens on the port (connection refused) | `TypeError` whose `cause.code` is `ECONNREFUSED` | `AxiosError` whose `code` is `ECONNREFUSED` |
| The host name does not resolve | `TypeError` whose `cause.code` is `ENOTFOUND` (`EAI_AGAIN` without a network) | `AxiosError` whose `code` is `ENOTFOUND` (`EAI_AGAIN` without a network) |
| The operation's `x-retry-timeout-seconds` / policy `timeoutMs` elapsed, also while the body is read, or the policy's `x-retry-total-timeout-seconds` (`totalTimeoutMs`) | `DOMException` named `TimeoutError` | `DOMException` named `TimeoutError` |
| You aborted the signal | `AbortError` (or the reason you aborted with, e.g. `AbortSignal.timeout`'s `TimeoutError`) | `CanceledError` |

The codes are Node's; a browser's fetch rejects with a `TypeError` that names no cause. None of these is an `ApiError`, which stands for an error response. Without a retry policy the clients have no timeout of their own: pass `AbortSignal.timeout(ms)`, or declare `x-retry-timeout-seconds`. The React Query and SWR hooks surface the same errors in `error`. React Query cancels a query nobody observes any more; SWR gives its fetcher no signal.

> ⚠️ **Node's fetch and two statuses.** On Node, the Fetch client sits on Node's own `fetch` (undici), which rejects every `407` response with `TypeError: fetch failed` before any client code runs. A `421 Misdirected Request` on a reused connection is sent again on a new connection, as the Fetch standard says. Node now and then fails that resend for a request with a body (`TypeError`, `cause.code` `UND_ERR_REQ_CONTENT_LENGTH_MISMATCH`; about 2 in 100 against Kestrel). So a request answered `421` reaches the server twice - a PUT or POST too. The Axios client on Node's http adapter does neither.

## 🎯 ApiResult Pattern

Each client method returns a **per-operation discriminated union** whose arms match the responses the server can actually produce: the codes the OpenAPI spec declares, plus the ones the generated server adds on its own. The generic `ApiResult<T>` exists too (used by `request()` internally) and carries every standard arm; the per-op alias narrows it down to only what's reachable.

A typical per-op result type:

```typescript
// client/PetsClient.ts (auto-generated)
export type GetPetResult =
  | { status: 'ok'; data: Pet; response: Response }
  | { status: 'badRequest'; error: ValidationError; response: Response }
  | { status: 'notFound'; error: ApiError<Error>; response: Response }
  | { status: 'clientError'; error: ApiError; response: Response }
  | { status: 'serverError'; error: ApiError; response: Response }
  | { status: 'parseError'; error: Error; response: Response };
```

The full set of arms used by the generator:

| Arm                  | When emitted                                              | Payload          |
|----------------------|-----------------------------------------------------------|------------------|
| `ok`                 | 200 declared                                              | `data: TModel`   |
| `created`            | 201 declared                                              | `data: TModel`   |
| `accepted`           | 202 declared                                              | `data: TModel`   |
| `noContent`          | 204 declared                                              | (none)           |
| `badRequest`         | 400 declared, or the operation has parameters             | `error: ValidationError` |
| `unauthorized` / `forbidden` | 401/403 declared, or the operation is secured      | `error: ApiError` |
| `notFound` / `conflict` / `unprocessableEntity` / `tooManyRequests` | 404/409/422/429 declared, or added by the server (path parameters, `POST`/`PUT`, rate limiting) | `error: ApiError` - `ApiError<T>` when the spec declares a body `T` |
| `clientError`        | Always - any other 4xx                                    | `error: ApiError` |
| `serverError`        | Always - any 5xx                                          | `error: ApiError` |
| `parseError`         | Always (synthetic) — the declared model did not arrive: the JSON is malformed, or a JSON operation got a body that is not JSON (`text/html` from a proxy). An empty success body is not an error: it is `data: undefined` | `error: Error`   |
| `schemaMismatch`     | `--zod-runtime-validate` + response failed Zod parse      | `issues: ZodIssue[]`, `data: unknown` |

`default:` responses in the spec fan out to the common 4xx/5xx arms so a generic PetStore-style `default: { $ref: '#/components/schemas/Error' }` still narrows correctly without listing every status code.

Error bodies, `ApiError<TBody>` (`body`, `title`, `detail`, …) and how `message` is chosen are described in
[[Working with Error Responses|Working-with-Error-Responses#-typescript-client]].

### Type Guards

Generated type guard functions provide type narrowing:

```typescript
import { isOk, isBadRequest, isNotFound } from './api/types/ApiResult';

const result = await api.users.getUserById(userId);

if (isOk(result)) {
  // result.data is typed as User
  console.log(result.data.firstName);
} else if (isNotFound(result)) {
  // result.error is typed as ApiError
  console.log(result.error.message);
} else if (isBadRequest(result)) {
  // result.error is typed as ValidationError
  console.log(result.error.errors); // Record<string, string[]>
}
```

### Validation Errors

Every 400 is a `ValidationError`; its `errors` are keyed by the field names the client sent (empty when the 400 carries none):

```typescript
if (isBadRequest(result)) {
  // errors is Record<string, string[]>
  for (const [field, messages] of Object.entries(result.error.errors)) {
    console.log(`${field}: ${messages.join(', ')}`);
  }
  // Output: "firstName: FirstName must start with an uppercase letter."
}
```

### Typed Response Headers

An arm whose responses declare headers has them typed in `headers`, keyed by the header's name as the specification writes it (the raw ones stay on `response`):

```typescript
const result = await api.things.getStatus(id);
if (result.status === 'ok') {
  const mode = result.headers['X-Mode'];          // Mode | undefined
  const left = result.headers['X-Rate-Limit'];    // number | undefined
  const window = result.headers['X-Window'];      // Window | undefined
} else if (result.status === 'serverError') {
  const retryAfter = result.headers['Retry-After']; // number | undefined - the 503's own headers, and default's
}
```

| Header schema | Type |
|---------------|------|
| `string`, `uuid` (and anything not listed here) | `string` |
| `integer`, `number` | `number` |
| `boolean` | `boolean` (`true` / `false`, whatever the casing) |
| `date-time`, `date` | `Date` with `--convert-dates` (ISO 8601 or an HTTP date), otherwise `string` |
| `$ref` to an enum, an inline `enum` | the enum |
| `array` of the above | `T[]` - its items separated by commas, or sent as several header lines |
| `$ref` to an object whose properties are values | the model, from OpenAPI's `simple` style (`start,1,end,5`, or `start=1,end=5` with `explode: true`) |

- **Every header is optional.** One that is absent, or is not a value of its type (`X-Rate-Limit: soon`), is `undefined` - reading never throws. An open enum (extensible enums, the default, with `--enum-style Union`) keeps a value the specification does not list; a closed one - `--no-extensible-enums`, or `--enum-style Enum` for a `$ref` enum - reads it as `undefined`. An object is `undefined` when a required property is missing.
- **An arm's headers** are those of the statuses it stands for: a declared status, `default` for an arm the specification does not declare (`default`'s headers are not the validation `400`'s), and the redirect's (`Location`) for `redirection`. The same header declared with different types is a `string`. Which headers are typed, and as what, is the same as in the C# clients - see [[Response headers|Working-with-OpenAPI#-response-headers]].
- **Each arm has its own interface** - `{Operation}{Arm}Headers` (`GetStatusOkHeaders`) - exported next to the result type.
- **Hooks return the data**, so the headers are on the client method's result only; streaming methods yield items and have none.
- **In a browser**, a cross-origin response shows only the headers the server exposes: list the declared ones in `Access-Control-Expose-Headers` (ASP.NET Core: `policy.WithExposedHeaders("ETag", "Retry-After")`), or they read as `undefined`.

## 🔀 HTTP Client Libraries

### Fetch (default)

The default `--client-type Fetch` uses the native `fetch` API with zero runtime dependencies:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api
```

### Axios

Use `--client-type Axios` to generate an Axios-based client. The Axios variant uses `axios.create()` with `validateStatus: () => true` (prevents Axios from throwing on error codes), auth via interceptor, and `AxiosResponse` throughout:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --client-type Axios
```

Only 4 infrastructure files differ between modes (`ApiClient.ts`, `ApiError.ts`, `ValidationError.ts`, `ApiResult.ts`). Segment clients, hooks, models, enums, and `ApiService` are identical across both variants.

### Your own transport

Both clients can send with what the app already has. The **Fetch** client takes a `fetch` - an SSR framework's
(Nuxt's `useRequestFetch()`, SvelteKit's `load` `fetch`), one with your agent or tracing, or a test double. It is
called as a plain function, so `window.fetch` works as it is. Without it, the global `fetch` sends.

```typescript
const api = new ApiService(baseUrl, { fetch: event.fetch });
```

The **Axios** client takes an `axiosInstance` - one with your interceptors, adapter, agent or defaults. Your
instance's interceptors and defaults apply; the client's own settings (base URL, status handling, body parsing, query
format) go with each request, so a 404 is still a result arm, not a throw. `defaultHeaders` go with each request, and
the client's `requestInterceptors` / `responseInterceptors` are added to the instance.

```typescript
const http = axios.create({ httpsAgent: agent });
http.interceptors.request.use(addTracing);
const api = new ApiService(baseUrl, { axiosInstance: http });
```

Streams go through the same transport.

## 🔒 Interceptors

Both Fetch and Axios clients support request and response interceptors via `ApiClientOptions`:

### Fetch Interceptors

```typescript
import type { FetchRequestInterceptor, FetchResponseInterceptor } from './api/client/ApiClient';

const logRequest: FetchRequestInterceptor = (url, init) => {
  console.log(`${init.method} ${url}`);
  return init;
};

const logResponse: FetchResponseInterceptor = (response) => {
  console.log(`${response.status} ${response.url}`);
  return response;
};

const api = new ApiService('https://localhost:7100/api/v1', {
  requestInterceptors: [logRequest],
  responseInterceptors: [logResponse],
});
```

### Axios Interceptors

```typescript
import type { AxiosRequestInterceptor, AxiosResponseInterceptor } from './api/client/ApiClient';

const addCorrelationId: AxiosRequestInterceptor = (config) => {
  config.headers['X-Correlation-Id'] = crypto.randomUUID();
  return config;
};

const api = new ApiService('https://localhost:7100/api/v1', {
  requestInterceptors: [addCorrelationId],
});
```

> 💡 For the Axios variant, the credentials are set on the request before your request interceptors run, so they see `Authorization` and can change it.

> ℹ️ **What an Axios response interceptor sees.** The Axios client asks for every body as bytes
> (`responseType: 'arraybuffer'`) and decodes the text itself by the charset the `Content-Type` names, because the
> adapters do not (Node's http adapter and the fetch adapter read every text as UTF-8). Axios runs `transformResponse`
> before the response interceptors, so your interceptor still gets the parsed `data` - a JSON body as an object, a
> text body as a string; `response.config.responseType` reads `'arraybuffer'`, and what the operation asked for is
> `response.config.bodyType`. The cost of the bytes path is the decode: on an 8.9 MB JSON list of 40,000 items under
> Node 24, `JSON.parse` of the text takes 23 ms and decoding the bytes first adds 3 ms (15 %); on a typical page of a
> few hundred KB it is well under a millisecond.

Streamed operations go through the same interceptors. The Fetch client runs the `responseInterceptors` on a stream's response, so a 401 handler that refreshes the token and repeats the request works for streams too. The Axios client sends a stream through its axios instance (`adapter: 'fetch'`, `responseType: 'stream'`, axios 1.7 or later).

## 🔑 Authentication

Each operation sends the credentials its security requirements name:

- **Bearer** (http bearer, OAuth2, OpenID Connect): `getAccessToken()` is sent as `Authorization: Bearer ...`.
- **API key**: `apiKeys[schemeName]` (a string or a sync/async function) is sent in the header, query parameter or cookie the scheme declares. A cookie key is a `Cookie` header, so Node only (browsers send their own cookies).
- **Anonymous** (`security: []`, or `x-authentication-required: false`): no credentials.
- An operation with alternatives (`- bearer: []` / `- apiKey: []`) sends every credential the client has.
- A specification that declares no security at all sends the access token with every request.

```ts
const api = new ApiClient('https://api.contoso.com', {
  getAccessToken: () => auth.getToken(),
  apiKeys: { ApiKeyAuth: () => settings.apiKey },
  defaultHeaders: { 'X-Correlation-Id': correlationId },
});
```

http basic schemes are not sent; put a basic `Authorization` header in `defaultHeaders`.

A relative base URL (`/api`) resolves against the page's origin. Without a page (SSR, Node) the request URL stays relative instead of throwing; use an absolute base URL on the server.

## ⚛️ React Query Hooks

The `--hooks ReactQuery` flag auto-generates [TanStack Query](https://tanstack.com/query) hooks alongside the clients, eliminating the need to write them by hand.

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --hooks ReactQuery
```

> 💡 **OpenAPI 3.2 `query:` operations get a `useQuery`, not a `useMutation`.** An HTTP `QUERY` is a
> read, so it is cached and refetched like a `GET`. Its request body becomes the first hook argument
> and part of the query key, and the hook guards on `enabled: body != null && (options?.enabled ?? true)` - like
> every hook guards on each of its path parameters being present (an id of `0` is an id), with the caller's
> `enabled` narrowing the guard rather than replacing it:
>
> ```typescript
> const { data } = useQueryResources({ ids: selectedIds });
> ```
>
> Two calls with the same criteria share a cache entry; a changed body refetches. See
> [[Working with OpenAPI]] → *HTTP QUERY and Custom Verbs*.

### Generated Hook Structure

Each API segment gets a hook file with:
- **Query key factory** for cache management — includes path **and** query params so cached entries fan out per filter combination
- **Query options factory** (`<segment>Queries`) — the `queryOptions` of every read, for loaders and prefetching (see [Query Options Factories](#query-options-factories))
- **`useQuery` hooks** for GET operations (or `useSuspenseQuery` under `--hooks-mode Suspense`)
- **`useMutation` hooks** for POST/PUT/PATCH/DELETE with automatic cache invalidation
- **`useXxxStream` hooks** for `x-return-async-enumerable` operations (see [Streaming hooks](#-streaming-hooks-usexxxstream))
- **`useXxxInfinite` hooks** for paginated reads (see [Infinite hooks](#%EF%B8%8F-infinite-hooks-for-paginated-reads))
- **Per-op `options?` pass-through** — every hook accepts `options?: Omit<UseQueryOptions<TData, ApiError>, 'queryKey' | 'queryFn'>` (or `UseMutationOptions<TData, ApiError, TVariables>` for mutations) so callers can override `staleTime`, `enabled`, `select`, `onSuccess`, etc. without wrapping the hook. For mutations, the generator wraps `onSuccess` with `queryClient.invalidateQueries({ queryKey: <segment>Keys.all })` and then forwards to the caller's `onSuccess` — the cache invalidation always runs alongside whatever the caller passes.

### Setup — Wrap Your App

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ApiProvider } from './api/hooks/ApiProvider';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <ApiProvider
        baseUrl="https://localhost:7100/api/v1"
        options={{ getAccessToken: () => token }}
      >
        <YourApp />
      </ApiProvider>
    </QueryClientProvider>
  );
}
```

### Using Generated Hooks

```tsx
import { useListAccounts, useCreateAccount } from './api/hooks/useAccounts';

function AccountsPage() {
  const { data: accounts, isLoading } = useListAccounts();
  const createAccount = useCreateAccount();

  if (isLoading) return <p>Loading...</p>;

  return (
    <div>
      {accounts?.map((a) => <div key={a.id}>{a.name}</div>)}
      <button onClick={() => createAccount.mutate({ id: 0, name: 'New' })}>
        Add Account
      </button>
    </div>
  );
}
```

### Query Key Factories

Each hook file exports a key factory for manual cache management:

```typescript
import { accountsKeys } from './api/hooks/useAccounts';

// Invalidate all accounts queries
queryClient.invalidateQueries({ queryKey: accountsKeys.all });

// Invalidate a specific account
queryClient.invalidateQueries({ queryKey: accountsKeys.detail('abc-123') });
```

### Query Options Factories

Each hook file also exports `<segment>Queries`, which holds the TanStack v5 `queryOptions` of every read
(`infiniteQueryOptions` for a [paginated read](#%EF%B8%8F-infinite-hooks-for-paginated-reads)). The hooks are built
on them. You can use them directly wherever there is no hook, such as a route loader, server rendering or a prefetch
on hover:

```typescript
import { accountsQueries } from './api/hooks/useAccounts';

// A route loader: fetch before the page renders, from the cache when it is fresh
await queryClient.ensureQueryData(accountsQueries.getAccount(api, accountId));

// Prefetch on hover
queryClient.prefetchQuery(accountsQueries.listAccounts(api, { limit: 10 }));

// Or in a component with your own options
const { data } = useQuery({ ...accountsQueries.getAccount(api, accountId), staleTime: 60_000 });
```

Each factory takes the `ApiService` first, then the same arguments as the hook. A factory sets the query key, the
query function and `retry: false` (the client already retries as the specification says). Its query function hands
React Query's `AbortSignal` to the client. So a query React Query cancels stops its HTTP request, too. That happens
when the last component using it unmounts, when a newer fetch replaces it, or when you call
`queryClient.cancelQueries`.

## 🔄 SWR Hooks

The `--hooks Swr` flag generates [SWR](https://swr.vercel.app/) hooks as an alternative to React Query.

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --hooks Swr
```

### Generated Hook Structure

Since 3.0 the SWR hooks are built on the same operation model as the React Query hooks, so both take the
same parameters and share the segment's query-key factory. Each API segment gets a hook file with:

- **`useSWR` hooks** for GET and OpenAPI 3.2 QUERY operations - every path, query, header and cookie
  parameter (and the body of a QUERY read), then an optional `config?: SWRConfiguration<TData, ApiError>`.
  The key is `null` (no request) while the first path parameter or the body is missing.
- **`useSWRMutation` hooks** for POST/PUT/PATCH/DELETE and custom `additionalOperations:` verbs. `trigger(arg)`
  takes the same variables a React Query mutation takes (the body, the path parameter, or `{ id, ...data }`);
  query and header parameters are hook arguments. On success every query of the segment is revalidated.
- **`useXxxInfinite` hooks** (`useSWRInfinite`) for paginated reads - see [Infinite hooks](#%EF%B8%8F-infinite-hooks-for-paginated-reads).
- **`useXxxStream` hooks** for `x-return-async-enumerable` operations — same `useState`/`useEffect`/`useRef`/`AbortController` shape as the React Query variant (the streaming hook is framework-agnostic React code)

```typescript
export function useGetPetById(petId: string, query?: { expand?: boolean }, config?: SWRConfiguration<Pet, ApiError>) {
  const api = useApiService();
  return useSWR<Pet, ApiError>(
    petId ? petsKeys.petById(petId, query) : null,
    async () => { /* api.pets.getPetById(petId, query) - unwraps `ok`, throws the ApiError */ },
    { shouldRetryOnError: false, ...config },
  );
}
```

> 💡 A `query:` operation gets a `useSWR` hook taking its request body, with the body in the cache
> key: `useQueryResources({ ids: selectedIds })`. The safe metadata verbs (HEAD, OPTIONS, TRACE) are
> deliberately not given hooks. See [[Working with OpenAPI]] → *HTTP QUERY and Custom Verbs*.

> ⚠️ Errors are the client's own `ApiError` (`ValidationError` for a 400), so `error.detail`, `error.body` and
> `error.errors` are available in `useSWR(...).error` and in a mutation's `onError`.

> ℹ️ SWR gives its fetcher no `AbortSignal`, so a SWR read runs to the end even after its component unmounts. SWR
> discards the answer, but the server still does the work. If a read is expensive, use the React Query hooks, or call
> the client yourself with an `AbortController`.

### Setup — Wrap Your App

```tsx
import { SWRConfig } from 'swr';
import { ApiProvider } from './api/hooks/ApiProvider';

function App() {
  return (
    <SWRConfig value={{ revalidateOnFocus: false }}>
      <ApiProvider baseUrl="https://localhost:7100/api/v1">
        <YourApp />
      </ApiProvider>
    </SWRConfig>
  );
}
```

### Using Generated Hooks

```tsx
import { useListAccounts, useCreateAccount } from './api/hooks/useAccounts';

function AccountsPage() {
  const { data: accounts, isLoading } = useListAccounts();
  const { trigger: createAccount } = useCreateAccount();

  if (isLoading) return <p>Loading...</p>;

  return (
    <div>
      {accounts?.map((a) => <div key={a.id}>{a.name}</div>)}
      <button onClick={() => createAccount({ id: 0, name: 'New' })}>
        Add Account
      </button>
    </div>
  );
}
```

> 💡 SWR uses `swr` as a peer dependency. Install it alongside React: `npm install swr`.

> 📦 The Showcase React apps (Fetch and Axios) have a **Tasks → SWR Hooks** page (`/tasks/swr`) that uses the
> SWR hooks (generated into `src/api-swr` with `npm run generate-api-swr`) against the live API: the list
> loads by itself, a created task appears through the mutation's revalidation, and looking up an unknown id
> shows the server's `ApiError` after a single request.

## 🧪 MSW Mock Handlers

The `--msw` flag generates [Mock Service Worker](https://mswjs.io/) handlers from your OpenAPI spec, enabling realistic API mocking in tests and development.

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --msw
```

> 💡 **Non-standard verbs use `http.all` with a method guard.** MSW's `http` namespace has no
> `http.query` or `http.link`, so an OpenAPI 3.2 `query:` operation or a custom
> `additionalOperations:` verb is matched like this instead:
>
> ```typescript
> http.all('/resources', ({ request }) => {
>   if (request.method !== 'QUERY') return;
>   return HttpResponse.json([{ id: '00000000-0000-0000-0000-000000000001', name: 'sample-name' }]);
> }),
> ```
>
> Standard verbs keep their dedicated `http.get` / `http.post` / … helper.

Mock bodies have the declared shape (arrays of primitives, `$ref` arrays and primitives included). A path parameter like `{pet-id}` becomes `:pet_id`. A literal route is registered before a parameterized route that would match it (`/pets/mine` before `/pets/:id`).

### Generated Structure

Each path segment produces a handler file with mock responses derived from OpenAPI schemas:

```
mocks/
├── accounts.ts             # GET /accounts → mock array, POST → mock 201, etc.
├── users.ts
├── handlers.ts             # Combined: export all segment handlers as one array
└── index.ts                # Barrel — re-exports './handlers' so api/index.ts resolves
```

> 💡 The `mocks/index.ts` barrel exists specifically so the root `api/index.ts` can `export * from './mocks'` under strict `tsc -b` without a `TS2307: Cannot find module` error.

### Usage in Tests

```typescript
import { setupServer } from 'msw/node';
import { handlers } from './api/mocks/handlers';

const server = setupServer(...handlers);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Usage in Development

```typescript
import { setupWorker } from 'msw/browser';
import { handlers } from './api/mocks/handlers';

const worker = setupWorker(...handlers);
worker.start();
```

> 💡 `--msw` can be combined with `--hooks` to get both hooks and mocks in a single generation pass.

The handlers match the path from any origin and under any base path - `http.get('*/items', ...)` - so a specification with `servers: - url: /api/v1` and a client with any base URL hit them.

## 🔁 Retry with Exponential Backoff

The generator automatically produces retry infrastructure when it detects `x-retry-*` extensions in the OpenAPI spec (see [[Working with Resilience]] for extension syntax).

### Generated Files

| File | Purpose |
|------|---------|
| `helpers/retryConfig.ts` | `RetryPolicy` and `RequestRetry` interfaces, the named `retryPolicies` and `defaultRetryPolicy` |
| `helpers/retryInterceptor.ts` | `retryWithBackoff()` and `resolveRetryPolicy()`, wired into every request |

### RetryPolicy Configuration

```typescript
interface RetryPolicy {
  readonly maxAttempts: number;
  readonly delayMs: number;
  readonly backoff: 'constant' | 'linear' | 'exponential';
  readonly useJitter: boolean;
  readonly timeoutMs?: number;
  readonly handle429: boolean;
}

// Per request - the generated methods pass it for operations with their own x-retry-* settings
interface RequestRetry {
  readonly policy?: RetryPolicy;   // the operation's policy; defaults to the ApiClient's
  readonly enabled?: boolean;      // false: one attempt; true: retry even a POST/PATCH
  readonly timeoutMs?: number;     // per-attempt timeout override
}
```

### Behavior

- Retries are automatic for `429 Too Many Requests` (respects `Retry-After` header) and `5xx` errors
- **Per operation:** a method whose operation (or path) sets `x-retry-policy` / `x-retry-enabled` passes
  `retry: { ... }` to `api.request`; the rest use the ApiClient's policy
- **POST and PATCH are not retried** unless the operation opts in - also for hand-written `api.request('POST', ...)`
- "No retry" still applies the policy's per-attempt timeout (one attempt)
- A 429 asking for a longer `Retry-After` than the policy timeout (30 s without one) is returned right away
- `new ApiClient(url, { retryPolicy: false })` switches retry off for every request
- Generated query hooks don't add their own retry on top: React Query `retry: false`, SWR `shouldRetryOnError: false`
  (override per hook through `options` / `config`)
- Supports `AbortSignal` for cancellation during retry delays
- Exponential backoff with optional jitter prevents thundering herd

See [[Working with Resilience]] for the full resolution rules.

> 💡 No `x-retry-*` extensions? No retry files are generated — the client stays minimal.

## 🚨 Error Handling Patterns

`error.message` is a short (≤ 200 characters) `text/plain` body or JSON string, else the ProblemDetails `detail`, `title` or a `message` property, else the status text, else `HTTP {status}`. An HTML page from a proxy, an XML body or a long text never becomes the message; it stays in `error.body`.

### Exhaustive Status Checking

Handle all possible outcomes of an API call:

```tsx
const result = await api.orders.createOrder({ items, shippingAddress });

switch (result.status) {
  case 'ok':
  case 'created':
    toast.success(`Order ${result.data.id} created!`);
    router.push(`/orders/${result.data.id}`);
    break;

  case 'badRequest':
    // Validation errors with per-field details
    setFormErrors(result.error.errors);
    break;

  case 'unauthorized':
    // Token expired — redirect to login
    router.push('/login');
    break;

  case 'forbidden':
    toast.error('You do not have permission to create orders.');
    break;

  case 'conflict':
    toast.error('This order already exists.');
    break;

  case 'tooManyRequests':
    toast.warning('Too many requests — please wait and try again.');
    break;

  case 'unprocessableEntity':
    toast.error(result.error.message); // the ProblemDetails `detail` - the server's message
    break;

  case 'clientError':
    toast.error(result.error.message); // any other 4xx
    break;

  case 'serverError':
    toast.error('Something went wrong. Please try again later.');
    console.error(result.error);
    break;
}
```

### With React Query Mutations

```tsx
const createOrder = useCreateOrder({
  onSuccess: (result) => {
    if (result.status === 'ok' || result.status === 'created') {
      queryClient.invalidateQueries({ queryKey: ordersKeys.all });
      toast.success('Order created!');
    } else if (result.status === 'badRequest') {
      setFormErrors(result.error.errors);
    } else {
      toast.error(result.error?.message ?? 'Failed to create order');
    }
  },
});
```

### Global Error Handling

Centralize error handling with a helper:

```typescript
// api/helpers/handleApiError.ts
import type { ApiResult } from '../types/ApiResult';
import type { ApiError } from '../errors/ApiError';

export function handleApiError<T>(
  result: ApiResult<T>,
  options?: {
    onUnauthorized?: () => void;
    onForbidden?: () => void;
  }
): ApiError | null {
  switch (result.status) {
    case 'ok':
    case 'created':
    case 'noContent':
      return null; // Success — no error

    case 'unauthorized':
      options?.onUnauthorized?.();
      return result.error;

    case 'forbidden':
      options?.onForbidden?.();
      return result.error;

    default:
      return 'error' in result ? result.error : null;
  }
}
```

## 📝 Form Integration

### With React Hook Form

```tsx
import { useForm } from 'react-hook-form';
import { useCreateUser } from './api/hooks/useUsers';
import { isBadRequest } from './api/types/ApiResult';
import type { CreateUserRequest } from './api/models/CreateUserRequest';

function CreateUserForm() {
  const { register, handleSubmit, setError, formState: { errors } } = useForm<CreateUserRequest>();
  const createUser = useCreateUser();

  const onSubmit = async (data: CreateUserRequest) => {
    const result = await createUser.mutateAsync(data);

    if (isBadRequest(result)) {
      // Map API validation errors to form fields
      for (const [field, messages] of Object.entries(result.error.errors)) {
        // API returns "Request.FirstName" — extract the field name
        const fieldName = field.split('.').pop()!.charAt(0).toLowerCase() + field.split('.').pop()!.slice(1);
        setError(fieldName as keyof CreateUserRequest, {
          type: 'server',
          message: messages[0],
        });
      }
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('firstName')} />
      {errors.firstName && <span>{errors.firstName.message}</span>}

      <input {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}

      <button type="submit" disabled={createUser.isPending}>
        {createUser.isPending ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

## 📁 File Uploads

The generated client handles `multipart/form-data` and raw file bodies (`application/octet-stream`, `application/pdf`,
`image/png`, …) automatically.

### Single file (raw body)

```typescript
const file = document.getElementById('fileInput') as HTMLInputElement;
const result = await api.files.uploadSingleFileAsFormData(file.files![0]);
```

A raw file is sent with the declared media type as its `Content-Type` (the `contentType` request option). When the
operation declares several media types or a wildcard, the file's own `type` is sent if the declaration covers it, else
the first declared concrete type - see [[Working with Files]].

### File with metadata (multipart/form-data)

```typescript
const result = await api.files.uploadSingleObjectWithFileAsFormData({
  itemName: 'photo.jpg',
  file: file.files![0],
  items: ['tag1', 'tag2'],
});
```

### Multiple files

```typescript
const result = await api.files.uploadMultiFilesAsFormData(
  Array.from(file.files!)
);
```

The Axios client names a `FormData` body `multipart/form-data` itself: axios then adds the boundary, and in a
browser it drops the header so the browser sets it. Left to axios, its fetch adapter in Node labels the body
`application/x-www-form-urlencoded`, which a server answers with 415.

### URL-encoded forms (application/x-www-form-urlencoded)

A body declared as `application/x-www-form-urlencoded` takes the model, like a JSON body, and is sent as a
`URLSearchParams` with the declared media type - every field as its text, a list as one field per item, a `Date`
(with `--convert-dates`) as its ISO text:

```typescript
const result = await api.auth.login({ user: 'anna', password: 's3cret', remember: true });
// user=anna&password=s3cret&remember=true
```

## ⬇️ File Downloads

Endpoints that return binary content use `responseType: 'blob'`:

```typescript
import { getDownloadFileName } from './api/helpers/download';

const result = await api.files.getFileById(fileId);

if (isOk(result)) {
  // result.data is a Blob of the response's media type
  const url = URL.createObjectURL(result.data);
  const link = document.createElement('a');
  link.href = url;
  link.download = getDownloadFileName(result.response) ?? 'file.pdf';   // Content-Disposition, filename* first
  link.click();
  URL.revokeObjectURL(url);
}
```

> ⚠️ In a browser, `getDownloadFileName` can only read the header when the API sends
> `Access-Control-Expose-Headers: Content-Disposition`.

The Axios client asks for an `arraybuffer` and hands on a `Blob` of the response media type, so the bytes are the same
on every adapter. A download's error is parsed like any other (`error.body`, `error.message`).

A `200` that declares a model **and** a file is typed `Model | Blob` - check `result.data instanceof Blob`. See
[[Working with Files]].

## 📝 Text Responses

Endpoints that declare a `text/plain`, `text/csv`, or `application/xml` response body with `type: string` are generated as methods that return the raw body as a `string`:

```typescript
async getTextReport(): Promise<ApiResult<string>> {
  return this.api.request<string>('GET', '/reports/text', {
    responseType: 'text',
  });
}
```

Usage:

```typescript
const result = await api.reports.getTextReport();

if (isOk(result)) {
  // result.data is typed as string — no JSON parsing performed
  console.log(result.data);
}
```

The client's `responseType` union is `'json' | 'blob' | 'text'`. Every generated operation passes its `responseType`, picked from the OpenAPI response media type, and the body is read that way whatever `Content-Type` the server sends (a JSON operation reads JSON; a body that is not JSON is `parseError`, an empty body `data: undefined`). A hand-written `request()` without a `responseType` is read by the response's `Content-Type`, and a body without one is its text - never a `Blob`:

| OpenAPI response media type             | Generated `responseType` | `result.data` type |
|-----------------------------------------|--------------------------|--------------------|
| `application/json` (default)            | `'json'`                 | the model          |
| `application/octet-stream`, `application/pdf`, `image/*`, … | `'blob'` | `Blob`             |
| `text/plain`, `text/csv`, `application/xml` (+ `type: string`) | `'text'` | `string`           |
| `application/xml` (+ a component model)  | `'json'` with the `xml` option | the model, read by `helpers/xml.ts` - see [Working with XML](Working-with-XML) |

> 💡 **Tip**: A text operation skips the JSON code path, so content types like `text/csv` round-trip without being mangled by a JSON parser.

**Text in another charset.** Every body the client reads as text - a `text/*` or XML success, a JSON body, an error body - is decoded by the charset its `Content-Type` names (`text/plain; charset=iso-8859-1`, `charset=utf-16le`), and as UTF-8 without one or for a name the runtime does not know. The transports do not do that on their own: fetch's `text()` and `json()`, Node's Axios adapter and Axios' fetch adapter read every body as UTF-8, so a proxy's or an older server's Latin-1 message arrived as `�`. Both clients therefore take the bytes and decode them (`decodeText` in `errors/ApiError.ts`); the Axios client asks every request for `responseType: 'arraybuffer'` to get them.

The Fetch client reads the empty body of a 204, 205 or 304 to its end, so the browser does not report a successful call as a cancelled request.

## 🌊 Streaming

### Client method: `AsyncGenerator`

Endpoints marked `x-return-async-enumerable: true`, or answering JSON Lines, a JSON Text Sequence or Server-Sent Events, are generated as `AsyncGenerator` methods. A request body in JSON Lines or a JSON Text Sequence is an `AsyncIterable<T> | Iterable<T>`, streamed or buffered by the `requestStreaming` option - see [[Working with JSON Lines]]:

```typescript
// Stream items one-by-one as the server yields them
for await (const account of api.accounts.listAsyncEnumerableAccounts()) {
  console.log(account); // Each item arrives as soon as the server sends it
}
```

You can cancel a stream by passing an `AbortSignal`:

```typescript
const controller = new AbortController();

for await (const item of api.accounts.listAsyncEnumerableAccounts(undefined, controller.signal)) {
  items.push(item);
  if (items.length >= 50) {
    controller.abort(); // Stop streaming early
    break;
  }
  // Breaking out of the loop (or a hook's unmount) cancels the HTTP body as well: the server sees the disconnect
}
```

A stream reader takes at most `streamLimits.maxRecordLength` characters (16 MB) of one record - a Server-Sent Event, a JSON Lines line, a JSON Text Sequence record, a JSON array element, a multipart part. A longer one, or a server that never ends one, rejects the iteration with a `RangeError` and cancels the body, so the buffer cannot grow without bound. The limit is exported next to `ApiClient` and can be set:

```typescript
import { streamLimits } from './client/ApiClient';

streamLimits.maxRecordLength = 64 * 1024 * 1024;
```

An operation that streams Server-Sent Events takes one more argument, `onEvent`: it is called for every event that is yielded as an item, before it is yielded, with the id of the last event read (`lastEventId` - the event's own or an earlier one's), the event's name and the retry time the server asked for. The id is what a caller sends as `Last-Event-ID` to continue a stream that dropped - the client does not reconnect by itself:

```typescript
let lastEventId: string | undefined;
for (let attempt = 1; attempt <= 3; attempt++) {
  let seen = lastEventId;
  try {
    const prices = api.streams.listPriceEvents(
      { count: 12, dropAfter: 5 },
      lastEventId === undefined ? undefined : { 'Last-Event-ID': lastEventId },
      signal,
      (event) => { seen = event.lastEventId; },
    );
    for await (const tick of prices) show(tick);
    break; // the server ended the stream
  } catch (e) {
    if (!seen || seen === lastEventId) throw e;
    lastEventId = seen; // the connection dropped: go on after the last event that was read
  }
}
```

The stream hooks (`useXxxStream`) give the items only; for a resume, call the client method as above.

### 🪝 Streaming hooks (`useXxxStream`)

With `--hooks ReactQuery` (or `Swr`), each streaming operation also gets a dedicated hook backed by `useState` + `useEffect` + `useRef` + `AbortController`:

```typescript
const { items, status, error, cancel, reset } = useListItemsStream(
  { filter: 'active' },
  { enabled: shouldFetch },
);
```

**Returned shape:**

| Field    | Type                                            | Notes                                           |
|----------|-------------------------------------------------|-------------------------------------------------|
| `items`  | `readonly T[]`                                  | Accumulates as the server yields                |
| `status` | `'idle' \| 'streaming' \| 'success' \| 'error'` | 4-state machine, progressive-render friendly    |
| `error`  | `Error \| null`                                 | Surfaced if the stream throws (excluding aborts) |
| `cancel` | `() => void`                                    | Aborts the in-flight stream                     |
| `reset`  | `() => void`                                    | Cancels + clears `items` and `error`            |

The hook re-streams whenever the query args change (keyed via `JSON.stringify({ query })`). Unmount aborts cleanly via the cleanup function; `AbortError` is swallowed so consumers don't see noise on cancel.

> 💡 SWR streaming hooks have an **identical** shape — the streaming hook body is framework-agnostic React code with no React Query / SWR coupling.

### ♾️ Infinite hooks for paginated reads

A **paginated read** is a GET (or `QUERY`) whose 200 response carries a continuation token and which takes that
token back as a parameter:

- the token is a response property named `continuationToken`, `continuation`, `nextPageToken`, `nextCursor` or
  `cursor` - on the response itself or in one of its `allOf` parts (typically a pagination wrapper such as
  `PaginatedResult`);
- the operation has an **optional** query - or else header - parameter with the same name, or one named
  `continuation`, `continuationToken`, `pageToken`, `nextPageToken` or `cursor` (`x-` prefixes, `-` and `_` are
  ignored, so `x-continuation` counts);
- both are strings (a token is opaque; an integer cursor or a required token parameter is not paginated this way),
  and the response has a named type (an inline, unnamed response object is `unknown` in TypeScript).

Next to its query hook, such an operation gets a **`useXxxInfinite`** hook - `useInfiniteQuery` with
`--hooks ReactQuery`, `useSWRInfinite` with `--hooks Swr` (since 3.0):

```yaml
/accounts/paginated:
  get:
    operationId: listPaginatedAccounts
    parameters:
      - { name: pageSize, in: query, schema: { type: integer } }
      - { name: continuation, in: query, schema: { type: string } }
    responses:
      '200':
        content:
          application/json:
            schema:
              allOf:
                - $ref: '#/components/schemas/PaginatedResult'   # has `continuation` and `results`
                - type: object
                  properties:
                    results: { type: array, items: { $ref: '#/components/schemas/Account' } }
```

```typescript
// React Query: the hook takes the query without the token; each page sends the previous page's token.
export function useListPaginatedAccountsInfinite(query?: { pageSize?: number }) {
  const api = useApiService();
  return useInfiniteQuery({
    queryKey: accountsKeys.listPaginatedInfinite(query),
    queryFn: async ({ pageParam }: { pageParam: string | undefined }) => {
      const result = await api.accounts.listPaginatedAccounts({ ...query, continuation: pageParam ?? undefined });
      // ... unwrap as every query hook
    },
    initialPageParam: undefined as string | undefined,
    getNextPageParam: (lastPage) => lastPage.continuation ?? undefined,
    retry: false,
  });
}
```

```typescript
const { data, hasNextPage, fetchNextPage, isFetchingNextPage } = useListPaginatedAccountsInfinite({ pageSize: 50 });
const accounts = data?.pages.flatMap((page) => page.results ?? []) ?? [];

// SWR: data is the array of pages; load the next one with setSize.
const { data: pages, size, setSize } = useListPaginatedAccountsInfinite({ pageSize: 50 });
const hasMore = !!pages?.[pages.length - 1]?.continuation;
```

The pages end at the first page without a token. Path, header and cookie parameters and the body of a `QUERY` read
are passed as in the query hook, and a missing path parameter (or body) makes no request. The query-key factory
gains a `<key>Infinite` entry without the token: `accountsKeys.listPaginatedInfinite({ pageSize: 50 })` →
`['accounts', 'listPaginatedInfinite', { pageSize: 50 }]`.

- An empty token (`""`) ends the pages too.
- An operation that pages through a **header** includes its headers in both query keys (headers normally stay out of
  keys), so two pages never share a cache entry.
- A mutation of the same segment revalidates the infinite lists too (SWR keeps them under `$inf$` keys, which its
  filter `mutate` skips - the generated `onSuccess` revalidates them by key; React Query's `invalidateQueries`
  covers them already).
- React Query emits the infinite hook in every `--hooks-mode`; it takes no `options` argument yet.

The page type follows the wrapper schema:

| Wrapper schema | Page type |
|---|---|
| Generic base - an array property with untyped items (`results: { type: array, items: {} }`), emitted as `PaginatedResult<T>` | `PaginatedResult<Account>` (an item that is itself an array alias, `items: $ref Accounts`, is unwrapped to `Account`, as in the C# client) |
| Plain base + an inline `items` array in the `allOf` | `(PaginationResult & { items?: Item[] })` |

> 📦 The Showcase React apps prove both hooks against the live API on **Accounts → Infinite Scroll**
> (`/accounts/infinite`): 120 accounts, 50 per page, each page sending the previous page's `continuation`.

> ⚠️ A **stream** (`x-return-async-enumerable` or `itemSchema`) is one response - the generated server writes every
> item (or page) as one streamed array - so it gets the `useXxxStream` hook and no infinite hook. Before 3.0 a
> paginated *stream* got a `<methodName>Page` companion and an infinite hook that sent an `x-continuation` header;
> the generated server never answered that with a single page, so they could not page.

## 🔢 Enum Styles

The `--enum-style` flag controls how OpenAPI string enums are generated.

### Union types (default: `--enum-style Union`)

```typescript
/** User's role in the system */
export type UserRole = 'Admin' | 'Manager' | 'Employee' | 'Guest' | (string & {});
```

Union types are the default because they produce the simplest output and work well with JSON serialization — values are plain strings with no mapping layer.

### Open unions (extensible enums, the default)

The trailing `| (string & {})` makes the union *open*: the listed values still autocomplete, and a value the server
adds after the client was generated still type-checks - it is a `string` at run time either way. With `--zod`, the
enum schema accepts it too (`z.union([z.enum([…]), z.string()])`), so a new value no longer turns the whole
response into a `parseError`. Handle the unknown value in a `switch` `default`, and give lookup tables a fallback:

```typescript
const roleLabel: Record<UserRole, string> = { Admin: 'Administrator', Manager: 'Manager', Employee: 'Employee', Guest: 'Guest' };
const label = roleLabel[user.role] ?? user.role;   // a role this app does not know yet is shown as it is
```

`--no-extensible-enums` generates the closed union (and `z.enum`) instead. TypeScript `enum` declarations
(`--enum-style Enum`) cannot be opened. Why this is the default, and the same feature in the C# clients:
[[Working with Extensible Enums]].

### TypeScript enums (`--enum-style Enum`)

```typescript
/** User's role in the system */
export enum UserRole {
  Admin = 'Admin',
  Manager = 'Manager',
  Employee = 'Employee',
  Guest = 'Guest',
}
```

Use this style if you prefer `UserRole.Admin` syntax or need reverse lookups.

### Runtime values for Union enums (`--enum-runtime-values`)

A Union type is erased at compile time, so there is no runtime list to iterate — populating a `<select>` from the enum means hand-maintaining a parallel array (which drifts). Add `--enum-runtime-values` to emit a tree-shakeable `{EnumName}Values` const array beside the type:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --enum-runtime-values
```

```typescript
/** User's role in the system */
export type UserRole = 'Admin' | 'Manager' | 'Employee' | 'Guest' | (string & {});

export const UserRoleValues = ['Admin', 'Manager', 'Employee', 'Guest'] as const;
```

The type declaration is unchanged (so IDE hover and existing imports are unaffected); the const is purely additive and re-exported from `enums/index.ts`. Use it to drive UI lists:

```tsx
<select>
  {UserRoleValues.map((role) => (
    <option key={role} value={role}>{role}</option>
  ))}
</select>
```

The flag only affects `--enum-style Union`. With `--enum-style Enum` it has no effect — TypeScript enums already expose `Object.values(UserRole)`. If you use `--zod`, the listed values are also in the Zod schema: `UserRoleSchema.options` with `--no-extensible-enums`, `UserRoleSchema.options[0].options` for the default open schema - `--enum-runtime-values` is the simpler way to get them.

## 📛 Naming Strategies

The `--naming-strategy` flag controls property and parameter casing in generated code.

| Strategy     | Input property | Output         |
|-------------|----------------|----------------|
| `CamelCase` (default) | `first_name`  | `firstName`    |
| `Original`  | `first_name`   | `first_name`   |
| `PascalCase`| `first_name`   | `FirstName`    |

Naming strategy applies to model properties, function parameters, query types, FormData access, and path interpolation. Method names (always camelCase), hook names (React convention), and query key segment names are not affected.

### The wire keeps the API's names

The strategy renames what your code sees - never what goes over the wire. Parameters are sent under their spec
names (`pageSize` → `?page_size=`), and when a model property is renamed (`user_name` → `userName`), the generated
client renames the JSON too (since 3.0), in both directions, the way `[JsonPropertyName]` does in C#:

```yaml
Person:
  properties:
    user_name:   { type: string }
    UserId:      { type: string }
    home_address: { $ref: '#/components/schemas/Address' }
```

```typescript
export interface Person { userName?: string; userId?: string; homeAddress?: Address; }

const result = await api.people.getPerson('42');     // wire: {"user_name":"anna","UserId":"7",...}
result.data.userName;                                  // "anna"

await api.people.updatePerson('42', { userName: 'anna' });
// sent as {"user_name":"anna"}
```

- **Responses, request bodies, declared error bodies** (`error.body`), **stream items** and **SignalR event payloads**
  are renamed. Nested models, arrays, `oneOf` / `anyOf` members and inherited (`allOf`) properties follow.
- **Dictionary keys** (`additionalProperties`) are data, not properties: they stay as they are - only their values
  are renamed. Validation-error keys (`ValidationError.errors`) are the field names the client sent, and stay too.
- `error.message` and the ProblemDetails fields (`detail`, `title`, …) are read from the body as it came over the
  wire; `error.body` is the declared error model under the models' names.
- Runtime Zod validation (`--zod-runtime-validate`) checks the renamed value - the schemas use the models' names.
- MSW mock handlers answer with the API's names, like the real server, so the renaming is exercised in tests too.
- The renaming lives in `helpers/wireNames.ts` (`fromWire` / `toWire`, exported for code of your own - e.g. a webhook
  receiver). It is generated only when a property is renamed: for a camelCase API with the default strategy nothing
  changes.

`--naming-strategy Original` keeps the API's names in the models - then nothing is renamed at all.

> ℹ️ Before 3.0 only the types were renamed: a snake_case or PascalCase API gave `undefined` for every renamed
> property, and request bodies were sent with the models' names.

## 📅 Date/Time Handling

By default, `date` and `date-time` properties are mapped to `string`. With `--convert-dates`, they are mapped to the native `Date` type:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --convert-dates
```

Exactly the values the specification declares `format: date` or `format: date-time` are converted - model properties, array items, dictionary values, a bare date as a body or response - through the shapes in `helpers/wireNames.ts`:
- From the wire: a `yyyy-MM-dd` becomes the local calendar day (`new Date(y, m, d)`), a date-time the instant it names (a value that is no valid date stays the string).
- To the wire: a `Date` is written as `yyyy-MM-dd` for `format: date` (its local calendar day, so Oct 6 is `2026-10-06` in every time zone) and as ISO 8601 for `format: date-time`.
- A plain `string` property stays a string even when its value looks like a date, so the runtime always matches the generated types.

This works for both Fetch and Axios clients, for responses, request bodies, declared error bodies and streaming items. A `format: date` path, query or header parameter, form field or XML value is written from the local year, month and day too (`dateOnly()`, exported by `ApiClient.ts`), and an XML date is read as the local day; a `format: date-time` parameter is sent as ISO 8601 text.

## 🛡️ Zod Schema Generation

The `--zod` flag generates [Zod](https://zod.dev) validation schemas alongside TypeScript types, enabling runtime validation:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --zod
```

### Generated Schemas

Each model gets a `.zod.ts` file:

```typescript
// models/User.zod.ts
import { z } from 'zod';

export const UserSchema = z.object({
  id: z.string().uuid(),
  firstName: z.string().min(1).max(100),
  lastName: z.string().min(1).max(100),
  email: z.string().email(),
  role: z.enum(['Admin', 'Manager', 'Employee', 'Guest']),
  isActive: z.boolean(),
});
```

### Supported Constraints

| OpenAPI Constraint      | Zod Equivalent           |
|------------------------|--------------------------|
| `minLength` / `maxLength` | `.min()` / `.max()`    |
| `pattern`              | `.regex()` - a pattern written for .NET is translated: `(?i)`, `(?m)`, `(?s)` become the literal's flags, `\A` is `^`, `\Z` / `\z` are `$` |
| `minimum` / `maximum`  | `.min()` / `.max()`      |
| `format: email`        | `.email()`               |
| `format: url`          | `.url()`                 |
| `format: uuid`         | `.uuid()`                |
| `format: date`         | `.date()`                |
| `format: date-time`    | `.datetime({ offset: true, local: true })` - with an offset, `Z`, or neither (a `DateTime` of kind Unspecified is written without one) |
| `nullable` / `type: [..., 'null']` / `oneOf: [$ref, {type: 'null'}]` | `.nullable()` on a required property; an optional property is `.nullish()` - null or absent - because a .NET server writes `null` for a property without a value |
| `default`              | `.default()`             |
| `allOf` / `$ref`       | `.extend()`              |
| `oneOf` / `anyOf`      | `z.discriminatedUnion()` with a `discriminator`; without one `z.union()` of the members, each object member `.passthrough()` so the first variant that parses does not strip the keys of another |
| integer `enum`         | `z.union([z.literal(1), z.literal(2), z.number()])` - open like a string enum with [extensible enums](Working-with-Extensible-Enums), closed with `--no-extensible-enums` |
| `additionalProperties` | `z.record()`, `.catchall()` or `.passthrough()` (see the type mapping) |

### Usage

```typescript
import { UserSchema } from './api/models/User.zod';

// Validate API responses at runtime
const result = await api.users.getUserById('abc-123');
if (isOk(result)) {
  const user = UserSchema.parse(result.data); // Throws on invalid data
}

// Validate form input before submission
const parsed = UserSchema.safeParse(formData);
if (!parsed.success) {
  console.log(parsed.error.issues);
}
```

## 📦 NPM Package Scaffolding

The `--scaffold` flag generates `package.json`, `tsconfig.json`, and an auto-generated `README.md`, making the output a ready-to-use npm package. They are written once: a scaffold file that exists is yours (the version, scripts and text you put in it stay); delete it to have it written again:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./my-api-client \
  --scaffold --package-name @myorg/api-client
```

Dependencies are added conditionally:
- `axios` (if `--client-type Axios`)
- `zod` (if `--zod` or `--zod-runtime-validate`)
- `@tanstack/react-query` + `react` as peer deps (if `--hooks ReactQuery`)
- `swr` + `react` as peer deps (if `--hooks Swr`)
- `@microsoft/signalr` (if the spec declares `x-signalr-hubs`; `react` only through a React hooks style)
- `msw` as dev dependency (if `--msw`)
- `@types/react` as dev dependency (if hooks enabled)

### Auto-generated `README.md`

A consumer-facing `README.md` ships alongside the package with:
- Quick-start (including the `ApiProvider` wrap when hooks are on)
- Auth configuration snippet (`new ApiClient(baseUrl, { getAccessToken, defaultHeaders })`)
- List of generated clients + sample call sites
- The exact regen command (echoed back from the CLI invocation)

### Dual ESM / CJS output

The scaffolded `package.json` ships with both module systems:

- `main` → CJS bundle (`dist/cjs/index.js`)
- `module` → ESM bundle (`dist/index.js`)
- `types` → shared `.d.ts` (`dist/index.d.ts`)
- `exports` map with `import` / `require` / `types` / `default` conditions

The scaffold writes a sibling `tsconfig.cjs.json` (extends the base) plus a post-build step that drops `dist/cjs/package.json` with `"type": "commonjs"` so Node resolves CJS correctly under the root's `"type": "module"`.

```jsonc
// package.json — abridged
{
  "type": "module",
  "main": "./dist/cjs/index.js",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "require": "./dist/cjs/index.js",
      "default": "./dist/index.js"
    }
  }
}
```

### Stricter scaffolded `tsconfig`

The generated `tsconfig.json` ships with explicit `"lib": ["ES2020", "DOM"]`, every strictness flag enabled, and a JSONC comment documenting why `skipLibCheck` is set the way it is. Known strict-mode failure modes — `TS2307` (missing `mocks/index.ts` barrel) and `TS7022` / `TS2448` (self-referencing Zod schemas) — have dedicated unit and scenario coverage.

## 🔒 Readonly vs. Mutable Models

By default, all model properties are generated as `readonly`:

```typescript
export interface User {
  readonly id: string;
  readonly firstName: string;
  readonly lastName: string;
}
```

Use `--no-readonly` to omit the modifier, useful when you need to mutate model instances (e.g., form state):

```typescript
export interface User {
  id: string;
  firstName: string;
  lastName: string;
}
```

## 🔁 `readOnly` / `writeOnly` Schema Split

OpenAPI lets schemas mark individual properties as `readOnly: true` (server-set, omitted from requests) or `writeOnly: true` (request-only, never returned). The generator honors this by emitting **two** TypeScript interfaces per affected schema:

- `<Name>` — response shape, drops `writeOnly` props
- `<Name>Writable` — request shape, drops `readOnly` props (used in body parameters)

```yaml
# User schema with markers
User:
  type: object
  properties:
    id: { type: string, format: uuid, readOnly: true }
    email: { type: string }
    password: { type: string, writeOnly: true }
```

Generated:

```typescript
export interface User {
  readonly email: string;
  // No `id` for write side; no `password` for read side
}

export interface UserWritable {
  readonly email: string;
  readonly password: string;
}
```

Client method signatures route request bodies to `<Name>Writable` automatically; per-op result types keep the canonical `<Name>` for response data. React Query mutation hooks mirror the client behavior for body types.

> 💡 The `Writable` suffix is intentional — it avoids colliding with explicit `*Request` schemas that real specs commonly declare side-by-side with the model.

## 🪪 Branded ID Types (`--branded-ids`)

The `--branded-ids` flag emits nominal types for `string + format: uuid` properties whose name ends in `Id`:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --branded-ids
```

Generated `types/BrandedIds.ts`:

```typescript
export type PetId = string & { readonly __brand: 'PetId' };
export type UserId = string & { readonly __brand: 'UserId' };
```

Brands flow through:
- **Model interfaces** — `interface Pet { readonly id: PetId; ... }`
- **Client path params** — `getPet(petId: PetId)`
- **Hook signatures** — `useGetPet(petId: PetId)` (React Query) and `useGetPetSwr(petId)` (SWR streaming)
- **Query key factories** — keys carry the branded type

Result: `getPet(userId)` becomes a **compile-time** error, not a runtime mystery.

```typescript
const petId = 'abc-123' as PetId;          // explicit cast at boundaries
const userId = 'def-456' as UserId;

api.pets.getPet(petId);   // ✅ ok
api.pets.getPet(userId);  // ❌ TS2345: Argument of type 'UserId' is not assignable to 'PetId'
```

> 💡 Use `crypto.randomUUID() as PetId` (or a constructor helper) at the boundary where strings enter your application. Inside the app, the brand catches mistakes for free.

## 🔍 Runtime Zod Validation (`--zod-runtime-validate`)

The `--zod-runtime-validate` flag wires emitted Zod schemas into the response parse path. When the server payload diverges from the spec, the client surfaces a `schemaMismatch` arm instead of silently passing bad data downstream:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --zod-runtime-validate
```

(Implies `--zod` — schemas are required for runtime validation.)

```typescript
const result = await api.pets.getPet(petId);

switch (result.status) {
  case 'ok':
    // result.data: Pet (already validated against PetSchema)
    break;
  case 'schemaMismatch':
    // result.issues: ZodIssue[]
    // result.data: unknown (the raw payload)
    console.error('Spec drift detected:', result.issues);
    break;
  case 'notFound':
    // ...
}
```

### Strict mode toggle

`ApiClient` exposes `setStrictMode(true)` so dev and staging builds throw on mismatch (immediate developer feedback), while prod logs to console and continues:

```typescript
if (import.meta.env.DEV) {
  apiClient.setStrictMode(true);
}
```

> 💡 This is unique to this generator — neither orval nor hey-api/openapi-ts nor kubb wires Zod into the response path automatically. Spec-drift detection comes for free as soon as the flag is on.

## 🎭 `useSuspenseQuery` Mode (`--hooks-mode`)

By default, `--hooks ReactQuery` emits `useQuery` calls. The `--hooks-mode` flag controls which React Query primitive is used:

```bash
# Default — Standard useQuery
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --hooks ReactQuery

# useSuspenseQuery only — Suspense-boundary friendly
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --hooks ReactQuery --hooks-mode Suspense

# Both — canonical hook + `*Suspense` sibling for every query op
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --hooks ReactQuery --hooks-mode Both
```

| Mode       | useQuery import     | Options type             | `enabled` guard | Hook names                       |
|------------|---------------------|--------------------------|-----------------|----------------------------------|
| `Standard` | `useQuery`          | `UseQueryOptions`        | Yes             | `useGetPet`                      |
| `Suspense` | `useSuspenseQuery`  | `UseSuspenseQueryOptions`| No (incompatible) | `useGetPet`                    |
| `Both`     | both                | both                     | only on standard | `useGetPet` + `useGetPetSuspense` |

Mutations (`useMutation`) are unchanged regardless of mode — suspense doesn't apply to writes. Streaming hooks (`useXxxStream`) keep their custom state machine.

## 🌐 Multiple Servers

When the OpenAPI spec declares two or more `servers:` entries, the generator emits `servers/Servers.ts` with a typed const and a `ServerName` keyof union:

```yaml
servers:
  - url: https://api.example.com/v1
    description: production
  - url: https://staging.api.example.com/v1
    description: staging
```

Generated:

```typescript
// servers/Servers.ts
export const Servers = {
  production: 'https://api.example.com/v1',
  staging: 'https://staging.api.example.com/v1',
} as const;

export type ServerName = keyof typeof Servers;
```

Consumer usage:

```typescript
const api = new ApiService(Servers.production, { /* options */ });
// new ApiService(Servers.staging, ...)
//                ^^^^^^^^^^^^^^^^ typo here → TS error
```

Server-URL `{variable}` placeholders resolve to their declared `default`. Keys come from `description` via camelCase (with collision suffixing) or fall back to `server1`, `server2`, … when missing. **Single-server specs skip this emission entirely** — the existing single-`baseUrl` ctor argument pattern stays intact.

## 📨 Webhook Callbacks (Operation `callbacks:`)

OpenAPI's operation-level `callbacks:` blocks describe API → consumer push notifications. When present, the generator emits typed payload aliases under `webhooks/Webhooks.ts`:

```yaml
paths:
  /subscriptions:
    post:
      operationId: createSubscription
      callbacks:
        onEvent:
          '{$request.body#/callbackUrl}':
            post:
              requestBody:
                content:
                  application/json:
                    schema:
                      $ref: '#/components/schemas/EventPayload'
              responses: { '200': { description: ok } }
```

Generated:

```typescript
// webhooks/Webhooks.ts
import type { EventPayload } from '../models';

export type CreateSubscriptionOnEventPayload = EventPayload;
```

Consumers writing a webhook handler get a typed `req.body as CreateSubscriptionOnEventPayload` shape without redeclaring it. Inline (non-`$ref`) callback bodies are skipped — they have no canonical name to alias.

> 💡 This is distinct from the OpenAPI 3.1 `webhooks:` root element. See [[Working with Webhooks]] for that (server-side) flavor.

## 🔌 SignalR Hubs (`x-signalr-hubs`)

When the specification declares SignalR hubs with the document extension `x-signalr-hubs` (the format is in
[[Working with SignalR Hubs]]), the generator emits under `hubs/`, per hub, a framework-neutral `<hubKey>Hub.ts` and -
with `--hooks ReactQuery` or `--hooks Swr` - its React hook `use<HubKey>Hub.ts`, plus a `hubs/index.ts` barrel that's
wired into the root `api/index.ts`. The package scaffold adds `@microsoft/signalr`.

```yaml
x-signalr-hubs:
  notifications:
    url: /hubs/notifications
    events:
      - name: SystemNotification
        payload: '#/components/schemas/SystemNotification'
      - name: user-activity
        payload: '#/components/schemas/UserActivityEvent'
    methods:
      - name: Subscribe
        payload: string[]
        returns: string
```

Each event has an optional callback, `on` + the event name in PascalCase: `user-activity` is `onUserActivity`, and the
connection still listens for `user-activity`. Each method has a function, its name in camelCase.

Without React (any `--hooks`):

```typescript
import { createNotificationsHubConnection, notificationsHubMethods } from './api/hubs';

const callbacks = { onSystemNotification: (event: SystemNotification) => toast.info(event.message) };
const connection = createNotificationsHubConnection('https://api.contoso.com', () => callbacks);
await connection.start();

const subscriptionId = await notificationsHubMethods(connection).subscribe(['System']);
```

The callbacks are read when an event arrives, so they can be swapped while the connection is open. A payload whose
model renames properties or carries dates is converted both ways, as in the HTTP client.

Generated hook (`--hooks ReactQuery` or `Swr`):

```typescript
const { connectionState, isConnected, connect, disconnect, methods } = useNotificationsHub({
  onSystemNotification: (event) => toast.info(event.message),   // typed as SystemNotification
  onUserActivity: (event) => console.log(event.action),          // typed as UserActivityEvent
});

await connect();
await methods.subscribe(['System', 'User']);
```

- Uses `@microsoft/signalr`'s `HubConnectionBuilder` with `withAutomaticReconnect()`
- Connects to the hub's path on the server the `ApiProvider`'s `baseUrl` is on (`https://host/api/v1` connects to
  `https://host/hubs/notifications`; a relative base URL to the page's server)
- A connection that closes is let go of, so `connect()` starts a new one; only the current connection updates the state
- StrictMode-safe: a stop waits for the start to settle (stopping during the negotiation fails the start)
- `methods` (when the hub has any) invoke on the connection of the moment and reject while there is none
- Events without a `payload` type as `unknown`

> 💡 The Showcase React apps' `useNotificationHub` wraps the generated `useNotificationsHub`, adding which subscription
> is open. The same hub is generated for the server and the C# client - see [[Working with SignalR Hubs]].

## 🎭 Discriminated `oneOf` / `anyOf` Unions

When a schema uses `oneOf` or `anyOf`, the generator emits a parent union type. With a `discriminator`, each
variant's discriminator property is the literal the union names it by, so TypeScript narrows on it and Zod
dispatches on it:

```yaml
Payment:
  oneOf:
    - $ref: '#/components/schemas/CreditCard'
    - $ref: '#/components/schemas/BankTransfer'
    - $ref: '#/components/schemas/PayPal'
  discriminator:
    propertyName: type
```

Generated:

```typescript
export interface CreditCard { type: 'credit_card'; /* ... */ }
export interface BankTransfer { type: 'bank_transfer'; /* ... */ }
export interface PayPal { type: 'paypal'; /* ... */ }

export type Payment = CreditCard | BankTransfer | PayPal;
```

The literal is the `mapping` key that names the variant, or the variant's schema name when the mapping leaves it
out (OpenAPI's implicit mapping) - the same values the generated C# converter dispatches on. A variant in two
unions under different keys gets the union of its literals. Only a plain `type: string` property is narrowed: a
discriminator declared as an enum reference keeps the enum type. Without a `discriminator` block nothing in the
specification fixes the value, so the variants keep `kind: string` and the union is a plain `A | B`.

With `--zod`, the union's schema is `z.discriminatedUnion('type', [CreditCardSchema, ...])` and each variant has
`type: z.literal('credit_card')`: a mismatch is reported against the variant the value names instead of against
every variant. (The union falls back to `z.union` when a variant is in a reference cycle, inherits the
discriminator from an `allOf` base, or does not require it.)

Consumers can write:

```typescript
function describe(payment: Payment): string {
  switch (payment.type) {
    case 'credit_card': return `Card ending in ${payment.last4}`;
    case 'bank_transfer': return `Bank ${payment.routingNumber}`;
    case 'paypal': return `PayPal ${payment.accountEmail}`;
  }
}
```

## 📡 Webhooks & Real-Time

If your OpenAPI spec defines [webhooks](https://swagger.io/docs/specification/v3_1/webhooks/), the generator produces typed models for each webhook payload. These models can then be consumed with any real-time transport — SignalR, WebSockets, or Server-Sent Events.

### Generated webhook models

The Showcase spec defines three webhooks, which produce these interfaces:

```typescript
// models/SystemNotification.ts
export interface SystemNotification {
  readonly id: string;
  readonly type: NotificationType;
  readonly severity?: NotificationSeverity;
  readonly timestamp: string;
  readonly message: string;
  readonly data?: string | null;
  readonly metrics?: SystemMetrics;
}
```

### Using with SignalR

The generated models give you type safety when handling SignalR hub events:

```typescript
import { HubConnectionBuilder } from '@microsoft/signalr';
import type { SystemNotification } from './api/models/SystemNotification';
import type { UserActivityEvent } from './api/models/UserActivityEvent';

const connection = new HubConnectionBuilder()
  .withUrl('/hubs/notifications')
  .withAutomaticReconnect()
  .build();

connection.on('SystemNotification', (notification: SystemNotification) => {
  console.log(notification.message, notification.severity);
});

await connection.start();
```

> 💡 See the [[Showcase Demo]] React app for a complete SignalR integration example with connect/disconnect lifecycle management and topic-based subscriptions.
>
> ✨ **New:** if your spec declares the `x-signalr-hubs` vendor extension, the generator now emits typed `useNotificationsHub` / `useXxxHub` hooks automatically — see [SignalR Hubs (`x-signalr-hubs`)](#-signalr-hubs-x-signalr-hubs) above.

## 🔄 npm Script for Re-generation

Add a script to `package.json` so the team can regenerate the client after OpenAPI spec changes:

```json
{
  "scripts": {
    "generate-api": "dotnet run --project path/to/Atc.Rest.Api.Generator.Cli.csproj -- generate client-typescript -s ../api.yaml -o src/api --hooks ReactQuery"
  }
}
```

Then simply run:

```bash
npm run generate-api
```

> 💡 The generated files are prefixed with `// <auto-generated />` — you should commit them to source control and regenerate when the spec changes. Do not edit them by hand.
>
> 🔁 Regenerating rewrites only the files whose content changed (a bundler or `--watch` sees just those), and removes the generated files of schemas, operations or options the specification no longer has - only files that start with `// <auto-generated />`, in the folders the run writes to, so a hand-written file next to them stays. A hand-written file *in the way* of a generated one (say your own `client/ApiClient.ts`) stays too: the run keeps it and lists it under `file(s) kept as they are`. `--watch` runs one regeneration at a time: a save during a run regenerates once more after it; it sees saves done by rename (VS Code, Vim, JetBrains) and keeps watching after a run that failed.
