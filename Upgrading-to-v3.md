# ⬆️ Upgrading to v3

> **Who needs to read this:** everyone whose API or clients handle **error responses**, or who uses **`x-retry-*`** - v3 is the release that
> makes every error an [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) ProblemDetails.
>
> v3 requires **Atc.Rest.MinimalApi 3.0**, which makes the same move for the errors it produces (validation,
> unhandled exceptions). Both are covered here, per consumer: [the server](#-server-handlers-and-the-wire),
> [the C# client](#-c-client), [the TypeScript client](#-typescript-client) and
> [what Atc.Rest.MinimalApi 3.0 changes](#-atcrestminimalapi-30).
>
> The full contract is on [[Working with Error Responses]].

---

## 🔄 What changed, in one table

| Status (nothing declared in the spec) | v2 on the wire | v3 on the wire |
|---|---|---|
| 400 from a handler | JSON of the argument, `application/json` - or an empty body | `ValidationProblemDetails` / ProblemDetails, `application/problem+json` |
| 401 | empty | ProblemDetails |
| 403 | an authentication **challenge** (`Forbid()`) - without an auth scheme a **409** | ProblemDetails with status 403 |
| 404, 409, 422 | a JSON **string** `"message"`, `application/json` | ProblemDetails, `detail` = the message |
| 429 | empty, `retryAfterSeconds` ignored | ProblemDetails + `Retry-After` header |
| 500, 504 | JSON of the argument, `application/json` | ProblemDetails, `application/problem+json` |
| any other 4xx/5xx | ProblemDetails | ProblemDetails (unchanged) |
| any error left with an empty body | empty | ProblemDetails (host wiring below) |
| malformed JSON / unknown route / wrong method | empty | ProblemDetails (host wiring below) |

Declared bodies are now honored for **every** status: a model `T` is written as `T` with the declared media type, a
`text/*` string as text. In v2 the 404/409/422 factories ignored the specification and always took a `string`.

---

## 🖥️ Server: handlers and the wire

### Source breaks

| v2 handler code | v3 | Fix |
|---|---|---|
| `NotFound("…")` where the spec declares a **model** for 404 (same for 409, 422 and any other status) | the factory is `NotFound(T? error = null)` - a string no longer compiles | return the declared model, or remove the `content` from the spec to get a ProblemDetails |
| `NotFound(null)` where the spec declares a schema named `ProblemDetails` | ambiguous: `NotFound(string?)` and `NotFound(ProblemDetails)` | `NotFound()` or `NotFound((string?)null)` |
| `Forbidden()` expecting the authentication scheme's *forbid* behavior (e.g. a cookie scheme's redirect to an access-denied page) | always a plain 403 ProblemDetails | enforce the rule with the spec's roles / policies (`x-authorize-roles`, OAuth2 scopes) so `RequireAuthorization` forbids before the handler runs - see [[Working with Security]] |
| a spec schema named `ProblemDetails` / `ValidationProblemDetails` used as `MyApi.Generated.Models.ProblemDetails` | no longer generated on the server; the factories use `Microsoft.AspNetCore.Mvc.ProblemDetails` | use the Mvc type |
| an inline (unnamed) error schema - in 2.x it shared the `{Operation}Response` naming of the inline success model and could fail to compile | now generated as `{Operation}{Status}Error`, e.g. `GetItemNotFoundError` | nothing, unless you worked around the 2.x build error - then use the new name |

Additive changes, source compatible:

- `TooManyRequests(int? retryAfterSeconds = null, string? message = null)` now sets `Retry-After`.
- `Error(T error)` became `Error(T error, int statusCode = 500)`; `Error(string? message = null, int statusCode = 500)`.
- `Unauthorized(string? message = null)` and `Forbidden(string? message = null)` take an optional message.
- A declared `ProblemDetails` adds an `X(ProblemDetails problem)` overload next to `X(string? message = null)`.

### Behavior changes you cannot see at compile time

- **Content-Type** of errors is `application/problem+json`. Clients that compare the header to `application/json`
  exactly must compare the media type and accept `+json`.
- **A 404/409/422 body is an object**, not a string. A client that read `"Item not found"` now reads
  `{"title":"Not Found","status":404,"detail":"Item not found",…}`.
- **400 with nothing declared** is written as a validation problem: `errors` keyed by the wire names the client
  sent (Atc.Rest.MinimalApi 3.0).
- **Endpoint metadata** (`.Produces…`) now matches the wire, so a runtime OpenAPI document changes: errors are
  described as `application/problem+json`, declared models with their declared media type.

### Host wiring (new, on by default)

The generated `Add{Project}Api()` / `Map{Project}Api()` now call `services.AddProblemDetails()` and
`app.UseStatusCodePages()`, so empty-bodied errors and framework errors get a ProblemDetails too. Both can be
turned off:

```csharp
builder.Services.AddMyApi(options => options.UseProblemDetails = false);
app.MapMyApi(options => options.UseStatusCodePages = false);
```

A host that already calls `AddProblemDetails()` / `UseStatusCodePages()` itself (as the 2.x FAQ recommended) keeps
working: `AddProblemDetails()` only registers what is missing, and a second status-code-pages middleware skips a
response that already has a body. You can remove your own calls - keep them only if they configure something
(`AddProblemDetails(o => o.CustomizeProblemDetails = …)`). If you write `Program.cs` yourself (no
Atc.Rest.MinimalApi), add the two lines yourself - see [[Working with Error Responses]].

---

## 🔌 C# client

- **`EndpointPerOperation`** parses what a v3 server writes. Declared `ProblemDetails` / `ValidationProblemDetails`
  map to the built-in types, a declared model / string / text to that type under any `+json` or text media type.
  `errorResponseFormat` now only applies to statuses with **nothing** declared.
- The `ProblemDetails` / `ValidationProblemDetails` accessors no longer throw for a plain-text or JSON-string body:
  it becomes the `Detail`.
- **`TypedClient`, `Throw` style:** GET operations no longer use `GetFromJsonAsync`, so the thrown
  `HttpRequestException` now contains the **error body**, like every other method. Code that parsed the old
  message text must be checked.
- Talking to a **v2** server with the default `ProblemDetails` format: its 404/409/422 JSON strings end up in
  `Detail` - nothing throws.

---

## 🟦 TypeScript client

| Change | Impact |
|---|---|
| New `clientError` arm for any 4xx without its own arm (v2: `serverError`) | code that handled 4xx under `serverError` must add `clientError`; exhaustive `switch` statements with a `never` check stop compiling until it is handled |
| Per-operation result unions gained the arms the server produces (`badRequest`, `unauthorized`, `forbidden`, `notFound`, `conflict`, `tooManyRequests`) and typed declared bodies (`ApiError<T>`) | same as above - exhaustive switches must handle them |
| **400 is always `badRequest`** (v2: only when the body had `errors`, otherwise `serverError`) | a 400 without validation errors has `errors: {}` |
| `ApiError.message` = string body → ProblemDetails `detail` → `title` → `message` → status text (v2: `title` first) | error toasts show the server's message instead of "Not Found" |
| `ApiError<TBody>` with `body`, `type`, `title`, `detail`, `instance`; `ValidationError` passes the body on | additive; the extra constructor argument is optional |
| The error body is read by its actual `Content-Type` (text, JSON string, `+json`) | a text error is no longer a `parseError` / `statusText` |
| Hooks rethrow the client's own `ApiError` (v2: a new `ApiError`) | `error instanceof ValidationError` now works in `onError` / `query.error` |
| **SWR hooks rebuilt** on the React Query hook model: query hooks take every path / query / header / cookie parameter and `config?: SWRConfiguration<TData, ApiError>`; mutation hooks take query / header parameters and `config?`, `trigger(arg)` takes the typed variables; mutations revalidate the segment's queries; paginated streams get `useXxxInfinite` (`useSWRInfinite`); the keys come from the shared factory (`petsKeys.petById(...)`, the old `detail(id)` is gone). v2's SWR hooks ignored parameters and did not compile under strict `tsc` | update the call sites `tsc` reports |
| `allOf` schemas without an explicit `type` (`Person: allOf: [$ref Entity, {properties}]`) are now emitted as models (`interface Person extends Entity`) and Zod schemas; v2 left them out while clients imported them | nothing - imports that failed to resolve now work |
| A pagination `allOf` whose base is not generic is typed as an intersection, `(PaginationResult & { items?: Item[] })` (v2: `PaginationResult<Item>`, which did not compile) | nothing |
| Zod: union schemas (`oneOf` / `anyOf`) get `z.union([...])` schemas; `pattern`s with `/` are escaped in the regex literal | nothing |
| `generate client-typescript` merges multi-part specifications (`MyApi_*.yaml`) like the build does | clients of multi-part specs now cover every part |

Regenerate the client (`atc-rest-api-gen generate client-typescript …`) and let `tsc` show the switches to update.

> ✅ Every scenario in the generator's test suite is type-checked under strict `tsc` (`strict`, `noUnusedLocals`,
> `noUncheckedIndexedAccess`) for Fetch and Axios, with no hooks, React Query and SWR - once with the defaults
> and once with every option on (Zod runtime validation, MSW, branded ids, suspense hooks, TS enums).
> The SWR hooks are also run in React under jsdom for both clients: parameters reach the wire, a missing path
> parameter makes no request, errors are an `ApiError` after one request, mutations revalidate the segment's
> queries, and the infinite hook follows the continuation token.

---

## 🔁 Retry (`x-retry-*`, C# and TypeScript clients)

v2 applied one retry policy to every request of a client: path- and operation-level `x-retry-policy` and
`x-retry-enabled` had no runtime effect, and a POST that timed out or got a 5xx was sent again. v3 resolves retry
**per operation** - see [[Working with Resilience]].

| Change | Who must act |
|---|---|
| **POST and PATCH are no longer retried** unless the operation opts in (`x-retry-enabled: true` or its own `x-retry-policy`). A path- or document-level policy does not count | specs whose POSTs *should* be retried (idempotency key, de-duplicating server): add `x-retry-enabled: true` to those operations |
| Path- and operation-level `x-retry-policy` / `x-retry-enabled` now apply | usually nothing - this is what the spec said. Workarounds such as a second `HttpClient` without resilience, or a TS `ApiClient` with `retryPolicy: false` for some endpoints, can be removed |
| C#: `AddApiResilience(policyName)` - `policyName` is now the **default** for operations without their own policy; one handler serves all policies | nothing for the usual `.AddApiResilience(ResiliencePolicies.Standard)`. Circuit breakers are per policy (and per retry / no-retry variant), no longer one per client |
| A 429 whose `Retry-After` is longer than the policy's per-attempt timeout (30 s without one) is returned instead of waited for | callers that relied on the client sleeping through long back-offs must handle the 429 |
| "No retry" keeps the policy's timeout (v2: an operation-level disable had no effect at all) | nothing |
| TS Axios: `Retry-After` now reaches the back-off (v2 dropped the header) | nothing |
| TS: 408 and 505-599 are now retried too (v2: 500-504 and 429 only) - the same transient set as the C# client | nothing |
| TS hooks: generated React Query queries default to `retry: false`, SWR queries to `shouldRetryOnError: false` (the ApiClient owns retry; the library's own retry multiplied the attempts and re-sent `x-retry-enabled: false` GETs). SWR query hooks gained an optional `config` parameter | nothing - a global `retry` in `QueryClient` no longer applies to generated hooks; pass `{ retry: … }` per hook to turn it back on |

> ⚠️ Check specs that relied on retrying POSTs through a path- or document-level policy - for example a payment
> endpoint under a path with an aggressive policy. v3 sends such a POST once; opt it in only when a resend is safe.

---

## 🧱 Atc.Rest.MinimalApi 3.0

What the package changes for errors it produces itself (the validation filter and the global error handler):

| Change | v2 | v3 |
|---|---|---|
| Validation `errors` keys | `Request.Reason`, `PageSize` | the names the client sent: `reason`, `page-size`, `lines[2].sku` |
| `InvalidOperationException` | 409 | **500** |
| `UnauthorizedAccessException` | 401 | **500** |
| `ArgumentNullException`, `ArgumentOutOfRangeException` | 400 | **500** |
| `BadHttpRequestException` with its own status | 400 | its `StatusCode` (e.g. 413) |
| `detail` of a 5xx outside Development | the exception type + message | none - use `traceId` to find the log entry |
| Content-Type / `title` / `type` | `application/json`, enum name, no `type` | `application/problem+json`, framework text, `type` |
| `traceId` | `HttpContext.TraceIdentifier` | `Activity.Current?.Id` first (W3C format with tracing) |

### Restoring v2 behavior where you need it

Only per item, and only if a client depends on it:

```csharp
app.MapMyApi(options => options.ConfigureErrorHandling = errors =>
{
    // v2 detail text (type name + message) outside Development. Not recommended in production.
    errors.IncludeException = true;

    // v2 status codes for exceptions thrown on purpose.
    errors.MapException<InvalidOperationException>(HttpStatusCode.Conflict);
    errors.MapException<UnauthorizedAccessException>(HttpStatusCode.Unauthorized);
    errors.MapException<ArgumentNullException>(HttpStatusCode.BadRequest);
    errors.MapException<ArgumentOutOfRangeException>(HttpStatusCode.BadRequest);
    errors.MapException<BadHttpRequestException>(HttpStatusCode.BadRequest);
});

// v2 validation keys
builder.Services.AddSingleton(new ValidationFilterOptions
{
    KeyStyle = ValidationKeyStyle.MemberPath,
    SkipFirstLevelOnValidationKeys = true, // only if v2 used it: "Request.Reason" -> "Reason"
});
```

Better than restoring: throw a domain exception mapped with `MapException`, or return the matching factory
(`Conflict("…")`) from the handler.

**Not restorable (by design):** `application/problem+json`, the framework `title`, the `type` field and the
`traceId` rule.

---

## ✅ Checklist

1. Update `Atc.Rest.Api.SourceGenerator` and `Atc.Rest.MinimalApi` to 3.x together.
2. Build. Fix the [source breaks](#source-breaks) the compiler reports (typically `NotFound("…")` where the spec
   declares a model).
3. Search handler code for `Forbidden()` used as a challenge, and for exceptions thrown to get 409/401/400.
4. Regenerate TypeScript clients; handle `clientError` and the new arms.
5. If you use `x-retry-*`: add `x-retry-enabled: true` to the POST/PATCH operations that should still be retried,
   and remove retry workarounds (separate clients without resilience, `retryPolicy: false` for some endpoints).
6. Tell API consumers: errors are ProblemDetails, the message is in `detail`, validation keys are wire names.
