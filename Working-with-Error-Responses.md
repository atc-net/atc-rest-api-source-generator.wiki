# 🚨 Working with Error Responses

> **Since 3.0.** Every error a generated API returns - from a handler, the validation filter, the global error
> handler or the framework itself - is an [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) ProblemDetails
> (`application/problem+json`), unless your specification declares a different body for that status.
> Coming from 2.x? See [[Upgrading to v3]].

---

## 📜 The contract in one table

What the generated server writes for a 4xx/5xx (or `default`) response depends only on what the specification
declares for it:

| The specification declares | The handler factory | On the wire |
|---|---|---|
| nothing (no `content`) | `NotFound(string? message = null)` | `application/problem+json` - ProblemDetails, `detail` = the message |
| a schema named `ProblemDetails` / `ValidationProblemDetails` (any JSON media type) | `NotFound(string? message = null)` **and** `NotFound(ProblemDetails problem)` (`NotFound(ValidationProblemDetails problem)` for the validation one; 400, 500 and 504 keep only their 2.x shape below, typed to the declared problem) | `application/problem+json` - ProblemDetails |
| any other JSON schema `T` (`application/json`, `application/problem+json`, `application/vnd.x+json`, …) | `NotFound(T error)` - the model is required; `NotFound(T? error = null)` only when `T` can hold a ProblemDetails (a `title`, `status` or `detail` property) | JSON of `T`, with the **declared** media type |
| `type: string` under a JSON media type | `NotFound(string? message = null)` | a JSON string (`"…"`) |
| `type: string` under `text/*` | `NotFound(string? message = null)` | raw text, with the declared media type |
| a `$ref` to a primitive alias (`ErrorMessage: { type: string }`, `ErrorCode: { type: integer }`) | as the primitive: `NotFound(string? message = null)`, `Conflict(int? error = null)` | a JSON string / number |
| a component model under an XML media type only (`application/xml`, `text/xml`, `+xml`) | `NotFound(T error)` (optional as for JSON when `T` can hold a ProblemDetails) | the model's XML (generated mapping), with the declared media type - see [Working with XML](Working-with-XML) |

