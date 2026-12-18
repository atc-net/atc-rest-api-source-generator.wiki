# 📝 Working with OpenAPI

This guide shows how to write OpenAPI YAML specifications that work well with the source generator, with examples of what code gets generated.

## 📑 Table of Contents

- [Validation Modes](#-validation-modes)
- [Servers Base Path](#-servers-base-path)
- [Security](#-security)
- [Basic Patterns](#-basic-patterns)
- [HTTP QUERY and Custom Verbs (OpenAPI 3.2)](#-http-query-and-custom-verbs-openapi-32)
- [Response Patterns](#-response-patterns)
- [File Operations](#-file-operations)
- [Advanced Types](#-advanced-types)
- [Property Behaviors](#️-property-behaviors)
- [Type-Safe Result Pattern](#-type-safe-result-pattern)
- [Standard vs Strict Mode](#️-standard-vs-strict-mode)
- [Quick Reference](#-quick-reference)

---

## ✅ Validation Modes

Configure validation in your marker file:

```json
{
  "validateSpecificationStrategy": "Standard"
}
```

| Mode       | Description                                                 |
|------------|-------------------------------------------------------------|
| `None`     | ⏭️ Only what the generated code needs: references that resolve, path templates and placeholders, parameters it can bind, types it can write, a document with operations |
| `Standard` | 📋 `None` + the OpenAPI reader's errors and warnings, and the rules of the features in use (rate limits, retries, streaming, `mutualTLS`, discriminators); a missing `operationId` is a warning |
| `Strict`   | 🔒 **(Default)** `Standard` + the style and completeness rules: naming, security, schemas, operations, servers, webhooks, and the version-migration rules (`VER`); a missing `operationId` is an error |

> 💡 **Tip**: Start with `Standard` for existing APIs, use `Strict` for new APIs to enforce best practices.

---

## 🌐 Servers Base Path

The generator can extract the base path from your OpenAPI `servers` section and prepend it to all generated routes and URLs.

### 📄 OpenAPI YAML

```yaml
openapi: "3.1.0"
info:
  title: My API
  version: 1.0.0
servers:
  - url: /api/v1
    description: API version 1.0
paths:
  /pets:
    get:
      operationId: listPets
      # ...
```

### ⚙️ Generated Server Code

With `useServersBasePath: true` (default):

```csharp
var pets = app
    .MapGroup("/api/v1/pets")    // Base path prepended!
    .WithTags("Pets");
```

With `useServersBasePath: false`:

```csharp
var pets = app
    .MapGroup("/pets")            // Just the path from OpenAPI
    .WithTags("Pets");
```

### 📱 Generated Client Code

With `useServersBasePath: true` (default):

```csharp
public async Task<Pet[]?> ListPetsAsync(CancellationToken ct = default)
{
    var url = "/api/v1/pets";     // Base path prepended!
    // ...
}
```

### 📋 Configuration

Control this behavior in your marker files:

**Server (`.atc-rest-api-server`):**

```json
{
  "useServersBasePath": true
}
```

**Client (`.atc-rest-api-client`):**

```json
{
  "useServersBasePath": true
}
```

### 💡 When to Use

| Scenario                       | `useServersBasePath` | Reason                            |
|--------------------------------|----------------------|-----------------------------------|
| API versioned in URL path      | `true`               | Routes include `/api/v1/` prefix  |
| Single version API             | `true` or `false`    | Personal preference               |
| Client uses different base URL | `false`              | Avoid duplicate prefixes          |
| Legacy compatibility           | `false`              | Preserve existing route structure |

### 🔗 URL Formats Supported

The generator extracts the path from various `servers.url` formats:

| `servers.url`                     | Extracted Path |
|-----------------------------------|----------------|
| `/api/v1`                         | `/api/v1`      |
| `http://example.com/api/v1`       | `/api/v1`      |
| `https://api.example.com/v2/beta` | `/v2/beta`     |
| `http://localhost:5000/`          | *(none)*       |
| `http://localhost:5000`           | *(none)*       |

---

## 🔒 Security

The generator supports comprehensive security configuration:

| Approach             | Use Case                    |
|----------------------|-----------------------------|
| **Standard OpenAPI** | OAuth2 scopes, JWT, API Key |
| **ATC Extensions**   | Role-based authorization    |

**🔑 Quick Example - JWT with Role-Based Auth:**

```yaml
# Document-level: all endpoints require JWT
security:
  - jwt: []

# ATC Extensions for roles
x-authorize-roles:
  - admin
  - manager
  - user

components:
  securitySchemes:
    jwt:
      type: http
      scheme: bearer
      bearerFormat: JWT

paths:
  /health:
    get:
      operationId: getHealth
      security: []  # Public override
      responses:
        '200':
          description: OK

  /admin/settings:
    x-authentication-required: true
    x-authorize-roles:
      - admin
    get:
      operationId: getAdminSettings
      responses:
        '200':
          description: OK
```

**⚙️ Generated Code:**

```csharp
// Public endpoint
health.MapGet("/", GetHealth).AllowAnonymous();

// Admin-only endpoint
admin.MapGet("/", GetAdminSettings)
    .RequireAuthorization(policy => policy.RequireRole("admin"));
```

See [[Working with Security]] for complete documentation.

---

## 🎯 Basic Patterns

### 📦 Return 200 - Single Item

Get a single resource by ID.

**📄 OpenAPI YAML:**

```yaml
paths:
  /pets/{petId}:
    get:
      operationId: getPetById        # -> IGetPetByIdHandler
      summary: Get a pet by ID
      parameters:
        - name: petId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: A single pet
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
        '404':
          description: Pet not found
```

**⚙️ Generated Code:**

```csharp
// Parameters: a record, one property per parameter, bound from where `in` says
public sealed record GetPetByIdParameters(
    [property: FromRoute(Name = "petId"), Required, Display(Name = "petId")] long PetId);

// Handler interface - you implement it
public interface IGetPetByIdHandler
{
    Task<GetPetByIdResult> ExecuteAsync(
        GetPetByIdParameters parameters,
        CancellationToken cancellationToken = default);
}

// Result: factory methods for the declared responses only (abridged)
public sealed class GetPetByIdResult : IResult, INestedHttpResult, IStatusCodeHttpResult, IValueHttpResult, IApiResult
{
    private GetPetByIdResult(IResult innerResult) { ... }   // no other way to make one

    public IResult Result { get; }                           // the ASP.NET Core result it writes
    public int? StatusCode { get; }                          // what a handler test asserts: 200, 404
    public object? Value { get; }                            // the Pet, or the problem
    public ProblemDetails? Problem { get; }                  // the problem of a refusal, else null
    public string? Location { get; }                         // the Location header it writes, else null
    public IReadOnlyDictionary<string, string> Headers { get; }  // every header it writes: declared, Location, Retry-After

    public static GetPetByIdResult Ok(Pet response) => ...
    public static GetPetByIdResult NotFound(string? message = null) => ...   // a ProblemDetails, `detail` = message

    public static implicit operator GetPetByIdResult(Pet response)
        => Ok(response);
}
```

In a test, build the parameters with the constructor: `new GetPetByIdParameters(PetId: 1)`.

### 📋 Return 200 - List of Items

Get a collection of resources.

**📄 OpenAPI YAML:**

```yaml
paths:
  /pets:
    get:
      operationId: listPets           # -> IListPetsHandler
      summary: List all pets
      parameters:
        - name: limit
          in: query
          description: Maximum number of pets to return
          schema:
            type: integer
            maximum: 100
      responses:
        '200':
          description: A list of pets
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Pet'
```

**⚙️ Generated Code:**

```csharp
// Parameters with validation
public class ListPetsParameters
{
    [FromQuery(Name = "limit")]
    [Range(long.MinValue, 100)]        // From maximum: 100
    public int? Limit { get; set; }
}
```

### 📄 Return 200 - Paginated List

Use `allOf` composition for generic pagination.

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    # Generic pagination wrapper
    PaginatedResult:
      title: PaginatedResult
      type: object
      properties:
        pageSize:
          type: integer
        pageIndex:
          type: integer
        totalCount:
          type: integer
        totalPages:
          type: integer
        results:
          type: array
          items: {}      # Empty items = generic T[]

    # Specific paginated type using allOf
    PaginatedAccounts:
      title: PaginatedAccounts
      allOf:
        - $ref: '#/components/schemas/PaginatedResult'
        - type: object
          properties:
            results:
              type: array
              items:
                $ref: '#/components/schemas/Account'
```

**⚙️ Generated Code:**

```csharp
// Generic pagination record
public record PaginatedResult<T>(
    int PageSize,
    int PageIndex,
    int TotalCount,
    int TotalPages,
    T[] Results);
```

> 💡 **Supported Pagination Property Names**: The generator recognizes these property names for the pagination array, in any case: `items`, `results`, `data`, `records`, `values`, `content`. Use any of these with `items: {}` to create a generic `T[]` property; the server, both C# clients and the TypeScript client then type a page `allOf: [PaginatedResult, { content: Account[] }]` as `PaginatedResult<Account>`, whichever of the names it uses. The base's name starts with `PaginatedResult`, `PaginationResult` or `PagedResult`.

> 💡 **A named page.** A component can extend the generic page: `AccountPage: allOf [PaginatedResult, { results: Account[] }]` generates `record AccountPage(...) : PaginatedResult<Account>(...)`. An inline `allOf` over a base that has no untyped array of its own is not a generic page; it becomes one model named after the operation (`ListItemPagesResponse`) with the properties of every part.

### 🌊 Return 200 - IAsyncEnumerable Streaming

Stream large datasets efficiently.

> 💡 A stream, a SignalR hub, webhooks or polling - which one fits? See [[Working with Server Push]].

**📄 OpenAPI YAML:**

```yaml
paths:
  /accounts/stream:
    get:
      operationId: listAccountsAsAsyncEnumerable
      summary: Stream accounts
      x-return-async-enumerable: true    # ✨ Magic extension!
      responses:
        '200':
          description: Stream of accounts
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Account'
```

**⚙️ Generated Code:**

```csharp
// The handler returns the items through its result: ListAccountsAsAsyncEnumerableResult.Ok(IAsyncEnumerable<Account>)
public interface IListAccountsAsAsyncEnumerableHandler
{
    Task<ListAccountsAsAsyncEnumerableResult> ExecuteAsync(
        CancellationToken cancellationToken = default);
}
```

> 💡 **What the schema means on a streamed operation.** An array schema streams its items. Any other schema is the element itself: `x-return-async-enumerable` on a response that is an object (a page, say) streams a sequence of that object, on the server and in every client. Under a streaming media type (`text/event-stream`, `application/jsonl`, `application/json-seq`, `multipart/mixed`) the `schema` is that framing's element, so Server-Sent Events can be declared without OpenAPI 3.2's `itemSchema`. For Server-Sent Events, JSON Lines and JSON Text Sequences the media type alone declares the stream - `x-return-async-enumerable` is optional there (`multipart/mixed` and a JSON array still need it). A request body in JSON Lines or a JSON Text Sequence is streamed too - see [[Working with JSON Lines]]:
>
> ```yaml
> x-return-async-enumerable: true    # optional for text/event-stream
> responses:
>   '200':
>     description: Events
>     content:
>       text/event-stream:
>         schema:
>           $ref: '#/components/schemas/OrderStatusUpdate'
> ```
>
> 📡 **What the clients read from an event stream.** The item event is the unnamed one (and `message`, which is the
> same by the standard) - what a browser's `EventSource.onmessage` receives. Read past: comments (`: keep-alive`),
> events without data, and every other *named* event (a heartbeat such as `event: ping`, a control frame such as
> `event: error` with `{"message":"…"}`). An item event whose data is no JSON fails the stream. When an API sends its
> items as named events, name them with `x-sse-item-events` on the operation; those are items too, by their exact
> name:
>
> ```yaml
> get:
>   operationId: listOrderUpdates
>   x-sse-item-events: [update]        # one name, or a list
>   responses:
>     '200':
>       description: Events
>       content:
>         text/event-stream:
>           schema:
>             $ref: '#/components/schemas/OrderStatusUpdate'
> ```
>
> ✍️ **What the server writes.** A handler of an event-stream operation returns the items, and each is one event:
> `{Operation}Result.Ok(items)`. To set what an event says besides its data - the id a client sends back as
> `Last-Event-ID`, a name, the retry time - return the events themselves: the result has a second factory that takes
> `IAsyncEnumerable<SseItem<T>>` (`System.Net.ServerSentEvents`).
>
> ```csharp
> yield return new SseItem<PriceTick>(tick) { EventId = tick.Sequence.ToString(CultureInfo.InvariantCulture) };
> ```
>
> Declare the `Last-Event-ID` header parameter on the operation: the EndpointPerOperation client then gets
> `ReadResumingAsync`, which reads the items across reconnects - sending the id of the last event read, waiting the
> server's `retry:` - until the server answers 204 or a 4xx, or a followed redirect lands on a page (see
> [Resuming an event stream](Working-with-CSharp-Client#-consuming-streaming-responses-iasyncenumerablet)). The
> TypeScript clients tell the id per item (`onEvent`), for a caller that calls again with it. A `multipart/mixed` stream whose `Content-Type` names no `boundary` is
> an error (C#: `InvalidDataException`), not an empty stream; a part needs no headers of its own.
>
> 🫀 **A long-lived event stream** needs three things besides its items, and the Showcase's `listLivePriceEvents`
> (`ListLivePriceEventsHandler`, `LivePriceFeed`) does all three:
>
> - **The headers go out with the first item, or after a second.** The generated result sends the status and the
>   headers (and a declared header such as `X-Events-Missed`) with the first item, in every stream format - or, when
>   the first item takes longer than `SequentialStreamWriter.FirstItemWait` (one second by default, a settable static
>   in `{root}.Generated.Streaming`), without it: a client waits for the headers, and its timeouts count until they
>   come, so a quiet stream must not hold them back. A stream that throws before its first item within that time is
>   answered with a problem (a 500, or the status the exception is mapped to); once the headers are sent, an
>   exception cuts the body off and the client sees it while it reads. Check a request's input before the handler
>   returns the stream.
> - **A heartbeat.** A proxy or load balancer closes a connection that is quiet for a while (often 60 seconds or less), so
>   send something well within that - every 15 seconds is common. The event writer (`TypedResults.ServerSentEvents`,
>   `SseFormatter`) writes items only and has no comment line (`: keep-alive`), so the heartbeat is a named event:
>   `new SseItem<T>(default!, "ping")`. Every generated client reads a named event past, so the callers never see it;
>   give it no id, so it does not move the client's `Last-Event-ID`. The handler waits for the next item and sends the
>   ping when that takes longer than the interval - the wait for the item goes on across pings, so none is missed.
> - **Replay.** The event id is the item's sequence. Keep a bounded buffer of the latest items; a client that sends
>   `Last-Event-ID` gets the items after it from the buffer, then the live ones - take the buffer's part and join the
>   live feed under one lock, so nothing comes twice or goes missing between them. When the id is older than the buffer,
>   the stream starts at the oldest item it still has and a declared response header says how many are gone
>   (`X-Events-Missed`); the client sees the gap in the ids as well.
> - **Fan-out.** One feed, a bounded queue (`Channel.CreateBounded`) per subscriber. A subscriber whose queue is full is
>   cut off - its stream ends as a dropped connection does, and it resumes from the buffer - so a slow reader never
>   holds up the feed or the other readers.
>
> 📐 **OpenAPI 3.2: `itemSchema`.** In a 3.2 document, declare a stream with `itemSchema` on the streaming media type,
> and nothing else: `itemSchema` alone makes the operation a stream on the server and in every client, without
> `x-return-async-enumerable`. `schema` + `x-return-async-enumerable` is the spelling for 3.0 and 3.1 documents, and
> keeps working in 3.2. Don't declare both `schema` and `itemSchema` on one media type: `itemSchema` describes each
> item, `schema` the whole body.
>
> ```yaml
> openapi: 3.2.0
> # ...
>       responses:
>         '200':
>           description: Events
>           content:
>             text/event-stream:
>               itemSchema:
>                 $ref: '#/components/schemas/OrderStatusUpdate'
> ```

### 📝 Return 200 - Plain Text / CSV / XML

For responses that carry a `text/plain`, `text/csv`, or `application/xml` body with a `type: string` schema, the generator treats the body as a raw `string` on both server and client — no JSON serialization is involved.

**📄 OpenAPI YAML:**

```yaml
paths:
  /reports/text:
    get:
      operationId: getTextReport      # -> IGetTextReportHandler
      summary: Get a plain text report
      responses:
        '200':
          description: Plain text report
          content:
            text/plain:               # also: text/csv, application/xml
              schema:
                type: string
```

**⚙️ Generated Server Code:**

```csharp
// Handler returns a string-shaped result
public interface IGetTextReportHandler
{
    Task<GetTextReportResult> ExecuteAsync(CancellationToken cancellationToken = default);
}

// Result class: Ok(string) emits TypedResults.Text with the declared media type
public sealed class GetTextReportResult : IResult
{
    public static GetTextReportResult Ok(string response)
        => new(TypedResults.Text(response, "text/plain"));

    // Implicit operator — `return "hello";` works from the handler
    public static implicit operator GetTextReportResult(string response)
        => Ok(response);
}

// Endpoint mapping declares the content type so OpenAPI/Swagger reflects it
reports
    .MapGet("text", GetTextReport)
    .Produces<string>(StatusCodes.Status200OK, contentType: "text/plain");
```

**📱 Generated C# Client (EndpointPerOperation):**

```csharp
// Uses AddSuccessTextResponse from Atc.Rest.Client — the body is read as a string,
// not parsed as JSON.
responseBuilder.AddSuccessTextResponse(HttpStatusCode.OK);
```

**🌐 Generated TypeScript Client:**

```typescript
async getTextReport(): Promise<ApiResult<string>> {
  return this.api.request<string>('GET', '/reports/text', {
    responseType: 'text',
  });
}
```

> 💡 **Tip**: This applies to any `text/*` media type plus `application/xml` with a `type: string` schema. An XML body whose schema is a component model is a **model**, mapped by the `xml` keyword - see [[Working with XML]]. Binary payloads (`application/octet-stream`, `application/pdf`, `image/*`, …) go through the file-download path - see [[Working with Files]].

### 📝 A Plain Text Request Body

A request body declared as `text/plain` (any `text/*` media type, or XML with a `type: string` schema) is text on every
side - no JSON. The server reads it by the charset of its `Content-Type` (UTF-8 when it names none); the clients send
the string as UTF-8.

**📄 OpenAPI YAML:**

```yaml
paths:
  /notes:
    post:
      operationId: createNote         # -> ICreateNoteHandler
      requestBody:
        required: true
        content:
          text/plain:
            schema:
              type: string
              minLength: 1
              maxLength: 500
      responses:
        '204':
          description: Created
```

**⚙️ Generated Server Code:**

```csharp
// The generated TextRequestBody reads the text (its BindAsync); the length and pattern attributes check the text
public sealed record CreateNoteParameters(
    [property: Required, ApiMinLength(1), ApiMaxLength(500)] TextRequestBody Request);

// The handler takes it as a string
string note = parameters.Request;     // or parameters.Request.Text

// The endpoint accepts the declared media type only
notes
    .MapPost("/", CreateNote)
    .WithRequestBodyProblems()
    .Accepts<string>("text/plain");
```

- An empty body is no body: a required one is a `400` (`The Request field is required.`), as an empty JSON string is.
- `minLength`, `maxLength` and `pattern` are a `400` naming `Request`.
- Another media type is a `415` (routing, by `Accepts`), and so is a charset the server does not know.

**📱 Generated C# Clients:**

```csharp
// EndpointPerOperation (Atc.Rest.Client's request builder)
requestBuilder.WithBinaryBody(new MemoryStream(Encoding.UTF8.GetBytes(parameters.Request)), "text/plain; charset=utf-8");

// TypedClient
var response = await httpClient.PostAsync(url, new StringContent(parameters.Request, Encoding.UTF8, "text/plain"), cancellationToken);
```

**🌐 Generated TypeScript Client:**

```typescript
async createNote(body: string, signal?: AbortSignal): Promise<CreateNoteResult> {
  return this.api.request<void>('POST', '/notes', {
    body: new Blob([body], { type: 'text/plain; charset=utf-8' }),   // sent as it is, not JSON.stringify
    contentType: 'text/plain; charset=utf-8',
    // ...
  });
}
```

> 💡 A webhook's text payload is read the same way (`TextRequestBody Payload`). A body offered as JSON **and** as text is
> JSON - the text alternative is not generated.

### ➕ POST with Request Body

**📄 OpenAPI YAML:**

```yaml
paths:
  /pets:
    post:
      operationId: createPet          # -> ICreatePetHandler
      summary: Create a new pet
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Pet'
      responses:
        '201':
          description: Pet created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
```

**⚙️ Generated Code:**

```csharp
// Parameters include request body as Request property
public sealed record CreatePetParameters(
    [property: Required] Pet Request);

// The model reads the body itself (a generated BindAsync): a JSON value that does not convert to its type
// (an invalid uuid or date) is a 400 naming it - "errors": { "birthDate": [...] } - where [FromBody] answers a
// bare 400 that names nothing
public partial record Pet
{
    public static async ValueTask<Pet?> BindAsync(HttpContext context, ParameterInfo parameter) { ... }
}
```

The endpoint declares what it reads (`.Accepts<Pet>("application/json")`), so ASP.NET Core's OpenAPI document
keeps the request body. The same reader reads a polymorphic (`oneOf`) body - its base record gets the `BindAsync` - and a
webhook payload; a JSON list body is the generated `JsonRequestBodyList<T>` (a `List<T>` with a `BindAsync`; keys
`[1].id`). A stream, a bare primitive, a dictionary and untyped JSON stay `[FromBody]`.

---

## 🔎 HTTP QUERY and Custom Verbs (OpenAPI 3.2)

OpenAPI 3.2 adds two things this generator supports today:

- a first-class **`query:`** path-item key for the IETF `QUERY` method
- an **`additionalOperations:`** map for custom verbs such as `LINK` / `UNLINK`

Declare the document as `openapi: "3.2.0"` and both are picked up automatically — no marker-file
configuration and no opt-in flag.

### 🤔 Why `QUERY` exists

`QUERY` is a **safe and idempotent** method that carries a **request body**. It is the standards-track
answer to a read whose criteria are too large for a URL, and it replaces the long-standing
"`POST` that is really a read" workaround.

The canonical case: **fetching 1000 records by id**.

1000 GUIDs serialised as `?id=<36 chars>&` is roughly **40 KB** of request line. Kestrel's default
`MaxRequestLineSize` is **8 KB**, so a `GET` is rejected with `414 URI Too Long` before it ever
reaches your handler. Raising that limit is not a real fix — proxies, CDNs and gateways impose their
own (often lower) caps, and the ids end up in every access log along the way.

With `QUERY` the criteria travel in the body, and the operation still reads as a read: caches,
clients and readers of your spec all know it does not mutate anything.

### 📄 OpenAPI YAML

```yaml
openapi: "3.2.0"

paths:
  /resources:
    get:
      operationId: listResources        # -> IListResourcesHandler
      summary: List resources
      tags:
        - resources
      responses:
        '200':
          description: A list of resources
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Resource'

    query:
      operationId: queryResources       # -> IQueryResourcesHandler
      summary: Query resources by id set
      tags:
        - resources
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ResourceQuery'
      responses:
        '200':
          description: Matching resources
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Resource'

    additionalOperations:
      LINK:
        operationId: linkResource       # -> ILinkResourceHandler
        summary: Link a resource (custom verb)
        tags:
          - resources
        responses:
          '204':
            description: Linked

components:
  schemas:
    Resource:
      type: object
      title: Resource
      required:
        - id
        - name
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string

    ResourceQuery:
      type: object
      title: ResourceQuery
      required:
        - ids
      properties:
        ids:
          type: array
          maxItems: 1000
          items:
            type: string
            format: uuid
```

> ⚠️ The request body schema **must** be a `$ref` to a component schema. An inline model is rejected
> by `ATC_API_OPR017`. This applies to every verb, not just `QUERY`.

### ⚙️ Generated Server Code

ASP.NET Core ships `MapGet` / `MapPost` / `MapPut` / `MapDelete` / `MapPatch` but has no `MapQuery`,
so non-standard verbs are registered through `MapMethods`:

```csharp
resources
    .MapMethods("/", new[] { "QUERY" }, QueryResources)
    .WithName(ApiOperations.QueryResources)
    .WithSummary("Query resources by id set")
    .Produces<List<Resource>>()
    .ProducesValidationProblem()
    .ProducesProblem(StatusCodes.Status500InternalServerError);

resources
    .MapMethods("/", new[] { "LINK" }, LinkResource)
    .WithName(ApiOperations.LinkResource)
    .Produces(StatusCodes.Status204NoContent);
```

The request body binds exactly as it does for `POST`:

```csharp
public sealed record QueryResourcesParameters(
    [property: FromBody, Required] ResourceQuery Request);
```

And you implement the usual handler interface:

```csharp
public sealed class QueryResourcesHandler : IQueryResourcesHandler
{
    public async Task<QueryResourcesResult> ExecuteAsync(
        QueryResourcesParameters parameters,
        CancellationToken cancellationToken = default)
    {
        var resources = await repository.GetByIdsAsync(parameters.Request.Ids, cancellationToken);
        return QueryResourcesResult.Ok(resources);
    }
}
```

### 🔌 Generated C# Client Code

Both client shapes emit a `QUERY` call site.

**EndpointPerOperation:**

```csharp
var requestBuilder = httpMessageFactory.FromTemplate("/resources");
requestBuilder.WithBody(parameters.Request);

using var requestMessage = requestBuilder.Build(HttpMethod.Query);
using var response = await client.SendAsync(requestMessage, cancellationToken);
```

**TypedClient:**

```csharp
using var requestMessage = new HttpRequestMessage(new HttpMethod("QUERY"), url);
requestMessage.Content = JsonContent.Create(parameters.Request, options: jsonSerializerOptions);

var response = await httpClient.SendAsync(requestMessage, cancellationToken);
```

### 🟦 Generated TypeScript Client Code

The Fetch and Axios clients both pass the verb through as a plain string, so `QUERY` needs no special
handling:

```typescript
/** Query resources by id set */
async queryResources(body: ResourceQuery): Promise<QueryResourcesResult> {
  return this.api.request<Resource[]>('QUERY', '/resources', {
    body,
  }) as Promise<QueryResourcesResult>;
}
```

Browsers allow `QUERY` in `fetch()` — only `CONNECT`, `TRACE` and `TRACK` are forbidden by the Fetch
standard.

### 🎪 A worked example you can run

`sample/Showcase` carries this exact scenario as a working feature: `QUERY /users` with a `UserQuery`
body of up to 1000 `format: uuid` ids, implemented in `QueryUsersHandler`. Running it and sending the
same 1000 ids both ways shows the difference plainly:

| Request | Result |
|---------|--------|
| `GET /api/v1/users?id=…` × 1000 | `414 URI Too Long` — a 41,731-byte query string |
| `QUERY /api/v1/users` with the ids in the body | `200 OK` — a 39,010-byte body |

### 🛡️ The build warns you before you hit this

Three rules fire under `Strict` validation, so these problems surface at build time rather than in
production. See [[Analyzer Rules]].

| Rule | Fires when |
|------|------------|
| `ATC_API_OPR027` | A `GET` declares an array query parameter with no `maxItems`, or one whose worst case exceeds the request-line limit — the `414` above, predicted from the spec. |
| `ATC_API_OPR028` | A `query:` operation declares no `requestBody`, which makes it a `GET` with a less widely understood verb. |
| `ATC_API_OPR029` | A `query:` operation declares a `201` or `409`, contradicting the safe/idempotent contract that lets callers and caches retry it freely. |

### 🔔 Webhooks honour the declared verb

A webhook declared with `query:`, or with a custom `additionalOperations` verb, is registered on that
verb. It used to fall back to `POST` silently. See [[Working with Webhooks]].

### ⚠️ Current limitations

`QUERY` works end-to-end for the server and all three client bodies, but a few surrounding features
are still verb-naive:

### ⚠️ Publish your source YAML, not the runtime `/openapi` document

This is the one that bites hardest, and it is not something the generator can fix.

`Microsoft.AspNetCore.OpenApi` — the `AddOpenApi()` / `MapOpenApi()` pair that publishes your app's
own document at `/openapi/v1.json` — emits at **OpenAPI 3.1.1**, which has no `query:` path-item key.
A `QUERY` endpoint is **silently dropped** from that document. So is a custom
`additionalOperations:` verb. There is no error and no warning.

Worse, the request schema survives. A minimal app with a `GET` and a `QUERY` on `/resources`
publishes this:

```jsonc
{
  "openapi": "3.1.1",
  "paths": {
    "/resources": {
      "get": { "operationId": "ListResources", /* ... */ }
      // the QUERY operation is simply absent
    }
  },
  "components": {
    "schemas": {
      // ...but its request schema is still here, referenced by nothing
      "ResourceQuery": { "type": "object", "properties": { "ids": { /* ... */ } } }
    }
  }
}
```

An orphaned schema is easy to skim past, so the omission can go unnoticed until a consumer of your
API asks where the endpoint went.

**Publish the source `.yaml` as your contract** for any API that uses `QUERY`. It is the only
artifact that describes the operation.

> ☁️ **Importing into Azure API Management?** APIM does not list OpenAPI 3.2 (nor 3.1.1) - it imports 3.0.x up to
> 3.0.3 and, import only, 3.1.0. What that means for `QUERY`, custom verbs and the other 3.2 constructs is on
> [FAQ and Troubleshooting](FAQ-and-Troubleshooting#-azure-api-management-the-import-fails-after-the-specification-moved-to-openapi-32).

### ⚠️ Other current limitations

| Area | Behaviour today |
|------|-----------------|
| Output caching (`x-cache-*`) | ASP.NET Core's output-cache middleware stores `GET`/`HEAD` responses only, and keys entries on the URL — so it could not tell two `QUERY` requests apart by body even if the verb were opted in. `ATC_API_CACHE001` warns about this at build time under `Strict` validation. Use `x-cache-type: hybrid` and cache inside the handler, keying on the request body yourself. See [Working with Caching](Working-with-Caching). |
| CORS | The generator emits no CORS configuration. `QUERY` is not a simple method, so browsers will send a preflight — your CORS policy must allow it (`Access-Control-Allow-Methods: QUERY`). |
| Streaming over `QUERY` | An `x-return-async-enumerable` response on a `query:` operation is buffered rather than streamed. The result is correct, just not incremental. |

> ✅ The React Query, SWR and MSW gaps that used to be listed here are fixed: a `query:` operation
> now produces a `useQuery` / `useSWR` hook with its body in the cache key, and non-standard verbs
> get a valid `http.all` MSW handler. See [[Working with TypeScript Client]].

See the [[Roadmap]] for the status of each.

---

## 📤 Response Patterns

### ✅ 201 Created Patterns

| Pattern             | When to Use                            | Best Practice            |
|---------------------|----------------------------------------|--------------------------|
| **Model in Body**   | Client needs the full created resource | ⭐ **Recommended**       |
| **Location Header** | Client only needs the URL              | Good for large resources |
| **URI in Body**     | Non-standard                           | ⚠️ Avoid                 |
| **Empty**           | Fire-and-forget                        | Use 202 Accepted instead |

### ✅ 201 with Model in Body (Best Practice)

```yaml
/items:
  post:
    operationId: createItem
    responses:
      '201':
        description: Item created
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Item'    # Returns the model
```

### ⬚ 204 No Content

Use for operations that succeed but have nothing to return.

```yaml
/items/{id}:
  delete:
    operationId: deleteItemById
    responses:
      '204':
        description: Item deleted              # No content
```

---

### 📨 Response headers

The headers a response declares are parameters of that response's factory: optional, typed, and after the parameters the factory already has.

```yaml
responses:
  '200':
    description: The summary
    headers:
      ETag:
        schema: { type: string }
      X-Rate-Limit:
        schema: { type: integer, format: int32 }
      Last-Modified:
        schema: { type: string, format: date-time }
    content:
      application/json:
        schema: { $ref: '#/components/schemas/Summary' }
  '304':
    description: Not modified
    headers:
      ETag:
        schema: { type: string }
```

```csharp
return GetSummaryResult.Ok(summary, eTag: etag, xRateLimit: 5000, lastModified: document.ChangedAt);
// ...
return GetSummaryResult.NotModified(eTag: etag);
```

| Header schema | Parameter | Written as |
|---------------|-----------|------------|
| `string` (and anything not listed here) | `string?` | the text |
| `integer` / `int64` | `int?` / `long?` | invariant digits |
| `number` / `float` | `double?` / `float?` | invariant, round-trip |
| `boolean` | `bool?` | `true` / `false` |
| `string`, `date-time` | `DateTimeOffset?` | RFC 3339 - or the HTTP date (`Tue, 13 Oct 2026 06:30:00 GMT`) for `Date`, `Expires`, `Last-Modified`, `Retry-After` and `Sunset` |
| `string`, `date` | `DateOnly?` | `yyyy-MM-dd` |
| `string`, `uuid` | `Guid?` | the usual 36 characters |
| `$ref` to a string enum | the enum (`Mode?`) | its value as the specification writes it (`slow-and-steady`, not the member name) |
| `$ref` to an integer enum | the enum (`Priority?`) | its number |
| an inline `enum` | an enum generated for the header, `{Operation}{Header}Header` (`GetStatusXLevelHeader?`) - next to the results on the server, next to the endpoint interfaces in the EndpointPerOperation client | as an enum above |
| `array` of the above | `IEnumerable<T>?` | the values joined by commas |
| `$ref` to an object whose properties are values of the above | the model (`Window?`) | OpenAPI's `simple` style: `start,1,end,5`, or with `explode: true` on the header `start=1,end=5`; a property without a value is left out |

An object header stays a `string?` - the text as sent - where the `simple` style cannot carry it or the model cannot be built from it: a property that is a list, another model or an inline enum, a property with a `default`, a composed object (`allOf` / `oneOf`), and an array of objects. The client reads an object header as `null` when a required property is missing or a property is not a value of its type.

- **Every header parameter is optional, also for a header the specification marks `required`.** A header that is not given is not written - a middleware may write it (a rate limiter, API versioning) - and the factory then returns the result it always did. A call that compiled before still compiles and means the same.
- **The name** is the header's in camel case (`X-Rate-Limit` is `xRateLimit`, `ETag` is `eTag`); one that is taken by another parameter of the factory gets `Header` appended (`messageHeader`).
- **Not a parameter:** `Content-Type` and `Content-Length` (the body's own), and a header the factory already writes from a parameter it has (`Location` of a 201, 202 or redirect; `Retry-After` of a 429).
- **A HEAD** has only its headers to answer with: `ProbeThingResult.Ok(eTag: etag)`.

**Reading them in a client.** The EndpointPerOperation client's result has a typed property per header the operation's responses declare.

> 💡 **The property is the header's name in Pascal case with `Header` appended** - always, so it never meets the result's own members (`Content`, `StatusCode`, `Headers`, `Problem`):
>
> | Declared header | Server factory parameter | Client result property |
> |-----------------|--------------------------|------------------------|
> | `ETag` | `eTag` | `ETagHeader` |
> | `X-Rate-Limit` | `xRateLimit` | `XRateLimitHeader` |
> | `X-Events-Missed` | `xEventsMissed` | `XEventsMissedHeader` |
>
> A name that would start with a digit gets `Response` in front, and two headers whose names come out the same are numbered (`XRateLimitHeader2`).

```csharp
var result = await getSummary.ExecuteAsync(new GetSummaryParameters(id, IfNoneMatch: etag));
var current = result.ETagHeader;            // string?
var left = result.XRateLimitHeader;         // int?
var changed = result.LastModifiedHeader;    // DateTimeOffset?
```

A header that is absent, or is not what the specification says (`X-Rate-Limit: soon`), is `null` - reading a header never throws - and the name is matched whatever its casing. An enum header is read from its wire value: an extensible enum (the default) keeps a value the specification does not list, as it does in a body; with `"extensibleEnums": false` such a value is `null`, as is an integer enum's number that is not listed. The same header declared with different types on two responses is a `string?`.

**The typed client** has a `{Operation}ResponseHeaders` class per operation whose responses declare headers, with the same properties, built from any headers - whatever the casing of their names:

```csharp
// Result style: the response's headers
var response = await client.GetSummaryAsync(new GetSummaryParameters(id));
var headers = new GetSummaryResponseHeaders(response.Headers);
var left = headers.XRateLimitHeader;        // int?

// Throw style: an error response's headers are on the exception
catch (ApiException exception)
{
    var retryHeaders = new GetSummaryResponseHeaders(exception.Headers);
}
```

A Throw-style call that succeeds returns the body only, so its headers are not there to read; use the Result style for them. The TypeScript clients type them on the result's arms (`result.headers['X-Rate-Limit']`) - see [[Typed response headers|Working-with-TypeScript-Client#typed-response-headers]].

## 📁 File Operations

### ⬆️ File Uploads

**📄 OpenAPI YAML:**

```yaml
paths:
  /files/upload:
    post:
      operationId: uploadSingleFile
      requestBody:
        required: true
        content:
          application/octet-stream:     # Single file
            schema:
              type: string
              format: binary
      responses:
        '200':
          description: File uploaded

  /files/upload-multiple:
    post:
      operationId: uploadMultipleFiles
      requestBody:
        required: true
        content:
          multipart/form-data:          # Multiple files
            schema:
              type: object
              properties:
                files:
                  type: array
                  items:
                    type: string
                    format: binary
      responses:
        '200':
          description: Files uploaded
```

**⚙️ Generated Server Code:**

```csharp
// Single file upload (application/octet-stream)
public class UploadSingleFileParameters
{
    public Stream File { get; set; } = default!;
}

// Single file upload (multipart/form-data)
public class UploadFormFileParameters
{
    public IFormFile File { get; set; } = default!;
}

// Multiple files (multipart/form-data)
public class UploadMultipleFilesParameters
{
    public IFormFileCollection Files { get; set; } = default!;
}
```

> 💡 **Note:** For a raw body - `application/octet-stream`, `application/pdf`, `image/png` or any other file media type - the generated parameter type is `Stream`, and `.Accepts<Stream>(...)` lists every declared media type. An upload that declares several media types or a wildcard also gets a `ContentType` parameter (see [[Working with Files]]). For `multipart/form-data`, single files use `IFormFile` and multiple files use `IFormFileCollection`.

### 📦 Form bodies: multipart with metadata, and URL-encoded forms

A request body declared as a form - `multipart/form-data` with fields beside the files, or
`application/x-www-form-urlencoded` (a login form, an OAuth token request) - is a component model whose
properties are the form's fields:

**📄 OpenAPI YAML:**

```yaml
/files/upload-with-metadata:
  post:
    operationId: uploadFileWithMetadata
    requestBody:
      content:
        multipart/form-data:
          schema:
            $ref: '#/components/schemas/FileUploadRequest'
/login:
  post:
    operationId: login
    requestBody:
      content:
        application/x-www-form-urlencoded:
          schema:
            $ref: '#/components/schemas/Credentials'

components:
  schemas:
    FileUploadRequest:
      type: object
      properties:
        description: { type: string }
        tags: { type: array, items: { type: string } }
        files: { type: array, items: { type: string, format: binary } }
    Credentials:
      type: object
      required: [user, password]
      properties:
        user: { type: string }
        password: { type: string }
        remember: { type: boolean }
```

**⚙️ Generated server code** - the endpoint binds the form **field by field** (ASP.NET Core Minimal APIs cannot
bind a wrapped model from a form) and builds the model for the handler, whose signature is the usual
`{Operation}Parameters` with a `Request`:

```csharp
internal static async Task<IResult> Login(
    [FromServices] ILoginHandler handler,
    [FromForm(Name = "user")] string? user,
    [FromForm(Name = "password")] string? password,
    [FromForm(Name = "remember")] bool? remember,
    CancellationToken cancellationToken)
{
    var request = new Credentials(User: user ?? string.Empty, Password: password ?? string.Empty, Remember: remember);
    var parameters = new LoginParameters(request);
    ...
}

// The route
.MapPost("login", Login)
.WithWireFormBinding(("user", typeof(string), true, false), ("password", typeof(string), true, false), ("remember", typeof(bool), false, false))
.Accepts<Credentials>("application/x-www-form-urlencoded")
.DisableAntiforgery()
```

- A **file** is an `IFormFile` (`IFormFileCollection` for a list, converted to the `List<IFormFile>` the model takes).
- A **list** of scalars is one field per item (`tags=a&tags=b`), bound through the generated `ParsableList<T>`.
- An **enum** is read by its wire value (`dark-blue`), as a query parameter is.
- The `WithWireFormBinding` step answers a **missing required field** and a **value that does not parse** with a
  `400` ValidationProblem that names the field, before the framework binds. Form binding opts an endpoint into
  antiforgery validation, so it is disabled as for a file upload; a request of another media type is a `415`.
- A body declared as a form **and** JSON is bound as JSON (and the clients send JSON); `ATC_API_OPR031` says so.
- A field that is an **object**, a **map** or a **`oneOf`/`anyOf`/`allOf` model** of a `multipart/form-data` body is
  an **`application/json` part**, as OpenAPI encodes it (a list of one is a part per item). The `WithWireFormBinding`
  step reads it through the app's JSON options (`ConfigureHttpJsonOptions`, so a trimmed or Native AOT app reads it
  from its `JsonSerializerContext`), from a form value or from a file part of the field's name (what a browser's
  `FormData` sends for a `Blob`). A part that is no such value, a `null` for a required field and a missing required
  field are a `400` naming the field. A field-by-field form is not checked against the model's DataAnnotations, so a
  rule inside the object (a required property, a `maxLength`) is not checked either.
- The form's **`encoding`** can name another media type for such a field, and the part is then that media type on every
  side - JSON first when it names several, then XML, then URL-encoded:

  | `encoding.<field>.contentType` | The part | For |
  |--------------------------------|----------|-----|
  | none, or a JSON one | `application/json`: the value as a JSON body of it | any object, map or composition |
  | `application/xml`, `text/xml`, `*+xml` | the model as an XML body of it is written and read (its element names, attributes and namespaces) | a model (not a map, not a composition) |
  | `application/x-www-form-urlencoded` | the model's fields by the API's property names, `start=1&express=true` - each property one value, as an object in the query | a model whose properties are each one value (a string, a number, a boolean, an enum, a date) |

  ```yaml
  requestBody:
    content:
      multipart/form-data:
        schema:
          $ref: '#/components/schemas/ShipmentForm'
        encoding:
          address:
            contentType: application/xml
          window:
            contentType: application/x-www-form-urlencoded
  ```

  The server reads a URL-encoded part's fields by their kind and answers a number or a boolean that is none, or a
  missing required field, with a `400` naming the form's field, as it does a malformed XML part.
- In an `application/x-www-form-urlencoded` body such a field has no encoding, nor has it in a multipart body whose
  `encoding` names only media types that do not carry it (`text/plain`, `application/octet-stream`, XML for a map or a
  composition, URL-encoded for a model with a nested object or a list): `ATC_API_OPR037` - the clients leave the field
  out with a warning, a server generator reports an error. Declare it as a scalar, a list of scalars or a file, declare
  the body as `multipart/form-data`, or declare it as `application/json`.

**📤 Generated clients** send the form as declared - the C# clients a `MultipartFormDataContent` /
`FormUrlEncodedContent` with every field as its wire text (a number and a date in the invariant culture, an enum
by its wire value, a boolean lowercase), the TypeScript clients a `FormData` / `URLSearchParams`. An object field of
a multipart form is an `application/json` part written as a JSON body is: the typed client through its serializer
options, the EndpointPerOperation client with Atc.Rest.Client's `WithFormJsonField`, the TypeScript clients
as a `Blob` with the API's property names. An XML or a URL-encoded part (as the `encoding` names) is its text with its
media type: `{Model}Xml.ToXml` and the fields by their wire names in C# (`WithFormField(name, text, mediaType)` in the
EndpointPerOperation client), `helpers/xml.ts`'s writer and a `URLSearchParams` in TypeScript:

```csharp
await client.LoginAsync(new LoginParameters(new Credentials("anna", "s3cret", Remember: true)));
```

```typescript
await api.auth.login({ user: 'anna', password: 's3cret', remember: true });
```

### ⬇️ File Downloads

**📄 OpenAPI YAML:**

```yaml
paths:
  /files/{fileId}:
    get:
      operationId: getFileById
      responses:
        '200':
          description: File content
          content:
            application/octet-stream:
              schema:
                type: string
                format: binary
```

**⚙️ Generated Server Code:**

```csharp
public sealed class GetFileByIdResult : IResult
{
    public static GetFileByIdResult Ok(byte[] bytes, string? contentType = null, string? fileName = null) => ...
    public static GetFileByIdResult Ok(Stream stream, string? contentType = null, string? fileName = null) => ...
    public static GetFileByIdResult NotFound(string? message = null) => ...
}

// Endpoint metadata: the runtime OpenAPI document shows a string/binary response
.Produces(StatusCodes.Status200OK, typeof(System.IO.Stream), "application/octet-stream")
```

The content type defaults to the declared one; a file name is sent in `Content-Disposition` (RFC 5987 `filename*`). The
C# clients return a `DownloadedFile` (bytes, content type, file name), the TypeScript client a `Blob`. Downloads of
several media types, a response that is a model **or** a file, and streamed downloads (`x-return-stream`) are on
[[Working with Files]].

---

## 🔧 Advanced Types

### 🔢 Enum Types

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    UserRole:
      title: UserRole
      type: string
      description: User's role in the system
      enum:
        - Admin
        - Manager
        - Employee
        - Guest
```

**⚙️ Generated Code:**

```csharp
/// <summary>
/// User's role in the system.
/// </summary>
public enum UserRole
{
    Admin,
    Manager,
    Employee,
    Guest,
}
```

**🔤 With Special Characters:**

```yaml
EventType:
  type: string
  enum:
    - user-created
    - monta:ocpp:RequestResponse
```

**⚙️ Generated Code:**

```csharp
[JsonConverter(typeof(JsonStringEnumConverter))]
public enum EventType
{
    [EnumMember(Value = "user-created")]
    [JsonStringEnumMemberName("user-created")]
    UserCreated,

    [EnumMember(Value = "monta:ocpp:RequestResponse")]
    [JsonStringEnumMemberName("monta:ocpp:RequestResponse")]
    MontaOcppRequestResponse,
}

// Next to every string enum: the value as the specification writes it, for a path, a query string, a header or a cookie
public static class EventTypeExtensions
{
    public static string ToWireValue(this EventType value) => ...;
}
```

> The value in the specification is what travels: `"user-created"` in JSON (`[JsonStringEnumMemberName]`; System.Text.Json does not read `[EnumMember]`) and in a path, a query string, a header or a cookie (the clients write `ToWireValue()`, the server maps it before binding).

**🔢 Integer enums** (`type: integer, enum: [1, 2, 3]`, members named by `x-enum-varnames` or `Value1`…) are their numbers on the wire:

```csharp
[JsonConverter(typeof(JsonNumberEnumConverter<Level>))]
public enum Level
{
    Low = 1,
    Medium = 2,
    High = 3,
}
```

#### 🔠 Any casing on the way in

A generated server reads a string enum value **in any casing**, wherever it arrives - the path, the query string
(alone, as a list, in a `deepObject`), a header, a cookie, and a JSON, URL-encoded, multipart or XML body. So a
request typed by hand in Postman or curl does not have to match the specification's casing:

| The specification lists | The request sends | The handler gets |
|---|---|---|
| `outOfStock` (camelCase) | `outOfStock`, `OutOfStock`, `outofstock`, `OUTOFSTOCK` | `outOfStock` |
| `OutOfStock` (PascalCase) | `OutOfStock`, `outOfStock`, `OUTOFSTOCK` | `OutOfStock` |
| `out-of-stock` (kebab-case) | `out-of-stock`, `Out-of-stock`, `OUT-OF-STOCK` | `out-of-stock` |
| `out_of_stock` / `OUT_OF_STOCK` | any casing of it | the listed value |
| `active` **and** `Active` | `active` / `Active` | that one - an exact match always wins |
| `active` **and** `Active` | `ACTIVE` | a **400**: the casing names both, so it names neither |

- It is the default; there is nothing to switch on. What the server writes is always the value as the specification
  writes it.
- Only the casing is free, not the spelling: `outOfStock` for `out-of-stock` is no match (with
  `"readEnumMemberNames": true` a JSON body may also carry the C# member name, `OutOfStock`).
- A value that matches nothing is a 400 that names the parameter or property. With `"extensibleEnums": true` it
  reaches the handler instead, kept as it was sent - `ACTIVE` too (see
  [Working with Extensible Enums](Working-with-Extensible-Enums#️-servers-keep-strict-enums)).
- It holds on every kind of host: `Add…ApiServices()` with Atc.Rest.MinimalApi, a hand-wired `MapEndpoints()`, the Request
  Delegate Generator (Native AOT), and a host that registers its own `JsonStringEnumConverter` - each enum names the
  generated converter itself. The **Enum casing** tab of the [test-suite report](https://html-preview.github.io/?url=https://github.com/atc-net/atc-rest-api-source-generator/blob/main/docs/test-suite-report.html) runs every casing
  in every place on each of them.

> 🛡️ System.Text.Json takes a converter in the options before the one a type names, so a host-wide `JsonStringEnumConverter` would write `"Medium"`. The generated `EnumWireConverterFactory` - first in the server's JSON options (`Add…ApiServices()`) and in both C# clients' serializer - makes every generated enum go as the specification writes it: an integer enum as its number, a string enum as its values, never read from a number (`{"state": 42}` is a 400). The clients write an integer enum in a path, a query string or a header as its number too.

### 🔢 Inline Enum Definitions

Enums can also be defined directly on properties (inline) rather than as separate schemas in `components/schemas`. The generator automatically extracts these and creates standalone enum types.

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    ResendEventsRequest:
      title: ResendEventsRequest
      type: object
      required:
        - resourceType
      properties:
        resourceType:
          type: string
          description: The type of resource to resend events for
          enum:
            - charge-point
            - transaction
            - team
        eventTypes:
          type: array
          items:
            type: string
            enum:
              - created
              - updated
              - deleted
```

**⚙️ Generated Code:**

The generator creates separate enum types named after the parent schema and property:

```csharp
/// <summary>
/// The type of resource to resend events for.
/// </summary>
public enum ResendEventsRequestResourceType
{
    ChargePoint,
    Transaction,
    Team,
}

public enum ResendEventsRequestEventTypes
{
    Created,
    Updated,
    Deleted,
}
```

The parent record uses the generated enum types:

```csharp
public record ResendEventsRequest(
    [property: Required] ResendEventsRequestResourceType ResourceType,
    ResendEventsRequestEventTypes[]? EventTypes);
```

**💡 When to Use Inline vs Schema Enums:**

| Approach | When to Use | Example |
|----------|-------------|---------|
| **Schema Enum** | Reusable across multiple schemas | `UserRole`, `OrderStatus` |
| **Inline Enum** | Property-specific, single use | Filter options, one-off values |

> 💡 **Tip**: The generator automatically deduplicates inline enums with identical values. If two properties have the same enum values, they share the same generated type.

### 🏗️ Nested Objects

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    User:
      title: User
      type: object
      properties:
        id:
          type: string
        address:
          $ref: '#/components/schemas/Address'    # Nested object
        tags:
          type: array
          items:
            $ref: '#/components/schemas/Tag'      # Array of objects
```

**⚙️ Generated Code:**

```csharp
public record User(
    [property: Required] string Id,
    Address? Address,         // Optional nested object
    Tag[]? Tags);             // Optional array of objects
```

### 🔀 Polymorphic Types (oneOf/anyOf)

The generator supports three strategies for `oneOf`/`anyOf` schemas, chosen automatically based on the spec:

| Strategy | When used | Generated output |
|----------|-----------|------------------|
| **Explicit discriminator** | `discriminator.propertyName` defined in spec | `abstract record` + `[JsonPolymorphic]` / `[JsonDerivedType]` - or, when a variant declares the discriminator as a property of its own (the usual shape), `[JsonConverter]` with a generated discriminator converter: System.Text.Json refuses a `[JsonPolymorphic]` discriminator that is also a property of a derived type |
| **Auto-detected discriminator** | All variants share a common `string` property | The generated discriminator converter (the property is a real property on every variant) |
| **Union type (no discriminator)** | No common string property across variants | `sealed record` wrapper + `JsonConverter<T>` that reads the variant the body fits (strictly: every required member present, no unknown member); a body that fits none or more than one is a `JsonException` |

#### Explicit Discriminator

When your spec declares a `discriminator` with `propertyName` and optional `mapping`, variants inherit from the base type.

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    PaymentMethod:
      title: Payment Method
      oneOf:
        - $ref: '#/components/schemas/CreditCard'
        - $ref: '#/components/schemas/BankTransfer'
      discriminator:
        propertyName: type
        mapping:
          credit_card: '#/components/schemas/CreditCard'
          bank_transfer: '#/components/schemas/BankTransfer'
```

**⚙️ Generated Code:**

```csharp
// The variants declare "type" themselves, so the base is read and written by a generated converter
[JsonConverter(typeof(PaymentMethodJsonConverter))]
public abstract record PaymentMethod;

public record CreditCard([property: Required] string Type, ...) : PaymentMethod;
public record BankTransfer([property: Required] string Type, ...) : PaymentMethod;
```

The converter dispatches on the discriminator value and deserializes the variant; a value no mapping names, a
discriminator that is no string, a missing one or a body that is no object is a `JsonException` - a 400 on the
server (with `discriminator.defaultMapping`, OpenAPI 3.2, an unknown value is the default variant instead). The
discriminator may stand anywhere in the object. Writing a variant writes its own properties, discriminator included.
When no variant declares the property, the base gets `[JsonPolymorphic]` / `[JsonDerivedType]` and System.Text.Json
writes the discriminator itself; for such a specification `Add…ApiServices()` sets `AllowOutOfOrderMetadataProperties` on the host's
JSON options, and the typed client on its own, so such a discriminator is read wherever it stands too (a host that only calls
`MapEndpoints()` sets it itself). Everything `Add…ApiServices()` / `Use…ApiMiddleware()` change in the host is listed in [Host wiring](Working-with-Error-Responses#host-wiring-addproblemdetails--usestatuscodepages).

#### Auto-Detected Discriminator

If you omit the `discriminator` block, the generator auto-detects a discriminator when every variant has the same `string` property and either each variant pins it to a value of its own (`const: email`, or `enum: [email]` - that value is the variant's), or the property is named `type`, `kind`, `discriminator` or `$type` (the schema names are the values). A value the converter does not know is a `JsonException`, as with an explicit discriminator. Any other shared property - a `color` on every shape - is data, not a discriminator: the variants are then told apart by their properties ([Union Type](#union-type-no-discriminator) below). A `discriminator` block without `propertyName` (allowed in OpenAPI 3.2) also auto-detects: the block says there is one, so any shared string property qualifies.

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    Notification:
      anyOf:
        - $ref: '#/components/schemas/EmailNotification'
        - $ref: '#/components/schemas/SmsNotification'
    # Both variants have a "kind" string property → auto-detected (a discriminator's name)
```

**⚙️ Generated Code:**

```csharp
[JsonConverter(typeof(NotificationJsonConverter))]   // dispatches on "kind"; an unknown value is a JsonException
public abstract record Notification;
```

> 💡 **Tip**: An explicit `discriminator` block is always the clearest: it names the property and, with a `mapping`, its wire values.

> 💡 **Discriminator values**: Without an explicit `discriminator.mapping`, the discriminator value for each variant is the **verbatim schema name** (e.g. `EmailNotification`), following the OpenAPI implicit-mapping convention and System.Text.Json's default. Add a `mapping` block if your API uses different wire values.

#### Union Type (No Discriminator)

When no discriminator is declared or detected (see above), the generator produces a sealed wrapper record with a `[JsonConverter]` that picks the variant the body fits.

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    Shape:
      oneOf:
        - $ref: '#/components/schemas/Circle'
        - $ref: '#/components/schemas/Square'
    # No discriminator — Circle has "radius", Square has "sideLength"

    Circle:
      type: object
      required: [radius]
      properties:
        radius:
          type: number
          format: double

    Square:
      type: object
      required: [sideLength]
      properties:
        sideLength:
          type: number
          format: double
```

**⚙️ Generated Code — Wrapper:**

```csharp
[JsonConverter(typeof(ShapeJsonConverter))]
public sealed record Shape(object Value)
{
    public static implicit operator Shape(Circle value) => new(value);
    public static implicit operator Shape(Square value) => new(value);
}
```

**⚙️ Generated Code — Converter (abridged):**

The converter takes the variant the body **fits**: every required member present and no member the variant does
not have. A body that fits no variant, or more than one, is a `JsonException` - a 400 on the server, never a guess.

```csharp
public sealed class ShapeJsonConverter : JsonConverter<Shape>
{
    public override Shape? Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
    {
        using var document = JsonDocument.ParseValue(ref reader);
        var rawText = document.RootElement.GetRawText();
        var strict = Strict(options);   // the host's options + RespectRequiredConstructorParameters, UnmappedMemberHandling.Disallow

        Shape? match = null;
        string? matchedVariant = null;
        JsonException? lastException = null;

        Circle? circleValue = null;
        try { circleValue = JsonSerializer.Deserialize(rawText, Info<Circle>(strict)); }
        catch (JsonException ex) { lastException = ex; }

        if (circleValue is not null)
        {
            match = new Shape(circleValue);
            matchedVariant = "Circle";
        }

        Square? squareValue = null;
        try { squareValue = JsonSerializer.Deserialize(rawText, Info<Square>(strict)); }
        catch (JsonException ex) { lastException = ex; }

        if (squareValue is not null)
        {
            if (match is not null)
            {
                throw new JsonException($"Ambiguous {nameof(Shape)}: the body fits {matchedVariant} and Square.");
            }

            match = new Shape(squareValue);
            matchedVariant = "Square";
        }

        return match ?? throw new JsonException($"Unable to deserialize {nameof(Shape)}: the body fits no variant.", lastException);
    }

    // Write: the variant as itself. Info<T>: the JsonTypeInfo the options resolve (no reflection; trim- and AOT-safe)
}
```

**⚙️ Generated Code — Variants (standalone, no inheritance):**

```csharp
public sealed record Circle([property: Required] double Radius);
public sealed record Square([property: Required] double SideLength);
```

**💻 Usage — Pattern matching on the wrapper:**

```csharp
Shape shape = GetShape();

if (shape.Value is Circle circle)
{
    Console.WriteLine($"Circle with radius {circle.Radius}");
}
else if (shape.Value is Square square)
{
    Console.WriteLine($"Square with side {square.SideLength}");
}
```

> ⚠️ **Note**: The converter reads every variant strictly - a variant fits when each of its required members is present and the body has no member the variant does not declare - and takes the one that fits. A body that fits no variant, or more than one (two variants with the same members), is a `JsonException`: a 400 on the server. Variants that can be told apart by their members need no discriminator; variants that cannot need one.

#### Where Base Types Are Placed

This applies to all three strategies above. The base type — and the JSON converter, where one is needed — is emitted into the **same namespace as its variants**: the `Models` namespace of the path segment that owns them, or the shared `Models` namespace when the schema is not segment-scoped:

```bash
MyApi.Generated.Shapes.Models.Shape          # base + converter
MyApi.Generated.Shapes.Models.Circle         # variant
MyApi.Generated.Shapes.Models.Square         # variant
```

Co-location is required rather than cosmetic: the base names its variants unqualified in `[JsonDerivedType(typeof(Circle), …)]` and in the converter body.

When a variant lands in a different namespace — the shared `Models` namespace, or another segment's — the generator adds a `using` for it to the base file, so the base still compiles.

### ❓ Nullable Object References

In OpenAPI 3.0, you cannot directly add `nullable: true` to a `$ref`. Use `allOf` composition instead.

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    User:
      title: User
      type: object
      required:
        - id
        - name
      properties:
        id:
          type: string
        name:
          type: string
        address:
          allOf:
            - $ref: '#/components/schemas/Address'
          nullable: true
          description: Optional user address
```

**⚙️ Generated Code:**

```csharp
public record User(
    [property: Required] string Id,
    [property: Required] string Name,
    Address? Address);    // Correctly typed as Address?
```

> 💡 **Tip**: Without `allOf`, a direct `$ref` with `nullable: true` doesn't work in OpenAPI 3.0. This pattern is the standard way to make referenced types nullable.

> 💡 **Polymorphic types too**: a nullable `allOf` reference to a `oneOf`/`anyOf` component is that component's type made nullable (`PaymentMethod? Payment`); the property reads the variant the discriminator names, or `null`.

### 🧮 Tuples (`prefixItems`, OpenAPI 3.1)

An array whose positions are typed one by one is a tuple. It is a JSON array on the wire and a record with named
members in C#; the generated converter maps the two.

```yaml
components:
  schemas:
    Coordinate:
      type: array
      description: A geographic coordinate with latitude and longitude
      prefixItems:
        - type: number
          description: Latitude
        - type: number
          description: Longitude
```

```csharp
[JsonConverter(typeof(CoordinateJsonConverter))]
public sealed record Coordinate(
    double Latitude,
    double Longitude);
```

```json
[55.67, 12.57]
```

- The member names come from each item's `description` (`Item1`, `Item2`, … without one).
- With `items` next to `prefixItems` (a tuple followed by more values) the record gets a trailing
  `AdditionalItems` array; without it, extra values in a received array are ignored.
- A received array with fewer values than the tuple names is a `JsonException` that names the missing item.
- A property may reference a tuple schema; the validator does not ask for `items` on it.
- The TypeScript client types the same schema as `[number, number]`.

### 📖 AdditionalProperties (Dictionary Types)

**📄 OpenAPI YAML:**

```yaml
components:
  schemas:
    AdminSettings:
      type: object
      properties:
        features:
          type: object
          additionalProperties:
            type: boolean
```

**⚙️ Generated Code:**

```csharp
public record AdminSettings(
    Dictionary<string, bool>? Features);
```

---

## 🏷️ Property Behaviors

This section explains how OpenAPI schema property modifiers affect the generated C# code.

### ✅ Required vs Optional Properties

The `required` array in a schema determines which properties must always be present. **Non-required** properties become nullable in C# records - a property the JSON leaves out is `null` - and are placed after required properties (C# language requirement: parameters with defaults must come last).

**📄 OpenAPI YAML:**

```yaml
Pet:
  type: object
  required:
    - id
    - name
  properties:
    id:
      type: integer
      format: int64
    name:
      type: string
    tag:
      type: string          # not in required array
    age:
      type: integer         # not in required array, a value type
```

**⚙️ Generated Code:**

```csharp
public sealed record Pet(
    [property: Required] long Id,
    [property: Required] string Name,
    string? Tag = null,                 // nullable, may be omitted - not in required array
    int? Age = null);                   // nullable, may be omitted - not in required array
```

> 💡 **Note**: Every non-required property is nullable - value types (`int?`, `bool?`, `Guid?`, an enum `?`) and reference types (`string?`, a model `?`, `List<T>?`) - so a property the JSON leaves out is `null` rather than `0` / `false` or a `null` behind a "never null" type. A property with a `default` keeps its type: the default is the value of an absent property. A **required** property is nullable only when the schema says `nullable: true` (or `type: [..., "null"]`). To avoid `?` on a property the API always sends, list it in `required` - ATC_API_SCH022 (a warning under every validation strategy) points at object schemas with properties but no `required` list, and a property added to `required` moves ahead of the optional parameters in the constructor, so construct models with named arguments. A required property is enforced by the server's validation (a missing one is a 400 with field errors); a C# client enforces it when reading responses with `"strictRequiredProperties": true` in its marker file (`[JsonRequired]`).

### 🔒 Nullable vs Non-Nullable

The `nullable: true` property explicitly marks a type as nullable **regardless of whether it's required**.

**📄 OpenAPI YAML:**

```yaml
User:
  type: object
  required:
    - name
    - bio        # required BUT nullable
  properties:
    name:
      type: string
    bio:
      type: string
      nullable: true         # required + nullable: must be present, but can be null
```

**⚙️ Generated Code:**

```csharp
public sealed record User(
    [property: Required, Display(Name = "name")] string Name,
    [property: global::System.Text.Json.Serialization.JsonRequired, Display(Name = "bio")] string? Bio);   // must be in the JSON, null allowed
```

`[Required]` would also reject an explicit `null`, so a required, nullable property gets `[JsonRequired]` (the key
must be present) instead. The full table: [[Working with Nullability]].

| Combination | C# Type | Behavior |
|------------|---------|----------|
| `required` + not `nullable` | `string` / `int` | Must be present, cannot be null |
| `required` + `nullable: true` | `string?` / `int?` | Must be present, but can be null |
| Not `required` + not `nullable` | `string?` / `int?` | Can be omitted (defaults to null) |
| Not `required` + `nullable: true` | `string?` / `int?` | Can be omitted or be null |

### 📋 Default Values

The `default` property sets the C# default value, making the property omittable in record constructors.

**📄 OpenAPI YAML:**

```yaml
Settings:
  type: object
  required:
    - name
    - isActive
    - maxRetries
  properties:
    name:
      type: string
    isActive:
      type: boolean
      default: true
    maxRetries:
      type: integer
      default: 3
    region:
      type: string
      default: "eu-west-1"
```

**⚙️ Generated Code:**

```csharp
public sealed record Settings(
    [property: Required] string Name,
    bool IsActive = true,           // default from spec
    int MaxRetries = 3,             // default from spec
    string Region = "eu-west-1");   // default from spec
```

> 💡 **Note**: Properties with default values are always placed at the end of the record (C# requirement). The `[Required]` attribute is omitted when a default exists since the property always has a value.

### 👁️ ReadOnly Properties

`readOnly: true` marks properties that are **set by the server** and should never be sent by the client (e.g., `id`, `createdAt`, `age` calculated from date of birth).

One record type serves requests and responses. What happens to a `readOnly` property listed in `required` depends on where the schema is used:

| The schema is used in | A required `readOnly` property is generated | Why |
|---|---|---|
| responses only | **required**: `[property: Required] T Name` (non-nullable, no default) | the server always sends it |
| requests and responses (or a request only) | **optional**: `T? Name = null` | a client must be able to leave it out of the request |
| no operation at all | **optional**: `T? Name = null` | the direction is unknown |

"Used" means reachable from a request body (any media type, form parts included) or a parameter, and from a response body or a response header - directly or through properties, array items, dictionary values and `allOf`/`oneOf`/`anyOf`. What a webhook or a callback references counts as used both ways. A schema derives its use from its `allOf` bases too, so a derived record and its base always agree on an inherited property.

When a required `readOnly` property is generated optional because the schema is used both ways, [`ATC_API_SCH029`](Analyzer-Rules) (Warning) says so. A schema no operation uses reports nothing.

**📄 OpenAPI YAML (used both ways):**

```yaml
User:
  type: object
  required:
    - id
    - name
    - createdAt
  properties:
    id:
      type: string
      format: uuid
    name:
      type: string
    createdAt:
      type: string
      format: date-time
      readOnly: true          # server-set: always in responses, never in requests
    age:
      type: integer
      readOnly: true          # calculated by server from date of birth
```

**⚙️ Generated Code:**

```csharp
public sealed record User(
    [property: Required] Guid Id,
    [property: Required] string Name,
    DateTimeOffset? CreatedAt = null,   // readOnly: optional despite being in required
    int? Age = null);                    // readOnly: optional
```

```text
warning ATC_API_SCH029: 'User.createdAt' is listed in 'required' but is readOnly and 'User' is used in requests too,
so it is generated optional (nullable, = null). Split the request and response schemas to keep it required.
```

**📄 OpenAPI YAML (split: `User` only in responses, `CreateUserRequest` in requests):**

```yaml
paths:
  /users:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: Created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
components:
  schemas:
    CreateUserRequest:
      type: object
      required: [name]
      properties:
        name: { type: string }
    User:
      type: object
      required: [id, name, createdAt]
      properties:
        id: { type: string, format: uuid }
        name: { type: string }
        createdAt: { type: string, format: date-time, readOnly: true }
```

**⚙️ Generated Code:**

```csharp
public sealed record User(
    [property: Required] Guid Id,
    [property: Required] string Name,
    [property: Required] DateTimeOffset CreatedAt);   // readOnly, but User is only in responses: required
```

| `User` used both ways | `User` used in responses only |
|--------------------|-----------------------|
| `DateTimeOffset? CreatedAt = null` + `ATC_API_SCH029` | `[property: Required] DateTimeOffset CreatedAt` |
| Client can omit it in a request | Always there; the client reads a non-nullable value |

### ✏️ WriteOnly Properties

`writeOnly: true` marks properties that the **client sends but the server never returns** (e.g., `password`, `secret`, `confirmPassword`).

The mirror image of `readOnly`: a required `writeOnly` property stays **required** when the schema is used in **requests only**, and becomes optional (`T? Name = null`, plus `ATC_API_SCH029` when the schema is also in a response) otherwise, so the response-side record doesn't need to include it.

**📄 OpenAPI YAML (used in requests only):**

```yaml
CreateUserRequest:
  type: object
  required:
    - email
    - password
  properties:
    email:
      type: string
    password:
      type: string
      writeOnly: true         # sent by client, never in responses
```

**⚙️ Generated Code:**

```csharp
public sealed record CreateUserRequest(
    [property: Required] string Email,
    [property: Required] string Password);   // writeOnly, but only requests carry it: required
```

Were `CreateUserRequest` also returned in a response, `Password` would be `string? Password = null` and `ATC_API_SCH029` would report it.

> 💡 **Tip**: Keep request and response schemas apart when a `readOnly`/`writeOnly` property should stay required: a schema used in one direction only gets exactly the contract its `required` list states.

### 🔀 Combined Example

A complete model using all property behaviors, used both in requests and responses (so its required `readOnly`/`writeOnly` properties are optional, and `ATC_API_SCH029` reports `id` and `password`):

**📄 OpenAPI YAML:**

```yaml
Account:
  type: object
  required:
    - id
    - email
    - name
    - password
  properties:
    id:
      type: string
      format: uuid
      readOnly: true              # server-generated
    email:
      type: string
    name:
      type: string
    password:
      type: string
      writeOnly: true             # never returned
    bio:
      type: string
      nullable: true              # optional + explicitly nullable
    isVerified:
      type: boolean
      default: false              # has default value
    createdAt:
      type: string
      format: date-time
      readOnly: true              # server-set timestamp
```

**⚙️ Generated Code:**

```csharp
public sealed record Account(
    [property: Required] string Email,          // required, not readOnly/writeOnly
    [property: Required] string Name,           // required, not readOnly/writeOnly
    string? Bio,                                 // not required, nullable
    Guid? Id = null,                             // readOnly -> optional
    string? Password = null,                     // writeOnly -> optional
    bool IsVerified = false,                     // has default value
    DateTimeOffset? CreatedAt = null);           // readOnly -> optional
```

> 💡 **Parameter ordering**: Required parameters without defaults come first, followed by all parameters with defaults (nullable readOnly/writeOnly fields, explicit defaults). This is a C# language requirement for record constructors.

---

## 🔐 Type-Safe Result Pattern

**🌟 Key Selling Point**: Result classes enforce **compile-time safety** for API responses.

### ⚙️ How It Works

Generated Result classes use three mechanisms:

1. **🔒 Private Constructors** - Cannot create arbitrary results
2. **🏭 Factory Methods** - Only methods matching OpenAPI responses exist
3. **➡️ Implicit Operators** - Clean syntax for returning models directly

> 🚨 The parameter type of an error factory - and what it writes on the wire - follows what the response declares:
> nothing → `NotFound(string? message = null)` writing a ProblemDetails, a model `T` → `NotFound(T? error = null)`.
> See [[Working with Error Responses]].

### 📝 Example

```csharp
public class GetPetByIdHandler : IGetPetByIdHandler
{
    public async Task<GetPetByIdResult> ExecuteAsync(
        GetPetByIdParameters parameters,
        CancellationToken ct)
    {
        var pet = await repository.GetByIdAsync(parameters.PetId, ct);

        // ✅ Clean syntax - implicit conversion to Ok(pet)
        if (pet is not null)
            return pet;

        // ✅ Explicit factory method for error response
        return GetPetByIdResult.NotFound();
    }
}
```

### ❌ What You CANNOT Do

Because only factory methods for defined responses exist, these are **compile errors**:

```csharp
// ❌ COMPILE ERROR - Method doesn't exist
return GetPetByIdResult.InternalServerError();

// ❌ COMPILE ERROR - Method doesn't exist
return GetPetByIdResult.Unauthorized();
```

---

## ⚖️ Standard vs Strict Mode

### 📋 Standard Mode

- What `None` checks (references that resolve, path templates, bindable parameters, writable types)
- The OpenAPI reader's errors (`ATC_API_VAL001`) and warnings (`ATC_API_VAL003`)
- The rules of the features in use: rate limits, retries, streaming, discriminators, `mutualTLS`
- A missing `operationId` is a warning (a name is made from the method and path)

### 🔒 Strict Mode (the default)

Everything in Standard, plus the style and completeness rules - for example:

**📌 Titles** - a schema without a `title` is a **warning** (`ATC_API_SCH001` for arrays, `ATC_API_SCH003` for
objects); generation goes on:

```yaml
# ⚠️ Strict warns - missing title
Pet:
  type: object
  properties:
    id:
      type: integer

# ✅ No warning
Pet:
  title: Pet
  type: object
  properties:
    id:
      type: integer
```

**📏 Naming Conventions:**

| Element        | Required Format | Example                  |
|----------------|-----------------|--------------------------|
| operationId    | camelCase       | `listPets`, `getPetById` |
| Model names    | PascalCase      | `Pet`, `UserRole`        |
| Property names | camelCase       | `firstName`, `createdAt` |

---

## 🔌 Custom Extensions

The generator supports custom `x-*` OpenAPI extensions for fine-grained control:

| Extension | Level | Type | Description |
|-----------|-------|------|-------------|
| `x-pagination` | Schema | `boolean` | Explicitly marks a schema as pagination (`true`) or not (`false`). Overrides heuristic detection. Absent = heuristic fallback |
| `x-operation-response-cardinality` | Operation | `single` \| `array` | Asserts response cardinality for [ATC_API_OPR008 / OPR009](Analyzer-Rules) on a `GET` or `QUERY`. Overrides the name-based heuristic when the operationId is ambiguous (e.g. `getTotalDownloads` — plural-looking but aggregate). Absent = heuristic fallback. Has no effect on write methods, which those rules no longer check |
| `x-implements` | Schema | `string` or `string[]` | Adds interfaces to the generated record, after its parameters (`x-implements: [IAuditable]` gives `record Pet(...) : IAuditable;`); a generic interface such as `IEquatable<Pet>` too. The interface must be one the record already satisfies, or a partial record must implement it |
| `x-return-async-enumerable` | Operation | `boolean` | Streams the response's items as `IAsyncEnumerable<T>` (see [IAsyncEnumerable Streaming](#-return-200---iasyncenumerable-streaming)) |
| `x-sse-item-events` | Operation | `string` or `string[]` | The names of the Server-Sent Events that carry an item of a streamed response, besides the unnamed event. Every other named event is read past (see [IAsyncEnumerable Streaming](#-return-200---iasyncenumerable-streaming)) |
| `x-return-stream` | Operation | `boolean` | A file download that the C# clients return as an open stream instead of bytes (see [Working with Files](Working-with-Files)) |
| `x-retry-*` | Document, Path, Operation | various | Configures retry/resilience policies (see [Working with Resilience](Working-with-Resilience)) |
| `x-ratelimit-*` | Document, Path, Operation | various | Configures rate limiting policies (see [Working with Rate Limiting](Working-with-Rate-Limiting)) |
| `x-cache-*` | Document, path, operation | various | Configures caching policies (see [Working with Caching](Working-with-Caching)); `x-cache-shared: true` caches an answer that is the same for every caller also for a signed-in caller |
| `x-authentication-required`, `x-authentication-schemes`, `x-authorize-roles` | Document, Path, Operation (on the document, the schemes and roles only list the names there are) | `boolean`, `string[]`, `string[]` | Authorization beside the standard `security` requirements (see [Working with Security](Working-with-Security)) |
| `x-authentication-scheme` | securityScheme | `string` | The registered ASP.NET Core scheme name a securityScheme maps to (see [Working with Security](Working-with-Security)) |
| `x-atc-suppress` | Document, Path, Operation, Schema | string[] | Rules about the specification switched off there, under every strategy, e.g. `[ATC_API_OPR003]` - an error is not. The marker's `ruleSeverities` sets a rule's severity for the whole project (see [Suppressing Rules](Analyzer-Rules#-suppressing-rules)) |
| `x-signalr-hubs` | Document | object | The SignalR hubs beside the HTTP operations: their path, events and methods with their payloads. The server gets the hub contract, the C# and TypeScript clients typed hub clients (see [Working with SignalR Hubs](Working-with-SignalR-Hubs)) |

> ℹ️ **Every other `x-` extension on an operation goes onto its server endpoint as metadata** (see
> [Your own extensions on the endpoint](#-your-own-extensions-on-the-endpoint)); it changes no generated behaviour.
> Elsewhere - on the document, a path, a schema - every other `x-` extension is ignored, without a diagnostic. That
> includes extensions other tools define, such as `x-enum-descriptions`, `x-pattern-message` and `x-sunset`: a
> third-party specification that carries them generates the same code as one without them (patterns are validated with
> the generic message, a sunset date is not surfaced). `x-enum-varnames` is the exception: the C# server and clients
> name enum members by it; the TypeScript client does not read it.

### 🔖 Your own extensions on the endpoint

An operation's `x-` extensions that the generator does not read itself (every one outside the table above) reach the
server endpoint as `ApiOperationExtension` metadata. A middleware, an endpoint filter or an authorization handler can
then act on what the specification says next to the operation - the place where its roles, rate limit and caching are
declared too:

```yaml
paths:
  /orders:
    get:
      operationId: listOrders
      x-audit: false
      x-owner:
        team: billing
```

```csharp
// Generated on the endpoint
.WithName(global::Contoso.Generated.ApiOperations.ListOrders)
.WithMetadata(new global::Contoso.Generated.ApiOperationExtension("x-audit", "false"))
.WithMetadata(new global::Contoso.Generated.ApiOperationExtension("x-owner", "{\"team\":\"billing\"}"))
```

```csharp
// A middleware that audits every operation unless the specification says x-audit: false
app.Use(async (context, next) =>
{
    await next(context);

    if (ApiOperationExtension.Find(context.GetEndpoint(), "x-audit") != "false")
    {
        // audit the request
    }
});
```

- A scalar is its text (`false`, `3`, `Orders`); an object or a list its compact JSON (`{"team":"billing"}`) - parse
  it with `JsonNode.Parse` where you need its parts.
- `ApiOperationExtension.Find(endpoint, name)` gives one value or `null`;
  `endpoint.Metadata.GetOrderedMetadata<ApiOperationExtension>()` lists them all.
- Only operation-level extensions, server side, webhook endpoints included. The type is generated only when an
  operation has one.

### 📄 x-pagination Example

```yaml
components:
  schemas:
    # Explicit: this IS a pagination schema (even with non-standard property names)
    CustomPagedResponse:
      type: object
      x-pagination: true
      properties:
        entries:            # Not a standard name — heuristic would miss this
          type: array
          items:
            $ref: '#/components/schemas/Account'
        nextToken:
          type: string

    # Explicit: this is NOT pagination (despite having "results" array)
    SearchResults:
      type: object
      x-pagination: false
      properties:
        results:            # Heuristic would falsely detect this as pagination
          type: array
          items:
            $ref: '#/components/schemas/SearchHit'
        totalHits:
          type: integer
```

> 💡 When `x-pagination` is absent, the generator falls back to naming heuristics: checking for properties named `items`, `results`, `data`, `records`, or `values` that are arrays, or schema names starting with `PaginatedResult` / `PagedResult`.

### 📄 x-operation-response-cardinality Example

OPR008/OPR009 infer whether an operationId is plural or singular from its words, then cross-check against the response shape. They run on `GET` and `QUERY` only, because the convention they enforce is a read-side one: a read's name is expected to describe what comes back. For inherently ambiguous reads — typically aggregates whose trailing noun looks plural but the response is a single summary object — the annotation lets the spec author declare intent explicitly.

```yaml
paths:
  /nuget-search/total-downloads:
    get:
      # `getTotalDownloads` looks plural (trailing `Downloads`) but the response is a scalar
      # summary object. The annotation asserts the intended cardinality, overriding the heuristic.
      operationId: getTotalDownloads
      x-operation-response-cardinality: single
      responses:
        '200':
          description: Aggregate download totals
          content:
            application/json:
              schema:
                type: object
                properties:
                  totalDownloads: { type: integer, format: int64 }
                  packageCount:   { type: integer, format: int32 }
```

Accepted values are `single` and `array` (case-insensitive). The annotation overrides the name-based inference, but the response-shape cross-check still runs — if the annotation disagrees with the actual response type, OPR008/OPR009 will still fire to surface the inconsistency.

> 💡 **For an aggregate read**, prefer fixing the operationId — rename with a single-item suffix like `Details`, `Summary` or `Statistics` where one is honest — and reach for the annotation when the spec is hand-maintained and renaming would break downstream consumers.
>
> **For a bulk action**, there is nothing to rename and nothing to annotate: OPR008/OPR009 do not run on `POST`, `PUT`, `PATCH` or `DELETE`. An operationId like `resendPendingDevices` names the devices it acts on, while the response describes what happened to them; both halves are correct, and inventing a filler noun to satisfy an analyzer (`…Command`, `…Batch`) makes the API worse. If you are still seeing OPR008 on a write, you are on a generator older than the version that narrowed these rules to reads.

---

## 📚 Quick Reference

### 🗺️ Schema Type Mapping

| OpenAPI type | Format | C# | TypeScript |
|---|---|---|---|
| `integer` | (none), `int32` | `int` | `number` |
| `integer` | `int64` | `long` | `number` |
| `number` | (none), `double` | `double` | `number` |
| `number` | `float` | `float` | `number` |
| `number` | `decimal` | `decimal` | `number` |
| `boolean` | | `bool` | `boolean` |
| `string` | (none), and any format not below (`time`, `duration`, `email`, `uri-reference`, ...) | `string` | `string` |
| `string` | `date` | `DateOnly` | `string` (`Date` with `--convert-dates`) |
| `string` | `date-time` | `DateTimeOffset` | `string` (`Date` with `--convert-dates`) |
| `string` | `uuid`, `guid` | `Guid` | `string` |
| `string` | `uri` | `Uri` (an absolute URI: `[ApiAbsoluteUri]`) | `string` |
| `string` | `int32` / `int64` (also `int` / `long`) | `int` / `long`, read from and written as the JSON string (`[JsonNumberHandling]`); a length or pattern is not validated on it | `string` |
| `string` | `byte`, or `contentEncoding: base64` / `base64url` | `byte[]` | `string` |
| `string` | `binary` | `IFormFile` in a form, `Stream` / a file result as a body | `Blob \| File` |
| `array` | `items: T` | `List<T>` | `T[]` |
| `object` | `additionalProperties: T` | `Dictionary<string, T>` | `Record<string, T>` |
| `object` | `properties: ...` | a `sealed record` | an `interface` |
| a `type` array with `null` (3.1), or `nullable: true` (3.0) | | `T?` | `T \| null` |

`format` values the table does not name are kept as `string` (no error). The type of a property that is not
`required` is nullable in C# and optional (`?:`) in TypeScript - see [[Working with Nullability]].

### 📍 Parameter Location Mapping

| OpenAPI `in` | C# Attribute   |
|--------------|----------------|
| `query`      | `[FromQuery]`  |
| `path`       | `[FromRoute]`  |
| `header`     | `[FromHeader]` |
| `cookie`     | `[FromHeader]` of a header the generated pre-binding step fills from the cookie |
| `body`       | a model or a `oneOf` base: its generated `BindAsync` (JSON, and XML where offered); a JSON list: `JsonRequestBodyList<T>`; otherwise `[FromBody]` |

> 💡 **How the server binds what the framework cannot.** Every endpoint with parameters gets `.WithWireBinding({Record}Wire.Parameters)`, a generated step that runs before ASP.NET Core binds the parameters record: an enum value is mapped from the value in the specification (`dark-blue`) to the member the binder reads, a cookie is copied to the header its property is bound from, an array query parameter's items are handed over as sent (a repeated key is one item each; a declared `explode: false`, `pipeDelimited` or `spaceDelimited` splits the value on its delimiter, nothing else, and an item keeps its spaces; a path or header array is its items joined by commas, `/things/1,2,3`, `X-Tags: a,b`), and a value that does not parse - like a required query or header parameter that was not sent - answers a validation problem naming the parameter (`The {name} field is required.`). The step answers those before the framework binds, so the answer is the same in Development, where `RouteHandlerOptions.ThrowOnBadRequest` makes the framework throw on a missing parameter before any filter runs, and a missing value type (`int limit`) is named too, which the ValidationFilter cannot tell from its default. Each parameter is described in a generated `{Record}Wire` class (its location, wire name, parser and an enum's wire values), so the step uses no reflection and works in a trimmed or Native AOT app.

### 🔢 Arrays in the path and in headers

A path or header parameter whose schema is an array is sent and bound in OpenAPI's `simple` style (the default there):
the items joined by commas.

```yaml
- name: ids
  in: path
  required: true
  schema: { type: array, items: { type: integer } }
- name: X-Tags
  in: header
  schema: { type: array, items: { type: string } }
```

`GET /things/1,2,3` with `X-Tags: a,b` binds `Ids = [1, 2, 3]` and `Tags = ["a", "b"]`; an enum item is sent and read
by its wire value, and an item that does not parse is a 400 naming the parameter. A comma inside an item cannot be told
apart from the delimiter. A path parameter in `label` (`.5`) or `matrix` (`;id=5`) style is not supported
(`ATC_API_OPR037`, an error) - declare it `simple`.

### 🧩 Objects in the query

A query parameter whose schema is a model with one value per property (a string, a number, a boolean, an enum) is sent and bound as OpenAPI serializes it:

| Declaration | On the wire |
|---|---|
| `style: deepObject` (`explode: true`) | `?filter[name]=a&filter[size]=2` |
| `style: form`, `explode: true` (the default for an object) | `?page=3&perPage=10` |

```yaml
- name: filter
  in: query
  style: deepObject
  explode: true
  schema: { $ref: '#/components/schemas/ItemFilter' }
```

The handler reads `parameters.Filter` (an `ItemFilter?`; null when none of its keys was sent). On the server the wire-binding step reads the keys, checks each property as its type (a value that does not parse, or a property the model requires missing from an object that was sent, is a 400 naming the key, `filter[size]`), and the model's generated `TryParse` builds it - so the parameter is described to ApiExplorer as the query parameter it is, and binds the same under the Request Delegate Generator. Both C# clients and the TypeScript clients send each property that is set by its key.

A `form` object whose property is named like another query parameter of the operation is an error (`ATC_API_OPR038`): both would be one key.

Not supported (`ATC_API_OPR037`: a client leaves the parameter out, a server reports an error): `style: form` with `explode: false` (the property names are lost), a property that is an object or an array (OpenAPI defines no serialization for them), an inline object (it has no model type).

### ✅ Validation Attribute Mapping

| OpenAPI Constraint      | C# Attribute                               |
|-------------------------|--------------------------------------------|
| `required`              | `[Required]`                               |
| `minimum`/`maximum`     | `[Range(min, max)]`                        |
| `minLength`/`maxLength` | `[ApiMinLength(min)]`/`[ApiMaxLength(max)]` |
| `pattern`               | `[ApiRegularExpression(@"pattern")]` (an empty string is matched too) |
| `items.pattern`         | `[ApiItemsRegularExpression(@"pattern")]`  |
| `format: email` / `uri` | `[EmailAddress]` / `[ApiAbsoluteUri]`      |
| `$ref` to a string component | the component's constraints       |
| `minItems`/`maxItems`   | `[ApiMinLength(min)]`/`[ApiMaxLength(max)]` |
