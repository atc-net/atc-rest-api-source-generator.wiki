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

If validation fails, fix the reported issues before proceeding.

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
├── PetStore.yaml                       # 📄 OpenAPI specification (single location)
├── .gitignore
├── Directory.Build.props
├── src/
│   ├── PetStore.Api/                   # 🖥️ ASP.NET Core host
│   │   ├── PetStore.Api.csproj
│   │   └── Program.cs
│   ├── PetStore.Api.Contracts/         # 📝 Generated contracts
│   │   ├── PetStore.Api.Contracts.csproj
│   │   └── .atc-rest-api-server
│   └── PetStore.Api.Domain/            # 🏢 Handler implementations
│       ├── PetStore.Api.Domain.csproj
│       └── .atc-rest-api-server-handlers
└── test/
    └── PetStore.Api.Tests/
        └── PetStore.Api.Tests.csproj
```

> 💡 **Note**: The specification file is kept in a single location (no duplicates). Projects reference it via relative paths in their `.csproj` files.

### 🎨 Alternative Project Structures

```bash
# Single project (everything in one project)
atc-rest-api-gen generate server \
  -s PetStore.yaml \
  -o ./petstore-api \
  -n PetStore \
  --project-structure SingleProject

# Two projects (Host + Contracts, no separate Domain)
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

The source generator runs during build and creates:

| Generated File                      | Description                                    |
|-------------------------------------|------------------------------------------------|
| `PetStore.Pets.Models.g.cs`         | 📦 C# record types (`Pet`)                     |
| `PetStore.Pets.Parameters.g.cs`     | 📥 Parameter DTOs with binding attributes      |
| `PetStore.Pets.Results.g.cs`        | 📤 Result classes with factory methods         |
| `PetStore.Pets.Handlers.g.cs`       | 🎯 Handler interfaces                          |
| `PetStore.Pets.Endpoints.g.cs`      | 🛣️ Minimal API endpoint registrations          |
| `PetStore.DependencyInjection.g.cs` | 💉 DI extension methods                        |

> 💡 **Tip**: Add `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` to your `.csproj` to see generated files in `obj/Generated/`

---

## 🎯 Step 6: Implement Your Handlers

The CLI generates handler stubs in the Domain project. Open `src/PetStore.Api.Domain/ApiHandlers/Pets/ListPetsHandler.cs`:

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
using PetStore.Generated.Pets.Handlers;
using PetStore.Generated.Pets.Parameters;
using PetStore.Generated.Pets.Results;
using PetStore.Generated.Pets.Models;

namespace PetStore.Api.Domain.ApiHandlers.Pets;

public sealed class ListPetsHandler : IListPetsHandler
{
    private readonly IPetRepository repository;

    public ListPetsHandler(IPetRepository repository)
    {
        this.repository = repository;
    }

    public async Task<ListPetsResult> ExecuteAsync(
        ListPetsParameters parameters,
        CancellationToken cancellationToken = default)
    {
        var pets = await repository.GetAllAsync(parameters.Limit, cancellationToken);
        return ListPetsResult.Ok(pets);
    }
}
```

---

## ▶️ Step 7: Run Your API

```bash
cd src/PetStore.Api
dotnet run
```

Visit:

- 📖 `https://localhost:5001/scalar` - Scalar API documentation (default)
- 🐾 `https://localhost:5001/pets` - List pets endpoint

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

Use the generated client:

```csharp
// Register in DI
services.AddPetStoreClient(options =>
{
    options.BaseAddress = new Uri("https://localhost:5001");
});

// Inject and use
public class MyService
{
    private readonly IPetStoreClient client;

    public MyService(IPetStoreClient client)
    {
        this.client = client;
    }

    public async Task<Pet[]> GetPetsAsync()
    {
        var result = await client.ListPetsAsync(limit: 10);
        return result.Content;
    }
}
```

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
- Missing `title` on schemas (in strict mode)
- Invalid `$ref` references

### ❓ Build errors after generation?

1. Ensure all projects reference each other correctly
2. Check that `Microsoft.NET.Sdk.Web` is used for the Contracts project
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
