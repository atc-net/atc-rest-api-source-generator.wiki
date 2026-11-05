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

builder.Services.AddPetStoreApiServices();    // ProblemDetails, JSON options, policies
builder.Services.AddApiHandlersFromDomain();  // handlers from the Domain project

var app = builder.Build();

app.UsePetStoreApiMiddleware();  // the middleware the endpoints rely on
app.MapPetStoreApiEndpoints();   // every endpoint, no middleware

app.Run();
```

`Use{Api}ApiMiddleware()` adds the middleware the generated endpoints rely on (the error handler, status code pages,
authentication, the rate limiter, the output cache); `Map{Api}ApiEndpoints()` then calls `MapEndpoints()` and adds no
middleware - and throws at startup when `Use{Api}ApiMiddleware()` was not called first. A host that builds that pipeline itself
skips `Use{Api}ApiMiddleware()` and calls `Map{Api}ApiEndpoints(requireUse: false)` - or `MapEndpoints()`, or one
`Map{Segment}Endpoints()`; the list is on
[Host wiring](Working-with-Error-Responses#host-wiring-addproblemdetails--usestatuscodepages).

> ℹ️ **The names say what each method does (3.3+):** `Add{Api}ApiServices()` registers services,
> `Use{Api}ApiMiddleware()` adds middleware, `Map{Api}ApiEndpoints()` maps endpoints. 3.0 - 3.2 called them
> `Add{Api}Api()`, `Use{Api}Api()` and `Map{Api}Api()`, which are no longer generated: rename the three calls in
> `Program.cs`. The arguments are the same.

### What `Add{Api}ApiServices()` and `Use{Api}ApiMiddleware()` change in your host

Both are generated from your specification, so they only add what the specification uses. Each step has a switch;
all switches are on by default. Rows marked "if the spec has it" are generated only when the specification uses that
feature.

**`builder.Services.Add{Api}ApiServices(o => ...)`** - services (`ApiServiceOptions`)

| Registers | When | Switch |
|---|---|---|
| `AddProblemDetails()` - RFC 9457 bodies for errors raised outside the handlers | always | `UseProblemDetails` |
| An `application/problem+xml` writer, ahead of the JSON one | the spec has XML bodies | `UseProblemDetails` |
| JSON options: `AllowOutOfOrderMetadataProperties = true` (a discriminator may stand anywhere in the object) | the spec has a polymorphic (`oneOf`/`anyOf`) schema | - |
| JSON options: the generated enum converter, first in the list (enums are written as the spec writes them, whatever enum converter the host adds) | the spec has enums | - |
| Rate limiting policies (`x-ratelimit-*`) | if the spec has it | `UseRateLimiting` |
| Output cache policies (`x-cache-*`) | if the spec has it | `UseOutputCaching` |
| API versioning | if the spec has it | `UseVersioning` |
| Authorization policies from the security schemes | if the spec has it | `UseSecurity` |

It does not register your handlers or validators: call the handler project's `AddApiHandlersFrom{HandlerProject}()`
next to it (and `AddApiValidatorsFrom{HandlerProject}()` when that project has validators) - the suffix is the last part
of the handler project's assembly name, so `Contoso.Api.Domain` gives `AddApiHandlersFromDomain()`.

**`app.Use{Api}ApiMiddleware(o => ...)`** - the pipeline, in this order (`ApiMiddlewareOptions`)

| # | Adds | When | Switch |
|---|---|---|---|
| 1 | `UseGlobalErrorHandler()` (Atc.Rest.MinimalApi) - outermost, so an exception from authentication or the limiter is a ProblemDetails too | Atc.Rest.MinimalApi referenced (marker `useGlobalErrorHandler`) | `UseGlobalErrorHandler`, `ConfigureErrorHandling` |
| 1 | `UseExceptionHandler()` - an unhandled exception as a ProblemDetails 500 | otherwise, outside Development, ProblemDetails registered | `UseExceptionHandler` |
| 2 | `UseStatusCodePages()` - a ProblemDetails body for an error response that has none (401, 404, 429, ...) | ProblemDetails registered | `UseStatusCodePages` |
| 3 | The host's own middleware (CORS, HSTS, HTTPS redirection, ...) - inside the error handling, before authentication | you set it | `AfterErrorHandling` |
| 4 | `UseRateLimiter()` - before authentication, so a rejected request costs no token check | if the spec has it | `UseRateLimiter` |
| 5 | `UseAuthentication()` + `UseAuthorization()` | an operation requires security | `UseAuthentication`, `UseAuthorization` |
| 4/5 | the rate limiter after authentication instead | a policy partitions by user | - |
| 6 | `UseOutputCache()` - after authentication; skipped when the host added it already | if the spec has it | `UseOutputCache` |

**`app.Map{Api}ApiEndpoints()`** - every endpoint (`MapEndpoints()`), no middleware. Call it after `Use{Api}ApiMiddleware()`: without that
call it throws an `InvalidOperationException` at startup that says so. A host that adds the middleware itself calls
`Map{Api}ApiEndpoints(requireUse: false)`.

`o.AfterErrorHandling = pipeline => pipeline.UseCors()` puts the host's own middleware at the spot it belongs: what it
throws is a ProblemDetails 500, what it answers empty gets a ProblemDetails body, and CORS runs before authentication
as ASP.NET requires. A host that adds some middleware itself turns off that switch - one that adds authentication only
in some environments must: `o.UseAuthentication = false; o.UseAuthorization = false;` (set the switches your
specification has - see the "When" column). A host that orders its whole pipeline skips `Use{Api}ApiMiddleware()`, adds
every row above itself and calls `Map{Api}ApiEndpoints(requireUse: false)`. Nothing else is added: no CORS or HTTPS redirection of its own, no OpenAPI document or API
browser - those stay in your `Program.cs`. Open the generated
`UnifiedServiceCollectionExtensions` and `UnifiedWebApplicationExtensions` to see exactly what your specification
produces (`EmitCompilerGeneratedFiles`, or F12 in the IDE).

**Why the generator adds no HSTS, HTTPS redirection or CORS.** `Use{Api}ApiMiddleware()` adds what the specification
describes: how errors look, rate limits, security, caching. HSTS, HTTPS redirection and CORS describe the
deployment, not the API, and the right choice differs per host and per environment:

- **HSTS** belongs to whoever terminates TLS. Behind a proxy, gateway or ingress, that is often not the app. The
  policy (`max-age`, `includeSubDomains`, `preload`) is for the whole domain, and browsers remember it, so turning it
  on by default is not safe. Only browsers read it; an `HttpClient` ignores it.
- **HTTPS redirection** is wrong for most APIs: a client that calls `http://` has already sent its token in clear
  text, and a redirect hides that. Behind a proxy without forwarded headers it loops. Microsoft recommends not
  listening on HTTP or rejecting it for an API.
