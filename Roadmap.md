# 🗺️ Roadmap

This document provides a comprehensive view of feature status, planned features, and strategic direction for the Atc.Rest.Api.SourceGenerator project.

---

## 🎯 Project Vision

To provide a **production-ready, enterprise-grade** Roslyn source generator that automatically generates high-quality REST API server and client code from OpenAPI specifications, with minimal runtime overhead - Native AOT-ready clients today, and Native AOT servers in 4.0.

**🌟 Core Principles:**

1. ⚡ **Minimal configuration** - a marker file and sensible defaults
2. 🔒 **Contract-enforced results** - Handlers can only return responses defined in OpenAPI
3. 🛡️ **Type safety** - Compile-time validation of API contracts
4. 🚀 **Minimal API** - Modern ASP.NET Core patterns (not MVC Controllers)
5. 📦 **Native AOT** - the C# clients today; the server is planned for 4.0 (`ATC_API_AOT001` until then)

---

## 📊 Feature Status Overview

### 🖥️ Server Features

| Feature                                    | Status  |
|--------------------------------------------|---------|
| Record type generation                     | ✅ Done |
| Nullable reference types                   | ✅ Done |
| Property validation attributes             | ✅ Done |
| Array/collection handling                  | ✅ Done |
| Nested object support                      | ✅ Done |
| allOf composition (generic types)          | ✅ Done |
| Type conflict resolution                   | ✅ Done |
| Enum generation                            | ✅ Done |
| oneOf/anyOf polymorphism                   | ✅ Done |
| AdditionalProperties (Dictionary)          | ✅ Done |
| Query/Path parameter DTOs                  | ✅ Done |
| Handler interfaces per operation           | ✅ Done |
| MapGet/MapPost/MapPut/MapDelete            | ✅ Done |
| [AsParameters] binding                     | ✅ Done |
| Endpoint grouping (MapGroup)               | ✅ Done |
| IEndpointDefinition pattern                | ✅ Done |
| ValidationFilter<T> integration            | ✅ Done |
| GlobalErrorHandlingMiddleware              | ✅ Done |
| RFC 9457 ProblemDetails error contract (3.0) | ✅ Done |
| Host wiring `AddProblemDetails` + `UseStatusCodePages` (3.0) | ✅ Done |
| API versioning support                     | ✅ Done |
| File upload (IFormFile)                    | ✅ Done |
| multipart/form-data                        | ✅ Done |
| Raw file uploads of any media type, `ContentType` for several (3.0) | ✅ Done |
| File downloads with media type + file name, `Stream` metadata (3.0) | ✅ Done |
| A response that is a model or a file (3.0) | ✅ Done |
| XML bodies: `xml` keyword mapping, `Accept` negotiation, XML request binding (3.0) | ✅ Done |
| `application/problem+xml` when `Accept` asks for it (3.0) | ✅ Done |
| XML validation keys as XML names (3.0)     | ✅ Done |
| XML list request bodies (`RequestBodyList<T>`) (3.0) | ✅ Done |
| Handler scaffolding with assembly scanning | ✅ Done |

### 🔐 Security & Authorization

| Feature                                    | Status  |
|--------------------------------------------|---------|
| x-authentication-* extensions (ATC)        | ✅ Done |
| x-authorize-roles extension                | ✅ Done |
| .RequireAuthorization() generation         | ✅ Done |
| [AllowAnonymous] override                  | ✅ Done |
| SecurityPolicies constants                 | ✅ Done |
| OAuth2 scopes policy generation            | ✅ Done |
| Bearer/JWT scheme                          | ✅ Done |
| API Key scheme                             | ✅ Done |
| OpenID Connect scheme                      | ✅ Done |

### 🚦 Rate Limiting

| Feature                                    | Status  |
|--------------------------------------------|---------|
| x-ratelimit-* extensions                   | ✅ Done |
| Document/Path/Operation-level policies     | ✅ Done |
| .RequireRateLimiting() generation          | ✅ Done |
| RateLimitPolicies constants                | ✅ Done |
| Fixed/Sliding/TokenBucket limiters         | ✅ Done |
| AddApiRateLimiting() DI extension          | ✅ Done |

### 🗄️ Caching

