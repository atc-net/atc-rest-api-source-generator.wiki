# 🔄 Working with Resilience (Retry)

This guide shows how to configure client-side resilience (retry policies) in your OpenAPI specification and what code gets generated.

## 📖 Overview

Resilience patterns help API clients handle transient failures gracefully. The C# clients use Microsoft.Extensions.Http.Resilience (Polly v8) for retry, timeout and circuit breaker; the TypeScript clients generate an equivalent `retryWithBackoff` helper.

**✨ Key Features:**

- 🔄 Automatic retry on transient failures (5xx, 408, 429)
- 🎯 **Per operation** — each request runs the policy its operation (or path) declares
- 🛡️ **POST and PATCH are not retried** unless the operation opts in
- 📈 Exponential backoff with jitter
- ⚡ Circuit breaker for failing services
- ⏱️ Configurable timeouts — also for operations that are not retried
- 🔢 Retry-After header support (429 and 503 responses), with a cap

> **Since 3.0.** Earlier versions applied one policy to every request of the client and ignored the path- and
> operation-level settings, including `x-retry-enabled: false`. See [[Upgrading to v3]].

---

## 📚 OpenAPI Extension Reference

| Extension                              | Type    | Default       | Description                         |
| -------------------------------------- | ------- | ------------- | ----------------------------------- |
| `x-retry-policy`                       | string  |               | Named policy to apply               |
| `x-retry-enabled`                      | boolean | `true` (`false` for POST/PATCH) | Enable/disable retry |
| `x-retry-max-attempts`                 | integer | `3`           | Maximum retry attempts              |
| `x-retry-delay-seconds`                | number  | `1.0`         | Initial delay between retries       |
| `x-retry-backoff`                      | string  | `exponential` | `constant`, `linear`, `exponential` |
| `x-retry-use-jitter`                   | boolean | `true`        | Add randomness to delays            |
| `x-retry-timeout-seconds`              | number  |               | Per-attempt timeout                 |
| `x-retry-total-timeout-seconds`        | number  |               | Timeout over all attempts and waits |
| `x-retry-circuit-breaker`              | boolean | `false`       | Enable circuit breaker              |
| `x-retry-cb-failure-ratio`             | number  | `0.5`         | CB failure ratio threshold          |
| `x-retry-cb-sampling-duration-seconds` | number  | `30`          | CB sampling window                  |
| `x-retry-cb-minimum-throughput`        | integer | `10`          | Min requests before CB evaluates    |
| `x-retry-cb-break-duration-seconds`    | number  | `30`          | Duration CB stays open              |
| `x-retry-handle-429`                   | boolean | `true`        | Retry a 429 (Too Many Requests)     |

---

## 🎯 How an operation's retry is resolved

The same rules apply to the C# and the TypeScript clients:

1. **Policy** — the operation's `x-retry-policy`, else its path's, else the client default (the document policy).
   A policy's values come from where its name is declared, inheriting operation → path → document. Declare each
   policy name once: a name declared at more than one level takes its values from the first declaration found,
   which is the document-level one. An operation's own `x-retry-max-attempts` / `x-retry-timeout-seconds`
   without its own `x-retry-policy` are not applied to a retried operation - give the operation a named policy
   instead (the one exception is the timeout next to `x-retry-enabled: false`, rule 4). With no `x-retry-policy`
   anywhere in the document no retry code is generated at all. Each of these dropped settings is reported as
   [ATC_API_RTY001](Analyzer-Rules#-retry-rules-rty).
2. **Enabled** — `x-retry-enabled` inherits operation → path → document. `false` means the request is sent once.
3. **POST and PATCH** are not idempotent: resending one after a timeout or a 5xx can apply it twice. They are only
   retried when the **operation itself** opts in with `x-retry-enabled: true` or its own `x-retry-policy`.
   A path- or document-level policy does not count as opting in.
4. **"No retry" keeps the rest of the policy** — its per-attempt timeout and circuit breaker still apply. An
   `x-retry-timeout-seconds` next to `x-retry-enabled: false` replaces the timeout for that operation.
5. **Total timeout** — `x-retry-total-timeout-seconds` bounds a retried request as a whole: every attempt and
   every wait between them. When it runs out the call fails (C#: Polly's `TimeoutRejectedException`; TypeScript: a
   `DOMException` named `TimeoutError`), whatever attempt it is in. Use it beside a long per-attempt timeout:
   `x-retry-timeout-seconds: 120` with three retries could otherwise take more than eight minutes; with
   `x-retry-total-timeout-seconds: 300` it ends after five. A request that is not retried has one attempt, and only
   its per-attempt timeout applies.
6. **Retry-After** — a 429 or 503 that says how long to wait (`Retry-After`, RFC 9110 section 10.2.3) is retried
   after that wait instead of the back-off. A wait longer than the policy's per-attempt timeout (30 seconds when the
   policy has none) is not retried; the caller gets the response right away. Another status's `Retry-After` is not
   read - a 500 is retried on the back-off.

