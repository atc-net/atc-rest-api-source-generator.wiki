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

| Extension                      | Type    | Description                                                  |
|--------------------------------|---------|--------------------------------------------------------------|
| `x-ratelimit-policy`           | string  | Named policy to apply                                        |
| `x-ratelimit-enabled`          | boolean | Enable/disable (allows override to disable)                  |
| `x-ratelimit-permit-limit`     | integer | Max requests per window                                      |
| `x-ratelimit-window-seconds`   | integer | Time window in seconds                                       |
| `x-ratelimit-queue-limit`      | integer | Max queued requests (optional)                               |
| `x-ratelimit-algorithm`        | string  | `fixed`, `sliding`, `token-bucket`, `concurrency`            |
| `x-ratelimit-emit-retry-after` | boolean | Emit `Retry-After` header on 429 responses (default: `true`) |
| `x-ratelimit-partition`        | string  | `global` (default), `ip`, `user`                             |
| `x-ratelimit-partition-claim`  | string  | Claim used when `partition: user` (default: `sub`)           |

### ✅ Value rules the generator checks for you

Rate limit misconfiguration is easy to write and hard to notice, so the generator reports it at build time rather than letting it surface as a startup crash or a silently missing header. See [[Analyzer Rules]] for the full list.

| Constraint | Why it matters | Rule |
|------------|----------------|------|
| `permit-limit` > 0, `window-seconds` > 0, `queue-limit` ≥ 0 | The .NET limiter constructors validate these inside `AddApiRateLimiting`, so a bad value throws at startup and the app never serves a request | `ATC_API_RL005` |
| Policy names must not collide after sanitization | `logs-read` and `logs_read` both become the constant `LogsRead`, emitting duplicate members that fail to compile | `ATC_API_RL004` |
| `x-ratelimit-enabled` belongs on an operation | It is the one extension that is *not* inherited — on a path or the document it is ignored | `ATC_API_RL006` |
| `window-seconds` is meaningless for `concurrency` | That limiter caps simultaneous requests and has no time component | `ATC_API_RL008` |

> **💡 To turn rate limiting off, use `x-ratelimit-enabled: false` — not `x-ratelimit-permit-limit: 0`.** A permit limit of `0` is rejected by the limiter and crashes the app at startup.

---

## ⚙️ Rate Limiting Algorithms

| Algorithm             | Value          | Description                              | Best For                    |
|-----------------------|----------------|------------------------------------------|-----------------------------|
| 🔲 **Fixed Window**   | `fixed`        | Count resets at fixed intervals          | Simple, predictable limits  |
| 📊 **Sliding Window** | `sliding`      | Rolling window for smoother distribution | Preventing burst traffic    |
| 🪣 **Token Bucket**   | `token-bucket` | Allows bursts with gradual token refill  | APIs with occasional spikes |
| 🔄 **Concurrency**    | `concurrency`  | Limits concurrent requests               | Long-running operations     |

---

## 🧩 Partitioning

The built-in limiters behind `AddFixedWindowLimiter`, `AddSlidingWindowLimiter`, etc. partition **globally** — each policy owns exactly one shared bucket, and *every* caller draws from it. If `orders-standard` allows 100 requests/minute and one client bursts through all 100, every other client is locked out until the window resets. A single noisy caller can exhaust the budget for everyone.

`x-ratelimit-partition` gives a policy its own bucket **per caller** instead:

| Mode         | Extension value                           | Partition key                                                    |
|--------------|-------------------------------------------|------------------------------------------------------------------|
| 🌐 **Global** | `x-ratelimit-partition: global` (default) | None — one shared bucket for every caller                        |
| 🌍 **IP**     | `x-ratelimit-partition: ip`               | The caller's remote IP address                                   |
| 👤 **User**   | `x-ratelimit-partition: user`             | A claim value from the authenticated user (fallback chain below) |

Values are matched case-insensitively. Unrecognized or unparseable values fall back to `global`, the same lenient behavior as an unrecognized `x-ratelimit-algorithm` — but because that fallback silently reinstates the shared bucket this section exists to avoid, the generator reports **`ATC_API_RL001`** (Warning) so a typo such as `users` or `per-user` cannot pass unnoticed.