| Feature                                        | Status  |
|------------------------------------------------|---------|
| 📤 **Output Caching** (`x-cache-type: output`) | ✅ Done |
| OutputCachePolicies constants                  | ✅ Done |
| AddApiOutputCaching() DI extension             | ✅ Done |
| .CacheOutput() endpoint integration            | ✅ Done |
| 🔀 **HybridCache** (`x-cache-type: hybrid`)    | ✅ Done |
| CachePolicies constants                        | ✅ Done |
| AddApiCaching() DI extension                   | ✅ Done |
| In-Memory/Distributed/Hybrid modes             | ✅ Done |
| Tag-based invalidation                         | ✅ Done |

### 📱 Client Features

| Feature                                    | Status  |
|--------------------------------------------|---------|
| TypedClient HTTP client                    | ✅ Done |
| GET/POST/PUT/DELETE methods                | ✅ Done |
| IAsyncEnumerable streaming                 | ✅ Done |
| File upload (IFileContent)                 | ✅ Done |
| PaginatedResult<T> support                 | ✅ Done |
| EndpointPerOperation mode                  | ✅ Done |
| Constants class with HttpClientName        | ✅ Done |
| File downloads as `DownloadedFile`, typed errors (3.0) | ✅ Done |
| Model or file: `ContentOrFile<T>` / `IsOkFile` (3.0) | ✅ Done |
| Streamed downloads (`x-return-stream`) (3.0) | ✅ Done |
| Text response body (text/plain, text/csv, `type: string` XML) | ✅ Done |
| XML models, `preferXml`, problem+xml and XML error models (3.0) | ✅ Done |
| OAuth token management                     | ✅ Done |
| JsonSerializerOptions with enum converter  | ✅ Done |

### 🟦 TypeScript Client Generation

**Core:**

| Feature                                              | Status  |
|------------------------------------------------------|---------|
| TypeScript code generation library                   | ✅ Done |
| CLI `generate client-typescript` command             | ✅ Done |
| Model interfaces from OpenAPI schemas                | ✅ Done |
| Enum generation (union types + TS enums)             | ✅ Done |
| Per-segment typed client classes                     | ✅ Done |
| `ApiService` root orchestrator                       | ✅ Done |
| `ApiError` + `ValidationError` classes               | ✅ Done |
| `ApiError<TBody>` with ProblemDetails fields + `clientError` arm (3.0) | ✅ Done |
| File upload (FormData + raw body with its media type) | ✅ Done |
| File download (Blob response, `getDownloadFileName`) | ✅ Done |
| Model or file (`Model \| Blob`) (3.0)                | ✅ Done |
| Text response body (text/plain, text/csv, `type: string` XML) | ✅ Done |
| XML models (`helpers/xml.ts`), problem+xml and XML error models (3.0) | ✅ Done |
| IAsyncEnumerable streaming (AsyncGenerator)          | ✅ Done |
| `--watch` flag for spec file changes                 | ✅ Done |
| `--dry-run` flag                                     | ✅ Done |
| `--report` (`.generation-report.md`)                 | ✅ Done |

**HTTP client variants:**

| Feature                                              | Status  |
|------------------------------------------------------|---------|
| Fetch client (`--client-type Fetch`, default)        | ✅ Done |
| Axios client (`--client-type Axios`)                 | ✅ Done |
| Request/response interceptors (Fetch + Axios)        | ✅ Done |
| `JSON.parse` safety + `parseError` `ApiResult` arm   | ✅ Done |
| Multi-status per-operation result types              | ✅ Done |
| Retry with exponential backoff (`x-retry-*`)         | ✅ Done |
| Retry signal hygiene (timeout + abort chaining)      | ✅ Done |

**Schemas & models:**

| Feature                                              | Status  |
|------------------------------------------------------|---------|
| Discriminated `oneOf` / `anyOf` unions               | ✅ Done |
| `readOnly` / `writeOnly` schema split (`<Name>Writable`) | ✅ Done |
| OpenAPI 3.1 `prefixItems` → tuple types              | ✅ Done |
| `default:` values surfaced into TS defaults          | ✅ Done |
| Reserved-word / hyphen / numeric-leading op-id escaping | ✅ Done |
| Recursive + mutually-recursive schemas (Zod `z.lazy()`) | ✅ Done |
| Branded ID types (`--branded-ids`)                   | ✅ Done |
| Date/time handling (`--convert-dates`, params + body) | ✅ Done |
| Readonly/mutable models (`--no-readonly`)            | ✅ Done |
| Naming strategy customization (`--naming-strategy`)  | ✅ Done |