| Operation (see the examples below) | Resolved |
|---|---|
| `GET /orders` | retry with `orders-fast` (path) |
| `POST /orders` (`x-retry-enabled: false`) | one attempt, `orders-fast` timeout |
| `DELETE /orders/{id}` (`x-retry-policy: orders-delete`) | retry with `orders-delete` |
| `POST /external/payment` (path policy only) | one attempt — POST, not opted in |
| `POST /external/payment` + `x-retry-enabled: true` | retry with `external-service` |
| `POST /reports/generate` (`x-retry-enabled: false`, `x-retry-timeout-seconds: 600`) | one attempt, 600 s timeout |
| `GET /health` | retry with `standard` (document) |

---

## ⏱️ Backoff Strategies

| Strategy           | Value         | Description              | Delay Pattern |
| ------------------ | ------------- | ------------------------ | ------------- |
| 🔲 **Constant**    | `constant`    | Same delay every retry   | 1s, 1s, 1s    |
| 📈 **Linear**      | `linear`      | Delay increases linearly | 1s, 2s, 3s    |
| 📊 **Exponential** | `exponential` | Delay doubles each retry | 1s, 2s, 4s    |

💡 **Jitter** adds randomness to prevent thundering herd problems.

---

## 📝 Configuration Examples

### 📄 Document-Level (Global)

```yaml
openapi: 3.0.3
info:
  title: Resilient API Client
  version: 1.0.0

# Document-level retry - the client default for every operation
x-retry-policy: standard
x-retry-max-attempts: 3
x-retry-delay-seconds: 1
x-retry-backoff: exponential
x-retry-use-jitter: true
x-retry-timeout-seconds: 30
x-retry-total-timeout-seconds: 120   # all attempts and the waits between them
x-retry-handle-429: true

paths:
  /users:
    get:
      operationId: listUsers
      # Inherits the standard retry policy
      responses:
        '200':
          description: OK
```

### 📁 Path-Level (Group)

```yaml
paths:
  /orders:
    x-retry-policy: orders-fast
    x-retry-max-attempts: 2
    x-retry-delay-seconds: 0.5
    x-retry-timeout-seconds: 10
    get:
      operationId: listOrders
      responses:
        '200':
          description: OK
    post:
      operationId: createOrder
      # Not retried anyway (POST), but saying so documents the intent
      x-retry-enabled: false
      responses:
        '201':
          description: Created
```

### ⚡ Circuit Breaker

Enable circuit breaker for external service calls:

```yaml
paths:
  /external/payment:
    x-retry-policy: external-service
    x-retry-max-attempts: 5
    x-retry-delay-seconds: 3
    x-retry-backoff: exponential
    x-retry-timeout-seconds: 60
    x-retry-circuit-breaker: true
    # 🔧 Custom circuit breaker settings
    x-retry-cb-failure-ratio: 0.3          # Break at 30% failure
    x-retry-cb-sampling-duration-seconds: 60
    x-retry-cb-minimum-throughput: 5
    x-retry-cb-break-duration-seconds: 45
    post:
      operationId: processPayment
      # POST is only retried when it opts in - do so only when the server de-duplicates
      # (for example with an idempotency key header), or a retry can charge twice.
      x-retry-enabled: true
      responses:
        '200':
          description: OK
```

### 🔄 Circuit Breaker States

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Open : Failure ratio exceeded
    Open --> HalfOpen : After break duration
    HalfOpen --> Closed : Request succeeds
    HalfOpen --> Open : Request fails

    Closed : ✅ Normal operation
    Closed : All requests allowed

    Open : ❌ Failing fast
    Open : Requests rejected immediately

    HalfOpen : 🔄 Testing recovery
    HalfOpen : Limited requests allowed
