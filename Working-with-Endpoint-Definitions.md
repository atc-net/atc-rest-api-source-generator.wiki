# 🛣️ Working with Endpoint Definitions

This guide explains the `IEndpointDefinition` pattern used by the generated minimal API endpoints.

## 🌟 Overview

The source generator creates structured endpoint definitions that implement the `IEndpointDefinition` interface. Each path segment gets its own definition class with route mapping, parameter binding, and OpenAPI metadata. All definition classes are emitted side by side in the shared `Endpoints` folder and namespace, since their type names are already segment-prefixed.

## 📂 Generated Structure

For an API with `/pets` and `/users` path segments:

```
Generated/
└── Endpoints/
    ├── IEndpointDefinition.cs           # Shared interface
    ├── PetsEndpointDefinition.cs
    ├── UsersEndpointDefinition.cs
    ├── EndpointDefinitionExtensions.cs  # One Map{Segment}Endpoints() per segment
    └── EndpointMappingExtensions.cs     # MapEndpoints() — maps all segments
```

## ⚙️ Generated Code

### 🔌 IEndpointDefinition Interface

Generated once in the shared `Endpoints` namespace:

```csharp
namespace MyApi.Generated.Endpoints;

[GeneratedCode("Atc.Rest.Api.SourceGenerator", "1.0.0")]
public interface IEndpointDefinition
{
    void DefineEndpoints(WebApplication app);
}
```

### 📋 Endpoint Definition Class

Each path segment gets a definition class, all sharing the root `Endpoints` namespace:

```csharp
namespace MyApi.Generated.Endpoints;

[GeneratedCode("Atc.Rest.Api.SourceGenerator", "1.0.0")]
public sealed class PetsEndpointDefinition : IEndpointDefinition
{
    internal const string ApiRouteBase = "/pets";

    public void DefineEndpoints(WebApplication app)
    {
        var pets = app
            .MapGroup(ApiRouteBase)
            .WithTags("Pets");

        pets
            .MapGet("/", ListPets)
            .WithName(global::MyApi.Generated.ApiOperations.ListPets)
            .WithSummary("List all pets")
            .Produces<List<Pet>>()
            .ProducesValidationProblem();

        pets
            .MapGet("{petId}", GetPetById)
            .WithName(global::MyApi.Generated.ApiOperations.GetPetById)
            .WithSummary("Get a pet by ID")
            .Produces<Pet>()
            .ProducesProblem(StatusCodes.Status404NotFound);

        pets
            .MapPost("/", CreatePet)
            .WithName(global::MyApi.Generated.ApiOperations.CreatePet)
            .WithSummary("Create a pet")
            .Produces<Pet>(StatusCodes.Status201Created)
            .ProducesValidationProblem();
    }

    internal async Task<IResult> ListPets(
        [FromServices] IListPetsHandler handler,
        [AsParameters] ListPetsParameters parameters,
        CancellationToken cancellationToken)
        => ListPetsResult.ToIResult(
            await handler.ExecuteAsync(parameters, cancellationToken));

    internal async Task<IResult> GetPetById(
        [FromServices] IGetPetByIdHandler handler,
        [AsParameters] GetPetByIdParameters parameters,
        CancellationToken cancellationToken)
        => GetPetByIdResult.ToIResult(
            await handler.ExecuteAsync(parameters, cancellationToken));

    // ... more endpoint methods ...
}
```

### 🏷️ Operation names: `ApiOperations`

Every endpoint is named after its operation (`.WithName(...)`, the operationId in PascalCase). The names are generated
once, as constants, into `{Project}.Generated.ApiOperations` - and the endpoints are named with them:

```csharp
namespace MyApi.Generated;

public static class ApiOperations
{
    /// <summary>
    /// <c>GET /pets</c>: List all pets
    /// </summary>
    public const string ListPets = "ListPets";

    /// <summary>
    /// <c>GET /pets/{petId}</c>: Get a pet by ID
    /// </summary>
    public const string GetPetById = "GetPetById";

    /// <summary>
    /// The name of each webhook endpoint.
    /// </summary>
    public static class Webhooks
    {
        public const string OnNewPet = "onNewPet";   // a webhook keeps its operationId as written
    }
}
```

Use them wherever code singles out operations, instead of repeating the names as strings - a rename in the
specification then breaks the build instead of silently changing what the code does:

```csharp
// A middleware that skips some operations
private static readonly HashSet<string> NotAudited = [ApiOperations.ListPets, ApiOperations.GetPetById];

app.Use(async (context, next) =>
{
    var name = context.GetEndpoint()?.Metadata.GetMetadata<IEndpointNameMetadata>()?.EndpointName;
    if (name is null || !NotAudited.Contains(name))
    {
        // audit the request
    }

    await next(context);
});

// A link to an endpoint
var url = linkGenerator.GetPathByName(ApiOperations.GetPetById, new { petId });
```

The generated C# clients (`TypedClient` and `EndpointPerOperation`) get the same class in their own
`{Project}.Generated` namespace, so a client can name an operation the way its server does (webhooks are left out:
a client does not call them). Deprecated operations are listed only when `includeDeprecated` is on, like their
endpoints.

### 🗺️ Endpoint Mapping Extensions

Two extension classes are generated, both in the root `Endpoints` namespace.

`EndpointDefinitionExtensions` exposes one `Map{Segment}Endpoints()` method per path segment, each instantiating that segment's definition class:

```csharp
public static class EndpointDefinitionExtensions
{
    public static WebApplication MapPetsEndpoints(this WebApplication app)
    {
        new PetsEndpointDefinition().DefineEndpoints(app);
        return app;
    }

    public static WebApplication MapUsersEndpoints(this WebApplication app)
    {
        new UsersEndpointDefinition().DefineEndpoints(app);
        return app;
    }
}
```

`EndpointMappingExtensions` aggregates them into the single entry point you call from `Program.cs`:

```csharp
public static class EndpointMappingExtensions
{
    public static WebApplication MapEndpoints(this WebApplication app)
    {
        app.MapPetsEndpoints();
        app.MapUsersEndpoints();
        return app;
    }
}
```

> 💡 Call `MapEndpoints()` to register everything, or call an individual `Map{Segment}Endpoints()` when you need to map only part of the API. When the segment adds nothing (the spec has only one path segment, or the segment repeats the last part of the root namespace) the operations are mapped by `MapApiEndpoints()` instead, which `MapEndpoints()` calls as well - so `MapEndpoints()` is the one call that always works.

## 🔧 Configuration

### UseMinimalApiPackage

Controls where the `IEndpointDefinition` interface comes from:

```json
{
  "useMinimalApiPackage": "auto"
}
```

| Value | Behavior |
|-------|----------|
| `"auto"` | Use `Atc.Rest.MinimalApi` package if referenced, otherwise generate locally (default) |
| `"enabled"` | Always use from `Atc.Rest.MinimalApi` NuGet package (error if not referenced) |
| `"disabled"` | Always generate the interface locally |

### UseValidationFilter

Adds FluentValidation filter to endpoint definitions:

```json
{
  "useMinimalApiPackage": "enabled",
  "useValidationFilter": "enabled"
}
```

When enabled, endpoint definitions include `.AddEndpointFilter<ValidationFilter<T>>()` for request validation.

## 🚀 Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddPetStoreApi();             // ProblemDetails, JSON options, policies
builder.Services.AddApiHandlersFromDomain();   // handlers from the Domain project

var app = builder.Build();

app.MapPetStoreApi();                          // the middleware the endpoints rely on, then every endpoint

