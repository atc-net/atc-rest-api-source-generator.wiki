# 🔔 Working with Webhooks

This guide explains how to use OpenAPI 3.1 webhooks with the source generator.

> 💡 Choosing between webhooks, a stream, a SignalR hub and polling? See [[Working with Server Push]].

## 📖 Overview

Webhooks are API callbacks — instead of your server responding to client requests, the API **sends data to your endpoint** when an event occurs. The source generator creates all the infrastructure you need to receive and handle webhook callbacks.

> **Requires OpenAPI 3.1** — Webhooks use the `webhooks` root element, which is only available in OpenAPI 3.1+. For OpenAPI 3.0 specs, use regular paths instead.

## 📦 What Gets Generated

For each webhook definition, the generator creates:

| File | Purpose |
|------|---------|
| `IOn{Name}WebhookHandler` | Handler interface to implement |
| `On{Name}WebhookParameters` | Request body parameter class |
| `On{Name}WebhookResult` | Type-safe result with factory methods |
| `WebhookEndpointExtensions` | Minimal API endpoint registration |
| `WebhookServiceCollectionExtensions` | DI registration template |

## ✍️ Defining Webhooks

### 📄 OpenAPI YAML

Webhooks are defined at the document root level (not inside `paths`):

```yaml
openapi: 3.1.1
info:
  title: My API
  version: 1.0.0

paths:
  # ... your regular API paths ...

webhooks:
  newPet:
    post:
      operationId: onNewPet
      summary: A new pet was added
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Pet'
      responses:
        '200':
          description: Webhook acknowledged
        '400':
          description: Bad request

  orderShipped:
    post:
      operationId: onOrderShipped
      summary: An order was shipped
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ShippingNotification'
      responses:
        '200':
          description: Notification acknowledged
        '202':
          description: Accepted for processing

components:
  schemas:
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

    ShippingNotification:
      type: object
      required:
        - orderId
        - trackingNumber
      properties:
        orderId:
          type: string
          format: uuid
        trackingNumber:
          type: string
        carrier:
          type: string
```

### 📏 Key Rules

- Each webhook has a **name** (e.g., `newPet`, `orderShipped`)
- Use `operationId` to control the generated class names (defaults to `On{WebhookName}`)
- `requestBody` defines the webhook payload (optional — webhooks without a body just signal an event)
- `responses` define the HTTP status codes your handler can return
- Webhooks are typically `post`, but any HTTP method is supported

## ⚙️ Generated Code

### 🧩 Handler Interface

```csharp
namespace MyApi.Generated.Webhooks.Handlers;

[GeneratedCode("Atc.Rest.Api.SourceGenerator", "1.0.0")]
public interface IOnNewPetWebhookHandler
{
    /// <summary>
    /// A new pet was added.
    /// </summary>
    Task<OnNewPetWebhookResult> ExecuteAsync(
        OnNewPetWebhookParameters parameters,
        CancellationToken cancellationToken = default);
}
```

### 📥 Parameter Class

```csharp
namespace MyApi.Generated.Webhooks.Parameters;

[GeneratedCode("Atc.Rest.Api.SourceGenerator", "1.0.0")]
public sealed class OnNewPetWebhookParameters
{
    /// <summary>
    /// The webhook payload.
    /// </summary>
    [Required]
    public Pet Payload { get; init; } = default!;
}
```

The payload is read by the model's generated `BindAsync` (a JSON list by the generated `JsonRequestBodyList<T>`), so a
JSON value that does not convert to its type is a 400 that names it (`"errors": { "birthDate": [...] }`), and where the
operations are validated (`ValidationFilter`, Atc.Rest.MinimalApi) the payload is too: its constraints, keyed by their
JSON names. A payload offered as XML is `[FromBody]`. A payload sent as JSON Lines (`application/jsonl`, a `schema`
or a 3.2 `itemSchema`) is a `StreamedRequestBody<T>` the handler reads record by record - see
[[Working with JSON Lines]].

### 📤 Result Class

Factory methods are generated from your `responses` definitions:

