# 🎪 Showcase & Sample Projects

## 🗺️ Which Sample Should I Use?

The `sample/` directory contains several projects demonstrating different use cases; its [README](https://github.com/atc-net/atc-rest-api-source-generator/blob/main/sample/README.md) has the full index (host wiring style, authentication, ports, how to run each). Every server sample runs: the handlers are implemented over in-memory stores, except MultipartDemo's, which stay as scaffolds on purpose. Pick the one that matches your scenario:

| Sample | Best For | Client Mode | Key Features |
|--------|----------|-------------|--------------|
| 🐕 **PetStoreSimple** | Getting started | EndpointPerOperation | 3 endpoints, Aspire, minimal setup, `MapEndpoints()` + `AddProblemDetails()` host — start here |
| 🐕 **PetStoreFull** | Extended server generation | TypedClient | Aspire, the full Petstore (19 operations), oauth2 scopes + API key with demo authentication, XML bodies, generated security policies |
| 🎪 **Showcase** | Full-featured reference | Both (Blazor=EPO, React=Typed) | Blazor UI, React apps, streaming, file upload/download, security, caching, rate limiting, webhooks, Playwright E2E |
| 📄 **MultipartDemo** | Multi-part spec workflows | TypedClient | Spec splitting into multiple YAML files, file uploads (handlers are scaffolds) |
| 🌐 **NexusSample** | IoT / Edge patterns | EndpointPerOperation | Custom namespace, `Strict` validation, roles from `x-authorize-roles` with demo authentication, streaming, health checks |
| 🔌 **ThirdParty-EPO-Clients/MontaClient** | External API client (no server) | EndpointPerOperation | OAuth, custom error model, partial models, an overlay, no server generation |
| 🔌 **ThirdParty-EPO-Clients/Eloverblik…**, **ThirdParty-Typed-Clients/Eloverblik…** | External API client, both modes | EndpointPerOperation / TypedClient | The same published spec in both client modes, an overlay, a console app and a test project each |

### 🎯 Quick Decision Guide

- **"I'm new to the generator"** → Start with **PetStoreSimple**
- **"I need to generate a client for an external API"** → Look at **MontaClient** or the **Eloverblik** clients
- **"I want to see everything the generator can do"** → Explore **Showcase**
- **"My API spec is split across files"** → Check **MultipartDemo**
- **"I need custom namespaces or IoT patterns"** → See **NexusSample**
- **"I want TypedClient mode"** → Look at **PetStoreFull**

### ▶️ Running Any Sample

```bash
# With Aspire (if the sample has an Aspire project)
dotnet run --project sample/{SampleName}/{SampleName}.Aspire/{SampleName}.Aspire.csproj

# Without Aspire
dotnet run --project sample/{SampleName}/{SampleName}.Api/{SampleName}.Api.csproj
```

---

## 🎪 Showcase Demo Details

The Showcase sample is a comprehensive demonstration of all features provided by the Atc.Rest.Api.SourceGenerator. It includes a full-featured API, a Blazor WebAssembly client, a React SPA, and Aspire orchestration.

### 👀 What you will see

Three apps over one generated API - Blazor (the C# EndpointPerOperation client) and two React apps (the TypeScript
client over Fetch and over Axios) - each with the same pages: accounts (paged, infinite scroll, streamed), tasks, users,
files, documents, notifications pushed over SignalR, live streams and a webhook demo.

![The Blazor app's users page: search and filter, roles and status, the actions per user](images/showcase-users.png)

Every page is exercised by the Playwright suite in `test/Showcase.E2ETests` - in all three apps, against the running
API. The last run is the **Playwright** tab of the [test-suite report](Development-Notes#-the-test-suite-report): each
spec, each app, what passed and what was skipped.

## 🚀 Quick Start

### 1️⃣ Option 1: Run with .NET Aspire (Recommended)

.NET Aspire orchestrates all projects together:

```bash
cd sample/Showcase

# Run the Aspire AppHost
dotnet run --project Showcase.Aspire/Showcase.Aspire.csproj
```

Open the Aspire Dashboard at `https://localhost:17037` to see:

- 🖥️ **Showcase.Api** - The REST API
- 🌐 **Showcase.BlazorApp** - Blazor WebAssembly UI
- ⚛️ **Showcase.ReactApp** - React SPA (Vite + MUI)
- 💻 **Showcase.ClientApp** - Console client (optional)

### 2️⃣ Option 2: Run API Only

```bash
cd sample/Showcase

# Start the API
dotnet run --project Showcase.Api/Showcase.Api.csproj
```

Then access:

- 📖 **Swagger UI**: `https://localhost:7100/swagger`
- ⚡ **Scalar API Docs**: `https://localhost:7100/scalar`
- 📄 **OpenAPI Spec**: `https://localhost:7100/openapi/v1.json`

### 3️⃣ Option 3: Run API + Blazor App Separately

```bash
# Terminal 1: Start the API
dotnet run --project sample/Showcase/Showcase.Api/Showcase.Api.csproj

# Terminal 2: Start the Blazor app
dotnet run --project sample/Showcase/Showcase.BlazorApp/Showcase.BlazorApp.csproj
```

---

## 📋 API Endpoints Overview

The Showcase API demonstrates a variety of patterns. All endpoints are registered under the `/api/v1` base path (extracted from the OpenAPI `servers` section using `useServersBasePath: true`).

### 💼 Accounts

| Method    | Endpoint                    | Description          | Features              |
|-----------|----------------------------|----------------------|-----------------------|
| 📋 GET    | `/api/v1/accounts`          | List accounts        | Basic CRUD            |
| 📄 GET    | `/api/v1/accounts/paginated`| List with pagination | `PaginatedResult<T>`  |
| 🌊 GET    | `/api/v1/accounts/stream`   | Stream accounts      | `IAsyncEnumerable<T>` |
| 🔍 GET    | `/api/v1/accounts/{id}`     | Get by ID            | Single item           |
| ➕ POST   | `/api/v1/accounts`          | Create account       | Request body          |
| ✏️ PUT    | `/api/v1/accounts/{id}`     | Update account       | Route + body          |
| 🗑️ DELETE | `/api/v1/accounts/{id}`     | Delete account       | 204 No Content        |

### ✅ Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| 📋 GET | `/api/v1/tasks` | List all tasks |
| 🔍 GET | `/api/v1/tasks/{id}` | Get task by ID |
| ➕ POST | `/api/v1/tasks` | Create task |
| ✏️ PUT | `/api/v1/tasks/{id}` | Update task |
| 🗑️ DELETE | `/api/v1/tasks/{id}` | Delete task |

> ⚠️ **Type Conflict Resolution**: The `Task` model conflicts with `System.Threading.Tasks.Task`. The generator automatically uses fully qualified names.

### 👥 Users

| Method | Endpoint | Description | Features |
|--------|----------|-------------|----------|
| 📋 GET | `/api/v1/users` | List users | Query filters |
| 🔍 GET | `/api/v1/users/{userId}` | Get user | Nested `Address` object; JSON **or XML** by `Accept` |
| ➕ POST | `/api/v1/users` | Create user | `UserRole` enum |
| 📥 POST | `/api/v1/users/import` | Import users | A list as JSON **or XML**, every user validated |
| ✏️ PUT | `/api/v1/users/{id}` | Update user | Profile image (base64) |
| 🗑️ DELETE | `/api/v1/users/{id}` | Delete user | Confirmation |

**🔍 Query Parameters on GET /api/v1/users:**

- `search` - Search by name
- `country` - Filter by country
- `role` - Filter by `UserRole` enum
- `isActive` - Filter by status

### 📁 Files

| Method | Endpoint | Description | Features |
|--------|----------|-------------|----------|
| ⬆️ POST | `/api/v1/files/form-data/singleFile` | Single file | `application/octet-stream` (raw body) |
| ⬆️ POST | `/api/v1/files/form-data/multiFile` | Multiple files | `multipart/form-data` |
| ⬆️ POST | `/api/v1/files/form-data/singleObject` | File + metadata | Mixed form data |
| ⬆️ POST | `/api/v1/files/form-data/singleObjectMultiFile` | Files + metadata | Mixed form data |
| ⬇️ GET | `/api/v1/files/{id}` | Download file | A `DownloadedFile` (bytes, content type, file name) |

### 📄 Documents

| Method | Endpoint | Description | Features |
|--------|----------|-------------|----------|
| ⬆️ POST | `/api/v1/documents?fileName=…` | Upload a document | Raw PDF, Excel, PNG or JPEG body; the handler reads `ContentType` |
| 📋 GET | `/api/v1/documents` | List documents | |
| ⬇️ GET | `/api/v1/documents/{documentId}` | Download a document | Its own media type and file name (`Content-Disposition`, `filename*`) |
| 🗂️ GET | `/api/v1/documents/{documentId}/summary` | A summary | A model **or** a file: JSON, or `?printable=true` as a PDF; an `ETag`, and **304 Not Modified** for an unchanged `If-None-Match` |
| 📑 POST | `/api/v1/documents/{documentId}/copy` | Copy a document | **303 See Other** to the copy's summary (post / redirect / get) |

> 💡 **Documents page**: Blazor, React (Fetch) and React (Axios) each upload, list, download and preview files, and show
> a summary as JSON or as a PDF. The API exposes `Content-Disposition` through CORS so the browsers can read the file
> name. The user details page has a **View as XML** button that asks for `application/xml` and reads the answer back
> with the generated `UserXml` / `readUser`, and the users page has an **Import users as XML** panel: a list written by
> the generated `CreateUserRequestXml.ListToXml` / `writeCreateUserRequestList`, bound by the server into a
> `RequestBodyList<CreateUserRequest>` and validated user by user. The Blazor app's client sets `"preferXml": true`,
> so both XML operations go through its generated endpoints (`IGetUserByIdEndpoint`, `IImportUsersEndpoint`) as XML.
> See [[Working with Files]] and [[Working with XML]].

---

## 🌐 Blazor WebAssembly Features

The Blazor app demonstrates a complete client-side implementation:

### 🎨 UI Framework

- 🎭 **MudBlazor v9** - Material Design components
- 🌙 **Light/Dark Mode** - Toggle in app bar
- 📱 **Responsive Layout** - Works on mobile and desktop

### 🧭 Navigation

The nav menu is organized by API path segment:

- 💼 Accounts
- ✅ Tasks
- 👥 Users
- 📁 Files
- 📄 Documents

### 🧩 Component Patterns

**📋 List Pages:**

```text
+-----------------------------------------+
| Accounts                      [+ New]   |
+-----------------------------------------+
| 🔍 Search...                            |
+-----------------------------------------+
| ID    | Name        | Actions           |
| abc-1 | Account One | [👁️][✏️][🗑️]     |
| def-2 | Account Two | [👁️][✏️][🗑️]     |
+-----------------------------------------+
```

**📄 Detail Pages:**

```text
+--------------------------------------+
| ← Back                               |
+--------------------------------------+
| 👤 User Details                      |
|                                      |
| Name: John Doe                       |
| Role: Admin                          |
| Status: ✅ Active                    |
|                                      |
| 📍 Address:                          |
|   123 Main St                        |
|   New York, USA 10001                |
|                                      |
|              [✏️ Edit] [🗑️ Delete]  |
+--------------------------------------+
```

### ⚠️ Confirmation Dialogs

All delete operations use confirmation dialogs:

```csharp
var confirmed = await DialogService.ShowAsync<ConfirmDialog>(
    "Delete User",
    new DialogParameters
    {
        ["Message"] = $"Are you sure you want to delete {user.Name}?",
        ["ConfirmText"] = "Delete",
        ["ConfirmColor"] = Color.Error
    });

if (confirmed)
{
    await UsersClient.DeleteUserByIdAsync(userId);
}
```

### 🔢 Enum Handling

The Users section demonstrates enum dropdowns. `UserRole` comes from the generated client, so it is an
[extensible enum](Working-with-Extensible-Enums): the listed values are `KnownValues`, and a `switch` goes over
`.Value` with the constants in `Names`:

```csharp
<MudSelect @bind-Value="model.Role" Label="Role">
    @foreach (UserRole role in UserRole.KnownValues)
    {
        <MudSelectItem Value="@role">@role</MudSelectItem>
    }
</MudSelect>
```

```csharp
private static Color GetRoleColor(UserRole role)
    => role.Value switch
    {
        UserRole.Names.Admin => Color.Error,
        UserRole.Names.Manager => Color.Warning,
        UserRole.Names.Employee => Color.Info,
        _ => Color.Default,   // also a role this app does not know yet
    };
```

### 🌊 IAsyncEnumerable Streaming

The Accounts section shows real-time streaming:

```csharp
await foreach (var account in AccountsClient.ListAccountsAsAsyncEnumerableAsync())
{
    accounts.Add(account);
    StateHasChanged();  // Update UI as each item arrives
}
```

---

## ✅ Validation: the specification's rules and the domain's

A user is checked twice in one request. The **specification** says what each field looks like - required, 2-50
characters, an e-mail address, a phone pattern - and the generator writes that as DataAnnotations. The **domain**
(`Showcase.Api.Domain/Validators`) adds what no specification can say, as FluentValidation validators:

| Rule | Where | Kind |
|---|---|---|
| A name starts with an uppercase letter; first and last name differ | `CreateUserRequestValidator`, `UpdateUserRequestValidator` | synchronous |
| A user is 18 or older | both | synchronous, a rule OpenAPI cannot state |
| An administrator has an `@example.com` e-mail address | both | across two fields (role decides e-mail) |
| No two users share a name - looked up in the repository, half a second as a database would take; also for each user of an import (a list body, with the Atc.Rest.MinimalApi release after 3.1.0) | `CreateUserRequestValidator` | **asynchronous** |
| A renamed user may keep its own name, but not take another user's | `UpdateUserByIdParametersValidator` - the route's `userId` and the body together | asynchronous, on the whole request |

### 👀 Try it

In any of the three apps, open **Users → Create**:

- Create a user, then create another with the same first and last name: after the half-second lookup (the button
  shows it is busy) the error appears under **Last Name**.
- Give a phone number like `12-34-56`: the form accepts it, the specification's pattern does not - the error appears
  under **Phone**.
- Pick the role **Admin** with an address outside `example.com`, or a date of birth less than 18 years ago.

![The create form after the server's 400: a taken name under Last Name (the domain's rule), a phone number under Phone (the specification's pattern), both in the summary](images/showcase-validation.png)

Both kinds answer in one 400, keyed by the field names the request used - so each form shows every message at its
field:

```json
{
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "firstName": ["The field firstName must be a string or array type with a minimum length of '2'.", "FirstName must start with an uppercase letter."],
    "lastName": ["A user named Ada Lovelace already exists."],
    "address.city": ["Address.City must start with an uppercase letter."]
  }
}
```

How the two run together (order, what runs after a failure, the same field from both, registration and lifetime) and
the code: [[Working with Validations]] (Option 3, Combined). Every rule is checked by the Playwright suite
(`users-validation.spec.ts` for the API, `users-validation-ui.spec.ts` for the forms of the three apps).

---

## 🧪 Beyond CRUD

The three apps (Blazor, React with Fetch, React with Axios) show the same operations:

- **Accounts / Tasks** - edit an item's name and tag (`updateAccountById`, `updateTaskById`).
- **Users** - "Query users by ids" sends the ids in the body of an OpenAPI 3.2 `QUERY /users` (`queryUsers`).
- **Notifications** - besides SignalR, "HTTP stream" reads `GET /notifications/stream` (`listNotifications`), a streamed JSON array, item by item.
- **Live streams** (`/streams/prices`) - the same prices as Server-Sent Events, JSON Lines, a JSON array, a JSON Text Sequence and `multipart/mixed`, a closed exchange's 503, an event stream that drops and resumes after its last event id, and an import of prices sent as JSON Lines (`POST /streams/prices/import`) whose invalid price is a 400 naming it; see [[Working with JSON Lines]].
- **Live price feed** (`GET /streams/prices/live`, API only) - one feed every subscriber shares, a replay of the latest prices after `Last-Event-ID` and a `ping` heartbeat; see [[Working with Server Push]].
- **Subscriptions** - Details reads a subscription on its own (`getSubscriptionById`).
- **Webhook demo** - shows "Listening" once subscribed; any call to `/webhooks/system-notification`, `/user-activity` or `/data-change` appears there over SignalR.

The API starts with `Showcase__DisableRateLimiter=true` to skip the rate limiter middleware - the E2E run does, see [[Working with E2E Testing]].

---

## 🔍 Code Exploration Guide

### 📂 Where to Find Generated Code

```
sample/Showcase/
├── 📁 Showcase.Api.Contracts/
│   └── 📁 obj/Generated/                    # ⚙️ Generated server code
│       └── Atc.Rest.Api.SourceGenerator/
│           └── ApiServerGenerator/
│               ├── Showcase.Accounts.Models.g.cs
│               ├── Showcase.Accounts.Parameters.g.cs
│               ├── Showcase.Accounts.Results.g.cs
│               ├── Showcase.Accounts.Handlers.g.cs
│               ├── Showcase.Accounts.Endpoints.g.cs
│               ├── Showcase.Users.Models.g.cs
│               ├── Showcase.Users.Enums.g.cs
│               └── ... (other path segments)
```

### 🖥️ Where to Find Handler Implementations

```
sample/Showcase/
├── 📁 Showcase.Api.Domain/
│   └── 📁 ApiHandlers/
│       ├── 📁 Accounts/
│       │   ├── ListAccountsHandler.cs
│       │   ├── GetAccountByIdHandler.cs
│       │   └── CreateAccountHandler.cs
│       ├── 📁 Tasks/
│       │   └── ... (task handlers)
│       ├── 📁 Users/
│       │   └── ... (user handlers)
│       └── 📁 Files/
│           └── ... (file handlers)
```

### 🌐 Where to Find Blazor Pages

```
sample/Showcase/
├── 📁 Showcase.BlazorApp/
│   ├── 📁 Pages/
│   │   ├── 📁 Accounts/
│   │   │   ├── AccountsPage.razor      # 📋 List
│   │   │   ├── AccountDetails.razor    # 📄 Detail view
│   │   │   └── AccountForm.razor       # ✏️ Create/Edit
│   │   ├── 📁 Tasks/
│   │   │   └── ...
│   │   ├── 📁 Users/
│   │   │   └── ...
│   │   └── 📁 Files/
│   │       └── FilesPage.razor         # ⬆️ Upload demos
│   ├── 📁 Services/
│   │   └── GatewayService.cs           # 🔌 API client wrapper
│   └── 📁 Components/
│       └── ConfirmDialog.razor         # ⚠️ Reusable dialog
```

### ⚙️ Where to Find Configuration

```
sample/Showcase/
├── 📄 Showcase.yaml                        # 📝 OpenAPI specification
├── 📁 Showcase.Api.Contracts/
│   └── .atc-rest-api-server      # 🖥️ Server generator config
├── 📁 Showcase.Api.Domain/
│   └── .atc-rest-api-server-handlers       # 🛠️ Handler scaffold config
├── 📁 Showcase.BlazorApp/
│   ├── .atc-rest-api-client      # 📱 Client generator config
│   └── wwwroot/appsettings.json            # 🔗 API base URL
└── 📁 Showcase.Aspire/
    └── Program.cs                          # ☁️ Orchestration config
```

---

## 🔑 Key Implementation Patterns

### 🔒 Type-Safe Result Pattern

The generated Result classes ensure handlers can **only return responses defined in the OpenAPI spec**:

```csharp
// GetAccountByIdResult has ONLY these factory methods:
// - Ok(Account) for 200
// - NotFound() for 404
// (because those are the only responses in the OpenAPI spec)

public class GetAccountByIdHandler : IGetAccountByIdHandler
{
    public async Task<GetAccountByIdResult> ExecuteAsync(
        GetAccountByIdParameters parameters,
        CancellationToken ct)
    {
        var account = await repository.GetByIdAsync(parameters.Id, ct);

        // ✅ Clean syntax with implicit operator
        if (account is not null)
            return account;  // Implicitly converts to Ok(account)

        // ✅ Explicit factory method
        return GetAccountByIdResult.NotFound();

        // ❌ COMPILE ERROR - Method doesn't exist!
        // return GetAccountByIdResult.InternalServerError();
    }
}
```

**✨ Benefits:**

- 🛡️ **Compile-time enforcement** of OpenAPI contract
- 📝 **Clean code** with implicit operators (`return account;`)
- 💡 **IDE support** - IntelliSense shows only valid responses
- 🔧 **Refactoring safety** - Change OpenAPI, get compile errors

### 🔌 GatewayService Pattern

The Blazor app uses a `GatewayService` that wraps all generated endpoints:

```csharp
// Using [EndpointRegistration] attribute
[EndpointRegistration("Showcase")]
public sealed partial class GatewayService
{
    // 🔄 Fields and constructor auto-generated!
    // All 22 endpoint dependencies injected automatically
}

// Partial class methods organized by path segment
public partial class GatewayService
{
    public Task<Account[]?> ListAccountsAsync(CancellationToken ct = default)
        => listAccountsEndpoint.ExecuteAsync(ct);
}
```

---

## ⚛️ React App

The Showcase also includes a React SPA that consumes the same API as the Blazor app, using a TypeScript client generated by the CLI. The React app uses **auto-generated TanStack Query hooks** (`--hooks ReactQuery`) — no hand-written hooks required.

### 🚀 Quick Start

**Option 1: via Aspire** (starts API + React dev server together)

```bash
cd sample/Showcase
dotnet run --project Showcase.Aspire/Showcase.Aspire.csproj
```

**Option 2: standalone** (requires the API to be running separately)

```bash
cd sample/Showcase/Showcase.ReactApp
npm install
npm run dev
```

The dev server starts at `http://localhost:5173` by default. Set `VITE_API_BASE_URL` to point to the API if it isn't running on the default port.

### 🔄 Regenerating the TypeScript Client

The generated `src/api/` directory is committed to source control. To regenerate after changing `Showcase.yaml`:

```bash
npm run generate-api
```

This runs `generate client-typescript` against the Showcase spec with `--hooks ReactQuery` and overwrites `src/api/`.

### 🛠️ Technology Stack

| Library                | Purpose                         |
|------------------------|---------------------------------|
| **Vite**               | Build tooling and dev server    |
| **React 19**           | UI framework                    |
| **MUI (Material UI)**  | Component library               |
| **TanStack Query**     | Server state management         |
| **React Router v7**    | Client-side routing             |
| **React Hook Form**    | Form state and validation       |
| **@microsoft/signalr** | Real-time notifications         |

### ⚛️ Generated Hooks

The `src/api/hooks/` directory is fully auto-generated by the CLI. Each API segment gets a hook file with query key factories, `useQuery` hooks for GET operations, and `useMutation` hooks for write operations with automatic cache invalidation:

```typescript
// Auto-generated — no hand-written code needed
import { useListAccounts, useCreateAccount, accountsKeys } from './api/hooks/useAccounts';

function AccountsPage() {
  const { data, isLoading } = useListAccounts();
  const createAccount = useCreateAccount();
  // ...
}
```

### 📄 Page Mapping

The React app covers the same features as the Blazor app:

| Feature                | Blazor Page              | React Page                       |
|------------------------|--------------------------|----------------------------------|
| Account list           | `Accounts.razor`         | `AccountsPage.tsx`               |
| Paginated accounts     | `AccountsPaginated.razor` | `AccountsPaginatedPage.tsx`     |
| Streaming accounts     | `AccountsAsyncEnumerable.razor` | `AccountsStreamingPage.tsx` |
| Live streams (five stream formats, a dropped Server-Sent Events stream resumed) | `LiveStreams.razor` | `LiveStreamsPage.tsx` |
| Task list              | `Tasks.razor`            | `TasksPage.tsx`                  |
| User list              | `Users.razor`            | `UsersPage.tsx`                  |
| User detail            | `UserDetails.razor`      | `UserDetailsPage.tsx`            |
| User create/edit       | `UserForm.razor`         | `UserFormPage.tsx`               |
| File downloads         | `Files.razor`            | `FilesPage.tsx`                  |
| File uploads           | `FilesUpload.razor`      | `FilesUploadPage.tsx`            |
| Documents (upload, download, preview, model or file) | `Documents.razor` | `DocumentsPage.tsx` |
| User as XML            | `UserDetails.razor`      | `UserXmlView.tsx` (on `UserDetailsPage.tsx`) |
| Import users as XML    | `Shared/UsersImport.razor` (on `Users.razor`) | `UsersImport.tsx` (on `UsersPage.tsx`) |
| Notifications          | `Notifications.razor`    | `NotificationsPage.tsx`          |
| Notification subscriptions | `NotificationSubscriptions.razor` | `NotificationSubscriptionsPage.tsx` |
| Webhook demo           | `WebhookDemo.razor`      | `WebhookDemoPage.tsx`            |
| Exception & error-response testing | `ExceptionTesting.razor` | `ExceptionTestingPage.tsx` |

### 📂 Where to Find React Code

```
sample/Showcase/Showcase.ReactApp/
├── src/
│   ├── api/                     # 🟦 Generated TypeScript client (auto-generated)
│   │   ├── client/              #    ApiClient, ApiService, per-segment clients
│   │   ├── models/              #    Interfaces from OpenAPI schemas
│   │   ├── enums/               #    Union types from string enums
│   │   ├── errors/              #    ApiError, ValidationError
│   │   ├── types/               #    ApiResult discriminated union
│   │   ├── hooks/               #    Generated TanStack Query hooks (--hooks ReactQuery)
│   │   │   ├── ApiProvider.ts   #    React context provider for ApiService
│   │   │   ├── useApiService.ts #    Hook to access ApiService from context
│   │   │   ├── useAccounts.ts   #    Per-segment hooks with query key factories
│   │   │   ├── useUsers.ts
│   │   │   └── ...
│   │   └── index.ts
│   ├── config/
│   │   └── api.ts               # 🔌 Client instances + base URL
│   ├── hooks/                   # 🛠️ App-specific hooks (non-generated)
│   │   └── useNotificationHub.ts #   The subscription over the generated useNotificationsHub (x-signalr-hubs)
│   ├── pages/                   # 📄 Route components
│   ├── layout/                  # 🧭 AppLayout + NavMenu
│   ├── components/              # 🧩 Shared components (ConfirmDialog)
│   ├── theme/                   # 🎨 MUI theme configuration
│   ├── router.tsx               # 🛣️ React Router route definitions
│   └── main.tsx                 # 🚀 App entry point
├── package.json
└── index.html
```

> 💡 See [[Working with TypeScript Client]] for full documentation on the generated client, the `ApiResult` pattern, interceptors, Zod schemas, and React Query hook integration.
