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
| `Forbidden()` expecting the authentication scheme's *forbid* behavior (e.g. a cookie scheme's redirect to an access-denied page) | always a plain 403 ProblemDetails | enforce the rule with the spec's roles / policies (`x-authorize-roles`, OAuth2 scopes) so `RequireAuthorization` forbids before the handler runs - see [[Working with Security]] |
| a spec schema named `ProblemDetails` / `ValidationProblemDetails` used as `MyApi.Generated.Models.ProblemDetails` | not generated on the server when nothing else references it; the factories use `Microsoft.AspNetCore.Mvc.ProblemDetails`. When another schema extends it or holds it as a property, it is still generated (the models need it), and the Results files alias the name to the Mvc type | use the Mvc type in handlers |
| an inline (unnamed) error schema - in 2.x it shared the `{Operation}Response` naming of the inline success model and could fail to compile | now generated as `{Operation}{Status}Error`, e.g. `GetItemNotFoundError` | nothing, unless you worked around the 2.x build error - then use the new name |

Additive changes, source compatible:

- `TooManyRequests(int? retryAfterSeconds = null, string? message = null)` now sets `Retry-After`.
- `Error(T error)` became `Error(T error, int statusCode = 500)`; `Error(string? message = null, int statusCode = 500)`.
- `Unauthorized(string? message = null)` and `Forbidden(string? message = null)` take an optional message.
- A declared `ProblemDetails` adds an `X(ProblemDetails problem)` overload next to `X(string? message = null)`; `X(null)` still resolves to the string overload, as in v2 (`[OverloadResolutionPriority]`).

### Behavior changes you cannot see at compile time

- **Content-Type** of errors is `application/problem+json`. Clients that compare the header to `application/json`
  exactly must compare the media type and accept `+json`.
- **A 404/409/422 body is an object**, not a string. A client that read `"Item not found"` now reads
  `{"title":"Not Found","status":404,"detail":"Item not found",…}`.
- **400 with nothing declared** is written as a validation problem: `errors` keyed by the wire names the client
  sent (Atc.Rest.MinimalApi 3.0).
- **Endpoint metadata** (`.Produces…`) now matches the wire, so a runtime OpenAPI document changes: errors are
  described as `application/problem+json`, declared models with their declared media type.
- **Statuses below 400 follow RFC 9110** (v2 answered every one but 200/201/202/204 with a ProblemDetails of that
  status): a declared 203/206/207/208/226/300 writes its declared body (`PartialContent(T response)`); 205 and 304
  write no body; 301/302/303/307/308 take the location as a `Uri` (`SeeOther(Uri location)`) and write the
  `Location` header; a `1xx` gets no factory at all (ATC_API_OPR030). v2 had `X(string? message = null)` for all of
  them: a call with a message no longer compiles for a redirect (pass the location) or a JSON body (pass the model).
  **A status declared with a text body** (`text/plain`) takes `X(string content)`, so a v2 `X(message)` call still
  compiles - it now writes the message as the declared text body instead of a ProblemDetails.
- **Status names use the RFC names**: 307 is `TemporaryRedirect` (v2 could produce `RedirectKeepVerb`), 303
  `SeeOther`, 302 `Found`, 301 `MovedPermanently`, 300 `MultipleChoices` - for factories and the C# client's
  `Is…` accessors.
- **Property names are written exactly as the specification declares them.** A property whose name already is the
  C# name (`UserId`, `Status`) got no `[JsonPropertyName]` in v2, so ASP.NET Core's camelCase default wrote it as
  `userId` / `status`. Clients that read the camelCase name from a v3 server must use the declared name - the
  generated C# client reads either (case-insensitive), the generated TypeScript client the declared one.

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

## 🧱 C# models (server and client)

**An optional property is nullable.** A property that is not in the schema's `required` list and has no `default` is
generated nullable - value types (`int?`, `bool?`, `DateTimeOffset?`, `Guid?`, an enum `?`) and reference types
(`string?`, a model `?`, `List<T>?`) alike (v2: `int`, `string`, …, nullable only with `nullable: true`). A property the
JSON leaves out **is** `null` at run time, and v2's types hid that: a value type read as `0` / `false` (an update
request without `isActive` read as `false`, a `[Range(1, 10)]` passed a missing value as `0`), and a reference type
was `null` behind a "never null" type - no compiler warning, then a `NullReferenceException`; with
`JsonSerializerOptions.RespectNullableAnnotations` a legitimate `"tag": null` even threw. `required` means *present*,
`nullable` means *may be null*; an optional property may be absent, so its C# type must allow `null`. Properties with a
`default` keep their type - the default is what an absent property means.

