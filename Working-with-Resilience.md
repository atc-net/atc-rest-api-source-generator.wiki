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
| -------------------------------------- | ------- | ------------- | ----------------------------------- |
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
| ------------------ | ------------------------------- |
| Most API calls     | `exponential` with jitter       |
| Predictable delays | `constant`                      |
| Gradual increase   | `linear`                        |
| External services  | `exponential` + circuit breaker |

### ✅ Idempotency Guidelines

| HTTP Method | Idempotent | Retry Default                       |
| ----------- | ---------- | ----------------------------------- |
| GET         | ✅ Yes      | Enable                              |
| HEAD        | ✅ Yes      | Enable                              |
| PUT         | ✅ Yes      | Enable                              |
| DELETE      | ✅ Yes      | Enable                              |
| POST        | ❌ No       | Disable unless idempotency key used |
| PATCH       | ❌ No       | Consider case-by-case               |

### 📊 Hierarchical Inheritance

Retry settings inherit: **Operation** overrides **Path** overrides **Document**

| Operation           | Policy        | Max Attempts | Source    |
| ------------------- | ------------- | ------------ | --------- |
| GET /orders         | orders-fast   | 2            | Path      |
| POST /orders        | (disabled)    | 0            | Operation |
| DELETE /orders/{id} | orders-delete | 5            | Operation |
| GET /health         | standard      | 3            | Document  |