```csharp
namespace MyApi.Generated.Webhooks.Results;

[GeneratedCode("Atc.Rest.Api.SourceGenerator", "1.0.0")]
public sealed class OnNewPetWebhookResult : IResult
{
    private readonly IResult innerResult;

    private OnNewPetWebhookResult(IResult innerResult)
    {
        this.innerResult = innerResult;
    }

    /// <summary>
    /// 200 - Webhook acknowledged
    /// </summary>
    public static OnNewPetWebhookResult Ok()
        => new(TypedResults.Ok());

    /// <summary>
    /// 400 - Bad request
    /// </summary>
    public static OnNewPetWebhookResult BadRequest()
        => new(TypedResults.BadRequest());

    public Task ExecuteAsync(HttpContext httpContext)
        => innerResult.ExecuteAsync(httpContext);
}
```

### 🔗 Endpoint Registration

All webhooks are registered under a route group (default: `/webhooks`):

```csharp
namespace MyApi.Generated.Webhooks.Endpoints;

[GeneratedCode("Atc.Rest.Api.SourceGenerator", "1.0.0")]
public static class WebhookEndpointExtensions
{
    public static IEndpointRouteBuilder MapMyApiWebhooks(
        this IEndpointRouteBuilder endpoints)
    {
        var webhooksGroup = endpoints.MapGroup("/webhooks")
            .WithTags("Webhooks");

        webhooksGroup
            .MapPost(
                "/new-pet",
                async (
                    [AsParameters] OnNewPetWebhookParameters parameters,
                    IOnNewPetWebhookHandler handler,
                    CancellationToken cancellationToken
                ) =>
                {
                    return await handler.ExecuteAsync(
                        parameters,
                        cancellationToken);
                })
            .WithSummary("A new pet was added")
            .WithName(ApiOperations.Webhooks.OnNewPet)   // = "onNewPet"
            .AddEndpointFilter<ValidationFilter<OnNewPetWebhookParameters>>()
            .WithRequestBodyProblems()
            .Accepts<Pet>("application/json")
            .Produces(StatusCodes.Status200OK)
            .ProducesProblem(StatusCodes.Status400BadRequest);

        // ... more webhooks ...

        return endpoints;
    }
}
```

> 💡 **Non-standard verbs are honoured.** Webhooks are almost always `post:`, but one declared with an
> OpenAPI 3.2 `query:` operation, or a custom `additionalOperations` verb such as `LINK`, is now
> registered on **that** verb via `MapMethods` rather than being silently downgraded to `POST`:
>
> ```csharp
> webhooksGroup
>     .MapMethods(
>         "/resource-lookup",
>         new[] { "QUERY" },
>         async (
> ```
>
> The standard verbs keep their dedicated `MapPost` / `MapGet` / … as shown above. See
> [[Working with OpenAPI]] → *HTTP QUERY and Custom Verbs*.

## 🛠️ Implementing Handlers

Create your handler implementation in the Domain project:

```csharp
using MyApi.Generated.Webhooks.Handlers;
using MyApi.Generated.Webhooks.Parameters;
using MyApi.Generated.Webhooks.Results;

namespace MyApi.Domain.Handlers.Webhooks;

public sealed class OnNewPetWebhookHandler : IOnNewPetWebhookHandler
{
    private readonly ILogger<OnNewPetWebhookHandler> logger;
    private readonly IPetRepository repository;

    public OnNewPetWebhookHandler(
        ILogger<OnNewPetWebhookHandler> logger,
        IPetRepository repository)
    {
        this.logger = logger;
        this.repository = repository;
    }

    public async Task<OnNewPetWebhookResult> ExecuteAsync(
        OnNewPetWebhookParameters parameters,
        CancellationToken cancellationToken = default)
    {
        var pet = parameters.Payload;

        logger.LogInformation("Received new pet webhook: {PetName} (ID: {PetId})", pet.Name, pet.Id);

        try
        {
            await repository.SyncPetAsync(pet, cancellationToken);
            return OnNewPetWebhookResult.Ok();
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Failed to process new pet webhook");
            return OnNewPetWebhookResult.BadRequest();
        }
    }
}
```