Likewise, `x-ratelimit-partition-claim` is only read when the effective partition is `user`; declaring it anywhere it cannot take effect reports **ATC_API_RL002** (Warning). Both are resolved through the usual operation → path → document inheritance, so a document-level claim combined with a path-level `x-ratelimit-partition: user` is valid and does not warn. See [[Analyzer Rules]] for the full diagnostic reference.

### 🌍 Partitioning by IP

```yaml
paths:
  /orders:
    x-ratelimit-policy: orders-standard
    x-ratelimit-permit-limit: 100
    x-ratelimit-window-seconds: 60
    x-ratelimit-algorithm: fixed
    x-ratelimit-partition: ip
    get:
      operationId: listOrders
      responses:
        '200':
          description: OK
```

### 👤 Partitioning by User (custom claim)

`x-ratelimit-partition-claim` selects which claim to use as the partition key (default: `sub`):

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
      # ⚠️ Operation override - stricter limit, partitioned per user
      x-ratelimit-policy: orders-strict
      x-ratelimit-permit-limit: 10
      x-ratelimit-window-seconds: 60
      x-ratelimit-partition: user
      x-ratelimit-partition-claim: oid
      responses:
        '204':
          description: Deleted
```

**⚙️ Generated Code — `user`-partitioned sliding window (`reports-sliding`):**

```csharp
            options.AddPolicy(RateLimitPolicies.ReportsSliding, httpContext =>
            {
                var partitionKey =
                    httpContext.User.FindFirst("sub")?.Value
                    ?? httpContext.User.FindFirst(ClaimTypes.NameIdentifier)?.Value
                    ?? httpContext.Connection.RemoteIpAddress?.ToString()
                    ?? "anonymous";

                return RateLimitPartition.GetSlidingWindowLimiter(partitionKey, _ => new SlidingWindowRateLimiterOptions
                {
                    PermitLimit = 50,
                    Window = TimeSpan.FromSeconds(120),
                    SegmentsPerWindow = 12,
                    QueueProcessingOrder = QueueProcessingOrder.OldestFirst,
                    QueueLimit = 0,
                });
            });
```

**⚙️ Generated Code — `ip`-partitioned fixed window (`orders-standard`):**

```csharp
            options.AddPolicy(RateLimitPolicies.OrdersStandard, httpContext =>
            {
                var partitionKey = httpContext.Connection.RemoteIpAddress?.ToString() ?? "unknown";

                return RateLimitPartition.GetFixedWindowLimiter(partitionKey, _ => new FixedWindowRateLimiterOptions
                {
                    PermitLimit = 100,
                    Window = TimeSpan.FromSeconds(60),
                    QueueProcessingOrder = QueueProcessingOrder.OldestFirst,
                    QueueLimit = 0,
                });
            });