**Hooks:**

| Feature                                              | Status  |
|------------------------------------------------------|---------|
| TanStack React Query hooks (`--hooks ReactQuery`)    | ✅ Done |
| SWR hooks (`--hooks Swr`)                            | ✅ Done |
| Streaming hooks (`useXxxStream`, 4-state machine)    | ✅ Done |
| Infinite hooks for paginated reads (`useInfiniteQuery` / `useSWRInfinite`) | ✅ Done (3.0: paginated reads; streams have no infinite hook) |
| `useSuspenseQuery` mode (`--hooks-mode`)             | ✅ Done |
| Per-op hook options pass-through                     | ✅ Done |
| Query params + path params in `queryKey`             | ✅ Done |
| SignalR hub hooks (`x-signalr-hubs` extension)       | ✅ Done |

**Runtime & validation:**

| Feature                                              | Status  |
|------------------------------------------------------|---------|
| Zod schema generation (`--zod`)                      | ✅ Done |
| Runtime Zod validation (`--zod-runtime-validate`)    | ✅ Done |
| `schemaMismatch` `ApiResult` arm + `setStrictMode()` | ✅ Done |
| MSW handlers (`--msw`)                               | ✅ Done |
| Cookie parameter warning (silent drop → CLI warning) | ✅ Done |

**Spec coverage:**

| Feature                                              | Status  |
|------------------------------------------------------|---------|
| Multiple servers (`servers/Servers.ts` const)        | ✅ Done |
| Webhook callback payload aliases (operation `callbacks:`) | ✅ Done |
| Webhook payload models (OpenAPI 3.1 `webhooks:` root) | ✅ Done |

**DX polish:**

| Feature                                              | Status  |
|------------------------------------------------------|---------|
| JSDoc emission (models, enums, methods, hooks)       | ✅ Done |
| `@deprecated` JSDoc tag                              | ✅ Done |
| `--include-deprecated` flag                          | ✅ Done |
| Auto-generated README (with `ApiProvider` quick-start) | ✅ Done |
| npm package scaffolding (`--scaffold`)               | ✅ Done |
| Dual ESM/CJS scaffold (`exports` map + `tsconfig.cjs.json`) | ✅ Done |
| Stricter scaffolded `tsconfig` (explicit `lib`, JSONC docs) | ✅ Done |
| Barrel exports for every subdirectory                | ✅ Done |
| React sample apps (Showcase.ReactApp.Fetch + .Axios) | ✅ Done |

**Strategic differentiators in flight:**

| Feature                                              | Status      |
|------------------------------------------------------|-------------|
| Vue 3 composables (`--hooks VueQuery`)               | ⬜ Not started |
| Angular HttpClient + RxJS services                   | ⬜ Not started |
| Solid / Svelte / Qwik hooks                          | ⬜ Not started |
| Spec-merge `--watch` mode                            | ⬜ Not started |

### 🔄 Resilience & Retry

| Feature                                    | Status  |
|--------------------------------------------|---------|
| x-retry-* extensions                       | ✅ Done |
| ResiliencePolicies constants               | ✅ Done |
| AddApiResilience() DI extension            | ✅ Done |
| Exponential backoff retry                  | ✅ Done |
| Circuit breaker support                    | ✅ Done |
| Configurable CB parameters                 | ✅ Done |
| Timeout configuration                      | ✅ Done |
| Retry-After header handling                | ✅ Done |
| Per-operation policies in both clients (3.0) | ✅ Done |
| No automatic retry for POST/PATCH unless opted in (3.0) | ✅ Done |
| Retry-After cap (3.0)                      | ✅ Done |

### ✅ Validation

| Feature                                    | Status  |
|--------------------------------------------|---------|
| None / Standard / Strict strategies        | ✅ Done |
| Generation rules (GEN001-019)              | ✅ Done |
| Dependency rules (DEP001-010)              | ✅ Done |
| Multi-part rules (MPT001-011)              | ✅ Done |
| Core validation rules (VAL001-002)         | ✅ Done |
| Naming rules (NAM001-006)                  | ✅ Done |
| Security rules (SEC001-011)                | ✅ Done |
| Server rules (SRV001-002)                  | ✅ Done |
| Schema rules (SCH001-022)                  | ✅ Done |
| Path rules (PTH001)                        | ✅ Done |
| Operation rules (OPR001-038)               | ✅ Done |
| Rate-limiting rules (RL001-008)            | ✅ Done |
| Caching rules (CACHE001)                   | ✅ Done |
| Client rules (CLT001-002)                  | ✅ Done |
| Streaming rules (STREAM001)                | ✅ Done |
| Version-migration rules (VER001-004)       | ✅ Done |
| Webhook rules (WBH001-003)                 | ✅ Done |