An optional property also gets a `= null` default, and the required properties come first - so code creates a model
from the values it has (`new Pet(Name: "Rex")`), and System.Text.Json's `RespectRequiredConstructorParameters` accepts
JSON without the optional properties, as the schema does.

```csharp
// required: [name]; tag, owner, toys, age optional
public sealed record Pet(
    [property: Required] string Name,
    string? Tag = null,                           // v2: string Tag
    Owner? Owner = null,                          // v2: Owner Owner
    List<string>? Toys = null,                    // v2: List<string> Toys
    [property: Range(0, 150)] int? Age = null);   // v2: int Age
```

| v2 code | Fix |
|---------|-----|
| reads an optional property as non-null (`user.IsActive ? … : …`, `pet.Tag.Length`, `pet.Owner.Name`, `foreach (var t in pet.Toys)`) - the compiler reports CS0266 / CS8602 / CS8604 | handle `null`: `user.IsActive == true`, `pet.Tag?.Length`, `pet.Owner?.Name`, `pet.Toys ?? []` |
| passes it on to a non-nullable parameter (`isActive: request.IsActive`) | decide what a missing value means - often "leave unchanged" on an update: `request.IsActive ?? existing.IsActive` |
| creates a model positionally (`new Pet("x", "Rex", …)`) where the spec lists an optional property before a required one - the parameter order changed | named arguments: `new Pet(Tag: "x", Name: "Rex")` |
| implements an interface with it (`long Id` for an optional `id`) | an explicit implementation, or make the property required in the spec |
| a property the API always sends, now with `?` noise everywhere | list it in the schema's `required` - that is what the specification should say |

To keep a property non-nullable, list it in `required` or give it a `default` - in Strict mode ATC_API_SCH022 (Info) lists the object schemas without a `required` list. New, opt-in: `"strictRequiredProperties": true` in the client marker makes a response that leaves out a required property fail with a `JsonException` instead of a `null` inside a non-nullable property.

---

## 🔌 C# client

- **`EndpointPerOperation`** parses what a v3 server writes. Declared `ProblemDetails` / `ValidationProblemDetails`
  map to the built-in types, a declared model / string / text to that type under any `+json` or text media type.
  `errorResponseFormat` now only applies to statuses with **nothing** declared.
- The `ProblemDetails` / `ValidationProblemDetails` accessors no longer throw for a plain-text or JSON-string body:
  it becomes the `Detail`.
- **`default` responses are read:** the result gets `IsDefaultError` / `DefaultErrorContent` for every status the
  operation does not list. A 400/404/409/500/504 that carries the `default` body (for example the handler's
  `Error(body)`, a 500) is now `IsDefaultError` - in v2 it was read as an empty ProblemDetails. Code that read
  such an error through `InternalServerErrorContent` should use `DefaultErrorContent`; with a plain JSON
  `default`, the framework's own ProblemDetails (sent as `application/problem+json`) still arrive in
  `InternalServerErrorContent`. With a `default` that is a problem model of its own (e.g. `ApiProblem` under
  `application/problem+json`) every error status is `IsDefaultError`, and the per-status ProblemDetails accessors
  read the body again rather than throw. A `default: ProblemDetails` leaves the validation 400 a
  `ValidationProblemDetails`, as in v2. See
  [[Working with Error Responses]].
- **`TypedClient`, `Throw` style:** GET operations no longer use `GetFromJsonAsync`, so the thrown
  `HttpRequestException` now contains the **error body**, like every other method. Code that parsed the old
  message text must be checked.
- Talking to a **v2** server with the default `ProblemDetails` format: its 404/409/422 JSON strings end up in
  `Detail` - nothing throws.
- **String error accessors** (a declared string / text, `PlainText`, `PlainTextOnly`) now give an
  `application/problem+json` body's **message** (`detail`, else `title`) instead of the ProblemDetails' JSON text.
  Code that parsed that JSON from the string should read `result.Content`.
- **Non-text error bodies** (`application/xml`, `application/octet-stream`) are now in `result.Content` and the
  typed accessors - in v2 `Content` was empty for them.
- **A declared `ProblemDetails` 400** is read as the `ValidationProblemDetails` subtype (the generated
  `ValidationProblemDetails` now derives from `ProblemDetails`), so the ValidationFilter's field errors stay typed:
  `BadRequestContent is ValidationProblemDetails { Errors: var errors }`. A declared model or string 400 keeps its
  type; the field errors are then only in `result.Content`. Because `ValidationProblemDetails` is now a
  `ProblemDetails`, test for it first: `if (x is ProblemDetails) … else if (x is ValidationProblemDetails)` never
  reaches the second branch, and a `switch` with the arms in that order no longer compiles (CS8120).
- **Declared error-model accessors** no longer throw for a body of another shape (a proxy's page, another API's
  error): they return the model with the shared properties filled, as the custom model already did.
