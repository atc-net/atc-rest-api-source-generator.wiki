# 🚦 Working with Rate Limiting

This guide shows how to configure rate limiting in your OpenAPI specification and what code gets generated.

## 📖 Overview

Rate limiting protects APIs from abuse by limiting the number of requests a client can make within a time period. ASP.NET Core 7+ provides built-in rate limiting middleware that the generator leverages.

The generator supports hierarchical rate limiting configuration:

| Level            | Scope           | Use Case             |
|------------------|-----------------|----------------------|
| 📄 **Document**  | All endpoints   | Global API limits    |
| 📁 **Path**      | Endpoint group  | Per-resource limits  |
| 🎯 **Operation** | Single endpoint | Fine-grained control |

---

## 📚 OpenAPI Extension Reference

| Extension                    | Type    | Description                                       |
|------------------------------|---------|---------------------------------------------------|
| `x-ratelimit-policy`         | string  | Named policy to apply                             |
| `x-ratelimit-enabled`        | boolean | Enable/disable (allows override to disable)       |
| `x-ratelimit-permit-limit`   | integer | Max requests per window                           |
| `x-ratelimit-window-seconds` | integer | Time window in seconds                            |
| `x-ratelimit-queue-limit`    | integer | Max queued requests (optional)                    |
| `x-ratelimit-algorithm`      | string  | `fixed`, `sliding`, `token-bucket`, `concurrency` |

---

## ⚙️ Rate Limiting Algorithms

| Algorithm             | Value          | Description                              | Best For                    |
|-----------------------|----------------|------------------------------------------|-----------------------------|
| 🔲 **Fixed Window**   | `fixed`        | Count resets at fixed intervals          | Simple, predictable limits  |
| 📊 **Sliding Window** | `sliding`      | Rolling window for smoother distribution | Preventing burst traffic    |
| 🪣 **Token Bucket**   | `token-bucket` | Allows bursts with gradual token refill  | APIs with occasional spikes |
| 🔄 **Concurrency**    | `concurrency`  | Limits concurrent requests               | Long-running operations     |

---

## 📝 Configuration Examples

### 📄 Document-Level (Global)

Apply rate limiting to **all endpoints** in the API:

```yaml
openapi: 3.0.3
info:
  title: Rate Limited API
  version: 1.0.0

# Document-level rate limit - applies to ALL endpoints
x-ratelimit-policy: global
x-ratelimit-permit-limit: 1000
x-ratelimit-window-seconds: 60
x-ratelimit-algorithm: fixed

paths:
  /health:
    get:
      operationId: getHealth
      # Inherits global rate limit
      responses:
        '200':
          description: OK
```

### 📁 Path-Level (Group)

Apply rate limiting to a **specific path segment**:

```yaml
paths:
  # Orders - moderate rate limit for all order operations
  /orders:
    x-ratelimit-policy: orders-standard
    x-ratelimit-permit-limit: 100
    x-ratelimit-window-seconds: 60
    x-ratelimit-algorithm: sliding
    get:
      operationId: listOrders
      responses:
        '200':
          description: OK
    post:
      operationId: createOrder
      responses:
        '201':
          description: Created
```

### 🎯 Operation-Level (Override)

Override for **specific operations**:

```yaml
paths:
  /orders/{orderId}:
    x-ratelimit-policy: orders-standard
    get:
      operationId: getOrderById
      responses:
        '200':
          description: OK
    delete:
      operationId: deleteOrder
      # ⚠️ Operation override - stricter limit for deletions
      x-ratelimit-policy: orders-strict
      x-ratelimit-permit-limit: 10
      x-ratelimit-window-seconds: 60
      responses:
        '204':
          description: Deleted
```

---

## ⏸️ Disabling Rate Limiting

Disable rate limiting for specific operations:

```yaml
paths:
  /webhooks:
    post:
      operationId: receiveWebhook
      # 🟢 Disable rate limiting for webhooks
      x-ratelimit-enabled: false
      responses:
        '200':
          description: OK
```

**⚙️ Generated Code:**

```csharp
webhooks
    .MapPost("/", ReceiveWebhook)
    .WithName("ReceiveWebhook")
    .DisableRateLimiting();  // Explicitly disabled
```

---

## ⚙️ Generated Code

### 📋 Rate Limit Policies

```csharp
// RateLimitPolicies.g.cs
public static class RateLimitPolicies
{
    /// <summary>
    /// Policy: Fixed window, 1000 requests/60s
    /// </summary>
    public const string Global = "global";

    /// <summary>
    /// Policy: Sliding window, 100 requests/60s
    /// </summary>
    public const string OrdersStandard = "orders-standard";
}
```

### 💉 Dependency Injection

```csharp
// RateLimitingServiceCollectionExtensions.g.cs
public static IServiceCollection AddApiRateLimiting(this IServiceCollection services)
{
    services.AddRateLimiter(options =>
    {
        options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

        // 🔲 Fixed window limiter
        options.AddFixedWindowLimiter(RateLimitPolicies.Global, opt =>
        {
            opt.PermitLimit = 1000;
            opt.Window = TimeSpan.FromSeconds(60);
            opt.QueueLimit = 0;
        });

        // 📊 Sliding window limiter
        options.AddSlidingWindowLimiter(RateLimitPolicies.OrdersStandard, opt =>
        {
            opt.PermitLimit = 100;
            opt.Window = TimeSpan.FromSeconds(60);
            opt.SegmentsPerWindow = 6;
            opt.QueueLimit = 0;
        });
    });

    return services;
}
```

### 📝 Program.cs Usage

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddApiRateLimiting();  // ✅ Register rate limiter policies
builder.Services.AddApiHandlersFromDomain();

var app = builder.Build();

app.UseRateLimiter();  // ✅ Enable rate limiting middleware

app.MapApiEndpoints();
app.Run();
```

---

## 📤 Response Headers

ASP.NET Core's rate limiter automatically adds these headers:

| Header                  | Description                       |
|-------------------------|-----------------------------------|
| `X-RateLimit-Limit`     | Maximum requests allowed          |
| `X-RateLimit-Remaining` | Remaining requests in window      |
| `X-RateLimit-Reset`     | When the window resets            |
| `Retry-After`           | Seconds to wait (on 429 response) |

---

## 📚 Quick Reference

### 🎯 Algorithm Selection

| Scenario                      | Recommended Algorithm |
|-------------------------------|-----------------------|
| Simple API limits             | `fixed`               |
| Smoother traffic distribution | `sliding`             |
| Allow occasional bursts       | `token-bucket`        |
| Long-running operations       | `concurrency`         |

### 📊 Hierarchical Inheritance

Rate limit settings inherit: **Operation** overrides **Path** overrides **Document**

| Operation           | Policy        | Permit Limit | Source    |
|---------------------|---------------|--------------|-----------|
| GET /orders         | orders        | 100          | Path      |
| DELETE /orders/{id} | orders-strict | 10           | Operation |
| GET /users          | global        | 1000         | Document  |