**📋 Total: 167 rule ids across 19 categories** (the ranges have gaps where a rule was retired; every id is listed on [[Analyzer Rules]])

---

## 📜 OpenAPI Version Support

| Version                     | Status                    |
|-----------------------------|---------------------------|
| OpenAPI 3.0.x (3.0.0-3.0.4) | ✅ Supported              |
| OpenAPI 3.1.x               | ✅ Supported (limits below) |
| OpenAPI 3.2.x               | ✅ Supported (limits below) |
| OpenAPI 2.0 (Swagger)       | 🚫 Blocked (VAL002 error) |

**⚠️ OpenAPI 3.1 specific features not yet supported:**

- JSON Schema 2020-12 keywords the generators do not read: `$dynamicRef` is an error (`ATC_API_SCH027`), `unevaluatedProperties` is a warning and not enforced (`ATC_API_SCH017`)

A `$ref` with siblings is supported for what a property says about itself: its `description`, `deprecated` and `default` are the referencing property's own (`ATC_API_SCH015` names them); other siblings are not read.

OpenAPI 3.1 `webhooks:` are supported on every side (the receiving endpoints, handlers and results). Operation-level `callbacks:` generate TypeScript payload type aliases only (`webhooks/Webhooks.ts`): no server or C# client code. The rest is on [[Known Limitations]].

**📋 OpenAPI 3.2 feature status:**

| Feature                                   | Status     | Notes                                                                        |
|-------------------------------------------|------------|------------------------------------------------------------------------------|
| `query:` path-item operation (HTTP QUERY) | ✅ Supported | Server, both C# clients and both TypeScript clients — see [Working with OpenAPI](Working-with-OpenAPI) |
| `additionalOperations:` custom verbs      | ✅ Supported | e.g. `LINK` / `UNLINK`; registered via `MapMethods`                          |
| `in: querystring` parameters              | ✅ Supported | Raw query string appended verbatim                                            |
| Optional `discriminator.propertyName`     | ✅ Supported | The 3.0/3.1 "must be required" rule is suppressed for 3.2 documents           |
| `summary` on schemas and responses        | ✅ Supported | Flows into generated doc comments                                             |

**⚠️ Known gaps for HTTP QUERY** (see [[Working with OpenAPI]] → *HTTP QUERY and Custom Verbs*):

| Gap                                                                                     | Priority        | Status |
|-----------------------------------------------------------------------------------------|-----------------|--------|
| React Query emits `useMutation` instead of `useQuery` for `QUERY`                        | 🔺 High         | ✅ Fixed |
| SWR emits no hook at all for `QUERY`                                                     | 🔺 High         | ✅ Fixed |
| MSW handlers emit a non-existent `http.query(...)`                                        | 🔺 High         | ✅ Fixed |
| TypedClient uses `new HttpMethod("QUERY")`; EndpointPerOperation uses `HttpMethod.Query` | 🔽 Low          | ✅ Fixed |
| Output caching on a `QUERY` endpoint is a silent no-op                                    | 🔽 Low          | ✅ Warns via `ATC_API_CACHE001` |
| A `QUERY` endpoint is dropped from the runtime `/openapi` document                        | 🔺 High         | ❌ Cannot fix — publish the source YAML |
| Webhooks map every non-standard verb to `POST`                                            | 💭 Nice-to-have | ✅ Fixed |
| SWR and MSW output had no snapshot master folder, so nothing checked it                    | 🔽 Low          | ✅ Fixed |
| `ATC_API_OPR027` — suggest `QUERY` for unbounded array query parameters                   | 🔽 Low          | ✅ Shipped |
| `ATC_API_OPR028` / `ATC_API_OPR029` — `QUERY` shape rules (no body, mutation responses)   | 💭 Nice-to-have | ✅ Shipped |
| Streaming (`IAsyncEnumerable`) responses over `QUERY` are buffered, not streamed           | 💭 Nice-to-have | ❌ Declined — no reported need |
| `X-HTTP-Method-Override` fallback for proxies that reject `QUERY`                          | 💭 Nice-to-have | ❌ Declined — no reported need |