```

(Both fragments are shown exactly as emitted, indented as they appear inside the `AddRateLimiter(options => { ... })` lambda of the generated `AddApiRateLimiting` method.)

### 🔑 Why the fallback chain?

ASP.NET Core's JWT bearer handler remaps well-known JWT claim types by default (`MapInboundClaims = true`) — the `sub` claim shows up on `HttpContext.User` as `ClaimTypes.NameIdentifier`, not as a claim literally named `"sub"`. The generated partition key checks both, in order, so it works whether or not a consumer has disabled claim remapping:

```
<claim> → ClaimTypes.NameIdentifier → remote IP → "anonymous"
```

`<claim>` is whatever `x-ratelimit-partition-claim` resolves to (default `sub`). If neither claim is present the key falls back to the caller's IP, and finally to the literal string `"anonymous"` — so unauthenticated requests still land in *a* bucket instead of throwing.

> **⚠️ Middleware ordering**
>
> `user`/`ip` partitioning reads `HttpContext.User` and `HttpContext.Connection.RemoteIpAddress`. `app.UseRateLimiter()` **must** run *after* `UseAuthentication()`/`UseAuthorization()` — otherwise `HttpContext.User` is unpopulated and every caller collapses into the same `"anonymous"` bucket:
>
> ```csharp
> app.UseAuthentication();
> app.UseAuthorization();
> app.UseRateLimiter();   // ⚠️ must come last
> ```
>
> Behind a reverse proxy, `ip` partitioning also needs forwarded headers honored (`app.UseForwardedHeaders()`) — otherwise `RemoteIpAddress` is always the proxy's address and every caller looks like the same client.

> With `user` partitioning the generated `Use{Project}ApiMiddleware()` runs `UseAuthentication()` **before** `UseRateLimiter()` (the limiter reads `HttpContext.User`); otherwise the limiter stays in front of authentication, where a rejected request costs no token validation. The security and rate-limit matrix in the test suite proves both orders - a second user has its own budget, and a `429` reaches every generated client as `IsTooManyRequests` / `tooManyRequests` with its `Retry-After`.

### 🔗 One policy name = one limiter

A policy name is the **unit of limiter registration** in ASP.NET Core's `RateLimiterOptions`: `AddApiRateLimiting` registers exactly one limiter per name, and `.RequireRateLimiting(RateLimitPolicies.LogsRead)` attaches that one limiter. A single name therefore cannot hold two permit limits, two algorithms, or two partition strategies — this is a framework constraint, not a generator limitation.

Two consequences follow.

**1. Settings must match at every declaring site.** Policy collection is first-wins, so if the same name is declared at more than one site (e.g. `orders-standard` on both `/orders` and `/orders/{orderId}`), every site must carry identical `x-ratelimit-*` values — otherwise the generated output silently depends on the order the generator happens to visit `paths` in. Conflicts report **`ATC_API_RL003`**.

Re-declaring a policy name on a sub-path *without* repeating every setting is fine and idiomatic — it contradicts nothing and does not warn:

```yaml
paths:
  /accounts:
    x-ratelimit-policy: accounts
    x-ratelimit-permit-limit: 100
    x-ratelimit-partition: user
    # ...
  /accounts/{accountId}:
    # 🟢 Inherits the accounts policy - no settings repeated, nothing contradicted
    x-ratelimit-policy: accounts
    x-ratelimit-partition: user
```

**2. Different behaviour needs a different name.** If two endpoints share a name but need *different* partitioning, they cannot stay on one policy — split them:

```yaml
paths:
  # ❌ Before - one name, two intended partitions. RL003; the first wins silently.
  /logs/device:
    get:
      operationId: getDeviceLogs
      x-ratelimit-policy: logs-read
      x-ratelimit-partition: user
  /logs/workspace:
    get:
      operationId: getWorkspaceLogs
      x-ratelimit-policy: logs-read
      x-ratelimit-partition: global
```

```yaml
paths:
  # ✅ After - one policy per distinct behaviour
  /logs/device:
    get:
      operationId: getDeviceLogs
      x-ratelimit-policy: logs-read-device
      x-ratelimit-permit-limit: 120
      x-ratelimit-partition: user
  /logs/workspace:
    get:
      operationId: getWorkspaceLogs
      x-ratelimit-policy: logs-read-workspace
      x-ratelimit-permit-limit: 120
      x-ratelimit-partition: global
```

That generates `RateLimitPolicies.LogsReadDevice` and `RateLimitPolicies.LogsReadWorkspace`, and each endpoint gets its own `.RequireRateLimiting(...)`.

> **⚠️ Splitting also splits the budget**
>
> While the two endpoints shared `logs-read`, they drew from **one** bucket. After the split each policy has its own independent budget, so the total allowance across both endpoints roughly doubles unless you re-tune `x-ratelimit-permit-limit`. Note that `user`/`ip` partitioning multiplies the budget again — once per distinct caller — so a permit limit sized for a shared global bucket is usually far too generous once partitioned.

> **💡 Which settings belong to the policy, which to the endpoint?**
>
> Inheritance (operation → path → document) decides which **policy name** each operation ends up with. The policy's **settings** come from the first site that declares that name. So inheriting a policy onto a sub-path never changes that policy's limits — it just points another endpoint at the same bucket.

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

> **⚠️ `x-ratelimit-enabled` is operation-only and is *not* inherited.**
>
> Every other `x-ratelimit-*` extension follows the operation → path → document chain. This one does not: only an operation-level declaration produces `.DisableRateLimiting()`. Putting `x-ratelimit-enabled: false` on a path or on the document looks like it exempts everything beneath it, but changes nothing — those endpoints stay rate limited. The generator reports **`ATC_API_RL006`** (Warning) when it sees that. Repeat the extension on each operation that should be exempt.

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
    .WithName(ApiOperations.ReceiveWebhook)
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
public static IServiceCollection AddApiRateLimiting(
    this IServiceCollection services,
    Action<RateLimiterOptions>? configure = null)
{
    // A repeat call (a host's own call beside the generated Add...Api()) adds no policy twice - it only applies its configure
    if (services.Any(d => d.ServiceType == typeof(ApiRateLimitingMarker)))
    {
        if (configure is not null)
        {
            services.Configure(configure);
        }

        return services;
    }

    services.AddSingleton<ApiRateLimitingMarker>();

    services.AddRateLimiter(options =>
    {
        options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

        options.OnRejected = static (context, cancellationToken) =>
        {
            if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
            {
                context.HttpContext.Response.Headers.RetryAfter =
                    ((int)retryAfter.TotalSeconds).ToString(NumberFormatInfo.InvariantInfo);
            }

            return ValueTask.CompletedTask;
        };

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

        configure?.Invoke(options);
    });

    return services;
}

// A private marker type in the same class
private sealed class ApiRateLimitingMarker
{
}
```