> 💡 A ProblemDetails is `application/problem+json`. When the specification has XML bodies, the server also answers
> `application/problem+xml` (RFC 9457 Appendix B) - but only to a request whose `Accept` rates it above every JSON
> media type. See [[Working with XML|Working-with-XML#-errors-problemxml-and-xml-error-models]].

The status code is always the response's status - also when the handler passes a `ProblemDetails` whose
`Status` says something else.

> 💡 "ProblemDetails" is decided by the schema **name**, never by its shape. A schema called `ApiProblem` with
> exactly the RFC fields is a plain model `T`.
>
> 💡 A spec schema named `ProblemDetails` is not generated as a model - the factories use the framework type -
> unless another schema extends it (`allOf`) or holds it as a property: then it is generated like any other model,
> and the generated Results files alias `ProblemDetails` to `Microsoft.AspNetCore.Mvc.ProblemDetails`.
>
> 💡 An inline error schema is generated as `{Operation}{Status}Error` (an array of inline objects as
> `{Operation}{Status}ErrorItem`), so it never takes the success body's type.

### A few status codes keep their 2.x call shape

So existing handlers keep compiling:

| Status | Factory | Notes |
|---|---|---|
| 400 (nothing or a problem declared) | `BadRequest(ValidationProblemDetails? errors = null)` (`ProblemDetails?` when the spec declares `ProblemDetails`), and `BadRequest(string message)` | written as a validation problem (`errors` dictionary); the message as a ProblemDetails' `detail`, for a refusal that is no field error |
| 500, 504 (nothing or `ProblemDetails` declared) | `InternalServerError(ProblemDetails? error = null)` | the problem you pass, with the response status |
| 429 | `TooManyRequests(int? retryAfterSeconds = null, string? message = null)` - with a declared model `T`: `TooManyRequests(T error, int? retryAfterSeconds = null)` (`TooManyRequests(int? retryAfterSeconds = null, T? error = null)` when `T` can hold a ProblemDetails) | sets the `Retry-After` header |
| 403 | `Forbidden(string? message = null)` | a plain 403 ProblemDetails - **not** an authentication challenge |
| `default` | `Error(string? message = null, int statusCode = 500)` / `Error(T error, int statusCode = 500)` | the status is a parameter |

### Generated code

```yaml
responses:
  '204':
    description: No Content
  '404':
    description: Not Found
  '422':
    description: Unprocessable Entity
```

```csharp
/// <summary>
/// 404 Not Found - Not Found.
/// </summary>
public static SetItemIsEnabledResult NotFound(string? message = null)
    => new(TypedResults.Problem(detail: message, statusCode: 404));

/// <summary>
/// 422 Unprocessable Entity - Unprocessable Entity.
/// </summary>
public static SetItemIsEnabledResult UnprocessableEntity(string? message = null)
    => new(TypedResults.Problem(detail: message, statusCode: 422));
```

```csharp
// In the handler
return SetItemIsEnabledResult.UnprocessableEntity("The item cannot be enabled while it is archived.");
```

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/problem+json

{"type":"https://tools.ietf.org/html/rfc4918#section-11.2","title":"Unprocessable Entity","status":422,
 "detail":"The item cannot be enabled while it is archived.","traceId":"00-…-…-01"}
```

A declared model:

```yaml
'409':
  description: Conflict
  content:
    application/json:
      schema:
        $ref: '#/components/schemas/ErrorResponse'
```

```csharp
public static CreateItemResult Conflict(ErrorResponse error)
    => new(JsonTypeInfoHttpResult.Of(error, "application/json", 409));
```

The model is required: a call without it would send no body of its own, the host would write its ProblemDetails, and a
client reading `ErrorResponse` would find its fields empty. Only a model that can hold that ProblemDetails - one with a
`title`, `status` or `detail` property - keeps the call without it (`Conflict(ApiProblem? error = null)`), and the
factory's remarks say what that call writes.

---

## 🧭 Where errors come from

A handler is only one of four producers. All of them end up as ProblemDetails:

| Producer | Example | Body |
|---|---|---|
| The handler (generated factories) | `NotFound("…")` | per the table above |
| The validation filter (`Atc.Rest.MinimalApi`) | a `[MaxLength]` violation | `ValidationProblemDetails`, `errors` keyed by the **wire names** the client sent (`reason`, `lines[2].sku`) |
| The global error handler (`Atc.Rest.MinimalApi`) | an unhandled exception | ProblemDetails; no `detail` for 5xx outside Development |
| The framework | malformed JSON, unknown route, wrong method | ProblemDetails via the host wiring below |

### Host wiring (`AddProblemDetails` + `UseStatusCodePages`)

With `Atc.Rest.MinimalApi` referenced (and the marker's `useGlobalErrorHandler` not switched off), the generated `Add{Project}ApiServices()` calls `services.AddProblemDetails()`
and `Use{Project}ApiMiddleware()` calls `app.UseStatusCodePages()` right after the error handler. Together they give every error
response that has **no body** a ProblemDetails - framework 400/404/405, an empty `NotFound()`, a 401 from the
authentication handler.

> ℹ️ The generated code reads and writes JSON through the host's `JsonSerializerOptions` (the enum wire converter,
> the results' bodies, form fields declared as JSON). Those options become **read-only at the first generated
> (de)serialization**, as `System.Text.Json` makes any options it has used, and a change after that throws
> `InvalidOperationException`. Configure them at startup - `ConfigureHttpJsonOptions(...)`,
> `Add{Project}ApiServices(json => ...)` - before the first request.

Both are on by default and can be turned off:

```csharp
builder.Services.AddPetStoreApiServices(options => options.UseProblemDetails = false);
app.UsePetStoreApiMiddleware(options => options.UseStatusCodePages = false);
```

`UseStatusCodePages` is only applied when ProblemDetails is registered: on its own it writes `text/plain`.

`Add{Project}ApiServices()` / `Use{Project}ApiMiddleware()` / `Map{Project}ApiEndpoints()` are generated **with or without
`Atc.Rest.MinimalApi`**. Without the package there is no ValidationFilter and no global error handler, and
`Use{Project}ApiMiddleware()` adds the framework's
`UseExceptionHandler()` in the error handler's place (outside Development, where the developer exception page shows
the exception; `options.UseExceptionHandler = false` turns it off). Everything else is the same in both:

| Wired by `Add…ApiServices()` / `Use…ApiMiddleware()` | Without it |
|---|---|
| `AddProblemDetails()` and `UseStatusCodePages()` | an error without a body, and a framework error (a 404 for no route, a 401, a 429), is an empty response |
| an unhandled exception as a ProblemDetails 500 | an empty 500 |
| the generated enum converter, first in the HTTP JSON options | an enum converter the host registers decides how the specification's enums are written |
| `AllowOutOfOrderMetadataProperties` (a spec with a polymorphic schema) | a polymorphic body is read only when its discriminator is the first property |
| the output cache policies and middleware (`x-cache-type: output`) | the policies are attached, nothing is cached |
| authentication and authorization - for a security scheme, and for access declared with `x-authorize-roles` / `x-authentication-required` alone - before a rate limiter that partitions by user | every caller is one partition |
| the `application/problem+xml` writer (a specification with XML bodies) | problems are JSON only |

So a host that called `AddApiHandlersFromDomain()` + `MapEndpoints()` in 2.x should call `Use{Project}ApiMiddleware()` +
`Map{Project}ApiEndpoints()` instead of `MapEndpoints()`, and `Add{Project}ApiServices()` **next to** the handler registration
instead of adding these one by one.
`Add{Project}ApiServices()` does not add the whole API: it registers the services the generated endpoints rely on, chosen
from the specification and the marker (the rows above), much like Aspire's `AddServiceDefaults()`. The handlers come
from their own registration, the endpoints from `Map{Project}ApiEndpoints()`.
`Add{Project}ApiServices()` registers no handler: the handler project's own `AddApiHandlersFrom{HandlerProject}()` (named
after the last part of its assembly name - `Contoso.Api.Domain` gives `AddApiHandlersFromDomain()`) stays. The
extensions are in the `{root}.Generated.Extensions` namespace.

`{Project}` is the API's name: the namespace's last segment that names it - a trailing `Contracts`, `Api` or `Server`
is skipped, so `Contoso.IoT.Nexus.Api.Contracts` gives `AddNexusApiServices()` / `UseNexusApiMiddleware()` / `MapNexusApiEndpoints()` - or the server marker's
`apiName` (see [[Marker Files]]).

**`Use{Project}ApiMiddleware()` adds the middleware where it is called; `Map{Project}ApiEndpoints()` maps the endpoints and adds
none** - it throws an `InvalidOperationException` at startup when `Use{Project}ApiMiddleware()` was not called first. The middleware comes in this order: the error handler first (so it also catches what authentication and the
rate limiter throw), status code pages, the host's own middleware from `AfterErrorHandling`, the rate limiter and
authentication and authorization (authentication first when a rate-limit policy partitions by user), and the output
cache. The usual host calls the two and puts its own middleware - CORS, HSTS, HTTPS redirection - in with
`AfterErrorHandling`:

```csharp
app.UsePetStoreApiMiddleware(options => options.AfterErrorHandling = pipeline => pipeline.UseCors());
app.MapPetStoreApiEndpoints();
```

There, what the host's middleware throws is a ProblemDetails 500, what it answers empty gets a ProblemDetails body, and
CORS runs before authentication as ASP.NET requires.

Every middleware has a switch of its own - `UseGlobalErrorHandler` (with Atc.Rest.MinimalApi) or
`UseExceptionHandler` (without), `UseStatusCodePages`, `UseRateLimiter`, `UseAuthentication`, `UseAuthorization`,
`UseOutputCache` - for a host that adds that one itself. A switch exists only when the specification declares
the feature (`UseRateLimiter` with `x-ratelimit-*`, `UseAuthentication` / `UseAuthorization` when an operation
requires a caller, `UseOutputCache` with `x-cache-type: output`); its doc comment says why it was generated. The same
goes for `ApiServiceOptions` (`UseRateLimiting`, `UseSecurity`, `UseVersioning`, `UseOutputCaching`).

A host that orders its own pipeline (its own error handler outermost, then status code pages, CORS, authentication,
authorization - a host that adds authentication only in some environments must) has two ways:

- Keep its own middleware and call `Use{Project}ApiMiddleware()` after its `UseAuthorization()` with what it adds itself turned
  off (set the switches your specification has). The generator then adds only what the specification knows - the
  rate limiter and the output cache - at that spot:

  ```csharp
  app.UsePetStoreApiMiddleware(options =>
  {
      options.UseGlobalErrorHandler = false;   // UseExceptionHandler = false without Atc.Rest.MinimalApi
      options.UseStatusCodePages = false;
      options.UseAuthentication = false;
      options.UseAuthorization = false;
  });
  app.MapPetStoreApiEndpoints();
  ```

- Or not call `Use{Project}ApiMiddleware()` at all and add every middleware itself - `UseRateLimiter()` and `UseOutputCache()`
  too when the specification declares rate limits or output caching - then `Map{Project}ApiEndpoints(requireUse: false)`,
  which skips the check that `Use{Project}ApiMiddleware()` ran.

A host that keeps `MapEndpoints()` and calls `Add{Project}ApiServices()` for the services only is the second way; the table
above is then what it wires itself.

> ⚠️ A host that still calls `app.MapEndpoints()` alone gets none of the above. The least it has to add itself:
>
> ```csharp
> builder.Services.AddProblemDetails();
> // ...
> if (!app.Environment.IsDevelopment())
> {
>     app.UseExceptionHandler();   // an unhandled exception is a 500 ProblemDetails, not an empty 500
> }
>
> app.UseStatusCodePages();        // before the endpoints
> ```
>
> `UseExceptionHandler` goes outside Development only: it would otherwise sit inside the developer exception page
> the builder adds in Development and answer first, with the same bare 500 ProblemDetails - and nothing would say
> what went wrong.
>
> That host has neither the ValidationFilter nor the global error handler, and the test-suite report's
> *MapEndpoints host* tabs show exactly what that costs against the same specification and clients:
>
> - **Nothing validates a request.** A constraint - a `[MaxLength]`, a `[Range]`, a pattern - is not checked: the
>   value reaches the handler. What the generated code checks itself, it checks on this host too:
>   - a required query, header or cookie parameter that is not sent is a 400 `ValidationProblemDetails` naming it
>     (`errors.{name}`: `The {name} field is required.`), like a value that does not parse and a required form
>     field that is missing;
>   - a JSON body that leaves a required property out is rejected: on this host the generated models carry
>     `[JsonRequired]`, so the framework's JSON reader refuses it - a 400 ProblemDetails from the host wiring, which
>     names no property (with the ValidationFilter it is a `ValidationProblemDetails` naming it).
>
>   .NET 10's `builder.Services.AddValidation()` does not change that: the framework's validation takes its
>   metadata from its own source generator, which does not see the models and the `Map*` calls this generator
>   writes, so a body that breaks a constraint still reaches the handler (a package test pins it). To have the
>   constraints checked, reference Atc.Rest.MinimalApi - the generated endpoints then carry its ValidationFilter.
> - **No exception → status mapping.** With `UseExceptionHandler` every unhandled exception is a 500 ProblemDetails
>   with no `detail` outside Development - an `ArgumentException` is not a 400 here, a `TimeoutException` not a 504;
>   in Development the developer exception page names the exception. Without `UseExceptionHandler` it is a 500 with
>   an empty body.
>
> Everything else is the same: the generated factories, the host wiring's ProblemDetails for an error without a body,
> the framework's 400/404/405, and what every generated client reads.

### Exception → status mapping (`Atc.Rest.MinimalApi` 3.0)

| Exception thrown by handler code | Status |
|---|---|
| `ArgumentException`, validation exceptions | 400 |
| `BadHttpRequestException` | its own `StatusCode` (e.g. 413) |
| `NotImplementedException` | 501 |
| `TimeoutException`, `OperationCanceledException` | 504 |
| everything else - including `InvalidOperationException`, `UnauthorizedAccessException`, `ArgumentNullException` | 500 |

Map your own domain exceptions in the error-handling options:

```csharp
app.UsePetStoreApiMiddleware(options => options.ConfigureErrorHandling = errors =>
    errors.MapException<ItemConflictException>(HttpStatusCode.Conflict));
```

---

## ✍️ Declaring error responses

| You want | Declare |
|---|---|
| The default: a ProblemDetails with a message | nothing - just `description` |
| To document the ProblemDetails in the OpenAPI document | `application/problem+json` with a schema named `ProblemDetails` |
| Your own error model | `application/json` (or any `+json`) with that schema |

Reusable responses work, including `$ref: '#/components/responses/…'`:

```yaml
components:
  responses:
    Problem:
      description: Problem
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/ProblemDetails'
paths:
  /items/{id}:
    put:
      responses:
        '204': { description: No Content }
        '404': { $ref: '#/components/responses/Problem' }
        '422': { $ref: '#/components/responses/Problem' }
```

> ℹ️ A schema named `ProblemDetails` or `ValidationProblemDetails` is never generated as a model: the server
> binds the name to `Microsoft.AspNetCore.Mvc`, the `EndpointPerOperation` client to its built-in type
> (`ATC_API_SCH021` when the schema has a property that type drops; RFC 9457's shape is not reported). A
> `TypedClient` generates it.

An **inline** error schema is generated as `{Operation}{Status}Error` (e.g. `GetItemNotFoundError`), so it never
collides with the inline success model (`{Operation}Response`).

---

## 📑 Endpoint metadata / OpenAPI document

The generated `.Produces…` calls describe exactly what the factories write, so a runtime OpenAPI document
(Microsoft.AspNetCore.OpenApi, Swashbuckle, Scalar) matches the wire:

| Declared | Metadata |
|---|---|
| nothing (400) | `.ProducesValidationProblem()` |
| nothing / `ProblemDetails` | `.ProducesProblem(StatusCodes.Status404NotFound)` |
| a model `T` | `.Produces<T>(StatusCodes.Status409Conflict, contentType: "application/json")` |
| a string | `.Produces<string>(…, contentType: "text/plain")` |
| `default` | described under 500 |

Status codes without a `StatusCodes` constant (425, 499, …) are emitted as numbers.

---

## 🔌 C# client

### `EndpointPerOperation`

Each error status is registered with the same rules as the server, so a client generated from a specification
parses what a server generated from it writes:

- declared `ProblemDetails` / `ValidationProblemDetails` → the built-in types;
- a declared model / string / text → that type, under any `+json` or text media type;
- **nothing declared → `errorResponseFormat`** decides (the only place it applies).

```csharp
var result = await endpoint.ExecuteAsync(parameters, cancellationToken: ct);
if (result.IsUnprocessableEntity)
{
    var problem = result.UnprocessableEntityContent; // ProblemDetails
    logger.LogWarning("Rejected: {Detail}", problem.Detail);
}
```

**Any refusal, whatever its status.** Code that shows why a request was refused does not need to know which statuses
the operation declares: `result.Problem` is the `ProblemDetails` of every status that is not a success - read from the
body, or made from a text body or the status alone - and `result.ValidationProblem` is the same problem when it carries
field errors. Both are null for a success, and for an error answered with a declared model of another kind.

```csharp
if (result.ValidationProblem is { Errors.Count: > 0 } validation)
{
    ShowFieldErrors(validation.Errors);
}
else if (result.Problem is { } problem)
{
    ShowMessage(problem.Detail ?? problem.Title ?? result.StatusCode.ToString());
}
```

Every operation's result interface extends the generated `IEndpointResult` (in `{Project}.Generated`), which has
`Problem` and `ValidationProblem` - so one helper serves every operation:

```csharp
public static string Reason(IEndpointResult result, HttpStatusCode status)
    => result.ValidationProblem is { Errors.Count: > 0 } validation
        ? string.Join(Environment.NewLine, validation.Errors.SelectMany(e => e.Value))
        : result.Problem?.Detail ?? result.Problem?.Title ?? status.ToString();

// From the base type too: every generated result class is one
if (response is IEndpointResult result) { … }
```

The `ProblemDetails` and `ValidationProblemDetails` accessors never throw for an unexpected body: a plain-text or
JSON-string body becomes the `Detail` (unquoted), an empty or whitespace-only body a ProblemDetails with just status
and title.

A **string** accessor (a declared string / text, or `PlainText` / `PlainTextOnly`) gives the body as a string - and
for an `application/problem+json` body (the host wiring's ProblemDetails when the handler sent no body, or any RFC
9457 error) its message: the `detail`, else the `title`. It never throws; the raw JSON stays in `result.Content`.

`result.Content` holds the raw error body for **every** media type - also `application/xml` or
`application/octet-stream`, which Atc.Rest.Client keeps as bytes; the generated client turns such an error body into
text (by the Content-Type charset, else UTF-8), so the typed accessors read it too. Two XML bodies are read into
types instead: an `application/problem+xml` error into the `ProblemDetails` / `ValidationProblemDetails` accessors,
and a declared XML error model into its model (see [[Working with XML]]).

A **model** accessor (a declared error model, or the custom one) never throws for a body of another shape either: the
properties the body shares with the model are filled, the rest stay `null` (or their default), and a body that is no
JSON object - a proxy's page, XML - gives an empty model. Check `result.Content` for what was actually sent.

| `errorResponseFormat` | Use it for |
|---|---|
| `ProblemDetails` (default) | APIs generated by this project, and any RFC 9457 API |
| `PlainText`, `PlainTextOnly`, `Custom` | third-party APIs whose undeclared errors really are text or one custom model |

**The validation 400.** The ValidationFilter answers an invalid request with a `ValidationProblemDetails`
(`application/problem+json`) whatever the specification declares for 400. The client keeps its field errors typed
when the 400 is a ProblemDetails - nothing declared, or a declared `ProblemDetails`: `BadRequestContent` is then a
`ValidationProblemDetails` (a `ProblemDetails` subtype), so `result.BadRequestContent is ValidationProblemDetails
{ Errors: var errors }` works. A specification that declares its **own model** for 400 (or `errorResponseFormat:
Custom`) gets that type in `BadRequestContent`, and the field errors next to it in `BadRequestValidationErrors` -
`null` when the body has none:

```csharp
if (result.IsBadRequest)
{
    ApiProblem problem = result.BadRequestContent;                  // the declared model, as declared
    if (result.BadRequestValidationErrors is { } errors)            // the ValidationFilter's field errors
    {
        foreach (var (field, messages) in errors) { /* "name": ["The name field is required."] */ }
    }
}
```

A 400 declared as a **string** gets the title as that string; its field errors are only in `result.Content`. The
TypeScript clients always expose them as `ValidationError.errors`.

The format applies to the statuses the specification lists **without** a body. A status the client **adds by itself** (400/404/409/500/504 and, for secured or rate-limited operations,
401/403/429 - because the framework writes those as a ProblemDetails) is read as `ProblemDetails`
(`ValidationProblemDetails` for 400) in every format except `Custom`, which reads it as the custom model. When the
operation declares a `default` response, a body that is not `application/problem+json` on such a status is the
`default` body in every format - see [the `default` response](#the-default-response) below.

> ⚠️ `Custom` assumes every undeclared error body **is** your model. A body of another shape fills only the
> properties it shares with your model (a ProblemDetails fills e.g. `status`, never `detail`), and a body that is no
> JSON object leaves every property `null` - no exception. The raw body is always available as `result.Content`.

#### The `default` response

A `default` response covers every error status the operation does not list. The result gets
`IsDefaultError` and `DefaultErrorContent`, typed from the `default` schema (since 3.0):

```yaml
responses:
  '200': { ... }
  default:
    description: Unexpected error
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Error'
```

```csharp
var result = await endpoint.ExecuteAsync(parameters, cancellationToken: ct);
if (result.IsDefaultError)
{
    Error error = result.DefaultErrorContent; // any other status, e.g. 418, 503 - or 500 from Error(...)
    logger.LogWarning("{Status}: {Message}", result.StatusCode, error.Message);
}
```

The client adds some statuses by itself (400 validation, 401/403 with security, 404, 429 with rate
limiting, 500, 504), because the framework writes those as a ProblemDetails. The handler's
`Error(body, statusCode)` can write the same statuses with the `default` body - `Error(body)` is a 500. How
the client tells them apart depends on the `default` schema:

| `default` declares | A generator-added status (400/401/403/404/429/500/504) is read as |
|--------------------|-------------------------------------------------------------------------|
| a model / string / text under `application/json` or `text/*` | by media type: an `application/problem+json` body is the framework's ProblemDetails (with `errorResponseFormat: Custom`, the custom model), anything else is the `default` body |
| a problem model of its own under `application/problem+json` (e.g. `ApiProblem`) | the `default` body: the media type cannot tell it from the framework's ProblemDetails |
| the same type the client registers (e.g. `ProblemDetails` for 404) | that type, which is both |
| `ProblemDetails`, for the validation 400 | a `ValidationProblemDetails` (with `errors`), as in v2 - `IsBadRequest`, not `IsDefaultError` |

`errorResponseFormat` does not change this: with `Custom`, a generator-added status carries the custom model
instead of a ProblemDetails, and the same media-type rule applies - a declared `default` body is never read into
the custom model.

In every case the status accessors stay usable: `IsNotFound` is still true on a 404 read as the `default`
body, and `NotFoundContent` (a `ProblemDetails` / `ValidationProblemDetails`) then reads the raw body again
as a ProblemDetails instead of throwing. So a 404 answered with the `default` body is both `IsDefaultError`
and `IsNotFound` - check `IsDefaultError` first when the `default` body is what the handler writes.

```csharp
if (result.IsDefaultError)
{
    var error = result.DefaultErrorContent;  // the default model - also on a 404 from Error(body, 404)
}
else if (result.IsNotFound)
{
    var problem = result.NotFoundContent;    // the framework's ProblemDetails
}
```

`IsDefaultError` is only true when the body was read as the `default` model, so `DefaultErrorContent` never
throws when it is. An unlisted status with another body - for example an HTML 502 page from a proxy - is not
`IsDefaultError`: check `IsSuccess` / `StatusCode` and read the raw body from `result.Content`. (A `ProblemDetails`
default reads any body; the page then becomes the `Detail`.)

```csharp
if (result.IsDefaultError)
{
    Error error = result.DefaultErrorContent;
}
else if (!result.IsSuccess)
{
    logger.LogWarning("{Status}: {Body}", result.StatusCode, result.Content); // e.g. a proxy's error page
}
```

One limit of the `default` support:

- Streaming operations (`x-return-async-enumerable`, and downloads opted into `x-return-stream`) have no result
  class, so they get no `IsDefaultError`; their error body is in the response as before (a streamed download's
  declared error in `ErrorContentObject`). A file download has a result class with typed errors like any other
  operation (see [[Working with Files]]).

Before 3.0, `default` was not registered: an unlisted status left the raw body in `ContentObject`, and a 500
from `Error(body)` was read as an empty ProblemDetails.

### `TypedClient`

- `Throw` style: a non-success status throws the generated `ApiException` - an `HttpRequestException` - with the
  status, the **error body** (`Content`, and in the message), the response's `Headers` and `RetryAfter` - for every
  operation, GETs included.
- `Result` style: `EndpointResponse` with `IsSuccess = false` and the raw body in `Content` - for file downloads
  too, whose `ContentObject` is the `DownloadedFile` only on success.

---

## ✅ Statuses below 400

Every other status the specification declares follows RFC 9110 - in the server's factories, the endpoint metadata and
both clients:

| Declared | Server factory | C# client | TypeScript client |
|---|---|---|---|
| `1xx` | none - never a final response (RFC 9110 §15.2); **ATC_API_OPR030** warns | no `Is…` accessor | no arm |
| `200`, `201`, `202` | `Ok(T)`, `Created(T)`, `Accepted(T)` | `IsOk` / `OkContent`, … | `ok` / `created` / `accepted` with `data` |
| `203`, `206`, `207`, `208`, `226` with a body | `PartialContent(T response)` - the body with that status | `IsPartialContent` / `PartialContentContent` | `ok` with `data` |
| `204`, `205` | `NoContent()`, `ResetContent()` - never a body | `IsNoContent` / `IsResetContent` | `noContent` |
| `300` (with or without a body) | `MultipleChoices(T response)` / `MultipleChoices()` | `IsMultipleChoices` (+ `…Content`), **not** `IsSuccess` | `redirection` with `data` |
| `301`, `302`, `303`, `307`, `308` | `MovedPermanently(Uri location)`, `Found(…)`, `SeeOther(…)`, `TemporaryRedirect(…)`, `PermanentRedirect(…)` - the `Location` header, no body (a declared body is ignored) | followed by `HttpClient` (its default): the target's response; not followed (`AllowAutoRedirect = false`): `IsMovedPermanently`, … | followed by fetch / axios: the target's response (`ok`); not followed (`redirect: 'manual'`, `maxRedirects: 0`): `redirection` |
| `304` | `NotModified()` - never a body | `IsNotModified`, **not** `IsSuccess` | `notModified` |
| `305`, `306` | `UseProxy()`, `Unused()` | `Is…`, **not** `IsSuccess` | `redirection` |

```csharp
// A handler answering a declared 303 and a declared 206
return GetReportResult.SeeOther(new Uri($"/reports/{id}", UriKind.Relative));
return GetChunkResult.PartialContent(chunk);
```

- A 3xx is never read as an error: no ProblemDetails, no `errorResponseFormat`. In C#, `IsSuccess` stays
  2xx-only, as `HttpResponseMessage.IsSuccessStatusCode`; the TypedClient's `Throw` style throws for a 3xx it did
  not follow.
- Status names use the RFC names, not the `HttpStatusCode` aliases: 300 `MultipleChoices`, 301
  `MovedPermanently`, 302 `Found`, 303 `SeeOther`, 307 `TemporaryRedirect`.
- An operation declares one 2xx (ATC_API_OPR018); the TypedClient returns the body of whichever it is.
- A followed redirect ends in the target's `200`, a status the redirecting operation does not declare: in C# its
  body is in `Content` (no typed accessor), in TypeScript it is the `ok` arm's untyped `data`.

> 💡 The Showcase proves a 303 and a 304 live in Blazor, React (Fetch) and React (Axios): `POST /documents/{id}/copy`
> answers `CopyDocumentResult.SeeOther(...)` to the copy's summary, which the browser follows; the summary answers
> `GetDocumentSummaryResult.NotModified()` when the `If-None-Match` header (a generated header parameter) matches its
> `ETag`. The Playwright test checks the wire: the POST's 303, the followed GET, and the 304. See [[Showcase Demo]].

---

## 🔔 Webhooks

Webhook result factories are acknowledgements (`BadRequest()`, `NotFound()`, `StatusCode(…)`) without a body. With
the host wiring above, their error statuses reach the sender as ProblemDetails as well.

---

## 🟦 TypeScript client

The generated Fetch and Axios clients read error bodies with the same rules as the C# client, and every operation
returns a discriminated union - one arm per status the server can produce.

### `ApiError<TBody>`

```typescript
export class ApiError<TBody = unknown> extends Error {
  readonly status: number;
  readonly statusText: string;
  readonly body?: TBody;      // the parsed error body
  readonly type?: string;     // ProblemDetails fields, when the body is one
  readonly title?: string;
  readonly detail?: string;
  readonly instance?: string;
}
```

`body` is read from the response's **actual** `Content-Type`: JSON (`application/json`, `application/problem+json`,
any `+json`) is parsed, text (`text/*`, `application/xml`, any `+xml`) is kept as a string, and anything else -
`application/octet-stream`, no Content-Type, or a malformed JSON body - leaves it `undefined`, in Fetch and Axios
alike (the same text rule as for success bodies). An Axios download's error body is read the same way.
A JSON-string body (`"Item not found"`) becomes that string. In a client generated from a specification with XML, an
`application/problem+xml` body is read like a ProblemDetails (`message`, `ValidationError` field errors) and a
declared XML error model into that model (see [[Working with XML]]).

`message` follows one precedence - in Fetch, Axios and the hooks alike:

1. a string body, as-is;
2. the ProblemDetails `detail` (the handler's message);
3. `title`, then a `message` property;
4. the HTTP status text, then `HTTP {status}`.

The same rule is exported as `errorMessage(status, statusText, body)` for your own error displays.

### Result arms

```yaml
'404':
  description: Not Found
  content:
    application/json:
      schema:
        $ref: '#/components/schemas/Error'
'409':
  description: Conflict
```

```typescript
export type GetItemResult =
  | { status: 'ok'; data: Item; response: Response }
  | { status: 'badRequest'; error: ValidationError; response: Response }
  | { status: 'notFound'; error: ApiError<Error>; response: Response }   // typed from the declared body
  | { status: 'conflict'; error: ApiError; response: Response }          // nothing declared: a ProblemDetails
  | { status: 'clientError'; error: ApiError; response: Response }       // any other 4xx
  | { status: 'serverError'; error: ApiError; response: Response }       // any 5xx
  | { status: 'parseError'; error: Error; response: Response };
```

- 400, 401, 403, 404, 409, 422 and 429 get their own arm (`badRequest`, `unauthorized`, `forbidden`, `notFound`,
  `conflict`, `unprocessableEntity`, `tooManyRequests`) when declared, typed `ApiError<T>` when the specification
  declares a body. Any other declared status (402, 405, 418, 503, …) is reported through `clientError` / `serverError`.
- Arms the server produces on its own are added too, exactly like the server's endpoint metadata: `badRequest` for
  operations with parameters, `unauthorized` / `forbidden` for secured ones, `notFound` for
  `GET`/`PUT`/`PATCH`/`DELETE` with path parameters, `conflict` for `POST`/`PUT`, `tooManyRequests` for rate-limited ones.
- `clientError` catches any other 4xx and `serverError` any 5xx - an undeclared 4xx is never reported as a server error.
- **400 is always `badRequest`** with a `ValidationError`. Its `errors` holds the validation errors keyed by the
  field names the client sent (`name`, `lines[2].sku`), or `{}` when the 400 carries none.

```typescript
const result = await client.items.getItem(id);
switch (result.status) {
  case 'ok':
    return result.data;
  case 'badRequest':
    showFieldErrors(result.error.errors);           // Record<string, string[]>
    break;
  case 'notFound':
    toast(result.error.body?.code ?? 'Not found');  // ApiError<Error>
    break;
  default:
    if ('error' in result) {
      toast(result.error.message);                  // the ProblemDetails detail
    }
}
```

### Hooks (React Query / SWR)

The hooks unwrap the result and **rethrow the client's own `ApiError`**, so `query.error` keeps `status`, `body`
and the ProblemDetails fields:

```typescript
const { error } = useGetItem(id);
if (error instanceof ValidationError) {
  showFieldErrors(error.errors);
} else if (error) {
  console.warn(error.status, error.detail);
}
```

### Reading `Retry-After` from a browser

A 429 carries `Retry-After`, but a browser only exposes it to a cross-origin client when the server allows it -
this also lets the client's retry policy honor the back-off:

```csharp
builder.Services.AddCors(options => options.AddDefaultPolicy(policy => policy
    .WithOrigins("https://app.example.com")
    .WithExposedHeaders("Retry-After")));
```

> 🧪 The Showcase React apps (`Showcase.ReactApp.Fetch` / `.Axios`) show all of this live on the
> **Exception Testing** page: the exception table and an "Error Responses" panel that calls
> `POST /testing/error-responses/{status}` and displays the arm, `title`, `detail`, `errors` and `Retry-After`.
