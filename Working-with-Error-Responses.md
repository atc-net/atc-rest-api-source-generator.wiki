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
| a schema named `ProblemDetails` / `ValidationProblemDetails` (any JSON media type) | `NotFound(string? message = null)` **and** `NotFound(ProblemDetails problem)` | `application/problem+json` - ProblemDetails |
| any other JSON schema `T` (`application/json`, `application/problem+json`, `application/vnd.x+json`, …) | `NotFound(T? error = null)` | JSON of `T`, with the **declared** media type |
| `type: string` under a JSON media type | `NotFound(string? message = null)` | a JSON string (`"…"`) |
| `type: string` under `text/*` | `NotFound(string? message = null)` | raw text, with the declared media type |

The status code is always the response's status - also when the handler passes a `ProblemDetails` whose
`Status` says something else.

> 💡 "ProblemDetails" is decided by the schema **name**, never by its shape. A schema called `ApiProblem` with
> exactly the RFC fields is a plain model `T`.

### A few status codes keep their 2.x call shape

So existing handlers keep compiling:

| Status | Factory | Notes |
|---|---|---|
| 400 (nothing declared) | `BadRequest(ValidationProblemDetails? errors = null)` | written as a validation problem (`errors` dictionary) |
| 500, 504 (nothing declared) | `InternalServerError(ProblemDetails? error = null)` | the problem you pass, with the response status |
| 429 | `TooManyRequests(int? retryAfterSeconds = null, string? message = null)` | sets the `Retry-After` header |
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
public static CreateItemResult Conflict(ErrorResponse? error = null)
    => new(error is null
        ? TypedResults.StatusCode(409)
        : TypedResults.Json(error, contentType: "application/json", statusCode: 409));
```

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

With `Atc.Rest.MinimalApi` referenced, the generated `Add{Project}Api()` calls `services.AddProblemDetails()`
and `Map{Project}Api()` calls `app.UseStatusCodePages()` first in the pipeline. Together they give every error
response that has **no body** a ProblemDetails - framework 400/404/405, an empty `NotFound()`, a 401 from the
authentication handler.

Both are on by default and can be turned off:

```csharp
builder.Services.AddMyApi(options => options.UseProblemDetails = false);
app.MapMyApi(options => options.UseStatusCodePages = false);
```

`UseStatusCodePages` is only applied when ProblemDetails is registered: on its own it writes `text/plain`.

> ⚠️ Without `Atc.Rest.MinimalApi` (you write `Program.cs` yourself), add the two lines yourself:
>
> ```csharp
> builder.Services.AddProblemDetails();
> // ...
> app.UseStatusCodePages();   // before the endpoints
> ```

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
app.MapMyApi(options => options.ConfigureErrorHandling = errors =>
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
> (`ATC_API_SCH021`). A `TypedClient` generates it.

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

The `ProblemDetails` and `ValidationProblemDetails` accessors never throw for an unexpected body: a plain-text or
JSON-string body becomes the `Detail` (unquoted), an empty body a ProblemDetails with just status and title.

| `errorResponseFormat` | Use it for |
|---|---|
| `ProblemDetails` (default) | APIs generated by this project, and any RFC 9457 API |
| `PlainText`, `PlainTextOnly`, `Custom` | third-party APIs whose undeclared errors really are text or one custom model |

> ⚠️ `Custom` assumes every undeclared error body **is** your model. A ProblemDetails deserializes into it with
> all fields `null` - no exception. The raw body is always available as `result.Content`.

> ℹ️ `default` responses are not registered (the client registers per status code); an otherwise undeclared
> status leaves the raw body in `ContentObject`.

### `TypedClient`

- `Throw` style: a non-success status throws `HttpRequestException` whose message contains the status and the
  **error body** - for every operation, GETs included.
- `Result` style: `EndpointResponse` with `IsSuccess = false` and the raw body in `Content`.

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
any `+json`) is parsed, `text/*` is kept as a string, and anything else (or a malformed body) leaves it `undefined`.
A JSON-string body (`"Item not found"`) becomes that string.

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

- A declared error status gets its own arm, typed `ApiError<T>` when the specification declares a body.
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