> `AddApiRateLimiting()` is idempotent: the policies are registered once, however often it is called. A repeat call registers no policy again and only applies its own `configure` (through `services.Configure<RateLimiterOptions>`, so it still runs after the generated setup). Without the guard the second call would register every policy name again, and `RateLimiterOptions` throws on a name it already has - the host would never start.

> `OnRejected` is emitted by default (opt out with `x-ratelimit-emit-retry-after: false`) and `configure` is invoked last — see the 🎛️ Customizing the options and ⏱️ Retry-After sections below for details. Note the handler only produces a `Retry-After` header for `fixed` and `token-bucket` policies; `sliding` and `concurrency` do not carry the value (see ⏱️ Retry-After).

### 📝 Program.cs Usage

The generated `Add{Project}ApiServices()` calls `AddApiRateLimiting()` (switch: `UseRateLimiting`) and `Use{Project}ApiMiddleware()`
adds `UseRateLimiter()` (switch: `UseRateLimiter`), so a host that uses them writes nothing for rate limiting:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddPetStoreApiServices();  // ✅ Registers the rate limiter policies (AddApiRateLimiting)
builder.Services.AddApiHandlersFromDomain();

var app = builder.Build();

app.UsePetStoreApiMiddleware();  // ✅ Adds the rate limiting middleware (UseRateLimiter)
app.MapPetStoreApiEndpoints();   // ✅ Maps the endpoints
app.Run();
```

To customize the options, call `AddApiRateLimiting(configure)` as well, before or after `Add{Project}ApiServices()`. The
policies are still registered once; the second call only applies its `configure`:

```csharp
builder.Services.AddPetStoreApiServices();
builder.Services.AddApiRateLimiting(options => options.RejectionStatusCode = StatusCodes.Status503ServiceUnavailable);
```

A host that wires the pipeline itself (`Map{Project}ApiEndpoints(requireUse: false)` or `MapEndpoints()` without `Use{Project}ApiMiddleware()`)
calls both:

```csharp
builder.Services.AddApiRateLimiting();  // ✅ Register rate limiter policies

var app = builder.Build();

app.UseRateLimiter();  // ✅ Enable rate limiting middleware

app.MapEndpoints();
app.Run();
```

---

## 🎛️ Customizing the options (`configure` callback)

`AddApiRateLimiting` accepts an optional `Action<RateLimiterOptions>? configure` parameter. It is invoked **last**, inside the same `AddRateLimiter(options => { ... })` lambda the generator builds — after `RejectionStatusCode`, the generated `OnRejected` (if any), and every policy limiter have already been registered — so it can add to, remove from, or override anything the generator set up. When the generated `Add{Project}ApiServices()` has already called `AddApiRateLimiting()`, a host's own `AddApiRateLimiting(configure)` registers no policy again; its `configure` is added through `services.Configure<RateLimiterOptions>` and still runs after the generated setup, so it works the same before or after `Add{Project}ApiServices()`.

```csharp
public static IServiceCollection AddApiRateLimiting(
    this IServiceCollection services,
    Action<RateLimiterOptions>? configure = null)