```

---

## ⏸️ Disabling Retry

Disable retry for an operation — or for a whole path:

```yaml
paths:
  /reports/generate:
    post:
      operationId: generateReport
      # One attempt, with a long timeout instead of the policy's
      x-retry-enabled: false
      x-retry-timeout-seconds: 600
      responses:
        '200':
          description: OK
  /testing/exception/{code}:
    # Everything under this path is sent once
    x-retry-enabled: false
    get:
      operationId: getExceptionTest
      responses:
        '200':
          description: OK
```

> [!IMPORTANT]
> **C#: `HttpClient.Timeout` still applies on top.** It defaults to 100 seconds and covers the whole resilience
> pipeline, so the 600 s above is cut at 100 s unless the client's timeout is raised:
>
> ```csharp
> builder.Services
>     .AddHttpClient<IMyApiClient, MyApiClient>(client =>
>     {
>         client.BaseAddress = new Uri("https://api.example.com");
>         client.Timeout = TimeSpan.FromMinutes(11); // above the longest per-operation timeout
>     })
>     .AddApiResilience();
> ```
>
> The TypeScript clients have no such outer limit: `timeoutMs` is the whole budget.

> **The timeout covers the body.** The generated clients mark every response they do not stream
> (`ApiResilienceRequest.BufferResponse`), and `AddApiResilience` reads that body inside the attempt. A body that stalls
> after the headers then times out (`TimeoutRejectedException`) like a request that gets no answer. A body the
> connection breaks off fails the attempt, which is retried like any failed attempt: GET/PUT/DELETE always,
> POST/PATCH only when they opt in. Streams (`x-return-async-enumerable`) and streamed downloads are never marked.
> A hand-written request may call `ApiResilienceRequest.BufferResponse(request)` too, but never one that is read as a
> stream.

**🚫 When to disable retry:**

- Non-idempotent operations (already the default for POST and PATCH)
- Long-running operations
- Operations with side effects that can't be repeated
- Diagnostics endpoints whose error responses you want to see as they are

---

## ⚙️ Generated Code (C#)

### 📋 Resilience Policies

```csharp
// ResiliencePolicies.g.cs
public static class ResiliencePolicies
{
    public const string ExternalService = "external-service";
    public const string OrdersFast = "orders-fast";
    public const string Standard = "standard";
}
```

### 💉 Dependency Injection

`AddApiResilience(policyName)` adds one resilience handler that picks a pipeline **per request**: the operation's
own policy, else `policyName` (the default); POST and PATCH without their own setting get the default policy
without retry. Each pipeline is built from its policy, with or without the retry strategy.

`policyName` defaults to the document-level policy (`x-retry-policy` at the root), so `.AddApiResilience()` is
enough. A specification whose policies are all declared on paths or operations has no client default, and the
caller names one. The extension is in `{Project}.Generated.Resilience.ApiResilienceHttpClientBuilderExtensions` -
a name of its own, so calling it by class name works next to `Microsoft.Extensions.DependencyInjection`.

```csharp
// {Project}.Generated.Resilience (abridged)
public static class ApiResilienceHttpClientBuilderExtensions
{
public static IHttpClientBuilder AddApiResilience(
    this IHttpClientBuilder builder,
    string policyName = ResiliencePolicies.Standard)   // the document-level policy
{
    builder
        .AddResilienceHandler("ApiResilience", static (pipeline, context) => ConfigurePipeline(pipeline, context.InstanceName))
        .SelectPipelineBy(_ => request => SelectPipelineKey(request, policyName));

    return builder;
}

private static void ConfigureOrdersFast(
    ResiliencePipelineBuilder<HttpResponseMessage> pipeline,
    bool retry,
    double? timeoutSeconds)
{
    var timeout = TimeSpan.FromSeconds(timeoutSeconds ?? 10);

    if (retry)
    {
        var maxRetryAfter = timeout;

        pipeline.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 2,
            Delay = TimeSpan.FromSeconds(0.5),
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
            DelayGenerator = static args => new ValueTask<TimeSpan?>(ApiResilienceRequest.GetRetryAfter(args.Outcome.Result)),
            ShouldHandle = new PredicateBuilder<HttpResponseMessage>()
                .HandleResult(response => response.StatusCode >= HttpStatusCode.InternalServerError ||
                                          response.StatusCode == HttpStatusCode.RequestTimeout ||
                                          (response.StatusCode == HttpStatusCode.TooManyRequests &&
                                           !(ApiResilienceRequest.GetRetryAfter(response) > maxRetryAfter)))
                .Handle<HttpRequestException>()
                .Handle<TimeoutRejectedException>(),
        });
    }

    pipeline.AddTimeout(timeout);
}
```

### 🏷️ How the clients tell the handler

Operations with their own settings mark their request with `ApiResilienceRequest` — in both
`EndpointPerOperation` and `TypedClient` mode:

```csharp
// GetOrderByIdEndpoint.g.cs
using var requestMessage = requestBuilder.Build(HttpMethod.Get);
ApiResilienceRequest.UsePolicy(requestMessage, ResiliencePolicies.OrdersFast);

