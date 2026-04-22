# 🟦 Working with TypeScript Client

The CLI can generate a fully typed TypeScript client from your OpenAPI specification. The generated code supports both the native `fetch` API (zero dependencies) and `Axios`, making it compatible with any framework — React, Vue, Angular, Svelte, or plain TypeScript.

## ⚡ Quick Start

```bash
# Install the CLI tool
dotnet tool install -g atc-rest-api-gen

# Generate TypeScript client from your OpenAPI spec
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api
```

### Command Options

| Option                 | Description                                                       | Default     |
|------------------------|-------------------------------------------------------------------|-------------|
| `-s`, `--specification` | Path to the OpenAPI specification file (YAML or JSON)            | Required    |
| `-o`, `--output`        | Output directory for generated TypeScript files                  | Required    |
| `--options`             | Path to `ApiGeneratorOptions.json` (auto-discovered if omitted)  |             |
| `--enum-style`          | Enum generation style: `Union` or `Enum`                         | `Union`     |
| `--client-type`         | HTTP client library: `Fetch` or `Axios`                          | `Fetch`     |
| `--hooks`               | Hook generation: `None`, `ReactQuery`, or `Swr`                 | `None`      |
| `--msw`                 | Generate Mock Service Worker handlers for testing                |             |
| `--naming-strategy`     | Property casing: `CamelCase`, `Original`, or `PascalCase`        | `CamelCase` |
| `--convert-dates`       | Map `date`/`date-time` to native `Date` type                     |             |
| `--no-readonly`         | Omit `readonly` modifier from model properties                   |             |
| `--zod`                 | Generate Zod validation schemas alongside models                 |             |
| `--scaffold`            | Generate `package.json` and `tsconfig.json`                      |             |
| `--package-name`        | Override package name (default: derived from OpenAPI title)       |             |
| `--package-version`     | Override package version                                          | `0.1.0`     |
| `--no-strict`           | Disable strict validation (skip naming convention checks)        |             |
| `--include-deprecated`  | Include deprecated operations and schemas                        |             |
| `--report`              | Generate a `.generation-report.md` file in the output directory  |             |
| `--dry-run`             | Preview what would be generated without writing any files        |             |
| `--watch`               | Watch the spec file for changes and re-generate automatically    |             |

### Examples

```bash
# Basic — fetch client with union enums
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api

# Axios client with React Query hooks
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --client-type Axios --hooks ReactQuery

# Full-featured — Zod, dates, scaffold, hooks
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api \
  --hooks ReactQuery --zod --convert-dates --scaffold

# Ready-to-publish npm package
atc-rest-api-gen generate client-typescript -s api.yaml -o ./my-api-client \
  --scaffold --package-name @myorg/api-client --package-version 1.0.0

# Dry run — preview generation counts without writing files
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --dry-run

# Watch mode — re-generate automatically on spec changes (Ctrl+C to stop)
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --watch
```

## 🗺️ Type Mapping

The generator maps OpenAPI types to TypeScript as follows:

| OpenAPI Type | OpenAPI Format    | TypeScript Type                    |
|-------------|-------------------|------------------------------------|
| `string`    | —                 | `string`                           |
| `string`    | `date`            | `string` (or `Date` with `--convert-dates`) |
| `string`    | `date-time`       | `string` (or `Date` with `--convert-dates`) |
| `string`    | `uuid`            | `string`                           |
| `string`    | `email`           | `string`                           |
| `string`    | `uri`             | `string`                           |
| `string`    | `binary`          | `Blob \| File`                     |
| `string`    | `enum`            | Union type or `enum`               |
| `integer`   | `int32` / `int64` | `number`                           |
| `number`    | `float` / `double`| `number`                           |
| `boolean`   | —                 | `boolean`                          |
| `array`     | —                 | `T[]`                              |
| `object`    | —                 | `interface` or `Record<string, unknown>` |
| nullable    | —                 | `T \| null`                        |

## 📂 Generated Output Structure

Running the generator produces a self-contained `api/` directory:

```
src/api/
├── client/
│   ├── ApiClient.ts          # Base HTTP client (fetch or Axios wrapper)
│   ├── ApiService.ts         # Root orchestrator — aggregates all segment clients
│   ├── AccountsClient.ts     # Typed client for /accounts endpoints
│   ├── UsersClient.ts        # Typed client for /users endpoints
│   ├── FilesClient.ts        # Typed client for /files endpoints
│   └── index.ts              # Barrel export
├── models/
│   ├── Account.ts            # Interface per OpenAPI schema
│   ├── Account.zod.ts        # Zod schema (with --zod)
│   ├── User.ts
│   ├── User.zod.ts
│   └── index.ts
├── enums/
│   ├── UserRole.ts           # Union type or TS enum (configurable)
│   ├── UserRole.zod.ts       # Zod enum schema (with --zod)
│   └── index.ts
├── errors/
│   ├── ApiError.ts           # Base error class
│   ├── ValidationError.ts    # 400 response with field errors
│   └── index.ts
├── types/
│   ├── ApiResult.ts          # Discriminated union for all responses
│   └── index.ts
├── hooks/                    # (with --hooks ReactQuery or Swr)
│   ├── ApiProvider.ts        # React context provider
│   ├── useApiService.ts      # Hook to access ApiService from context
│   ├── useAccounts.ts        # Per-segment hooks with query key factories
│   ├── useUsers.ts
│   └── index.ts
├── mocks/                    # (with --msw)
│   ├── accountsHandlers.ts   # Per-segment MSW handlers
│   ├── usersHandlers.ts
│   ├── handlers.ts           # Combined handler index
│   └── index.ts
├── package.json              # (with --scaffold)
├── tsconfig.json             # (with --scaffold)
└── index.ts                  # Root barrel export
```

Clients are organized by the **first path segment** of each endpoint — the same grouping used for C# server code.

## 🔌 Using the Client

### ApiService — Root Orchestrator

The generated `ApiService` class aggregates all segment clients into a single entry point:

```typescript
import { ApiService } from './api/client/ApiService';

const api = new ApiService('https://localhost:7100/api/v1', {
  getAccessToken: () => localStorage.getItem('token') ?? '',
  defaultHeaders: { 'X-Request-Source': 'web' },
});

// Access any segment through the service
const accounts = await api.accounts.listAccounts();
const user = await api.users.getUserById('abc-123');
await api.files.uploadSingleFile(file);
```

### Individual Clients

You can also instantiate segment clients directly:

```typescript
import { ApiClient } from './api/client/ApiClient';
import { AccountsClient } from './api/client/AccountsClient';

const apiClient = new ApiClient('https://localhost:7100/api/v1', {
  getAccessToken: () => localStorage.getItem('token') ?? '',
});

const accountsClient = new AccountsClient(apiClient);
const result = await accountsClient.listAccounts({ limit: 10 });
```

### Calling Endpoints

```typescript
const result = await api.accounts.listAccounts({ limit: 10 });

if (result.status === 'ok') {
  console.log(result.data); // Account[] — fully typed
}
```

Every method returns `Promise<ApiResult<T>>` — a discriminated union that makes response handling type-safe.

## 🎯 ApiResult Pattern

All client methods return `ApiResult<T>`, a discriminated union where each variant maps to an HTTP status code:

```typescript
type ApiResult<T> =
  | { status: 'ok'; data: T; response: Response }
  | { status: 'created'; data: T; response: Response }
  | { status: 'noContent'; response: Response }
  | { status: 'badRequest'; error: ValidationError; response: Response }
  | { status: 'unauthorized'; error: ApiError; response: Response }
  | { status: 'forbidden'; error: ApiError; response: Response }
  | { status: 'notFound'; error: ApiError; response: Response }
  | { status: 'conflict'; error: ApiError; response: Response }
  | { status: 'unprocessableEntity'; error: ApiError; response: Response }
  | { status: 'tooManyRequests'; error: ApiError; response: Response }
  | { status: 'serverError'; error: ApiError; response: Response };
```

### Type Guards

Generated type guard functions provide type narrowing:

```typescript
import { isOk, isBadRequest, isNotFound } from './api/types/ApiResult';

const result = await api.users.getUserById(userId);

if (isOk(result)) {
  // result.data is typed as User
  console.log(result.data.firstName);
} else if (isNotFound(result)) {
  // result.error is typed as ApiError
  console.log(result.error.message);
} else if (isBadRequest(result)) {
  // result.error is typed as ValidationError
  console.log(result.error.errors); // Record<string, string[]>
}
```

### Validation Errors

400 responses with field-level errors are parsed into `ValidationError`:

```typescript
if (isBadRequest(result)) {
  // errors is Record<string, string[]>
  for (const [field, messages] of Object.entries(result.error.errors)) {
    console.log(`${field}: ${messages.join(', ')}`);
  }
  // Output: "Request.FirstName: FirstName must start with an uppercase letter."
}
```

## 🔀 HTTP Client Libraries

### Fetch (default)

The default `--client-type Fetch` uses the native `fetch` API with zero runtime dependencies:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api
```

### Axios

Use `--client-type Axios` to generate an Axios-based client. The Axios variant uses `axios.create()` with `validateStatus: () => true` (prevents Axios from throwing on error codes), auth via interceptor, and `AxiosResponse` throughout:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --client-type Axios
```

Only 4 infrastructure files differ between modes (`ApiClient.ts`, `ApiError.ts`, `ValidationError.ts`, `ApiResult.ts`). Segment clients, hooks, models, enums, and `ApiService` are identical across both variants.

> 💡 Streaming endpoints (`requestStream`) always use native `fetch` in the Axios variant, since Axios lacks `ReadableStream` iteration support.

## 🔒 Interceptors

Both Fetch and Axios clients support request and response interceptors via `ApiClientOptions`:

### Fetch Interceptors

```typescript
import type { FetchRequestInterceptor, FetchResponseInterceptor } from './api/client/ApiClient';

const logRequest: FetchRequestInterceptor = (url, init) => {
  console.log(`${init.method} ${url}`);
  return init;
};

const logResponse: FetchResponseInterceptor = (response) => {
  console.log(`${response.status} ${response.url}`);
  return response;
};

const api = new ApiService('https://localhost:7100/api/v1', {
  requestInterceptors: [logRequest],
  responseInterceptors: [logResponse],
});
```

### Axios Interceptors

```typescript
import type { AxiosRequestInterceptor, AxiosResponseInterceptor } from './api/client/ApiClient';

const addCorrelationId: AxiosRequestInterceptor = (config) => {
  config.headers['X-Correlation-Id'] = crypto.randomUUID();
  return config;
};

const api = new ApiService('https://localhost:7100/api/v1', {
  requestInterceptors: [addCorrelationId],
});
```

> 💡 For the Axios variant, interceptors are registered on the Axios instance after the auth interceptor. The auth interceptor always runs first.

## ⚛️ React Query Hooks