---

## 🔮 Not Yet Implemented

### 🖥️ Server Generation

| Feature                   | Priority        | Notes                      |
|---------------------------|-----------------|----------------------------|
| MVC Controller generation | 💭 Nice-to-have | Only Minimal API supported |

### 📄 Model Generation

| Feature       | Priority | Notes             |
|---------------|----------|-------------------|
| `not` schemas | 🔽 Low   | Negation patterns |

> Recursive and mutually-recursive schemas are supported in both the C# server output (via standard `$ref`) and in the TypeScript Zod schemas (via `z.lazy()` + `z.ZodType<Name>` annotation, with SCC detection for mutual recursion).

### 📱 Client Generation

| Feature                  | Priority        | Notes               |
|--------------------------|-----------------|---------------------|
| Request/response logging | 💭 Nice-to-have | ILogger integration |

---

## 🚀 Future Enhancements

### 📝 Custom Templates

Allow developers to customize generated code structure:

```json
{
  "templatePath": "Templates/CustomHandler.template"
}
```

### 🏗️ Repository Pattern Generation

Auto-generate repository interfaces alongside handlers:

```csharp
public interface IPetRepository
{
    Task<Pet?> GetByIdAsync(long id, CancellationToken ct);
    Task<Pet[]> ListAsync(int? limit, CancellationToken ct);
}
```

### 🧪 Unit Test Stub Generation

Generate xUnit test stubs for handlers:

```csharp
public class ListPetsHandlerTests
{
    [Fact]
    public async Task ExecuteAsync_ReturnsOk_WhenPetsExist()
    {
        // Arrange, Act, Assert
    }
}
```

### 🔌 Plugin System

Extensible validation and generation:

```csharp
public interface IGeneratorPlugin
{
    void OnSchemaProcessed(OpenApiSchema schema, StringBuilder output);
    void OnOperationProcessed(OpenApiOperation operation, StringBuilder output);
}
```

---

## 📈 What Is Proven