- **`TypedClient`, `Result` style, downloads:** the error body is now in `Content` (it was empty).
- **A 3xx is no error:** a declared 300/304/305/306 is `Is…` (with `…Content` for a body), never a ProblemDetails;
  `IsSuccess` stays 2xx-only.
- **`TypedClient`** returns the body of an operation's only 2xx whatever it is (v2 only read 200/201: a 202-only
  `CreateExportAsync` returned `Task`, now `Task<ExportJob>`).

---

## 🟦 TypeScript client

| Change | Impact |
|---|---|
| New `clientError` arm for any 4xx without its own arm (v2: `serverError`) | code that handled 4xx under `serverError` must add `clientError`; exhaustive `switch` statements with a `never` check stop compiling until it is handled |
| Per-operation result unions gained the arms the server produces (`badRequest`, `unauthorized`, `forbidden`, `notFound`, `conflict`, `tooManyRequests`) and typed declared bodies (`ApiError<T>`) | same as above - exhaustive switches must handle them |
| A status the operation's union does not declare is folded into one it does: an undeclared 4xx is `clientError`, an undeclared 5xx `serverError`, an undeclared success the declared success arm (v2 returned arms outside the union, e.g. `conflict` for an operation that declares only 204 - an exhaustive `switch` missed them at run time). Each generated method passes its union as `arms` to `ApiClient.request` | code that matched `unauthorized` / `conflict` / … on an operation that does not declare them now sees `clientError` (check `error.status`) |
| **400 is always `badRequest`** (v2: only when the body had `errors`, otherwise `serverError`) | a 400 without validation errors has `errors: {}` |
| `ApiError.message` = string body → ProblemDetails `detail` → `title` → `message` → status text (v2: `title` first) | error toasts show the server's message instead of "Not Found" |
| `ApiError<TBody>` with `body`, `type`, `title`, `detail`, `instance`; `ValidationError` passes the body on | additive; the extra constructor argument is optional |
| The error body is read by its actual `Content-Type` (text, JSON string, `+json`) | a text error is no longer a `parseError` / `statusText` |
| New arms `notModified` (304) and `redirection` (300, 305, 306 - a 3xx the runtime did not follow, with its body as `data`); 205 is `noContent`; a declared 203/206/207/208/226 is `ok` with its `data` (v2: 304 and every unfollowed 3xx were `serverError`) | exhaustive switches over a union that declares a 3xx handle the new arm |
| One rule for the error `body` in Fetch and Axios: JSON is parsed, text (`text/*`, `application/xml`, `+xml`) is a string, anything else is `undefined` (v2 Axios kept any string, e.g. `application/octet-stream`, and parsed a JSON-string error twice - `"42"` became the number 42; v2 Fetch dropped XML errors) | code that read an XML error from Fetch, or a binary one from Axios |
| Hooks rethrow the client's own `ApiError` (v2: a new `ApiError`) | `error instanceof ValidationError` now works in `onError` / `query.error` |
| **SWR hooks rebuilt** on the React Query hook model: query hooks take every path / query / header / cookie parameter and `config?: SWRConfiguration<TData, ApiError>`; mutation hooks take query / header parameters and `config?`, `trigger(arg)` takes the typed variables; mutations revalidate the segment's queries; the keys come from the shared factory (`petsKeys.petById(...)`, the old `detail(id)` is gone). v2's SWR hooks ignored parameters and did not compile under strict `tsc` | update the call sites `tsc` reports |
| `allOf` schemas without an explicit `type` (`Person: allOf: [$ref Entity, {properties}]`) are now emitted as models (`interface Person extends Entity`) and Zod schemas; v2 left them out while clients imported them | nothing - imports that failed to resolve now work |
| A pagination `allOf` whose base is not generic is typed as an intersection, `(PaginationResult & { items?: Item[] })` (v2: `PaginationResult<Item>`, which did not compile) | nothing |
| **Infinite hooks move to paginated reads.** A GET (or `QUERY`) whose response carries a continuation token (`continuation`, `continuationToken`, …) and which takes it back as a parameter gets `useXxxInfinite` (React Query `useInfiniteQuery`, SWR `useSWRInfinite`), sending each token through that parameter. A paginated **stream** no longer gets the `<methodName>Page` companion or an infinite hook - they sent an `x-continuation` header that the generated server never answered with a single page, so they could not page | move infinite scrolling to the paginated GET (`useListPaginatedAccountsInfinite`); streams keep `useXxxStream` |
| A generic pagination page whose items are an array alias (`items: $ref Accounts`) is `PaginatedResult<Account>`, as in the C# client and on the wire (v2: `PaginatedResult<Accounts>`, i.e. `Account[][]`) | code that indexed `results` twice |
| Zod: union schemas (`oneOf` / `anyOf`) get `z.union([...])` schemas; `pattern`s with `/` are escaped in the regex literal | nothing |
| `generate client-typescript` merges multi-part specifications (`MyApi_*.yaml`) like the build does | clients of multi-part specs now cover every part |
| **Renamed properties are renamed on the wire too.** With the default `CamelCase` strategy over an API whose properties are not camelCase (`user_name`, `UserId`), v2 renamed only the types: every such property read `undefined` and request bodies were sent with the models' names. The client now renames responses, request bodies, error bodies, stream items and SignalR payloads (`helpers/wireNames.ts`) - see [[Working with TypeScript Client]] | nothing - code written against the camelCase types starts working. For a camelCase API nothing changes |
| MSW mock handlers answer with the API's property names (v2: the models' names) | nothing, unless a test reads the mock's raw JSON |
| With a `default` response, the catch-all arms (`clientError`, `serverError`) and the arms it fans out to are typed `ApiError<DefaultModel>` (v2: untyped `ApiError`) | nothing - `error.body` is now typed |
| A spec model named `Error` no longer hides JavaScript's `Error` in the `parseError` arm (`error: globalThis.Error`) | nothing |
| A streamed operation is sent with its own method and request body - a streamed `POST` / `QUERY` search sends its criteria (v2: always `GET`, without the body) | nothing |
| With `--convert-dates`, Server-Sent Events items and the Axios client's error bodies get their dates converted too (v2 left them as strings) | nothing |
| Cookie and querystring parameters compile with the `Original` and `PascalCase` naming strategies (v2 read them under camelCase names that did not exist) | nothing |
| React Query infinite hooks take an `options` parameter (everything but `queryKey`, `queryFn`, `initialPageParam`, `getNextPageParam`), like the query hooks | nothing |
| Query-key names are unique per segment (`listAccounts` and `list` used to both be `list`, `allAccounts` became `all` - duplicate keys that did not compile) | only for specs that hit the collision: the second key is the method name (`accountsKeys.allAccounts()`) |