```

Because `configure` is optional, existing zero-argument call sites keep compiling unchanged:

```csharp
builder.Services.AddApiRateLimiting();  // ✅ still compiles — configure defaults to null
```

Pass a callback to layer your own behavior on top — for example, replacing the generated `OnRejected` with one that also writes a JSON problem-details body:

```csharp
builder.Services.AddApiRateLimiting(options =>
{
    options.OnRejected = async (context, cancellationToken) =>
    {
        if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
        {
            context.HttpContext.Response.Headers.RetryAfter =
                ((int)retryAfter.TotalSeconds).ToString(NumberFormatInfo.InvariantInfo);
        }

        context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;

        await context.HttpContext.Response.WriteAsJsonAsync(
            new ProblemDetails
            {
                Status = StatusCodes.Status429TooManyRequests,
                Title = "Too Many Requests",
                Detail = "Rate limit exceeded. Please try again later.",
            },
            cancellationToken);
    };
});
```

---

## ⏱️ Retry-After

ASP.NET Core's rate limiter does **not** add a `Retry-After` header automatically, and — just as importantly — **not every algorithm provides a value to emit.** A limiter can only surface `Retry-After` if its rejection `Lease` carries an actual `MetadataName.RetryAfter` *value*; `options.OnRejected` then reads that value and writes the header.

### Which algorithms populate `Retry-After`

| Algorithm      | `MetadataName.RetryAfter` on a rejected lease                                 |
|----------------|------------------------------------------------------------------------------|
| `fixed`        | ✅ Value — the window length (a constant "retry after up to N seconds" hint) |
| `token-bucket` | ✅ Value — the replenishment period until enough tokens are available        |
| `sliding`      | ❌ `null` — advertises the metadata *name* but never a value                 |
| `concurrency`  | ❌ None — no time component, so there is nothing to wait for                 |

> **⚠️ `sliding` and `concurrency` cannot emit `Retry-After`.** This is a .NET runtime behavior, not a generator limitation — the `SlidingWindowRateLimiter` does not attach a value to its rejection lease. The lease's `MetadataNames` **still lists `"RETRY_AFTER"`**, so it looks available in a debugger — but `TryGetMetadata(MetadataName.RetryAfter, out _)` returns **`false`**, the generated handler's `if` is skipped, and the response is a `429` with **no `Retry-After` header** — silently, even though `x-ratelimit-emit-retry-after` defaults to `true`.
>
> **If clients rely on `Retry-After`, use `fixed` or `token-bucket`.** If you need sliding-window smoothing *and* a `Retry-After`, supply a fallback in a [`configure`](#️-customizing-the-options-configure-callback) callback (e.g. use the window length when `TryGetMetadata` returns `false`) — but treat it as an approximation, since sliding window does not expose the true time-to-free.
>
> You do not have to remember this per policy: the generator reports **`ATC_API_RL007`** (Info) for every policy whose algorithm cannot supply the value while `x-ratelimit-emit-retry-after` is enabled. It is evaluated against the same first-wins policy set that becomes the limiter registrations, so it always names the algorithm actually emitted.

The generator emits that `OnRejected` for you by default:

```csharp
            options.OnRejected = static (context, cancellationToken) =>
            {
                if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
                {
                    context.HttpContext.Response.Headers.RetryAfter =
                        ((int)retryAfter.TotalSeconds).ToString(NumberFormatInfo.InvariantInfo);
                }

                return ValueTask.CompletedTask;
            };