app.Run();
```

`Map{Api}Api()` calls `MapEndpoints()` after the middleware the generated endpoints rely on (status code pages, the
error handler, authentication, the rate limiter, the output cache). Call `MapEndpoints()` - or one
`Map{Segment}Endpoints()` - yourself only in a host that builds that pipeline itself; the list is on
[Host wiring](Working-with-Error-Responses#host-wiring-addproblemdetails--usestatuscodepages).

### What `Add{Api}Api()` and `Map{Api}Api()` change in your host

Both are generated from your specification, so they only add what the specification uses. Each step has a switch;
all switches are on by default. Rows marked "if the spec has it" are generated only when the specification uses that
feature.

**`builder.Services.Add{Api}Api(o => ...)`** - services (`ApiServiceOptions`)

| Registers | When | Switch |
|---|---|---|
| `AddProblemDetails()` - RFC 9457 bodies for errors raised outside the handlers | always | `UseProblemDetails` |
| An `application/problem+xml` writer, ahead of the JSON one | the spec has XML bodies | `UseProblemDetails` |
| JSON options: `AllowOutOfOrderMetadataProperties = true` (a discriminator may stand anywhere in the object) | always | - |
| JSON options: the generated enum converter, first in the list (enums are written as the spec writes them, whatever enum converter the host adds) | the spec has enums | - |
| Rate limiting policies (`x-ratelimit-*`) | if the spec has it | `UseRateLimiting` |
| Output cache policies (`x-cache-*`) | if the spec has it | `UseOutputCaching` |
| API versioning | if the spec has it | `UseVersioning` |
| Authorization policies from the security schemes | if the spec has it | `UseSecurity` |

It does not register your handlers or validators: call the handler project's `AddApiHandlersFrom{HandlerProject}()`
next to it (and `AddApiValidatorsFrom{HandlerProject}()` when that project has validators) - the suffix is the last part
of the handler project's assembly name, so `Contoso.Api.Domain` gives `AddApiHandlersFromDomain()`.

**`app.Map{Api}Api(o => ...)`** - the pipeline, in this order (`ApiMiddlewareOptions`)

| # | Adds | When | Switch |
|---|---|---|---|
| 1 | `UseGlobalErrorHandler()` (Atc.Rest.MinimalApi) - outermost, so an exception from authentication or the limiter is a ProblemDetails too | Atc.Rest.MinimalApi referenced (marker `useGlobalErrorHandler`) | `UseGlobalErrorHandler`, `ConfigureErrorHandling` |
| 1 | `UseExceptionHandler()` - an unhandled exception as a ProblemDetails 500 | otherwise, outside Development, ProblemDetails registered | `UseExceptionHandler` |
| 2 | `UseStatusCodePages()` - a ProblemDetails body for an error response that has none (401, 404, 429, ...) | ProblemDetails registered | `UseStatusCodePages` |
| 3 | `UseRateLimiter()` - before authentication, so a rejected request costs no token check | if the spec has it | `UseRateLimiter` |
| 4 | `UseAuthentication()` + `UseAuthorization()` | an operation requires security | `UseAuthentication`, `UseAuthorization` |
| 3/4 | the rate limiter after authentication instead | a policy partitions by user | - |
| 5 | `UseOutputCache()` - after authentication; skipped when the host added it already | if the spec has it | `UseOutputCache` |
| 6 | `MapEndpoints()` - every endpoint | always | - |

`o.HostOwnsPipeline = true` turns off the error handler, status code pages and authentication in one go, for a host
that adds them itself - one that adds authentication only in some environments must; the rate limiter, the output
cache and the endpoints stay (a host's own `UseRateLimiter()` next to it is redundant and harmless). Nothing else is touched: no CORS, no
HTTPS redirection, no OpenAPI document or API browser - those stay in your `Program.cs`. Open the generated
`UnifiedServiceCollectionExtensions` and `UnifiedWebApplicationExtensions` to see exactly what your specification
produces (`EmitCompilerGeneratedFiles`, or F12 in the IDE).

### Polymorphic Endpoint Collection

Since all definition classes implement the shared `IEndpointDefinition` interface, you can collect and apply them dynamically:

```csharp
// Discover and register all endpoint definitions
var endpointDefinitions = typeof(PetsEndpointDefinition).Assembly
    .GetTypes()
    .Where(t => typeof(IEndpointDefinition).IsAssignableFrom(t) && !t.IsInterface)
    .Select(Activator.CreateInstance)
    .Cast<IEndpointDefinition>();

foreach (var definition in endpointDefinitions)
{
    definition.DefineEndpoints(app);
}
```

## 📋 Grouping Strategies

The `subFolderStrategy` setting controls how operations are grouped into endpoint definitions:

| Strategy | Grouping | Example |
|----------|----------|---------|
| `"FirstPathSegment"` (default) | By first path segment | `/pets/*` -> `PetsEndpointDefinition` |
| `"OpenApiTag"` | By OpenAPI operation tag | Tag `pets` -> `PetsEndpointDefinition` |

```json
{
  "subFolderStrategy": "FirstPathSegment"
}
```

## ➡️ Next Steps

- [[Getting Started with Basic]] — Create your first project
- [[Working with Validations]] — Add FluentValidation
- [[Working with Versioning]] — Version your endpoints
- [[Marker Files]] — Full configuration reference
