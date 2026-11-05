# 🚀 Getting Started Basic

This guide takes you from an OpenAPI file to a running ASP.NET Core API, and then calls it from a C# client and a
TypeScript client. Every step is something you type; nothing is left to guess.

> 💡 New to OpenAPI? Read [[OpenAPI in 10 Minutes]] first - it explains every line of the file below and what it
> becomes in C#.

## 📋 Prerequisites

- ✅ .NET 10 SDK **10.0.401** or later ([download](https://dotnet.microsoft.com/download)) - the source generator needs its
  Roslyn 5.9 compiler; with an older SDK the build reports `CS9057` and generates nothing
- ✅ An IDE (Visual Studio 2026, VS Code with C# Dev Kit, or Rider)
- ✅ C# and ASP.NET Core basics
- ✅ For step 9 only: Node.js 20+ and the CLI (`dotnet tool install -g atc-rest-api-gen`)

---

## 🎯 What You'll Build

```text
PetStore/
├── PetStore.yaml                 # the API contract (OpenAPI)
├── PetStore.Api/                 # the ASP.NET Core host: Program.cs
├── PetStore.Api.Contracts/       # generated on build: models, handler interfaces, endpoints
│   └── .atc-rest-api-server
├── PetStore.Api.Domain/          # your code: the handlers (stubs are written for you)
│   └── .atc-rest-api-server-handlers
└── PetStore.ClientApp/           # step 8: a console app calling the API through a generated client
    └── .atc-rest-api-client
```

Why three server projects? The contract (Contracts) is generated and never edited; the business logic (Domain) is
yours; the host wires them together. This is the layout the CLI's `generate server` creates too
([[Getting Started with CLI]]) and the one the [samples](https://github.com/atc-net/atc-rest-api-source-generator/tree/main/sample/PetStoreSimple) use.

---

## 📝 Step 1: The OpenAPI Specification

Create `PetStore.yaml` in the solution folder:

```yaml
openapi: 3.0.3
info:
  title: Pet Store API
  version: 1.0.0
  description: A simple pet store API

paths:
  /pets:
    get:
      operationId: listPets          # becomes IListPetsHandler, ListPetsParameters, ListPetsResult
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
        '400':
          description: The pet is not valid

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

The generated C# namespace is `PetStore`: the marker's `namespace` when set, else `info.title` when it is a valid
C# name (`Pet Store API` is not), else the file name. See [Namespace Resolution](Marker-Files#-namespace-resolution).

---

## 📁 Step 2: Create the Projects

```bash
dotnet new sln -n PetStore
dotnet new web -n PetStore.Api
dotnet new classlib -n PetStore.Api.Contracts
dotnet new classlib -n PetStore.Api.Domain
dotnet sln add PetStore.Api PetStore.Api.Contracts PetStore.Api.Domain

dotnet add PetStore.Api reference PetStore.Api.Contracts PetStore.Api.Domain
dotnet add PetStore.Api.Domain reference PetStore.Api.Contracts

# The generator, in the two projects it generates for
dotnet add PetStore.Api.Contracts package Atc.Rest.Api.SourceGenerator
dotnet add PetStore.Api.Domain package Atc.Rest.Api.SourceGenerator

# The server runtime: validation filter, global error handler, ProblemDetails
dotnet add PetStore.Api.Contracts package Atc.Rest.MinimalApi

# The OpenAPI document and an API browser for the host
dotnet add PetStore.Api package Microsoft.AspNetCore.OpenApi
dotnet add PetStore.Api package Scalar.AspNetCore

# classlib creates Class1.cs - not needed
rm PetStore.Api.Contracts/Class1.cs PetStore.Api.Domain/Class1.cs
```

---

## ⚙️ Step 3: Configure the Projects

### 📦 Contracts

`PetStore.Api.Contracts/PetStore.Api.Contracts.csproj` - a class library that uses ASP.NET Core types:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
  </ItemGroup>

  <ItemGroup>
    <!-- versions as dotnet add package wrote them -->
    <PackageReference Include="Atc.Rest.Api.SourceGenerator" Version="3.0.0" PrivateAssets="all" />
    <PackageReference Include="Atc.Rest.MinimalApi" Version="3.1.1" />
  </ItemGroup>

  <!-- What the generator reads: the specification and the marker file -->
  <ItemGroup>
    <AdditionalFiles Include="..\PetStore.yaml" />
    <AdditionalFiles Include=".atc-rest-api-server" />
  </ItemGroup>

</Project>
```

`PetStore.Api.Contracts/.atc-rest-api-server`:

```json
{
  "$schema": "https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-server.schema.json",
  "validateSpecificationStrategy": "Standard"
}
```

### 🏢 Domain

`PetStore.Api.Domain/PetStore.Api.Domain.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\PetStore.Api.Contracts\PetStore.Api.Contracts.csproj" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Atc.Rest.Api.SourceGenerator" Version="3.0.0" PrivateAssets="all" />
  </ItemGroup>

  <ItemGroup>
    <AdditionalFiles Include="..\PetStore.yaml" />
    <AdditionalFiles Include=".atc-rest-api-server-handlers" />
  </ItemGroup>

</Project>
```

`PetStore.Api.Domain/.atc-rest-api-server-handlers`:

```json
{
  "$schema": "https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-server-handlers.schema.json",
  "validateSpecificationStrategy": "Standard",
  "generateHandlersOutput": "Handlers",
  "subFolderStrategy": "FirstPathSegment"
}
```

> 💡 **`validateSpecificationStrategy`** decides how strictly the specification is checked on every build. Each
> finding is an `ATC_API_*` diagnostic in the build output, with a link to its fix in [[Analyzer Rules]]. An
> **error** stops generation; a **warning** does not.
>
> | Strategy | What is checked |
> |---|---|
> | `None` | Only what the generated code needs to compile (e.g. path parameters that match the path) |
> | `Standard` | Plus the parser's errors and the rules for the features you use (security, rate limits, streaming) |
> | `Strict` (the default) | Plus naming, a `title` on schemas, 400/404 responses where they belong, and the other style rules |
>
> `Standard` keeps a first API quiet; switch to `Strict` (or remove the setting) when the API is meant to last.

---

## 🔨 Step 4: Build

```bash
dotnet build
```

The build does two kinds of work:

1. **Generated code, in memory** (Contracts): the `Pet` record, `ListPetsParameters`, `ListPetsResult`,
   `IListPetsHandler` and the other interfaces, the endpoints, and the `AddPetStoreApiServices()` / `UsePetStoreApiMiddleware()` /
   `MapPetStoreApiEndpoints()` extensions. These are not files in your project; they are part of the compilation, regenerated on every build.
   To look at them, set `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` in the csproj: they are
   written under `obj/Debug/net10.0/generated/Atc.Rest.Api.SourceGenerator/`.
2. **Files written into your Domain project, once**: a stub for every handler
   (`Handlers/Pets/ListPetsHandler.cs`, `CreatePetHandler.cs`, `GetPetByIdHandler.cs`) and a `GlobalUsings.cs`.
   A stub is written only when the handler does not exist yet - your code is never overwritten - and when you change
   an operation in the YAML, the build updates the method signature of the handler you wrote. Stubs are not written
   on a CI server. See [When the Scaffolds Are Written](Marker-Files#-when-the-scaffolds-are-written).

---

## 🎯 Step 5: Implement the Handlers

A store first - `PetStore.Api.Domain/PetRepository.cs`:

```csharp
using PetStore.Generated.Models;

namespace PetStore.Api.Domain;

public sealed class PetRepository
{
    private readonly List<Pet> pets = [new Pet(1, "Fluffy", "cat"), new Pet(2, "Buddy", "dog")];

    public List<Pet> GetAll(int? limit)
        => [.. pets.Take(limit ?? int.MaxValue)];

    public Pet? GetById(long id)
        => pets.Find(p => p.Id == id);

    public Pet Add(Pet pet)
    {
        pets.Add(pet);
        return pet;
    }
}
```

Then open the stubs the build wrote and replace the `throw`. `Handlers/Pets/ListPetsHandler.cs`:

```csharp
namespace PetStore.Api.Domain.Handlers.Pets;

public sealed class ListPetsHandler(PetRepository repository) : IListPetsHandler
{
    public Task<ListPetsResult> ExecuteAsync(
        ListPetsParameters parameters,
        CancellationToken cancellationToken = default)
        => Task.FromResult(ListPetsResult.Ok(repository.GetAll(parameters.Limit)));
}
```

`Handlers/Pets/GetPetByIdHandler.cs`:

```csharp
namespace PetStore.Api.Domain.Handlers.Pets;

public sealed class GetPetByIdHandler(PetRepository repository) : IGetPetByIdHandler
{
    public Task<GetPetByIdResult> ExecuteAsync(
        GetPetByIdParameters parameters,
        CancellationToken cancellationToken = default)
        => Task.FromResult(repository.GetById(parameters.PetId) is { } pet
            ? GetPetByIdResult.Ok(pet)        // 200 with the pet
            : GetPetByIdResult.NotFound());   // 404 - declared in the YAML, so the factory exists
}
```

`Handlers/Pets/CreatePetHandler.cs` - the body is the parameters' `Request`:

```csharp
namespace PetStore.Api.Domain.Handlers.Pets;

public sealed class CreatePetHandler(PetRepository repository) : ICreatePetHandler
{
    public Task<CreatePetResult> ExecuteAsync(
        CreatePetParameters parameters,
        CancellationToken cancellationToken = default)
        => Task.FromResult(CreatePetResult.Created(repository.Add(parameters.Request)));
}
```

> 💡 **The responses are the specification's.** `GetPetByIdResult` has `Ok` and `NotFound` because the YAML declares
> 200 and 404; `GetPetByIdResult.Conflict()` does not compile. The generated `GlobalUsings.cs` brings in the
> handlers, parameters and results namespaces; a file that uses a model (`Pet`) adds `using PetStore.Generated.Models;`.

---

## 🔌 Step 6: Program.cs

`PetStore.Api/Program.cs`:

```csharp
using PetStore;                          // AddApiHandlersFromDomain() - generated in the Domain project
using PetStore.Api.Domain;
using PetStore.Generated.Extensions;     // AddPetStoreApiServices() / UsePetStoreApiMiddleware() / MapPetStoreApiEndpoints() - generated in Contracts
using Scalar.AspNetCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenApi();
builder.Services.AddPetStoreApiServices();    // ProblemDetails, validation, the generated services
builder.Services.AddApiHandlersFromDomain();  // every handler of the Domain project
builder.Services.AddSingleton<PetRepository>();

var app = builder.Build();

app.UsePetStoreApiMiddleware();                         // global error handler, status-code pages - the middleware only

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference();              // an API browser at /scalar/v1
}

app.MapPetStoreApiEndpoints();                   // every endpoint, no middleware

app.Run();
```

`AddPetStoreApiServices()`, `UsePetStoreApiMiddleware()` and `MapPetStoreApiEndpoints()` are generated from the specification's name; with
`Atc.Rest.MinimalApi` referenced they also add the validation filter (a `limit` of 500 is a 400 before your handler
runs) and the global error handler. `UsePetStoreApiMiddleware()` adds only the middleware the specification needs - a spec with
security or rate limits also gets authentication or the rate limiter there. [[Working with Error Responses]] shows how
to own the pipeline yourself instead.

---

## ▶️ Step 7: Run It

```bash
dotnet run --project PetStore.Api
```

Open the URL the console prints (`Now listening on: http://localhost:5xxx`) followed by `/scalar/v1` to browse and
call the API, or `/pets` for the list. Try `/pets?limit=500` to see the validation, and `/pets/99` for a 404 - both
answer with an RFC 9457 ProblemDetails body.

---

## 📞 Step 8: Call It from C#

```bash
dotnet new console -n PetStore.ClientApp
dotnet sln add PetStore.ClientApp
dotnet add PetStore.ClientApp package Atc.Rest.Api.SourceGenerator
dotnet add PetStore.ClientApp package Microsoft.Extensions.Http
```

In `PetStore.ClientApp.csproj` add the specification and the marker:

```xml
<ItemGroup>
  <AdditionalFiles Include="..\PetStore.yaml" />
  <AdditionalFiles Include=".atc-rest-api-client" />
</ItemGroup>
```

`PetStore.ClientApp/.atc-rest-api-client`:

```json
{
  "$schema": "https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-client.schema.json",
  "validateSpecificationStrategy": "Standard",
  "generationMode": "TypedClient"
}
```

`Program.cs` - use the port the API printed in step 7:

```csharp
using Microsoft.Extensions.DependencyInjection;
using PetStore.Generated;

var services = new ServiceCollection();
services.AddPetStoreClient(http => http.BaseAddress = new Uri("http://localhost:5046"));
using var provider = services.BuildServiceProvider();

var client = provider.GetRequiredService<IPetStoreClient>();

var pets = await client.ListPetsAsync(new ListPetsParameters(Limit: 10));
foreach (var pet in pets)
{
    Console.WriteLine($"{pet.Id}: {pet.Name}");
}

try
{
    await client.GetPetByIdAsync(new GetPetByIdParameters(PetId: 99));
}
catch (ApiException ex)
{
    Console.WriteLine($"{(int)ex.StatusCode!}: {ex.Message}");   // 404, with the ProblemDetails body in ex.Content
}
```

`AddPetStoreClient` and `IPetStoreClient` are generated because the project references `Microsoft.Extensions.Http`.
More - result styles, the `EndpointPerOperation` mode, retries - in [[Working with CSharp Client]].

---

## 🌐 Step 9: Call It from TypeScript

The TypeScript client is generated by the CLI and committed with your front end:

```bash
atc-rest-api-gen generate client-typescript -s PetStore.yaml -o ./petstore-web/src/api
```

```typescript
import { ApiService } from './api/client/ApiService';

const api = new ApiService('http://localhost:5046');

const result = await api.pets.listPets({ limit: 10 });
if (result.status === 'ok') {
  console.log(result.data);   // Pet[], fully typed
}
```

A browser app on another origin (e.g. Vite on `http://localhost:5173`) needs CORS on the API:

```csharp
builder.Services.AddCors(o => o.AddDefaultPolicy(p => p.WithOrigins("http://localhost:5173").AllowAnyHeader().AllowAnyMethod()));
// ...
app.UsePetStoreApiMiddleware(o => o.AfterErrorHandling = pipeline => pipeline.UseCors());   // step 6's call, with CORS before authentication
```

More - Axios, React Query and SWR hooks, Zod - in [[Working with TypeScript Client]].

---

## 🔧 Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `CS9057` and nothing is generated | The SDK is older than 10.0.401 (`dotnet --version`); update it, and the IDE |
| Nothing is generated, no error | The YAML or the marker is not an `AdditionalFiles` item, or the marker is not valid JSON (`ATC_API_GEN014` names a misspelled setting) |
| An `ATC_API_*` error and no generated types | The specification breaks a rule; the message says what to change, [[Analyzer Rules]] has the fix |
| `Unable to resolve service for type 'IListPetsHandler'` at run time | `AddApiHandlersFromDomain()` is not called, or the Domain project is not referenced by the host |
| Every route starts with `/v1` | `servers[0].url` in the YAML has a path (`http://example.com/v1`); see `useServersBasePath` in [[Marker Files]] |
| A handler stub was not written | Stubs are not written on CI, and not when the handler exists; [When the Scaffolds Are Written](Marker-Files#-when-the-scaffolds-are-written) |
| The `Pet` type is not found in a handler | Add `using PetStore.Generated.Models;` (models are not in the generated global usings) |

More in [[FAQ and Troubleshooting]].

---

## ➡️ Next Steps

- 📝 [[Working with OpenAPI]] - the patterns and what each generates
- ✅ [[Working with Validations]] - DataAnnotations and FluentValidation
- 🚨 [[Working with Error Responses]] - the error contract between server and clients
- 🔐 [[Working with Security]] - authentication and authorization from the specification
- 🎪 [[Showcase Demo]] - every feature in one solution, with Blazor and React front ends
