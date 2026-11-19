# ☁️ Working with .NET Aspire

This guide explains how to use the generated API with .NET Aspire for local development orchestration.

## 🌟 Overview

[.NET Aspire](https://learn.microsoft.com/en-us/dotnet/aspire/get-started/aspire-overview) provides a development-time orchestrator that manages service startup, health monitoring, environment variable injection, and service discovery. When combined with the source generator, you get a fully orchestrated stack from a single `dotnet run`.

## 📂 Project Structure

A typical Aspire-orchestrated solution:

```
MyApi/
├── MyApi.Aspire/              # Aspire AppHost (orchestrator)
│   ├── Program.cs
│   └── MyApi.Aspire.csproj
├── MyApi.Api/                 # ASP.NET Core API
│   └── Program.cs
├── MyApi.Api.Contracts/       # Generated code (source generator)
│   ├── .atc-rest-api-server
│   └── MyApi.yaml
├── MyApi.Api.Domain/          # Handler implementations
│   └── Handlers/
├── MyApi.ClientApp/           # Console/test client (optional)
│   └── .atc-rest-api-client
└── MyApi.BlazorApp/           # Blazor frontend (optional)
```

## 🔧 Setting Up the AppHost

### 1. Create the Aspire Project

```bash
# Using the CLI scaffolding
atc-rest-api-gen generate server \
  -s api.yaml \
  -o src/ \
  --aspire

# Or manually add the project
dotnet new aspire-apphost -n MyApi.Aspire
```

### 2. AppHost Program.cs

```csharp
var builder = DistributedApplication.CreateBuilder(args);

// Add the API project
var api = builder
    .AddDotnetProject("api", "../MyApi.Api/MyApi.Api.csproj");

// Add a console client that references the API
builder
    .AddDotnetProject("client", "../MyApi.ClientApp/MyApi.ClientApp.csproj")
    .WithReference(api.GetEndpoint("http"))
    .WaitFor(api);

// Add a Blazor frontend
builder
    .AddDotnetProject("blazor", "../MyApi.BlazorApp/MyApi.BlazorApp.csproj")
    .WithReference(api.GetEndpoint("http"))
    .WaitFor(api)
    .WithExternalHttpEndpoints();

await builder.Build().RunAsync();
```

### 3. AppHost .csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Aspire.Hosting.AppHost" Version="17.0.0" />
    <PackageReference Include="Aspire.Hosting.Dotnet" Version="17.0.0" />
  </ItemGroup>
</Project>
```

Aspire 17 made the `Aspire.AppHost.Sdk` obsolete (`ASPIRE012`) and `AddProject<TProject>` obsolete (`CS0618`): the
AppHost is a plain `Microsoft.NET.Sdk` project and adds each service by path with `AddDotnetProject`, so it needs no
`ProjectReference` to the services. The CLI's `--aspire` scaffold writes this layout.

## 🔍 Service Discovery

Aspire injects service URLs via environment variables. Use them in your client projects:

### Console Client

```csharp
var builder = Host.CreateApplicationBuilder(args);

// Aspire injects the API URL as an environment variable
var apiBaseUrl = builder.Configuration["services:api:http:0"]
    ?? "https://localhost:5001";

builder.Services.AddHttpClient<MyApiClient>(client =>
{
    client.BaseAddress = new Uri(apiBaseUrl);
});
```

### Blazor Client

```csharp
var builder = WebAssemblyHostBuilder.CreateDefault(args);

// The API URL is injected by Aspire's WithReference()
var apiBaseUrl = builder.Configuration["services:api:http:0"]
    ?? builder.HostEnvironment.BaseAddress;

builder.Services.AddHttpClient<MyApiClient>(client =>
{
    client.BaseAddress = new Uri(apiBaseUrl);
});
```

### React/Vite Client

For JavaScript frontends, Aspire can inject environment variables via `AddViteApp`:

```csharp
// In AppHost Program.cs
builder
    .AddViteApp("react-app", "../MyApi.ReactApp")
    .WithEnvironment("VITE_API_BASE_URL", api.GetEndpoint("http"))
    .WaitFor(api)
    .WithExternalHttpEndpoints();
```

Then in your React app:

```typescript
import { ApiProvider } from './api/hooks/ApiProvider';

const apiBaseUrl = import.meta.env.VITE_API_BASE_URL ?? 'http://localhost:5000';

function App() {
  return (
    <ApiProvider baseUrl={apiBaseUrl}>
      <YourApp />
    </ApiProvider>
  );
}
```

## 🏷️ Using Constants.HttpClientName

When using `EndpointPerOperation` mode, the generated `Constants.HttpClientName` integrates with Aspire's service discovery:

```csharp
// In your client project's Program.cs
builder.Services
    .AddHttpClient(
        MyApi.Generated.Constants.HttpClientName,
        client =>
        {
            client.BaseAddress = new Uri(apiBaseUrl);
        });
```

## 🚀 Running the Stack

Running a C# AppHost on Aspire 17 needs the [Aspire CLI](https://aspire.dev/get-started/install-cli/)
installed: the dashboard and the developer control plane come from its bundle.

```bash
# Start everything with Aspire
cd MyApi.Aspire
dotnet run

# The Aspire dashboard opens at https://localhost:15888
# - API:     https://localhost:{dynamic-port}
# - Client:  runs and calls API
# - Blazor:  https://localhost:{dynamic-port}
```

The Aspire dashboard shows:
- Service health and status
- Distributed traces across services
- Structured logs from all projects
- Environment variables and endpoints

## ⏳ WaitFor Dependencies

Use `WaitFor()` to ensure services start in the correct order:

```csharp
// Client waits for API to be healthy before starting
builder
    .AddDotnetProject("client", "../MyApi.ClientApp/MyApi.ClientApp.csproj")
    .WithReference(api.GetEndpoint("http"))
    .WaitFor(api);
```

This prevents the client from failing on startup because the API isn't ready yet.

## 📦 Sample Projects

The repository includes two Aspire-enabled samples:

| Sample | Description |
|--------|-------------|
| **Showcase** | Full-featured: API + Blazor + Console client + React app with Aspire orchestration |
| **PetStoreFull** | Simple: API + Aspire AppHost for basic orchestration |

Run the Showcase sample:

```bash
cd sample/Showcase/Showcase.Aspire
dotnet run
```

## 💡 Tips

- Use `WithExternalHttpEndpoints()` for browser-accessible services (Blazor, React)
- Aspire assigns dynamic ports — always use service discovery, not hardcoded URLs
- Add `launchSettings.json` with `"ASPIRE_ALLOW_UNSECURED_TRANSPORT": "true"` for HTTP-only development
- The `--aspire` flag in the CLI scaffolding creates the AppHost project automatically

## ➡️ Next Steps

- [[Getting Started with Basic]] — Create your first generated API
- [[Getting Started with CLI]] — Full CLI scaffolding options
- [[Working with Resilience]] — Add retry policies to HTTP clients
- [[Working with Security]] — Configure authentication