- **CORS** names the browser origins that may call the API, which the specification does not know.
- **Not from the specification.** `servers` lists addresses for documentation (often `http://localhost` too), and a
  security scheme is about authentication, not transport. An `x-` extension would put one environment's settings
  into the contract every client is generated from.

So the host adds them, and `AfterErrorHandling` is the spot for them: inside the error handling and before the rate
limiter and authentication. A middleware added **after** `Use{Api}ApiMiddleware()` never sees a request the limiter or
authentication rejects, so a 401 or 429 gets no `Strict-Transport-Security` header and no CORS headers (a browser
then sees a CORS error instead of the 401). Before `Use{Api}ApiMiddleware()` works for HSTS and for middleware that should see
the final response, such as `UseHttpLogging()`, which inside the error handling never sees the ProblemDetails 500
the error handler writes.

```csharp
if (app.Environment.IsDevelopment())
{
    app.UseHttpLogging();                     // outermost: logs the final response, error bodies too
}

app.UseContosoApiMiddleware(o => o.AfterErrorHandling = pipeline =>
{
    if (!app.Environment.IsDevelopment())
    {
        pipeline.UseHsts();                   // as the ASP.NET templates do; configure it with AddHsts(...)
    }

    pipeline.UseCors();
});
app.MapContosoApiEndpoints();
```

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