The lists on this page say what is built. What is **proven** is recorded by a real test run in the
[test-suite report](https://html-preview.github.io/?url=https://github.com/atc-net/atc-rest-api-source-generator/blob/main/docs/test-suite-report.html):
every generated client called against the generated server per case (error bodies, body media, request binding,
security and rate limiting, features, enum casing, validation), each runtime matrix on OpenAPI 3.0 and 3.1, 59
scenario specifications through every generator, the tests behind each of the 167 diagnostics, fuzzing, code
coverage, the mutation score and the demo apps in a browser. What is not supported is on [[Known Limitations]].

---

## ⚠️ Breaking Changes from CLI Tool

If migrating from [atc-rest-api-generator CLI](https://github.com/atc-net/atc-rest-api-generator):

| Change        | 🔴 Old                   | 🟢 New              |
|---------------|--------------------------|----------------------|
| Models        | Classes                  | Records              |
| Parameters    | Individual args          | Parameters class     |
| Request body  | Separate parameter       | `parameters.Request` |
| Endpoints     | MVC Controllers          | Minimal API          |
| Generation    | CLI command              | On build             |
| Configuration | ApiGeneratorOptions.json | Marker files         |

---

## 📅 Version History

| Version | Released | Breaking | Upgrade guide |
|---|---|---|---|
| 3.0 | 2026 - see the [CHANGELOG](https://github.com/atc-net/atc-rest-api-source-generator/blob/main/CHANGELOG.md) | yes | [[Upgrading to v3]] |
| 2.1.1 | 2026-09-28 | no | - |
| 2.1.0 | 2026-09-24 | no | - |
| 2.0.0 | 2026-09-16 | yes | [[Upgrading to v2]] |
| 1.x | 2025-12-25 (1.0.0) to 2026-09-10 (1.0.393) | - | from the old CLI: [[Migration Guide]] |

Versions follow Semantic Versioning: breaking changes come in a major version, with an upgrade guide.

### 🏷️ 3.0 (with `Atc.Rest.MinimalApi` 3.1.1)

Every change and its fix is on [[Upgrading to v3]]. In short: every error response is an RFC 9457 ProblemDetails on
every side, `format: date` is `DateOnly`, every status below 400 is handled, request binding is proven end to end
(wire enums, cookies, forms, arrays), scopes are enforced, string enums are strings on the wire in every host,
extensible client enums, OpenAPI Overlays, JSON schemas for the marker files, model property docs and `[Obsolete]`,
and a test-suite report (`docs/test-suite-report.html`) that shows what every run proved.

**Server & C# client:**

- ✅ Server Minimal API generation
- ✅ Client TypedClient + EndpointPerOperation modes
- ✅ Handler scaffolding
- ✅ Enum generation
- ✅ File upload/download support
- ✅ IAsyncEnumerable streaming
- ✅ Pagination with allOf
- ✅ 167 diagnostic rules (see [[Analyzer Rules]])
- ✅ Rate Limiting
- ✅ Resilience & Retry
- ✅ Security Enhancements
- ✅ OAuth Token Management
- ✅ API Versioning
- ✅ Server-Side Caching (Output Caching + HybridCache)
- ✅ Every error is an RFC 9457 ProblemDetails - server, C# and TypeScript clients aligned (3.0, see [[Upgrading to v3]])

**TypeScript client — foundational:**

- ✅ `generate client-typescript` command
- ✅ React sample apps (Showcase.ReactApp.Fetch + .Axios)
- ✅ Axios client variant, interceptors, React Query + SWR hooks
- ✅ Zod schemas, date handling, naming strategies, npm scaffolding
- ✅ `--dry-run` and `--watch` CLI flags

**TypeScript client — recent shipped features:**

- ✅ Discriminated `oneOf`/`anyOf` unions + `prefixItems` tuples
- ✅ `readOnly`/`writeOnly` schema split (`<Name>` + `<Name>Writable`)
- ✅ Multi-status per-op result types + `parseError` + `schemaMismatch` arms
- ✅ Streaming React Query + SWR hooks (`useXxxStream`, 4-state machine)
- ✅ Infinite hooks (`useInfiniteQuery` / `useSWRInfinite`) for paginated reads (3.0; was paginated streams)
- ✅ `--hooks-mode Standard|Suspense|Both`
- ✅ Per-op hook options pass-through (`UseQueryOptions` / `UseMutationOptions`)
- ✅ `--branded-ids` (nominal types for `string + format: uuid` Id properties)
- ✅ `--zod-runtime-validate` (response validation + `setStrictMode()`)
- ✅ `--msw` Mock Service Worker handlers
- ✅ Multiple servers (`servers/Servers.ts` const)
- ✅ Webhook callback payload aliases (operation `callbacks:`)
- ✅ SignalR hub hooks (`x-signalr-hubs` vendor extension)
- ✅ JSDoc emission + `@deprecated` tags
- ✅ Auto-generated README + dual ESM/CJS scaffold + stricter `tsconfig`
- ✅ Recursive + mutually-recursive zod schemas (`z.lazy()` + SCC)
- ✅ Retry signal hygiene (timeout + abort chaining)
- ✅ Relative paths resolve against the current directory (the `src/` and `bin/` stripping is gone)
- ✅ Strict-tsc compliance (`mocks/index.ts` barrel emitted; recursive Zod schemas use `z.lazy()`)

### 🏷️ Planned after 3.0

- 📋 3.2: MCP tool generation from the specification (opt-in per tag or operation)
- 📋 3.2: Native AOT - a generated `JsonSerializerContext` for server and clients, trim-safe output
- 📋 Performance benchmarks: a baseline exists (`benchmark/Atc.Rest.Api.Generator.Benchmarks`); publish the numbers

### 🏷️ Future

- 💭 MVC Controller support (maybe)
- 💭 Custom templates
- 💭 Unit test generation
- 💭 Repository pattern
- 💭 Plugin system

---

## 🤝 Contributing

Want to help implement a feature?

### 🌱 Good First Issues

- Add request/response logging support
- Vue 3 composables (`--hooks VueQuery`) — mirror the React Query hook extractor against `@tanstack/vue-query`

### 📝 How to Contribute

1. 🔍 Check existing issues on GitHub
2. 📝 Create an issue describing the feature
3. 🍴 Fork the repository
4. 💻 Implement following existing patterns
5. 🧪 Add tests using the scenario testing framework
6. 🚀 Submit a PR