Regenerate the client (`atc-rest-api-gen generate client-typescript …`) and let `tsc` show the switches to update.

> ✅ Every scenario in the generator's test suite is type-checked under strict `tsc` (`strict`, `noUnusedLocals`,
> `noUncheckedIndexedAccess`) for Fetch and Axios, with no hooks, React Query and SWR - once with the defaults
> and once with every option on (Zod runtime validation, MSW, branded ids, suspense hooks, TS enums).
> The SWR hooks are also run in React under jsdom for both clients: parameters reach the wire, a missing path
> parameter makes no request, errors are an `ApiError` after one request, mutations revalidate the segment's
> queries, and the infinite hook follows the continuation token.

---

## 🛠️ CLI: `spec split` and `spec merge`

| Change | Impact |
|---|---|
| **`spec split` rewritten.** v2 wrote its own YAML from part of the model: descriptions, enums, per-operation security, extensions, `oneOf` and nested schemas were lost, `$ref` parameters and responses were inlined, security schemes were written wrongly (`apiKey` as `apikey`, OAuth flows dropped), a schema used only through another schema was left out, and a path whose operations had different tags was written to several parts, so the merge dropped operations. Now the parts merge back into exactly the document that was split (tested for every scenario and sample specification), in its own OpenAPI version | split again rather than repairing files a v2 split produced |
| A path is kept whole in one part; when its operations belong to different groups, the split reports `ATC_API_MPT011` | nothing |
| The base file no longer gets an `x-multipart` block: the parts are found by the `{Base}_{Part}.yaml` convention, which the build also uses | nothing |
| `--min-operations` now works (it was ignored), and `--no-extract-common` turns the Common file off; `--pattern` was removed - it was ignored, and the build only finds `{Base}_{Part}.yaml` | remove `--pattern` from scripts |
| `spec merge` keeps `externalDocs`, `info.summary`, `info` extensions, `components.mediaTypes` (3.2) and schema keywords such as `prefixItems` (v2 lost the first four and wrote the last nested under `unrecognizedKeywords`) | nothing |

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
3. Fix the reads of optional properties the compiler reports - they are nullable now
   ([C# models](#-c-models-server-and-client)).
4. Search handler code for `Forbidden()` used as a challenge, and for exceptions thrown to get 409/401/400.
5. Regenerate TypeScript clients; handle `clientError` and the new arms.
6. If you use `x-retry-*`: add `x-retry-enabled: true` to the POST/PATCH operations that should still be retried,
   and remove retry workarounds (separate clients without resilience, `retryPolicy: false` for some endpoints).
7. Tell API consumers: errors are ProblemDetails, the message is in `detail`, validation keys are wire names.
