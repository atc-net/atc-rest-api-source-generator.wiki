# 🔄 Working with Resilience (Retry)

This guide shows how to configure client-side resilience (retry policies) in your OpenAPI specification and what code gets generated.

## 📖 Overview

Resilience patterns help API clients handle transient failures gracefully. The generator uses Microsoft.Extensions.Http.Resilience (Polly v8) to implement retry, timeout, and circuit breaker patterns.

**✨ Key Features:**

- 🔄 Automatic retry on transient failures (5xx, 408, 429)
- 📈 Exponential backoff with jitter
- ⚡ Circuit breaker for failing services
- ⏱️ Configurable timeouts
- 🔢 Retry-After header support (429 responses)

---

## 📚 OpenAPI Extension Reference

| Extension                              | Type    | Default       | Description                         |
|----------------------------------------|---------|---------------|-------------------------------------|
| `x-retry-policy`                       | string  |               | Named policy to apply               |
| `x-retry-enabled`                      | boolean | `true`        | Enable/disable retry                |
| `x-retry-max-attempts`                 | integer | `3`           | Maximum retry attempts              |
| `x-retry-delay-seconds`                | number  | `1.0`         | Initial delay between retries       |
| `x-retry-backoff`                      | string  | `exponential` | `constant`, `linear`, `exponential` |
| `x-retry-use-jitter`                   | boolean | `true`        | Add randomness to delays            |
| `x-retry-timeout-seconds`              | number  |               | Per-request timeout                 |
| `x-retry-circuit-breaker`              | boolean | `false`       | Enable circuit breaker              |
| `x-retry-cb-failure-ratio`             | number  | `0.5`         | CB failure ratio threshold          |
| `x-retry-cb-sampling-duration-seconds` | number  | `30`          | CB sampling window                  |
| `x-retry-cb-minimum-throughput`        | integer | `10`          | Min requests before CB evaluates    |
| `x-retry-cb-break-duration-seconds`    | number  | `30`          | Duration CB stays open              |
| `x-retry-handle-429`                   | boolean | `true`        | Respect Retry-After header          |

---

## ⏱️ Backoff Strategies

| Strategy           | Value         | Description              | Delay Pattern |
|--------------------|---------------|--------------------------|---------------|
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

# Document-level retry - applies to ALL operations
x-retry-policy: standard
x-retry-max-attempts: 3
x-retry-delay-seconds: 1
x-retry-backoff: exponential
x-retry-use-jitter: true
x-retry-timeout-seconds: 30
x-retry-handle-429: true

paths:
  /users:
    get:
      operationId: listUsers
      # Inherits standard retry policy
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
      # ⚠️ Disable retry for non-idempotent POST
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

Disable retry for specific operations:

```yaml
paths:
  /orders:
    post:
      operationId: createOrder
      # ⚠️ Disable retry for non-idempotent POST to prevent duplicates
      x-retry-enabled: false
      responses:
        '201':
          description: Created
```

**🚫 When to disable retry:**

- Non-idempotent operations (POST without idempotency key)
- Long-running operations
- Operations with side effects that can't be repeated

---

## ⚙️ Generated Code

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

```csharp
// ResilienceServiceCollectionExtensions.g.cs
public static IHttpClientBuilder AddApiResilience(
    this IHttpClientBuilder builder,
    string policyName)
{
    return policyName switch
    {
        ResiliencePolicies.Standard => ConfigureStandard(builder),
        ResiliencePolicies.ExternalService => ConfigureExternalService(builder),
        _ => builder.AddStandardResilienceHandler(),
    };
}

private static IHttpClientBuilder ConfigureStandard(IHttpClientBuilder builder)
{
    return builder.AddResilienceHandler(ResiliencePolicies.Standard, pipeline =>
    {
        pipeline.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            Delay = TimeSpan.FromSeconds(1),
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
        });

        pipeline.AddTimeout(TimeSpan.FromSeconds(30));
    });
}
```

### 📝 Program.cs Usage

```csharp
var builder = WebApplication.CreateBuilder(args);

// ✅ Register typed HTTP client with resilience
builder.Services
    .AddHttpClient<IMyApiClient, MyApiClient>(client =>
    {
        client.BaseAddress = new Uri("https://api.example.com");
    })
    .AddApiResilience(ResiliencePolicies.Standard);

var app = builder.Build();
app.Run();
```

---

## 📚 Quick Reference

### 🎯 Strategy Selection

| Scenario           | Recommended Strategy            |
|--------------------|---------------------------------|
| Most API calls     | `exponential` with jitter       |
| Predictable delays | `constant`                      |
| Gradual increase   | `linear`                        |
| External services  | `exponential` + circuit breaker |

### ✅ Idempotency Guidelines

| HTTP Method | Idempotent | Retry Default                       |
|-------------|------------|-------------------------------------|
| GET         | ✅ Yes     | Enable                              |
| HEAD        | ✅ Yes     | Enable                              |
| PUT         | ✅ Yes     | Enable                              |
| DELETE      | ✅ Yes     | Enable                              |
| POST        | ❌ No      | Disable unless idempotency key used |
| PATCH       | ❌ No      | Consider case-by-case               |

### 📊 Hierarchical Inheritance

Retry settings inherit: **Operation** overrides **Path** overrides **Document**

