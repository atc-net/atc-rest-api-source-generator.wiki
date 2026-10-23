# 📖 OpenAPI in 10 Minutes

OpenAPI is a file that describes an HTTP API: its URLs, what each one takes and what it answers. This generator
reads that file and writes the C# (and TypeScript) for both sides of the API. This page explains the parts of the
file you will write every day, using the Pet Store from [[Getting Started with Basic]], and shows what each part
becomes in the generated code.

To learn OpenAPI itself in depth: [learn.openapis.org](https://learn.openapis.org/) (a guided tour) and
[spec.openapis.org](https://spec.openapis.org/oas/latest.html) (the specification). The generator reads OpenAPI
**3.0**, **3.1** and **3.2**, as YAML or JSON.

---

## 🧱 The Five Parts

```yaml
openapi: 3.0.3                 # 1. the version of OpenAPI the file is written in
info:                          # 2. the API's name and version
  title: Pet Store API
  version: 1.0.0
servers:                       # 3. where the API runs (optional)
  - url: https://api.example.com
paths:                         # 4. the URLs and the operations on them
  /pets/{petId}:
    get:
      ...
components:                    # 5. reusable pieces, above all the data types (schemas)
  schemas:
    Pet:
      ...
```

| Part | What it becomes |
|---|---|
| `info.title` | The C# namespace, when it is a valid C# name (`PetStore`); otherwise the file name is used (`PetStore.yaml` → `PetStore`), and a marker file's `namespace` overrides both |
| `servers[0].url` | Nothing by default. When the URL has a path (`https://api.example.com/v1`) and `useServersBasePath` is on, every route starts with `/v1` |
| `paths` | The endpoints (`MapGet`, `MapPost`, ...) - one per operation |
| `components.schemas` | The models: one C# `record` per schema |

---

## 🛣️ Paths and Operations

A **path** is a URL template; the **operations** under it are the HTTP methods it accepts:

```yaml
paths:
  /pets:                     # the URL
    get:                     # an operation: GET /pets
      operationId: listPets  # its name - the most important line
      ...
    post:                    # another operation: POST /pets
      operationId: createPet
      ...
  /pets/{petId}:             # {petId} is a path parameter
    get:
      operationId: getPetById
```

The **`operationId`** names everything generated for the operation:

| `operationId: listPets` | Generated |
|---|---|
| Server: the interface you implement | `IListPetsHandler` |
| Server: what the request carries | `ListPetsParameters` |
| Server: what you may answer | `ListPetsResult` |
| C# client | `ListPetsAsync(...)` |
| TypeScript client | `listPets(...)` |

Write it in camelCase, starting with a verb that matches the method: `list...`/`get...` for GET, `create...` for
POST, `update...` for PUT, `delete...` for DELETE (rules `ATC_API_NAM001` and `ATC_API_OPR003`-`OPR007`).

The **first path segment** groups the operations: `/pets` and `/pets/{petId}` both go in `PetsEndpointDefinition`,
and with more than one group, in their own namespaces (`PetStore.Generated.Pets.Models`, ...).

---

## 📥 Parameters

```yaml
parameters:
  - name: petId
    in: path          # path | query | header | cookie
    required: true    # a path parameter is always required
    schema:
      type: integer
      format: int64
  - name: limit
    in: query
    schema:
      type: integer
      maximum: 100
```

Becomes one record with a property per parameter, bound from where `in` says:

```csharp
public sealed record GetPetByIdParameters(
    [property: FromRoute(Name = "petId"), Required, Display(Name = "petId")] long PetId);

public sealed record ListPetsParameters(
    [property: FromQuery(Name = "limit"), Range(long.MinValue, 100), Display(Name = "limit")] int? Limit = null);
```

(`Display` names the parameter as the client sent it, so a validation error says `limit`, not `Limit`.)

Not `required` → nullable (`int?`). `maximum: 100` → `[Range]`, checked before your handler runs (with
`Atc.Rest.MinimalApi`; see [[Working with Validations]]).

---

## 📦 Request Bodies

```yaml
post:
  operationId: createPet
  requestBody:
    required: true
    content:
      application/json:          # the media type
        schema:
          $ref: '#/components/schemas/Pet'
```

The body is the parameters record's `Request` property: `parameters.Request` is the `Pet`. Other media types -
forms, file uploads, XML, streams - are in [[Working with Files]], [[Working with XML]] and [[Working with JSON Lines]].

---

## 📤 Responses

```yaml
responses:
  '200':
    description: A single pet
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Pet'
  '404':
    description: Pet not found
```

Every status code you declare becomes a factory method on the result class - and only those:

```csharp
return GetPetByIdResult.Ok(pet);     // 200 with the pet
return GetPetByIdResult.NotFound();  // 404, a ProblemDetails body
return GetPetByIdResult.Conflict();  // does not compile: 409 is not in the specification
```

A response with no `content` (the 404 above) is answered with an RFC 9457 ProblemDetails body, and every client
reads it the same way - see [[Working with Error Responses]].

---

## 🧩 Schemas and `$ref`

A **schema** describes a piece of data. Put the ones you reuse under `components.schemas` and point at them with
`$ref`:

```yaml
components:
  schemas:
    Pet:
      title: Pet
      type: object
      required: [id, name]       # the properties that must be present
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

```csharp
public sealed record Pet(
    [property: Required, JsonRequired, Display(Name = "id")] long Id,
    [property: Required, JsonRequired, Display(Name = "name"), MinLength(1), MaxLength(100)] string Name,
    string? Tag = null);
```

| In the schema | In C# |
|---|---|
| a property in `required` | non-nullable, `[Required]` (validation) and `[JsonRequired]` (it must be in the JSON) |
| a property not in `required` | nullable (`?`), defaults to `null` |
| `type: integer` / `format: int64` | `int` / `long` |
| `type: number` | `double` |
| `type: string` / `format: date-time` / `format: date` / `format: uuid` | `string` / `DateTimeOffset` / `DateOnly` / `Guid` |
| `type: array`, `items: ...` | `List<T>` |
| `minLength`, `maxLength`, `minimum`, `maximum`, `pattern` | `[MinLength]`, `[MaxLength]`, `[Range]`, `[RegularExpression]` |
| `enum: [available, sold]` | a C# `enum` |
| `$ref: '#/components/schemas/Pet'` | the `Pet` record |

The full type table is in [Schema Type Mapping](Working-with-OpenAPI#️-schema-type-mapping); nullability in [[Working with Nullability]];
inheritance and polymorphism (`allOf`, `oneOf`, `discriminator`) in [[Working with OpenAPI]].

---

## ✏️ When You Change the File

Save and build. The generated types follow the file on every build. A new operation gets a handler stub in your
Domain project; an operation whose parameters changed gets its handler's method signature updated; your code inside
the method is kept. An operation you removed leaves its handler class behind for you to delete.

## 🧪 When the Build Complains

The file is checked on every build. Each finding is a diagnostic `ATC_API_*` - for example `ATC_API_OPR014` *GET
with path parameter missing NotFound response* - with a link to [[Analyzer Rules]], which says what to change. An
**error** stops generation; a **warning** does not. How strict the check is: `validateSpecificationStrategy` in the
[[Marker Files]] (`Strict` by default).

## 🛠️ Editor Tips

- A YAML extension with OpenAPI support (e.g. *OpenAPI (Swagger) Editor* or *Redocly* for VS Code) checks the file
  as you type.
- The marker files' `$schema` line gives completion for their settings.
- Set `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` to see the generated C# under
  `obj/Debug/net10.0/generated/`.