The `--hooks ReactQuery` flag auto-generates [TanStack Query](https://tanstack.com/query) hooks alongside the clients, eliminating the need to write them by hand.

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --hooks ReactQuery
```

### Generated Hook Structure

Each API segment gets a hook file with:
- **Query key factory** for cache management
- **`useQuery` hooks** for GET operations
- **`useMutation` hooks** for POST/PUT/PATCH/DELETE with automatic cache invalidation
- Streaming operations are skipped (they don't fit the request/response model)

### Setup — Wrap Your App

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ApiProvider } from './api/hooks/ApiProvider';

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <ApiProvider
        baseUrl="https://localhost:7100/api/v1"
        options={{ getAccessToken: () => token }}
      >
        <YourApp />
      </ApiProvider>
    </QueryClientProvider>
  );
}
```

### Using Generated Hooks

```tsx
import { useListAccounts, useCreateAccount } from './api/hooks/useAccounts';

function AccountsPage() {
  const { data: accounts, isLoading } = useListAccounts();
  const createAccount = useCreateAccount();

  if (isLoading) return <p>Loading...</p>;

  return (
    <div>
      {accounts?.map((a) => <div key={a.id}>{a.name}</div>)}
      <button onClick={() => createAccount.mutate({ id: 0, name: 'New' })}>
        Add Account
      </button>
    </div>
  );
}
```

### Query Key Factories

Each hook file exports a key factory for manual cache management:

```typescript
import { accountsKeys } from './api/hooks/useAccounts';

// Invalidate all accounts queries
queryClient.invalidateQueries({ queryKey: accountsKeys.all });

// Invalidate a specific account
queryClient.invalidateQueries({ queryKey: accountsKeys.detail('abc-123') });
```

## 🔄 SWR Hooks

The `--hooks Swr` flag generates [SWR](https://swr.vercel.app/) hooks as an alternative to React Query.

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --hooks Swr
```

### Generated Hook Structure

Each API segment gets a hook file with:
- **`useSWR` hooks** for GET operations
- **`useSWRMutation` hooks** for POST/PUT/PATCH/DELETE
- Streaming operations are skipped with a comment

### Setup — Wrap Your App

```tsx
import { SWRConfig } from 'swr';
import { ApiProvider } from './api/hooks/ApiProvider';

function App() {
  return (
    <SWRConfig value={{ revalidateOnFocus: false }}>
      <ApiProvider baseUrl="https://localhost:7100/api/v1">
        <YourApp />
      </ApiProvider>
    </SWRConfig>
  );
}
```

### Using Generated Hooks

```tsx
import { useListAccounts, useCreateAccount } from './api/hooks/useAccounts';

function AccountsPage() {
  const { data: accounts, isLoading } = useListAccounts();
  const { trigger: createAccount } = useCreateAccount();

  if (isLoading) return <p>Loading...</p>;

  return (
    <div>
      {accounts?.map((a) => <div key={a.id}>{a.name}</div>)}
      <button onClick={() => createAccount({ id: 0, name: 'New' })}>
        Add Account
      </button>
    </div>
  );
}
```

> 💡 SWR uses `swr` as a peer dependency. Install it alongside React: `npm install swr`.

## 🧪 MSW Mock Handlers

The `--msw` flag generates [Mock Service Worker](https://mswjs.io/) handlers from your OpenAPI spec, enabling realistic API mocking in tests and development.

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --msw
```

### Generated Structure

Each path segment produces a handler file with mock responses derived from OpenAPI schemas:

```
mocks/
├── accountsHandlers.ts     # GET /accounts → mock array, POST → mock 201, etc.
├── usersHandlers.ts
├── handlers.ts             # Combined: export all segment handlers as one array
└── index.ts
```

### Usage in Tests

```typescript
import { setupServer } from 'msw/node';
import { handlers } from './api/mocks/handlers';

const server = setupServer(...handlers);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Usage in Development

```typescript
import { setupWorker } from 'msw/browser';
import { handlers } from './api/mocks/handlers';

const worker = setupWorker(...handlers);
worker.start();
```

> 💡 `--msw` can be combined with `--hooks` to get both hooks and mocks in a single generation pass.

## 🔁 Retry with Exponential Backoff

The generator automatically produces retry infrastructure when it detects `x-retry-*` extensions in the OpenAPI spec (see [[Working with Resilience]] for extension syntax).

### Generated Files

| File | Purpose |
|------|---------|
| `helpers/retryConfig.ts` | `RetryPolicy` interface and per-operation policy constants |
| `helpers/retryInterceptor.ts` | `retryWithBackoff()` function wired into every request |

### RetryPolicy Configuration

```typescript
interface RetryPolicy {
  readonly maxAttempts: number;
  readonly delayMs: number;
  readonly backoff: 'constant' | 'linear' | 'exponential';
  readonly useJitter: boolean;
  readonly timeoutMs?: number;
}
```

### Behavior

- Retries are automatic for `429 Too Many Requests` (respects `Retry-After` header) and `5xx` errors
- Supports `AbortSignal` for cancellation during retry delays
- Exponential backoff with optional jitter prevents thundering herd
- Each operation maps to its own policy via the generated `operationPolicies` map

> 💡 No `x-retry-*` extensions? No retry files are generated — the client stays minimal.

## 🚨 Error Handling Patterns

### Exhaustive Status Checking

Handle all possible outcomes of an API call:

```tsx
const result = await api.orders.createOrder({ items, shippingAddress });

switch (result.status) {
  case 'ok':
  case 'created':
    toast.success(`Order ${result.data.id} created!`);
    router.push(`/orders/${result.data.id}`);
    break;

  case 'badRequest':
    // Validation errors with per-field details
    setFormErrors(result.error.errors);
    break;

  case 'unauthorized':
    // Token expired — redirect to login
    router.push('/login');
    break;

  case 'forbidden':
    toast.error('You do not have permission to create orders.');
    break;

  case 'conflict':
    toast.error('This order already exists.');
    break;

  case 'tooManyRequests':
    toast.warning('Too many requests — please wait and try again.');
    break;

  case 'unprocessableEntity':
    toast.error(result.error.message);
    break;

  case 'serverError':
    toast.error('Something went wrong. Please try again later.');
    console.error(result.error);
    break;
}
```

### With React Query Mutations

```tsx
const createOrder = useCreateOrder({
  onSuccess: (result) => {
    if (result.status === 'ok' || result.status === 'created') {
      queryClient.invalidateQueries({ queryKey: ordersKeys.all });
      toast.success('Order created!');
    } else if (result.status === 'badRequest') {
      setFormErrors(result.error.errors);
    } else {
      toast.error(result.error?.message ?? 'Failed to create order');
    }
  },
});
```

### Global Error Handling

Centralize error handling with a helper:

```typescript
// api/helpers/handleApiError.ts
import type { ApiResult } from '../types/ApiResult';
import type { ApiError } from '../errors/ApiError';

export function handleApiError<T>(
  result: ApiResult<T>,
  options?: {
    onUnauthorized?: () => void;
    onForbidden?: () => void;
  }
): ApiError | null {
  switch (result.status) {
    case 'ok':
    case 'created':
    case 'noContent':
      return null; // Success — no error

    case 'unauthorized':
      options?.onUnauthorized?.();
      return result.error;

    case 'forbidden':
      options?.onForbidden?.();
      return result.error;

    default:
      return 'error' in result ? result.error : null;
  }
}
```

## 📝 Form Integration

### With React Hook Form

```tsx
import { useForm } from 'react-hook-form';
import { useCreateUser } from './api/hooks/useUsers';
import { isBadRequest } from './api/types/ApiResult';
import type { CreateUserRequest } from './api/models/CreateUserRequest';

function CreateUserForm() {
  const { register, handleSubmit, setError, formState: { errors } } = useForm<CreateUserRequest>();
  const createUser = useCreateUser();

  const onSubmit = async (data: CreateUserRequest) => {
    const result = await createUser.mutateAsync(data);

    if (isBadRequest(result)) {
      // Map API validation errors to form fields
      for (const [field, messages] of Object.entries(result.error.errors)) {
        // API returns "Request.FirstName" — extract the field name
        const fieldName = field.split('.').pop()!.charAt(0).toLowerCase() + field.split('.').pop()!.slice(1);
        setError(fieldName as keyof CreateUserRequest, {
          type: 'server',
          message: messages[0],
        });
      }
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('firstName')} />
      {errors.firstName && <span>{errors.firstName.message}</span>}

      <input {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}

      <button type="submit" disabled={createUser.isPending}>
        {createUser.isPending ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

## 📁 File Uploads

The generated client handles `multipart/form-data` and `application/octet-stream` automatically.

### Single file (octet-stream)

```typescript
const file = document.getElementById('fileInput') as HTMLInputElement;
const result = await api.files.uploadSingleFileAsFormData(file.files![0]);
```

### File with metadata (multipart/form-data)

```typescript
const result = await api.files.uploadSingleObjectWithFileAsFormData({
  itemName: 'photo.jpg',
  file: file.files![0],
  items: ['tag1', 'tag2'],
});
```

### Multiple files

```typescript
const result = await api.files.uploadMultiFilesAsFormData(
  Array.from(file.files!)
);
```

## ⬇️ File Downloads

Endpoints that return binary content use `responseType: 'blob'`:

```typescript
const result = await api.files.getFileById(fileId);

if (isOk(result)) {
  // result.data is typed as Blob
  const url = URL.createObjectURL(result.data);
  const link = document.createElement('a');
  link.href = url;
  link.download = 'file.pdf';
  link.click();
  URL.revokeObjectURL(url);
}
```

## 📝 Text Responses

Endpoints that declare a `text/plain`, `text/csv`, or `application/xml` response body with `type: string` are generated as methods that return the raw body as a `string`:

```typescript
async getTextReport(): Promise<ApiResult<string>> {
  return this.api.request<string>('GET', '/reports/text', {
    responseType: 'text',
  });
}
```

Usage:

```typescript
const result = await api.reports.getTextReport();

if (isOk(result)) {
  // result.data is typed as string — no JSON parsing performed
  console.log(result.data);
}
```

The client's `responseType` union is `'json' | 'blob' | 'text'`. The branch is picked per-operation based on the OpenAPI response media type:

| OpenAPI response media type             | Generated `responseType` | `result.data` type |
|-----------------------------------------|--------------------------|--------------------|
| `application/json` (default)            | `'json'`                 | the model          |
| `application/octet-stream`, `image/*`, … | `'blob'`                 | `Blob`             |
| `text/plain`, `text/csv`, `application/xml` (+ `type: string`) | `'text'` | `string`           |

> 💡 **Tip**: The underlying transport branches accordingly — the fetch variant calls `await response.text()`; the axios variant sets `responseType: 'text'`. Both strip the JSON code path so content types like `text/csv` round-trip without being mangled by a JSON parser.

## 🌊 Streaming

Endpoints backed by `IAsyncEnumerable<T>` on the server are generated as `AsyncGenerator` methods:

```typescript
// Stream items one-by-one as the server yields them
for await (const account of api.accounts.listAsyncEnumerableAccounts()) {
  console.log(account); // Each item arrives as soon as the server sends it
}
```

You can cancel a stream by passing an `AbortSignal`:

```typescript
const controller = new AbortController();

for await (const item of api.accounts.listAsyncEnumerableAccounts(controller.signal)) {
  items.push(item);
  if (items.length >= 50) {
    controller.abort(); // Stop streaming early
    break;
  }
}
```

## 🔢 Enum Styles

The `--enum-style` flag controls how OpenAPI string enums are generated.

### Union types (default: `--enum-style Union`)

```typescript
/** User's role in the system */
export type UserRole = 'Admin' | 'Manager' | 'Employee' | 'Guest';
```

Union types are the default because they produce the simplest output and work well with JSON serialization — values are plain strings with no mapping layer.

### TypeScript enums (`--enum-style Enum`)

```typescript
/** User's role in the system */
export enum UserRole {
  Admin = 'Admin',
  Manager = 'Manager',
  Employee = 'Employee',
  Guest = 'Guest',
}
```

Use this style if you prefer `UserRole.Admin` syntax or need reverse lookups.

## 📛 Naming Strategies

The `--naming-strategy` flag controls property and parameter casing in generated code.

| Strategy     | Input property | Output         |
|-------------|----------------|----------------|
| `CamelCase` (default) | `first_name`  | `firstName`    |
| `Original`  | `first_name`   | `first_name`   |
| `PascalCase`| `first_name`   | `FirstName`    |

Naming strategy applies to model properties, function parameters, query types, FormData access, and path interpolation. Method names (always camelCase), hook names (React convention), and query key segment names are not affected.

## 📅 Date/Time Handling

By default, `date` and `date-time` properties are mapped to `string`. With `--convert-dates`, they are mapped to the native `Date` type:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --convert-dates
```

The generated `ApiClient` emits `dateReviver`/`dateReplacer` functions that automatically:
- Convert ISO 8601 strings to `Date` objects on response parsing
- Convert `Date` objects back to ISO 8601 strings on request serialization

This works for both Fetch and Axios client variants, including streaming items.

## 🛡️ Zod Schema Generation

The `--zod` flag generates [Zod](https://zod.dev) validation schemas alongside TypeScript types, enabling runtime validation:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./src/api --zod
```

### Generated Schemas

Each model gets a `.zod.ts` file:

```typescript
// models/User.zod.ts
import { z } from 'zod';

export const UserSchema = z.object({
  id: z.string().uuid(),
  firstName: z.string().min(1).max(100),
  lastName: z.string().min(1).max(100),
  email: z.string().email(),
  role: z.enum(['Admin', 'Manager', 'Employee', 'Guest']),
  isActive: z.boolean(),
});
```

### Supported Constraints

| OpenAPI Constraint      | Zod Equivalent           |
|------------------------|--------------------------|
| `minLength` / `maxLength` | `.min()` / `.max()`    |
| `pattern`              | `.regex()`               |
| `minimum` / `maximum`  | `.min()` / `.max()`      |
| `format: email`        | `.email()`               |
| `format: url`          | `.url()`                 |
| `format: uuid`         | `.uuid()`                |
| `format: date`         | `.date()`                |
| `format: date-time`    | `.datetime()`            |
| `nullable`             | `.nullable()`            |
| `default`              | `.default()`             |
| `allOf` / `$ref`       | `.extend()`              |
| `oneOf`                | `z.union()`              |
| `additionalProperties` | `z.record()`             |

### Usage

```typescript
import { UserSchema } from './api/models/User.zod';

// Validate API responses at runtime
const result = await api.users.getUserById('abc-123');
if (isOk(result)) {
  const user = UserSchema.parse(result.data); // Throws on invalid data
}

// Validate form input before submission
const parsed = UserSchema.safeParse(formData);
if (!parsed.success) {
  console.log(parsed.error.issues);
}
```

## 📦 NPM Package Scaffolding

The `--scaffold` flag generates `package.json` and `tsconfig.json`, making the output a ready-to-use npm package:

```bash
atc-rest-api-gen generate client-typescript -s api.yaml -o ./my-api-client \
  --scaffold --package-name @myorg/api-client
```

Dependencies are added conditionally:
- `axios` (if `--client-type Axios`)
- `zod` (if `--zod`)
- `@tanstack/react-query` + `react` as peer deps (if `--hooks ReactQuery`)
- `@types/react` as dev dependency (if hooks enabled)

## 🔒 Readonly vs. Mutable Models

By default, all model properties are generated as `readonly`:

```typescript
export interface User {
  readonly id: string;
  readonly firstName: string;
  readonly lastName: string;
}
```

Use `--no-readonly` to omit the modifier, useful when you need to mutate model instances (e.g., form state):

```typescript
export interface User {
  id: string;
  firstName: string;
  lastName: string;
}
```

## 📡 Webhooks & Real-Time

If your OpenAPI spec defines [webhooks](https://swagger.io/docs/specification/v3_1/webhooks/), the generator produces typed models for each webhook payload. These models can then be consumed with any real-time transport — SignalR, WebSockets, or Server-Sent Events.

### Generated webhook models

The Showcase spec defines three webhooks, which produce these interfaces:

```typescript
// models/SystemNotification.ts
export interface SystemNotification {
  readonly id: string;
  readonly type: NotificationType;
  readonly severity?: NotificationSeverity;
  readonly timestamp: string;
  readonly message: string;
  readonly data?: string | null;
  readonly metrics?: SystemMetrics;
}
```

### Using with SignalR

The generated models give you type safety when handling SignalR hub events:

```typescript
import { HubConnectionBuilder } from '@microsoft/signalr';
import type { SystemNotification } from './api/models/SystemNotification';
import type { UserActivityEvent } from './api/models/UserActivityEvent';

const connection = new HubConnectionBuilder()
  .withUrl('/hubs/notifications')
  .withAutomaticReconnect()
  .build();

connection.on('SystemNotification', (notification: SystemNotification) => {
  console.log(notification.message, notification.severity);
});

await connection.start();
```

> 💡 See the [[Showcase Demo]] React app for a complete SignalR integration example with connect/disconnect lifecycle management and topic-based subscriptions.

## 🔄 npm Script for Re-generation

Add a script to `package.json` so the team can regenerate the client after OpenAPI spec changes:

```json
{
  "scripts": {
    "generate-api": "dotnet run --project path/to/Atc.Rest.Api.Generator.Cli.csproj -- generate client-typescript -s ../api.yaml -o src/api --hooks ReactQuery"
  }
}
```

Then simply run:

```bash
npm run generate-api
```

> 💡 The generated files are prefixed with `// <auto-generated />` — you should commit them to source control and regenerate when the spec changes. Do not edit them by hand.