```

Two details worth knowing:

- The header is written **only when `TryGetMetadata` succeeds**. For `sliding`/`concurrency` it never does, so the `if` is skipped and no header is added (see the warning above) — the handler is still emitted, it just has nothing to write.
- For `fixed`/`token-bucket` the value reflects the configured **window / replenishment period** — a conservative "retry after up to N seconds" — and does **not** tick down within the window (a request 55s into a 60s window still reports `60`). If you want a live countdown, do it client-side from the value received.

Opt out at document/path/operation level with `x-ratelimit-emit-retry-after: false`.

**⚠️ Aggregation rule:** `options.OnRejected` can only be assigned once — it is a single, global setting, not something that varies per request or per policy at runtime. `x-ratelimit-emit-retry-after` is still resolved hierarchically per policy like every other `x-ratelimit-*` extension, but the *emission* decision is a single OR across every resolved policy in the spec: the generator emits the `OnRejected` block above if **any** policy ends up with the flag enabled (the default). Because the handler is global, once it's emitted it adds `Retry-After` for 429 responses from every policy, not only the one that opted in. To suppress `Retry-After` entirely, disable the extension on **every** declared policy.

---

## 📤 Response Headers

ASP.NET Core's rate limiter does **not** add any rate-limit response headers automatically — not `Retry-After`, and not the `X-RateLimit-*` family. Anything that reaches the client has to be written explicitly from `options.OnRejected`.

| Header                  | Added by                                                                                                                      |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `Retry-After`           | The generated `OnRejected` handler — **`fixed` / `token-bucket` only** (`sliding` / `concurrency` don't carry the value; see ⏱️ Retry-After); opt out with `x-ratelimit-emit-retry-after: false` |
| `X-RateLimit-Limit`     | Not emitted by ASP.NET Core or by the generator — add it yourself                                                             |
| `X-RateLimit-Remaining` | Not emitted by ASP.NET Core or by the generator — add it yourself                                                             |
| `X-RateLimit-Reset`     | Not emitted by ASP.NET Core or by the generator — add it yourself                                                             |

If you need the `X-RateLimit-*` family, the `configure` callback is the escape hatch. `OnRejected` can set any header you want — `Retry-After` comes from `context.Lease.TryGetMetadata(MetadataName.RetryAfter, ...)`, but the built-in limiters don't carry limit/remaining/reset on the lease at all, so those values have to come from your own policy configuration:

```csharp
builder.Services.AddApiRateLimiting(options =>
{
    options.OnRejected = (context, cancellationToken) =>
    {
        if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
        {
            context.HttpContext.Response.Headers.RetryAfter =
                ((int)retryAfter.TotalSeconds).ToString(NumberFormatInfo.InvariantInfo);
        }

        // Not carried on the lease by the built-in limiters — supply your own values.
        context.HttpContext.Response.Headers["X-RateLimit-Limit"] = "100";
        context.HttpContext.Response.Headers["X-RateLimit-Reset"] = "60";

        return ValueTask.CompletedTask;
    };
});
```

---

## 📚 Quick Reference

### 🎯 Algorithm Selection

| Scenario                      | Recommended Algorithm | Emits `Retry-After`? |
|-------------------------------|-----------------------|----------------------|
| Simple API limits             | `fixed`               | ✅ Yes               |
| Smoother traffic distribution | `sliding`             | ❌ No (value is `null`) |
| Allow occasional bursts       | `token-bucket`        | ✅ Yes               |
| Long-running operations       | `concurrency`         | ❌ No (no time window) |

> **💡 Retry-After vs. smoothing is a real trade-off.** `sliding` gives the smoothest distribution but cannot report `Retry-After` (the .NET limiter leaves the value `null`). If clients depend on `Retry-After`, prefer `fixed` or `token-bucket` — both report a window/period-length value (see [⏱️ Retry-After](#️-retry-after)).

### 📊 Hierarchical Inheritance

Rate limit settings inherit: **Operation** overrides **Path** overrides **Document**

| Operation           | Policy        | Permit Limit | Source    |
|---------------------|---------------|--------------|-----------|
| GET /orders         | orders        | 100          | Path      |
| DELETE /orders/{id} | orders-strict | 10           | Operation |
| GET /users          | global        | 1000         | Document  |

`x-ratelimit-emit-retry-after`, `x-ratelimit-partition`, and `x-ratelimit-partition-claim` follow the same operation-overrides-path-overrides-document chain as every other `x-ratelimit-*` extension.

> **💡 Inheritance picks the policy, not the policy's settings**
>
> The chain above decides which **policy name** each operation ends up with. Once a name is chosen, that policy's limits come from the first site that declared the name — see [One policy name = one limiter](#-one-policy-name--one-limiter). So pointing a sub-path at an existing policy never re-tunes it; it just adds another endpoint to the same bucket.