| Operation           | Policy        | Max Attempts | Source    |
|---------------------|---------------|--------------|-----------|
| GET /orders         | orders-fast   | 2            | Path      |
| POST /orders        | (disabled)    | 0            | Operation |
| DELETE /orders/{id} | orders-delete | 5            | Operation |
| GET /health         | standard      | 3            | Document  |

---

## 🟦 TypeScript Client Auto-Retry

When your OpenAPI spec includes `x-retry-*` extensions, the TypeScript client generator automatically generates retry support — **no manual wiring needed**.

### 📂 Generated Files

```
src/api/
├── helpers/
│   ├── retryConfig.ts         # Typed policies extracted from the spec
│   ├── retryInterceptor.ts    # retryWithBackoff() implementation
│   └── index.ts
├── client/
│   ├── ApiClient.ts           # Automatically wraps fetch/axios with retry
│   └── ...
```

### 🔄 How It Works

1. The generator reads `x-retry-*` extensions from the OpenAPI spec
2. Named policies are extracted into `retryConfig.ts` as typed constants
3. `retryInterceptor.ts` provides the `retryWithBackoff()` function
4. `ApiClient.ts` automatically wraps every `request()` call with retry using the default policy from the spec

```typescript
// Generated ApiClient.ts (simplified)
import { retryWithBackoff } from '../helpers/retryInterceptor';
import { defaultRetryPolicy } from '../helpers/retryConfig';

export class ApiClient {
  private readonly retryPolicy: RetryPolicy | false;

  constructor(baseUrl: string, options?: ApiClientOptions) {
    // Defaults to spec-defined policy — consumer can override or disable
    this.retryPolicy = options?.retryPolicy !== undefined
      ? options.retryPolicy
      : defaultRetryPolicy;
  }

  async request<T>(method, path, options?): Promise<ApiResult<T>> {
    // ...build request...

    // Automatic retry with backoff
    if (this.retryPolicy) {
      response = await retryWithBackoff(() => fetch(url, init), this.retryPolicy, options?.signal);
    } else {
      response = await fetch(url, init);
    }

    return this.handleResponse<T>(response);
  }
}
```

### ⚙️ Consumer Configuration

The retry policy from the spec is applied **automatically** — consumers don't need to do anything:

```typescript
// ✅ Retry is enabled by default from the spec
const api = new ApiService('https://api.example.com');
```

Override the policy at construction time:

```typescript
import { retryPolicies } from './api/helpers/retryConfig';
import type { RetryPolicy } from './api/helpers/retryConfig';

// Use a specific named policy
const api = new ApiService('https://api.example.com', {
  retryPolicy: retryPolicies.ordersFast,
});

// Use a custom policy
const api = new ApiService('https://api.example.com', {
  retryPolicy: {
    maxAttempts: 5,
    delayMs: 2000,
    backoff: 'linear',
    useJitter: true,
    handle429: true,
  },
});

// Disable retry entirely
const api = new ApiService('https://api.example.com', {
  retryPolicy: false,
});
```

### 🛡️ Retry Interceptor Features

The generated `retryWithBackoff()` function supports:

| Feature | Description |
|---------|-------------|
| 📊 **Exponential backoff** | Delay doubles: 1s → 2s → 4s → 8s |
| 📈 **Linear backoff** | Delay increases linearly: 1s → 2s → 3s |
| 🔲 **Constant backoff** | Same delay every attempt: 1s → 1s → 1s |
| 🎲 **Jitter** | Randomizes delays (0.5x–1.5x) to avoid thundering herd |
| 🔢 **429 Retry-After** | Respects `Retry-After` header (seconds or HTTP-date) |
| ⏱️ **Per-attempt timeout** | Configurable timeout per individual attempt |
| ❌ **AbortSignal** | Cancellation support — aborts immediately between retries |
| 🔁 **Retryable status codes** | Retries on 429 (if enabled) and 500–504 |

### 🔌 Works with Both HTTP Clients

| Client Type | Retry Mechanism |
|-------------|-----------------|
| **Fetch** (default) | Wraps `fetch()` call directly with `retryWithBackoff()` |
| **Axios** | Wraps Axios request via fetch-compatible adapter for `retryWithBackoff()` |

> 💡 Streaming endpoints (`requestStream`) are **not retried** — they use a long-lived connection that doesn't fit the retry model.

### 📋 Generated Policy Example

From a spec with:

```yaml
x-retry-policy: standard
x-retry-max-attempts: 3
x-retry-backoff: exponential
```

The generator produces:

```typescript
// helpers/retryConfig.ts
export const retryPolicies = {
  standard: {
    maxAttempts: 3,
    delayMs: 1000,
    backoff: 'exponential',
    useJitter: true,
    handle429: true,
  } satisfies RetryPolicy,
} as const;

export const defaultRetryPolicy: RetryPolicy = retryPolicies.standard;
```

### 🆚 Comparison: C# vs TypeScript Retry

| Aspect | C# (EndpointPerOperation) | TypeScript |
|--------|---------------------------|------------|
| Library | Microsoft.Extensions.Http.Resilience (Polly v8) | Built-in `retryWithBackoff()` — zero dependencies |
| Wiring | DI via `AddApiResilience()` on `IHttpClientFactory` | Automatic in `ApiClient.request()` |
| Circuit breaker | ✅ Full Polly circuit breaker | Policy config extracted, not enforced at runtime |
| Consumer opt-out | Via DI configuration | `{ retryPolicy: false }` |
| Per-operation policies | Inherited via `IHttpClientFactory` named clients | Default policy applied to all requests (override via `ApiClientOptions`) |
