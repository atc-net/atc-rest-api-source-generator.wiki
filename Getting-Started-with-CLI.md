# 🚀 Getting Started with CLI

This guide shows you how to scaffold a complete REST API project using the `atc-rest-api-gen` CLI tool. The CLI automates project creation, configuration, and wiring - getting you from OpenAPI spec to running API in minutes.

## 📋 Prerequisites

Before you begin, ensure you have:

- ✅ .NET 10 SDK **10.0.401** or later installed ([download](https://dotnet.microsoft.com/download)) - the source generator needs its Roslyn 5.9 compiler
- ✅ An IDE (Visual Studio 2026, VS Code, or Rider)
- ✅ An OpenAPI specification file (YAML or JSON)

---

## 📦 Step 1: Install the CLI Tool

```bash
# Install as a global .NET tool
dotnet tool install -g atc-rest-api-gen

# Verify installation
atc-rest-api-gen --version
```

> 💡 **Tip**: To update an existing installation, use `dotnet tool update -g atc-rest-api-gen`

---

## 📝 Step 2: Create Your OpenAPI Specification

Create a file named `PetStore.yaml`:

```yaml
openapi: 3.0.3
info:
  title: Pet Store API
  version: 1.0.0
  description: A simple pet store API

paths:
  /pets:
    get:
      operationId: listPets
      summary: List all pets
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            maximum: 100
      responses:
        '200':
          description: A list of pets
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Pet'
    post:
      operationId: createPet
      summary: Create a new pet
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Pet'
      responses:
        '201':
          description: Pet created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'

  /pets/{petId}:
    get:
      operationId: getPetById
      summary: Get a pet by ID
      parameters:
        - name: petId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: A single pet
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
        '404':
          description: Pet not found

components:
  schemas:
    Pet:
      title: Pet
      type: object
      required:
        - id
        - name
      properties:
        id:
          type: integer
          format: int64
        name:
          type: string
          minLength: 1
          maxLength: 100
        tag:
          type: string
```

---

## ✅ Step 3: Validate Your Specification

Before generating, validate your OpenAPI spec:

```bash
atc-rest-api-gen spec validate -s PetStore.yaml
```

**Expected output** (after the banner):

```text
Validation mode: Strict
Multi-part mode: No

Specification:
.../PetStore.yaml

✓ Validation passed - no issues found.
```

Or a list of findings, each with its rule id and a link to [[Analyzer Rules]]. Only **errors** stop generation; a
warning (for example `ATC_API_OPR010`, a POST with input and no `400` response) is advice.

---

## 🏗️ Step 4: Generate the Server Project

Generate a complete server project structure with a single command:

```bash
atc-rest-api-gen generate server \
  -s PetStore.yaml \
  -o ./petstore-api \
  -n PetStore
```

This creates a **ThreeProjects** structure (3 projects) by default:

```bash
petstore-api/
├── PetStore.slnx                       # Solution file
├── ScriptsAndSpecifications/
│   └── PetStore.yaml                   # 📄 the specification, copied here (it was outside petstore-api)
├── .gitignore
├── src/
│   ├── PetStore.Api/                   # 🖥️ ASP.NET Core host
│   │   ├── PetStore.Api.csproj
│   │   ├── Properties/launchSettings.json
│   │   └── Program.cs
│   ├── PetStore.Api.Contracts/         # 📝 generated on build: models, handler interfaces, endpoints
│   │   ├── PetStore.Api.Contracts.csproj
│   │   └── .atc-rest-api-server
│   └── PetStore.Domain/                # 🏢 your handlers (stubs written on the first build)
│       ├── PetStore.Domain.csproj
│       └── .atc-rest-api-server-handlers
└── test/
    └── PetStore.Tests/
        └── PetStore.Tests.csproj
```

The host's `Program.cs` is wired with the three generated calls - services, middleware, endpoints:

```csharp
builder.Services.AddPetStoreApiServices();    // 1. services: ProblemDetails, JSON options, the spec's policies
builder.Services.AddApiHandlersFromDomain();  //    your handlers (Domain project)

var app = builder.Build();

app.UsePetStoreApiMiddleware();                         // 2. middleware: error handling, status code pages, auth, ...
// app.MapOpenApi() and the API browser (Development only)
app.MapPetStoreApiEndpoints();                         // 3. endpoints
```

> 💡 The specification is kept in one place; the projects include it with a relative path. A specification that is
> already inside the output folder stays where it is. `Directory.Build.props` and the `.editorconfig` files are added
> by the [ATC coding rules](https://github.com/atc-net/atc-coding-rules-updater) tool when it is installed
> (`dotnet tool install -g atc-coding-rules-updater`); without it the CLI prints a warning and continues.
> `--no-coding-rules` skips the step.

### 🎨 Alternative Project Structures

```bash
# Single project (everything in one project)
atc-rest-api-gen generate server \
  -s PetStore.yaml \
  -o ./petstore-api \
  -n PetStore \
  --project-structure SingleProject

# Two projects (the host, plus one Domain project with the contracts and the handlers)
atc-rest-api-gen generate server \
  -s PetStore.yaml \
  -o ./petstore-api \
  -n PetStore \
  --project-structure TwoProjects
```

---

## 🔨 Step 5: Build and See Generated Code

```bash
cd petstore-api
dotnet build
```

The source generator runs during the build:

- **In the Contracts project, in memory**: the `Pet` record, `ListPetsParameters`, `ListPetsResult`, the handler
  interfaces (`IListPetsHandler`, ...), the endpoints and the `AddPetStoreApiServices()` / `UsePetStoreApiMiddleware()` / `MapPetStoreApiEndpoints()`
  extensions. To look at them, add `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` to the csproj: they are written
  under `obj/Debug/net10.0/generated/Atc.Rest.Api.SourceGenerator/`.
- **In the Domain project, on disk, once**: a stub per handler and a `GlobalUsings.cs`. Your code is never overwritten;
  see [When the Scaffolds Are Written](Marker-Files#-when-the-scaffolds-are-written).

---

## 🎯 Step 6: Implement Your Handlers

The first build wrote a stub for every handler in the Domain project. Open `src/PetStore.Domain/ApiHandlers/ListPetsHandler.cs`:

```csharp
// Generated stub - implement your business logic
public sealed class ListPetsHandler : IListPetsHandler
{
    public Task<ListPetsResult> ExecuteAsync(
        ListPetsParameters parameters,
        CancellationToken cancellationToken = default)
    {
        throw new NotImplementedException();  // Replace this!
    }
}
```

Replace with your implementation:

```csharp
using PetStore.Generated.Models;   // the handlers, parameters and results come from the generated GlobalUsings.cs

namespace PetStore.Domain.ApiHandlers;

public sealed class ListPetsHandler : IListPetsHandler
{
    private static readonly List<Pet> Pets = [new Pet(1, "Fluffy", "cat"), new Pet(2, "Buddy", "dog")];

    public Task<ListPetsResult> ExecuteAsync(
        ListPetsParameters parameters,
        CancellationToken cancellationToken = default)
        => Task.FromResult(ListPetsResult.Ok([.. Pets.Take(parameters.Limit ?? int.MaxValue)]));
}
```

A real handler takes its services by constructor injection; [[Getting Started with Basic]] has a repository.

---

## ▶️ Step 7: Run Your API

```bash
dotnet run --project src/PetStore.Api
```

The host starts in Development (from `Properties/launchSettings.json`). Open the URL the console prints: `/`
redirects to the Scalar API browser at `/scalar/v1`, and `/pets` lists the pets. An operation whose handler is still
a stub answers `500` (the stub throws `NotImplementedException`); `--stub-implementation error-501` makes the stubs
answer `501 Not Implemented` instead.

---

## ☁️ Optional: Add Aspire Support

Generate with .NET Aspire AppHost for orchestration:

```bash
atc-rest-api-gen generate server \
  -s PetStore.yaml \
  -o ./petstore-api \
  -n PetStore \
  --aspire
```

This adds a `PetStore.Aspire` project for service orchestration.

---

## 📱 Bonus: Generate a Client

Generate a typed HTTP client for your API:

```bash
atc-rest-api-gen generate client \
  -s PetStore.yaml \
  -o ./petstore-client \
  -n PetStore.Client
```

This creates a class library, `PetStore.Client` (it references `Atc.Rest.Client`), whose code is generated on
build in the `PetStore.Client.Generated` namespace. Reference it from the app that calls the API (a console app, a
worker, a Blazor app):

```csharp
using Microsoft.Extensions.DependencyInjection;
using PetStore.Client.Generated;
using PetStore.Client.Generated.Models;

var services = new ServiceCollection();
services.AddPetStoreClient(http => http.BaseAddress = new Uri("http://localhost:5046")); // the URL the API printed
using var provider = services.BuildServiceProvider();

var client = provider.GetRequiredService<IPetStoreClient>();
List<Pet> pets = await client.ListPetsAsync(new ListPetsParameters(Limit: 10));
```

An error response is an `ApiException` (status code, body, headers). See [[Working with CSharp Client]].

---

## 🔧 Common CLI Options

| Option                   | Description                          | Example                            |
|--------------------------|--------------------------------------|------------------------------------|
| `--no-strict`            | Use standard validation (less rules) | `--no-strict`                      |
| `--include-deprecated`   | Include deprecated operations        | `--include-deprecated`             |
| `--versioning-strategy`  | Enable API versioning                | `--versioning-strategy UrlSegment` |
| `--host-ui`              | API documentation UI                 | `--host-ui Swagger`                |
| `--no-coding-rules`      | Skip ATC coding rules files          | `--no-coding-rules`                |

For full CLI reference, see [[Working with CLI]].

---

## 🔄 Updating Generated Code

When you modify your OpenAPI spec:

1. Update `PetStore.yaml` with your changes
2. Run `dotnet build` - the source generator automatically regenerates code
3. Implement any new handlers that were created

> 💡 **Note**: Your handler implementations are never overwritten. Only the contracts (interfaces, models, endpoints) are regenerated. You can also move handlers to different folders - the generator detects existing handlers by class name convention (e.g., `GetPetByIdHandler`), not just by location.

---

## 🔧 Troubleshooting

### ❓ CLI command not found?

```bash
# Ensure the tool is installed
dotnet tool list -g

# If missing, install it
dotnet tool install -g atc-rest-api-gen
```

### ❓ Validation errors?

Each finding is listed with its rule id, the message, the file and a link to the rule's documentation ([[Analyzer Rules]]). `--no-strict` validates with the OpenAPI parser's checks only and skips the ATC rules:

```bash
atc-rest-api-gen spec validate -s PetStore.yaml --no-strict
```

Common issues:

- Missing `operationId` on operations (error in strict mode; a warning otherwise, where a name is synthesized from the method and path)
- Missing `title` on schemas (a warning in strict mode, `ATC_API_SCH001` / `SCH003`)
- A `$ref` to a schema that does not exist (`ATC_API_SCH013`, an error under every strategy)

### ❓ Build errors after generation?

1. Ensure all projects reference each other correctly
2. The Contracts and Domain projects are class libraries (`Microsoft.NET.Sdk`) with `<FrameworkReference Include="Microsoft.AspNetCore.App" />`; only the host uses `Microsoft.NET.Sdk.Web`
3. Verify the OpenAPI spec is valid YAML

---

## ➡️ Next Steps

- 📝 [[Working with OpenAPI]] - Learn YAML patterns and what gets generated
- 🛠️ [[Working with CLI]] - Full CLI command reference
- ✅ [[Working with Validations]] - DataAnnotations and FluentValidation
- 🔢 [[Working with Versioning]] - Configure API versioning
- 🎪 [[Showcase Demo]] - Run the comprehensive demo with Blazor UI

---

## 📋 Quick Command Reference

```bash
# Validate specification
atc-rest-api-gen spec validate -s api.yaml

# Generate server (3-project structure)
atc-rest-api-gen generate server -s api.yaml -o ./output -n MyApi

# Generate server (single project)
atc-rest-api-gen generate server -s api.yaml -o ./output -n MyApi --project-structure SingleProject

# Generate client
atc-rest-api-gen generate client -s api.yaml -o ./output -n MyApi.Client

# Create options file
atc-rest-api-gen options create -o ./ApiGeneratorOptions.json
```
