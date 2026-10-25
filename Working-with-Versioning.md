# 🔢 Working with API Versioning

This guide shows how to configure API versioning in your OpenAPI specification and what code gets generated.

## 📖 Overview

API versioning allows you to evolve your API while maintaining backward compatibility. The generator supports three versioning strategies using ASP.NET Core's `Asp.Versioning` package.

| Strategy           | Location        | Example                     |
|--------------------|-----------------|-----------------------------|
| 🔍 **QueryString** | Query parameter | `GET /pets?api-version=1.0` |
| 🛤️ **UrlSegment**  | URL path        | `GET /v1/pets`              |
| 📨 **Header**      | HTTP header     | `X-Api-Version: 1.0`        |

> 💡 **Tip**: For simpler URL-based versioning without ASP.NET Core API Versioning package, consider using the OpenAPI `servers` section with `useServersBasePath: true`. See [Servers Base Path](Working-with-OpenAPI#-servers-base-path) for details.

---

## ⚙️ Marker File Configuration

Configure versioning in your `.atc-rest-api-server` marker file:

```json
{
  "generate": true,
  "validateSpecificationStrategy": "Standard",
  "versioningStrategy": "QueryString",
  "defaultApiVersion": "1.0",
  "reportApiVersions": true,
  "assumeDefaultVersionWhenUnspecified": true
}
```

---

## 🔀 Versioning Strategies

### 🔍 Query String (Default)

Version is specified as a query parameter. This is the most common approach and works with all HTTP clients.

**⚙️ Configuration:**

```json
{
  "versioningStrategy": "QueryString",
  "versionQueryParameterName": "api-version",
  "defaultApiVersion": "1.0"
}
```

**📝 Usage:**

```http
GET /pets?api-version=1.0 HTTP/1.1
Host: api.example.com
```

**✅ Benefits:**

- Works with all HTTP clients and browsers
- Easy to test and debug
- Version visible in logs
- Can assume default version when unspecified

---

### 🛤️ URL Segment

Version is embedded in the URL path. This provides the cleanest URLs when versioning is always required.

**⚙️ Configuration:**

```json
{
  "versioningStrategy": "UrlSegment",
  "versionRouteSegmentTemplate": "v{version:apiVersion}",
  "defaultApiVersion": "1.0"
}
```

**📝 Usage:**

```http
GET /v1/pets HTTP/1.1
Host: api.example.com
```

**⚙️ Generated Route:**

```csharp
var pets = app
    .MapGroup("/v{version:apiVersion}/pets")
    .WithApiVersionSet(versionSet)
    .WithTags("Pets");
```

**✅ Benefits:**

- Version is explicit and always visible
- Clean, self-documenting URLs
- Common in public APIs (GitHub, Stripe, etc.)

> ⚠️ **Note:** URL Segment versioning always requires explicit version in the URL. `AssumeDefaultVersionWhenUnspecified` is ignored for this strategy.

---

### 📨 Header

Version is specified in a custom HTTP header. This keeps URLs clean but requires header support from clients.

**⚙️ Configuration:**

```json
{
  "versioningStrategy": "Header",
  "versionHeaderName": "X-Api-Version",
  "defaultApiVersion": "1.0"
}
```

**📝 Usage:**

```http
GET /pets HTTP/1.1
Host: api.example.com
X-Api-Version: 1.0
```

**✅ Benefits:**

- Clean URLs without version clutter
- Good for internal APIs
- Version hidden from URL logs

---

## 📋 Configuration Options

| Option                                | Type   | Default                   | Description                                   |
|---------------------------------------|--------|---------------------------|-----------------------------------------------|
| `versioningStrategy`                  | enum   | `None`                    | `None`, `QueryString`, `UrlSegment`, `Header` |
| `defaultApiVersion`                   | string | `"1.0"`                   | Default version (format: `major.minor`)       |
| `versionQueryParameterName`           | string | `"api-version"`           | Query parameter name (QueryString only)       |
| `versionHeaderName`                   | string | `"X-Api-Version"`         | Header name (Header only)                     |
| `versionRouteSegmentTemplate`         | string | `"v{version:apiVersion}"` | Route template (UrlSegment only)              |
| `reportApiVersions`                   | bool   | `true`                    | Include version headers in responses          |
| `assumeDefaultVersionWhenUnspecified` | bool   | `true`                    | Use default when client omits version         |

---

## ⚙️ Generated Code

### 💉 Versioning Dependency Injection

When versioning is enabled, the generator creates a versioning DI extension. The method name is `Add{Project}ApiVersioning()`, where `{Project}` is the last dot-segment of the project name with any trailing `Api` suffix stripped (e.g. `PetStore` → `AddPetStoreApiVersioning()`, `MyCompany.Product.Api` → `AddApiVersioning()`). See the [[API Reference]] for the full naming convention.

```csharp
// PetStore.Versioning.DependencyInjection.g.cs
namespace PetStore.Generated.DependencyInjection;

[GeneratedCode("Atc.Rest.Api.SourceGenerator", "1.0.0")]
public static class ApiVersioningServiceCollectionExtensions
{
    public static IServiceCollection AddPetStoreApiVersioning(this IServiceCollection services)
    {
        services.AddApiVersioning(options =>
        {
            options.DefaultApiVersion = new ApiVersion(1, 0);
            options.AssumeDefaultVersionWhenUnspecified = true;
            options.ReportApiVersions = true;
            options.ApiVersionReader = new QueryStringApiVersionReader("api-version");
        });

        return services;
    }
}
```

**📝 Usage in Program.cs:**

```csharp
var builder = WebApplication.CreateBuilder(args);

// ✅ Register API versioning
builder.Services.AddPetStoreApiVersioning();

// ✅ Register handlers
builder.Services.AddApiHandlersFromDomain();

var app = builder.Build();

app.MapEndpoints();
app.Run();
```

---

### 🛣️ Endpoint Registration

When versioning is enabled, endpoints are registered with API version set:

```csharp
public sealed class PetsEndpointDefinition : IEndpointDefinition
{
    public void DefineEndpoints(WebApplication app)
    {
        var versionSet = app.NewApiVersionSet()
            .HasApiVersion(new ApiVersion(1, 0))
            .ReportApiVersions()
            .Build();

        var pets = app
            .MapGroup("/pets")
            .WithApiVersionSet(versionSet)
            .WithTags("Pets");

        pets
            .MapGet("/", ListPets)
            .WithName(ApiOperations.ListPets)
            .MapToApiVersion(new ApiVersion(1, 0));

        pets
            .MapPost("/", CreatePet)
            .WithName(ApiOperations.CreatePet)
            .MapToApiVersion(new ApiVersion(1, 0));
    }
}
```

For **UrlSegment** versioning, the route includes the version:

```csharp
var pets = app
    .MapGroup("/v{version:apiVersion}/pets")
    .WithApiVersionSet(versionSet)
    .WithTags("Pets");
```

---

## 📤 Response Headers

When `reportApiVersions` is enabled, ASP.NET Core adds these headers to responses:

| Header                    | Description                                   |
|---------------------------|-----------------------------------------------|
| `api-supported-versions`  | List of supported versions (e.g., `1.0, 2.0`) |
| `api-deprecated-versions` | List of deprecated versions                   |

---

## 📦 Required Packages

To use API versioning, add this package to your API project:

```xml
<ItemGroup>
  <PackageReference Include="Asp.Versioning.Http" Version="8.*" />
</ItemGroup>
```

---

## 📚 Quick Reference

### ⚖️ Strategy Comparison

| Aspect             | QueryString             | UrlSegment    | Header               |
|--------------------|-------------------------|---------------|----------------------|
| 🌐 Client support  | Universal               | Universal     | Requires headers     |
| 🔗 URL appearance  | `/pets?api-version=1.0` | `/v1/pets`    | `/pets`              |
| 🎯 Default version | Supported               | Not supported | Supported            |
| 👁️ Visibility      | Query string            | URL path      | Headers              |
| 💾 Caching         | Varies by query         | Varies by URL | May need Vary header |

### 📋 Configuration Patterns

**🔍 Minimal (default QueryString):**

```json
{
  "versioningStrategy": "QueryString"
}
```

**🛤️ URL Segment with custom template:**

```json
{
  "versioningStrategy": "UrlSegment",
  "versionRouteSegmentTemplate": "v{version:apiVersion}",
  "defaultApiVersion": "2.0"
}
```

**📨 Header with custom name:**

```json
{
  "versioningStrategy": "Header",
  "versionHeaderName": "Api-Version",
  "defaultApiVersion": "1.0"
}
```
