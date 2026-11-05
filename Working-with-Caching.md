# 🗄️ Working with Caching

This guide shows how to configure server-side caching in your OpenAPI specification using either **Output Caching** (endpoint-level) or **HybridCache** (handler-level).

## 📖 Overview

Caching improves API performance by storing frequently accessed data closer to the consumer. The generator supports **two caching approaches**:

| Approach              | `x-cache-type`     | Level    | Generated Code        | Best For                  |
|-----------------------|--------------------|----------|-----------------------|---------------------------|
| 📤 **Output Caching** | `output` (default) | Endpoint | `.CacheOutput()`      | Simple, automatic caching |
| 🔀 **HybridCache**    | `hybrid`           | Handler  | `HybridCache` helpers | Complex, explicit caching |

**✨ Key Features:**

- 🔀 Two caching strategies: Output Caching and HybridCache
- 📛 Named policies (like rate limiting pattern)
- 🏠 L1 (in-memory) + 🌐 L2 (distributed) with HybridCache
- 🛡️ Stampede protection with HybridCache
- 🏷️ Tag-based invalidation for both approaches
- 📊 Hierarchical configuration inheritance

---

## 🤔 Choosing Your Cache Type

### 📤 Output Caching (Endpoint-Level)

**Output Caching** automatically caches the entire HTTP response at the endpoint level. The framework manages everything.

```yaml
paths:
  /products:
    x-cache-type: output
    x-cache-policy: products
    x-cache-expiration-seconds: 60
    x-cache-vary-by-query:
      - page
      - limit
    get:
      operationId: listProducts
      responses:
        '200':
          description: OK
```

**⚙️ Generated Endpoint:**

```csharp
products
    .MapGet("/", ListProducts)
    .WithName(ApiOperations.ListProducts)
    .CacheOutput(OutputCachePolicies.Products);
```

**✅ When to use Output Caching:**

- Simple GET endpoints returning static or semi-static data
- Response doesn't vary by user identity
- No need for programmatic cache invalidation
- Want automatic response caching without handler code

### 🔀 HybridCache (Handler-Level)

**HybridCache** provides fine-grained control. You write the caching logic in your handler.

```yaml
paths:
  /products/{productId}:
    x-cache-type: hybrid
    x-cache-policy: product-detail
    x-cache-mode: hybrid              # L1+L2 storage
    x-cache-expiration-seconds: 300
    get:
      operationId: getProductById
      responses:
        '200':
          description: OK
```

**✅ When to use HybridCache:**

- Complex cache key generation (user-specific, tenant-specific)
- Need programmatic invalidation (on updates/deletes)
- Multi-server environments requiring distributed cache (L2)
- Stampede protection for expensive operations

### 📊 Quick Decision Guide

| Want this?                    | Use `x-cache-type` |
|-------------------------------|--------------------|
| 🔄 Automatic response caching | `output` (default) |
| 🎛️ Handler-controlled caching | `hybrid`           |
| 📋 Simple GET caching         | `output`           |
| 👤 User-specific caching      | `hybrid`           |
| 🔧 Complex invalidation       | `hybrid`           |

---

## 📚 OpenAPI Extension Reference

### 🔧 Core Extensions (Both Types)

| Extension                    | Type    | Default  | Description                               |
|------------------------------|---------|----------|-------------------------------------------|
| `x-cache-type`               | string  | `output` | `output` (endpoint) or `hybrid` (handler) |
| `x-cache-policy`             | string  |          | Named cache policy                        |
| `x-cache-enabled`            | boolean | `true`   | Enable/disable caching                    |
| `x-cache-expiration-seconds` | integer | `300`    | TTL in seconds                            |
| `x-cache-tags`               | array   | `[]`     | Tags for invalidation                     |
| `x-cache-vary-by-query`      | array   | `[]`     | Query params in cache key                 |
| `x-cache-vary-by-header`     | array   | `[]`     | Headers in cache key                      |

### 📤 Output Caching Extensions

| Extension               | Type  | Default | Description               |
|-------------------------|-------|---------|---------------------------|
| `x-cache-vary-by-route` | array | `[]`    | Route values in cache key |
| `x-cache-shared`        | boolean | `false` | The answer is the same for every caller: cache it also for a signed-in caller (below) |