## 🔌 Wiring Up in Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register webhook handlers
builder.Services.AddScoped<IOnNewPetWebhookHandler, OnNewPetWebhookHandler>();
builder.Services.AddScoped<IOnOrderShippedWebhookHandler, OnOrderShippedWebhookHandler>();

var app = builder.Build();

// Map webhook endpoints
app.MapMyApiWebhooks();

// Map regular API endpoints
app.MapEndpoints();

app.Run();
```

## 🔧 Configuration

### 📌 Marker File Options

In your `.atc-rest-api-server` marker file:

```json
{
  "generateWebhooks": true,
  "webhookBasePath": "/webhooks"
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `generateWebhooks` | `boolean` | `true` | Enable/disable webhook generation |
| `webhookBasePath` | `string` | `"/webhooks"` | Route prefix for webhook endpoints |

### 🏷️ Naming Convention

| YAML | Interface | Parameters | Result | Route |
|------|-----------|------------|--------|-------|
| `newPet` | `IOnNewPetWebhookHandler` | `OnNewPetWebhookParameters` | `OnNewPetWebhookResult` | `/webhooks/new-pet` |
| `orderShipped` | `IOnOrderShippedWebhookHandler` | `OnOrderShippedWebhookParameters` | `OnOrderShippedWebhookResult` | `/webhooks/order-shipped` |
| `userActivity` | `IOnUserActivityWebhookHandler` | `OnUserActivityWebhookParameters` | `OnUserActivityWebhookResult` | `/webhooks/user-activity` |

The `operationId` overrides the default naming. If you specify `operationId: handleNewPet`, the handler becomes `IHandleNewPetWebhookHandler`.

### 🗂️ Namespace Structure

```
{ProjectName}.Generated.Webhooks.Handlers/     — Handler interfaces
{ProjectName}.Generated.Webhooks.Parameters/    — Parameter classes
{ProjectName}.Generated.Webhooks.Results/       — Result classes
{ProjectName}.Generated.Webhooks.Endpoints/     — Endpoint registration
{ProjectName}.Generated.DependencyInjection/    — DI registration
```

## 🚦 Response Status Codes

The result class factory methods are generated from your `responses` definition:

| Status Code | Factory Method | TypedResults Equivalent |
|------------|----------------|------------------------|
| `200` | `Ok()` | `TypedResults.Ok()` |
| `201` | `Created()` | `TypedResults.StatusCode(201)` |
| `202` | `Accepted()` | `TypedResults.StatusCode(202)` |
| `204` | `NoContent()` | `TypedResults.NoContent()` |
| `400` | `BadRequest()` | `TypedResults.BadRequest()` |
| `401` | `Unauthorized()` | `TypedResults.Unauthorized()` |
| `403` | `Forbidden()` | `TypedResults.StatusCode(403)` (a plain 403, not an authentication challenge) |
| `404` | `NotFound()` | `TypedResults.NotFound()` |
| `409` | `StatusCode409()` | `TypedResults.Conflict()` |
| `500` | `InternalServerError()` | `TypedResults.StatusCode(500)` |
| `default` | `Error()` | `TypedResults.StatusCode(500)` |
| Other | `StatusCode{N}()` | `TypedResults.StatusCode(N)` |

If no `responses` are defined, a default `Ok()` method is generated.

Webhook factories are acknowledgements without a body. With the generated host wiring (`AddProblemDetails()` +
`UseStatusCodePages()`, on by default since 3.0), their error statuses still reach the sender as an RFC 9457
ProblemDetails - see [[Working with Error Responses]].

## 📭 Webhooks Without a Payload

For event-only webhooks (no request body), the handler interface omits the parameters class:

```yaml
webhooks:
  systemHeartbeat:
    post:
      operationId: onSystemHeartbeat
      summary: System heartbeat signal
      responses:
        '200':
          description: Heartbeat acknowledged
```

```csharp
public interface IOnSystemHeartbeatWebhookHandler
{
    Task<OnSystemHeartbeatWebhookResult> ExecuteAsync(
        CancellationToken cancellationToken = default);
}
```

## ➡️ Next Steps

- [[Working with Security]] — Protect webhook endpoints with authentication
- [[Working with Validations]] — Add FluentValidation to webhook parameters
- [[Getting Started with Basic]] — Set up your first project