// CreateOrderEndpoint.g.cs (POST, x-retry-enabled: false)
ApiResilienceRequest.DisableRetry(requestMessage, ResiliencePolicies.OrdersFast);

// GenerateReportEndpoint.g.cs (x-retry-enabled: false, x-retry-timeout-seconds: 600)
ApiResilienceRequest.DisableRetry(requestMessage, timeoutSeconds: 600);
```

Hand-written requests through the same client can use `ApiResilienceRequest.UsePolicy` / `DisableRetry` too.

> ℹ️ Circuit breakers are per pipeline: a policy with retry and the same policy without retry keep separate
> breaker state.

### 📝 Program.cs Usage

```csharp
var builder = WebApplication.CreateBuilder(args);

// ✅ Register the HTTP client with resilience; the document's policy (Standard) is the default
builder.Services
    .AddHttpClient<IMyApiClient, MyApiClient>(client =>
    {
        client.BaseAddress = new Uri("https://api.example.com");
    })
    .AddApiResilience();

var app = builder.Build();
app.Run();
```

---

## 🟦 Generated Code (TypeScript)

`helpers/retryConfig.ts` holds the named policies (`retryPolicies`); the `RetryPolicy` and `RequestRetry` types are
in `helpers/retryRuntime.ts` (re-exported from `retryConfig.ts`). The generated client methods pass the
operation's settings as the `retry` request option — only for operations that differ from the ApiClient default:

```typescript
// client/OrdersClient.ts
async getOrderById(orderId: string): Promise<GetOrderByIdResult> {
  return this.api.request<Order>('GET', `/orders/${orderId}`, {
    retry: { policy: retryPolicies.ordersFast },
  }) as Promise<GetOrderByIdResult>;
}

// client/ReportsClient.ts
return this.api.request<void>('POST', '/reports/generate', {
  body,
  retry: { enabled: false, timeoutMs: 600000 },
}) as Promise<GenerateReportResult>;
```

The `ApiClient` resolves each request with `resolveRetryPolicy(method, clientPolicy, retry)`: the same method rule
applies to hand-written `api.request('POST', ...)` calls, and `new ApiClient(url, { retryPolicy: false })` switches
retry off for every request.

In a specification that declares a retry policy (`x-retry-policy` on the document, a path or an operation), the
generated hooks leave retry to the ApiClient: React Query queries default to `retry: false` and SWR queries to
`shouldRetryOnError: false` - otherwise the library's own retry would multiply the attempts and re-send operations
marked `x-retry-enabled: false`. Without `x-retry-policy` the ApiClient does not retry, and the hooks set neither:
the app's `QueryClient` / `SWRConfig` defaults apply. Both can be overridden per hook (`options` / `config`).

> ⚠️ A browser only exposes `Retry-After` to a cross-origin client when the server allows it
> (`WithExposedHeaders("Retry-After")`); otherwise the back-off falls back to the policy delay.

---

## 📚 Quick Reference

### 🎯 Strategy Selection

| Scenario           | Recommended Strategy            |
| ------------------ | ------------------------------- |
| Most API calls     | `exponential` with jitter       |
| Predictable delays | `constant`                      |
| Gradual increase   | `linear`                        |
| External services  | `exponential` + circuit breaker |

### ✅ Idempotency Guidelines

| HTTP Method | Idempotent | Retry Default |
| ----------- | ---------- | ------------- |
| GET         | ✅ Yes      | Retried       |
| HEAD        | ✅ Yes      | Retried       |
| QUERY       | ✅ Yes      | Retried       |
| PUT         | ✅ Yes      | Retried       |
| DELETE      | ✅ Yes      | Retried       |
| POST        | ❌ No       | Not retried — opt in per operation (`x-retry-enabled: true`) when an idempotency key is used |
| PATCH       | ❌ No       | Not retried — opt in per operation |