> ⚠️ **Output caching only applies to `GET` and `HEAD`.** ASP.NET Core's output-cache middleware
> [stores those verbs only](https://learn.microsoft.com/aspnet/core/performance/caching/output#work-with-the-default-output-caching-policy),
> and keys entries on the URL — scheme, host, port, path and query string — so the request body is
> not part of the key.
>
> Put `x-cache-*` on anything else and the generator still emits `.CacheOutput(...)`, but nothing is
> cached. **`ATC_API_CACHE001` warns about this at build time** under `Strict` validation. The call
> is still emitted, because you *can* opt a verb in by overriding the output-cache base policy — but
> for an OpenAPI 3.2 `query:` operation that is not enough on its own: two queries to the same URL
> with different bodies would collide on one cache entry.
>
> For `QUERY`, use **`x-cache-type: hybrid`** and cache inside the handler, deriving the key from
> the request body yourself. See [[Working with OpenAPI]] → *HTTP QUERY and Custom Verbs*.
>
> This applies to inherited configuration too: path-level `x-cache-*` reaches every operation under
> that path, including the `POST`. Opt those out with `x-cache-enabled: false`.

### 🔐 Output caching for a signed-in caller (`x-cache-shared`)

ASP.NET Core's output-cache default policy, which every named policy starts from, **never caches a request that
carries an `Authorization` header or has an authenticated user**: the answer may be the caller's own. On an API where
every operation needs a sign-in (a root `security` requirement), `x-cache-type: output` therefore caches nothing -
**`ATC_API_CACHE002` warns about this at build time**.

When the answer is the same for every caller - a catalog, a list of device types, settings every signed-in user
reads - say so:

```yaml
/devices/types:
  get:
    operationId: listDeviceTypes
    x-cache-policy: device-types
    x-cache-expiration-seconds: 60
    x-cache-shared: true
```

The generated policy is then built without the default policy and with a generated `SharedOutputCachePolicy`:

```csharp
options.AddPolicy(
    OutputCachePolicies.DeviceTypes,
    policy =>
    {
        policy.AddPolicy<SharedOutputCachePolicy>();
        policy.Expire(TimeSpan.FromSeconds(60));
    },
    excludeDefaultPolicy: true);
```

| `SharedOutputCachePolicy` | |
|---|---|
| Caches | `GET` and `HEAD` only, for every caller, signed in or not |
| Stores | a `200` without a `Set-Cookie` header only - an error (`404`, `500`, a problem) is never served from the cache |
| Key | the URL and every query value, as the default policy; `x-cache-vary-by-*` narrows or extends it |
| Authorization | still applies: `Use{Project}ApiMiddleware()` adds the output cache after authentication and authorization, so a caller who may not read the answer gets a 401 / 403, never the cached answer |

> ⚠️ **Only for an answer that does not depend on who asks.** A shared cache hands the first caller's answer to the
> next: an operation whose answer is the caller's own (their profile, their devices) must not set `x-cache-shared` -
> use `x-cache-type: hybrid` and put the user in the key inside the handler. There is deliberately no per-user output
> cache: keyed on the wrong claim it would mix users, and a token's header changes with every refresh.

Evict a shared answer when the data changes, by its tag (`x-cache-tags`), from the handler that changes it:

```csharp
await outputCacheStore.EvictByTagAsync(OutputCacheTags.Accounts, cancellationToken);
```

The Showcase sample does this for its account list.

### 🔀 HybridCache Extensions

| Extension                            | Type    | Default  | Description                                            |
|--------------------------------------|---------|----------|--------------------------------------------------------|
| `x-cache-mode`                       | string  | `hybrid` | `in-memory` (L1), `distributed` (L2), `hybrid` (L1+L2) |
| `x-cache-sliding-expiration-seconds` | integer |          | Sliding expiration                                     |
| `x-cache-key-prefix`                 | string  |          | Custom key prefix                                      |

---

## ⚙️ Caching Strategies (HybridCache Only)

### 🏠 L1 (In-Memory)

Use when data is process-local:

```yaml
x-cache-mode: in-memory
```

**✅ Pros**
- Fastest access
- No external dependencies

**❌ Cons**
- Not shared across instances
- Lost on restart

### 🌐 L2 (Distributed)

Use when data must be shared across all instances:

```yaml
x-cache-mode: distributed
```

**✅ Pros**
- Shared across instances
- Survives restarts

**❌ Cons**
- Network latency
- Requires an external cache

### 🔀 L1+L2 (Hybrid)

Best of both worlds (default):

```yaml
x-cache-mode: hybrid
```

**🔄 How it works:**

```text
Request -> Check L1 -> Hit? -> Return
              |
            Miss
              |
         Check L2 -> Hit? -> Store L1 -> Return
              |
            Miss
              |
         Fetch Data -> Store L2 -> Store L1 -> Return
```

---

## ⚙️ Generated Code

### 📤 Output Caching

**📋 OutputCachePolicies.g.cs:**

```csharp
public static class OutputCachePolicies
{
    public const string ProductList = "product-list";
    public const string ProductDetail = "product-detail";
}
```

**💉 DI Extension:**

```csharp
public static IServiceCollection AddApiOutputCaching(this IServiceCollection services)
{
    services.AddOutputCache(options =>
    {
        options.AddPolicy(OutputCachePolicies.ProductList, policy =>
            policy.Expire(TimeSpan.FromSeconds(60))
                  .SetVaryByQuery("page", "limit")
                  .Tag("products"));
    });

    return services;
}
```

**📝 Program.cs:** nothing to add to the usual host wiring. `Add{Project}ApiServices()` registers the policies (`ApiServiceOptions.UseOutputCaching`), and `Use{Project}ApiMiddleware()` adds `UseOutputCache()` after authentication (`ApiMiddlewareOptions.UseOutputCache`). So an authenticated caller's answer, whether by token or by cookie, is never cached or served from the cache. Both options are on when the specification has `x-cache-type: output`:

```csharp
builder.Services.AddPetStoreApiServices();  // registers the output cache policies
app.UsePetStoreApiMiddleware();             // UseOutputCache() after authentication
app.MapPetStoreApiEndpoints();              // the endpoints
```

A host that still calls `app.UseOutputCache()` itself keeps working, because the generated middleware then stands aside, but the call is no longer needed. A host that does not call `Use{Project}ApiMiddleware()` calls `app.UseOutputCache()` itself, after `UseAuthentication()` and before `app.Map{Project}ApiEndpoints(requireUse: false)`; without the unified extensions it also calls `builder.Services.AddApiOutputCaching()`.

### 🔀 HybridCache

**📋 CachePolicies.g.cs:**

```csharp
public static class CachePolicies
{
    public const string Products = "products";
    public const string AccountSummary = "account-summary";
}
```

**💉 DI Extension:**

```csharp
public static IServiceCollection AddApiCaching(
    this IServiceCollection services,
    Action<IServiceCollection>? configureDistributed = null)
{
    services.AddHybridCache(options =>
    {
        options.DefaultEntryOptions = new HybridCacheEntryOptions
        {
            Expiration = TimeSpan.FromSeconds(300),
            LocalCacheExpiration = TimeSpan.FromSeconds(60),
        };
    });

    configureDistributed?.Invoke(services);
    return services;
}

public static HybridCacheEntryOptions GetCacheEntryOptions(string policyName)
{
    return policyName switch
    {
        CachePolicies.Products => new HybridCacheEntryOptions
        {
            Expiration = TimeSpan.FromSeconds(600),
        },
        _ => new HybridCacheEntryOptions(),
    };
}
```

**🎯 Handler Usage:**

```csharp
public async Task<GetProductByIdResult> ExecuteAsync(
    GetProductByIdParameters parameters, CancellationToken ct)
{
    var cacheKey = $"product:{parameters.ProductId}";
    var options = CachingServiceCollectionExtensions
        .GetCacheEntryOptions(CachePolicies.Products);

    var product = await _cache.GetOrCreateAsync(
        cacheKey,
        async token => await _repository.GetByIdAsync(parameters.ProductId, token),
        options,
        tags: ["products"],
        cancellationToken: ct);

    return product is null ? GetProductByIdResult.NotFound() : product;
}
```

**📝 Program.cs with Redis:**

```csharp
builder.Services.AddApiCaching(services =>
{
    services.AddStackExchangeRedisCache(options =>
    {
        options.Configuration = "localhost:6379";
    });
});
```

---

## 🏷️ Cache Invalidation

### 🏷️ Using Tags

Tags allow bulk invalidation:

```yaml
paths:
  /products:
    x-cache-tags:
      - products
      - catalog
    get:
      operationId: listProducts
      responses:
        '200':
          description: OK
```

Every tag gets a constant beside the policies (in `{Project}.Generated.Caching`): `OutputCacheTags` for output
caching, `CacheTags` for HybridCache - `products` is `OutputCacheTags.Products` / `CacheTags.Products`. Evict by the
constant, so the tag is written once, in the specification:

```csharp
// Output caching: a handler or service that changes products
await outputCacheStore.EvictByTagAsync(OutputCacheTags.Products, ct);
```

### 🔧 Programmatic Invalidation (HybridCache)

```csharp
public class UpdateProductHandler : IUpdateProductHandler
{
    private readonly HybridCache _cache;

    public async Task<UpdateProductResult> ExecuteAsync(...)
    {
        await _repository.UpdateAsync(parameters.ProductId, parameters.Request, ct);

        // 🗑️ Invalidate all cache entries with the "products" tag
        await _cache.RemoveByTagAsync(CacheTags.Products, ct);

        return UpdateProductResult.Ok();
    }
}
```

---

## ⏸️ Disabling Caching

```yaml
paths:
  /orders:
    post:
      operationId: createOrder
      x-cache-enabled: false  # ⚠️ Mutations should not be cached
      responses:
        '201':
          description: Created
```

**🚫 When to disable caching:**

- Non-idempotent operations (POST, PUT, DELETE)
- Real-time data (live status, notifications)
- User-specific data without proper key variation
- Sensitive data that shouldn't be stored

---

## 📚 Quick Reference

### 🎯 Cache Type Selection

| Scenario                   | Recommended Type | Mode          |
|----------------------------|------------------|---------------|
| Simple GET endpoints       | `output`         |               |
| User-specific caching      | `hybrid`         | `hybrid`      |
| Single server, fastest     | `hybrid`         | `in-memory`   |
| Multi-server, shared state | `hybrid`         | `distributed` |

### 📊 Hierarchical Inheritance

Cache settings inherit: **Operation** overrides **Path** overrides **Document**

| Operation           | Policy        | Expiration | Source    |
|---------------------|---------------|------------|-----------|
| GET /products       | products-list | 120s       | Operation |
| GET /products/{id}  | products      | 600s       | Path      |
| GET /users          | global        | 300s       | Document  |
