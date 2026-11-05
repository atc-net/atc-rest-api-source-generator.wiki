# ✅ Working with Validations

This guide covers validation options when using the Atc.Rest.Api.SourceGenerator, from auto-generated DataAnnotations to custom FluentValidation rules.

## 📖 Overview

The source generator supports three validation approaches:

| Approach                      | Automatic                   | Custom Rules           | Best For                 |
|-------------------------------|-----------------------------|------------------------|--------------------------|
| 📋 **DataAnnotations Only**   | Auto-generated from OpenAPI | Limited to constraints | Simple APIs, quick setup |
| 🔧 **FluentValidation Only**  | Manual validators           | Full control           | Complex business rules   |
| ⭐ **Combined (Recommended)** | Auto-generated + custom     | Full control           | Production APIs          |

> 💡 **Recommendation**: Use the combined approach for production APIs. DataAnnotations handle basic constraints automatically, while FluentValidation adds business logic.

---

## 1️⃣ Option 1: DataAnnotations Only (Auto-Generated)

The source generator automatically extracts validation constraints from your OpenAPI specification and generates corresponding `System.ComponentModel.DataAnnotations` attributes.

### 🔄 OpenAPI Constraints to C# Attributes

| OpenAPI Constraint | C# Attribute | Example |
|-------------------|--------------|---------|
| `required: true` | `[Required]` | Required field |
| `minLength` / `maxLength` | `[ApiMinLength(min)]` / `[ApiMaxLength(max)]` | String length |
| `minimum` / `maximum` (and `exclusiveMinimum` / `exclusiveMaximum`) | `[Range(min, max)]` (`MinimumIsExclusive` / `MaximumIsExclusive`) | Numeric range |
| `pattern` | `[ApiRegularExpression(@"pattern")]` | Regex pattern - the whole value, an empty string too |
| `pattern` on the `items` of an array | `[ApiItemsRegularExpression(@"pattern")]` | Every item matches |
| `minItems` / `maxItems` | `[ApiMinLength(min)]` / `[ApiMaxLength(max)]` | Array length |
| `format: email` | `[EmailAddress]` | An email address (with a `pattern` too: both) |
| `format: uri` | `Uri` + `[ApiAbsoluteUri]` | An absolute URI (`format: uri-reference` is a relative one, a `string`) |
| `format: uuid` / `date` / `date-time` | `Guid` / `DateOnly` / `DateTimeOffset` | A value that does not parse is a 400 naming it |
| `$ref` to a string component (`ProductCode`) | the component's own attributes | The constraints come with the reference |

> `ApiMinLength` and `ApiMaxLength` are generated into the project (`{Project}.Generated`), derived from `MinLength` and `MaxLength`: validation, the error messages and ASP.NET Core's OpenAPI document are theirs. Unlike them they are trim- and Native AOT-safe - the constructors of `MinLength`/`MaxLength` require unreferenced code.
>
> `ApiRegularExpression` is derived from `RegularExpression`, with one difference: an empty string is matched against the pattern too. `RegularExpression` counts `""` as valid, while the specification's `pattern` applies to every string - so `code: ""` is a 400 for `^[A-Z]{2}\d{4}$`. `ApiItemsRegularExpression` and `ApiAbsoluteUri` are generated next to them, only when the specification uses them.

### 🧩 Patterns: on a component, on array items, and common form fields

A string component with a `pattern` is no generated type: a property, a parameter or the items of an array that
reference it are `string`, with the component's constraints:

```yaml
components:
  schemas:
    ProductCode:
      type: string
      description: A product code - two capital letters and four digits.
      pattern: '^[A-Z]{2}\d{4}$'
      example: DK9876
paths:
  /products:
    get:
      parameters:
        - name: codes
          in: query
          schema:
            type: array
            maxItems: 10
            items:
              $ref: '#/components/schemas/ProductCode'
        - name: properties
          in: query
          description: Only products that have all the given properties, each key:value (color:red).
          schema:
            type: array
            maxItems: 10
            items:
              type: string
              pattern: '^[^:]+:.+$'
```

```csharp
[FromQuery(Name = "codes")]
[ApiMaxLength(10)]
[ApiItemsRegularExpression(@"^[A-Z]{2}\d{4}$")]
public ParsableList<string>? Codes { get; init; } = Codes;

[FromQuery(Name = "properties")]
[ApiMaxLength(10)]
[ApiItemsRegularExpression(@"^[^:]+:.+$")]
public ParsableList<string>? Properties { get; init; } = Properties;
```

`?properties=color:red&properties=size` is a 400 whose key is the array, and whose message names the item:
`"properties": ["The field properties must hold items that each match the regular expression '^[^:]+:.+$'. Item 1 does not."]`.

Common form-field patterns (each is proven valid and invalid in every place a value arrives by the test-suite report's
**Validation** tab):

| Field | Pattern | Valid | Rejected |
|---|---|---|---|
| Phone number (E.164) | `^\+?[1-9]\d{6,14}$` | `+4512345678` | `12-34-56-78`, `+045123456` |
| Postal code (four digits) | `^\d{4}$` | `8000` | `800`, `DK-8000` |
| Country code (ISO 3166-1 alpha-2) | `^[A-Z]{2}$` | `DK` | `dk`, `DNK` |
| Hex colour | `^#[0-9A-Fa-f]{6}$` | `#1E90FF` | `1E90FF`, `#1E90FG` |
| URL slug | `^[a-z0-9]+(?:-[a-z0-9]+)*$` | `summer-sale-2026` | `Summer Sale`, `sale--2026` |
| Time of day (24-hour) | `^([01]\d\|2[0-3]):[0-5]\d$` | `23:59` | `24:00`, `9:30` |
| IBAN shape | `^[A-Z]{2}\d{2}[A-Z0-9]{11,30}$` | `DK5000400440116243` | `DK50 0040 0440 1162 43` |
| Version (major.minor.patch) | `^\d+\.\d+\.\d+$` | `3.0.0` | `v3.0.0`, `3.0` |
| `key:value` | `^[^:]+:.+$` | `color:red` | `red`, `:red` |

A pattern matches the whole value, on the server (as `RegularExpression` matches) and in the TypeScript client's Zod
schema (an unanchored pattern is written `/^(?:...)$/`). JSON Schema itself matches a pattern anywhere in the value, so
a pattern without `^...$` is reported as `ATC_API_SCH028` (Info): anchor it to say so, or widen it (`.*...`) where a
match inside the value is meant. An email is `format: email`; a pattern next to it narrows it
(`^.+@contoso\.com$`).

> DataAnnotations attributes with no OpenAPI keyword - `[Compare]`, `[Remote]`, `[ValidateNever]`, `[CreditCard]`,
> `[Phone]` - are not generated: a phone number is a `pattern`, a cross-field rule a FluentValidation validator
> (Option 2 below).

### 📝 Example: Pet Model with Constraints

**📄 OpenAPI YAML:**

```yaml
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
          pattern: "^[a-z-]+$"
        age:
          type: integer
          minimum: 0
          maximum: 30
```

**⚙️ Generated C# Model:**

```csharp
public record Pet(
    [property: Required] long Id,
    [property: Required, ApiMinLength(1), ApiMaxLength(100)] string Name,
    [property: ApiRegularExpression(@"^[a-z-]+$")] string? Tag,
    [property: Range(0, 30)] int? Age);
```

### 📝 Example: Parameters with Constraints

**📄 OpenAPI YAML:**

```yaml
paths:
  /pets:
    get:
      operationId: listPets
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            maximum: 100
        - name: search
          in: query
          schema:
            type: string
            minLength: 2
            maxLength: 50
```

**⚙️ Generated Parameters Record:**

```csharp
public sealed record ListPetsParameters(
    [property: FromQuery(Name = "limit"), Range(1, 100)] int? Limit,
#nullable disable annotations
    string Search)
#nullable restore annotations
{
    [FromQuery(Name = "search")]
    [ApiMinLength(2)]
    [ApiMaxLength(50)]
    public string? Search { get; init; } = Search;
}
```

An optional string is declared nullable-oblivious in the constructor and `string?` on the property, so the record also
compiles under ASP.NET Core's Request Delegate Generator (Native AOT).

### 📤 Response Format (400 Bad Request)

When validation fails, the `ValidationFilter` answers `400` with a validation problem
(`application/problem+json`). For `POST /pets?limit=500&search=x` with the body `{"name":"","age":31}`:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "limit": ["The field limit must be between 1 and 100."],
    "name": ["The name field is required."],
    "age": ["The field age must be between 0 and 30."],
    "search": ["The field search must be a string or array type with a minimum length of '2'."]
  },
  "traceId": "0HNP6917NECKG:00000001"
}
```

### 🔑 Error Keys

Each key is the name the client sent, so a client maps an error straight back to its field:

| Where the value came from | Key |
|---|---|
| A body property | its JSON name: `name`, `age` (the host's naming policy, or `[JsonPropertyName]`) |
| A nested object / a collection row | the path: `address.city`, `tags[1].label` |
| A query, route or header parameter | the parameter's `name` from the specification: `limit`, `page-size` |
| A cookie parameter | the cookie's name: `session` |
| A JSON value that does not convert to its type (an invalid `uuid` or `date`) | its JSON path: `id`, `address.zip` |
| JSON that is not well formed - a body cut short included (`{"entries":`) | no key: a 400 ProblemDetails for the body, `detail` "The JSON request body is invalid: …" (not keyed under the member the reader stopped at) |
| An XML request body | the XML names (`[XmlElement]` / `[XmlAttribute]`), see [Working with XML](Working-with-XML) |
| A missing body | the empty key `""`: `"A non-empty request body is required."` |
| A `ValidationException` the handler throws | its failures, keyed through the JSON naming policy; no member name → `""` |

For `{"name":"Rex","address":{"city":"Copenhagen"},"tags":[{"label":"ok"},{"label":"toolong"}]}`:

```json
"errors": {
  "address.city": ["The field city must be a string or array type with a maximum length of '5'."],
  "tags[1].label": ["The field label must be a string or array type with a maximum length of '3'."]
}
```

The message names the value the same way: a body property by its JSON name, a parameter by its name in the
specification (`The X-Tenant field is required.`, not the C# member `Tenant`). The generated server models and
parameter records carry `[Display(Name = "...")]` for that wherever the two names differ. A message names the
property itself, the key its whole path. A model that only XML requests carry is named by its XML names in the
messages too (`The field surname must be ...`). A model that JSON requests carry as well keeps the JSON name in its
messages - a message is fixed when the server is built - while the key of an XML request is the XML name.

An object's own checks (`IValidatableObject.Validate`, class-level attributes) run only when its members passed, and a
body nested deeper than 32 levels (`ValidationFilterOptions.MaxValidationDepth`) is a `400` with the `""` key.

**Pin the keys with a host test.** A UI maps `errors` back to its fields by these keys, so a test over the real
pipeline (`WebApplicationFactory`, `Microsoft.AspNetCore.Mvc.Testing`) should assert them - a change of
`ValidationFilterOptions`, of the host's naming policy or of a model's `[JsonPropertyName]` then cannot move them
unnoticed. A handler that builds its own `ValidationProblemDetails` keys it by the wire name too (`"lines"`, not
`nameof(request.Lines)`):

```csharp
using var client = factory.CreateClient();

// A body that fails one rule: lines is required and must not be empty
var response = await client.PostAsJsonAsync("/api/v1/orders", new { customerId = "c-1", lines = Array.Empty<object>() });

response.StatusCode.Should().Be(HttpStatusCode.BadRequest);
var problem = await response.Content.ReadFromJsonAsync<ValidationProblemDetails>();
problem!.Errors.Keys.Should().BeEquivalentTo("lines");
```

**v2 keys.** v2 used the C# member path (`Request.Name`). A host that needs it back registers:

```csharp
builder.Services.AddSingleton(new ValidationFilterOptions
{
    KeyStyle = ValidationKeyStyle.MemberPath,
    SkipFirstLevelOnValidationKeys = true, // "Request.Name" -> "Name"
});
```

---

## 2️⃣ Option 2: FluentValidation Only

For complex business rules that can't be expressed in OpenAPI constraints, use FluentValidation.

### 📋 Setup Requirements

1. **📦 Add FluentValidation package** to your Domain project:

  ```bash
  dotnet add package FluentValidation.DependencyInjectionExtensions
  ```

2. **📦 Add `Atc.Rest.MinimalApi` package** to your Contracts project (for `ValidationFilter<T>`):

  ```bash
  dotnet add package Atc.Rest.MinimalApi
  ```

3. **⚙️ Enable `useValidationFilter`** in your marker file:

  ```json
  {
    "generate": true,
    "useValidationFilter": "enabled"
  }
  ```

### 📝 Creating a Validator

Create validators in your Domain project:

```csharp
using FluentValidation;
using Showcase.Generated.Users.Models;

namespace Showcase.Api.Domain.Validators;

public sealed class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress()
            .WithMessage("A valid email address is required.");

        RuleFor(x => x.FirstName)
            .NotEmpty()
            .MinimumLength(2)
            .MaximumLength(50)
            .WithMessage("First name must be between 2 and 50 characters.");

        RuleFor(x => x.LastName)
            .NotEmpty()
            .MinimumLength(2)
            .MaximumLength(50)
            .NotEqual(x => x.FirstName)
            .WithMessage("Last name must be different from first name.");

        RuleFor(x => x.PhoneNumber)
            .Matches(@"^\+?[1-9]\d{1,14}$")
            .When(x => !string.IsNullOrEmpty(x.PhoneNumber))
            .WithMessage("Phone number must be in E.164 format.");
    }
}
```

### 💉 Registering Validators

The registration is generated. As soon as the Domain project (the one with the `.atc-rest-api-server-handlers`
marker) holds a validator, the build generates `AddApiValidatorsFrom{Project}()` - `AddApiValidatorsFromDomain()` for
a project named `...Domain` - in the specification's root namespace, next to `AddApiHandlersFromDomain()`
(`ApiValidatorDependencyRegistration.g.cs`). Call it in `Program.cs`:

```csharp
builder.Services.AddApiValidatorsFromDomain();
```

Do not write an extension of the same name yourself: both would be in scope and the call would be ambiguous
(`CS0121`).

### ⚙️ How It Works with ValidationFilter

The `ValidationFilter<T>` from `Atc.Rest.MinimalApi` automatically:

1. 🔍 **Discovers validators** registered in DI for the request body, and for the whole request (the generated parameters record)
2. ✅ **Executes validation** before the endpoint handler runs
3. ❌ **Returns 400 Bad Request** with `ValidationProblemDetails` on failure

**⚙️ Generated endpoint with validation filter:**

```csharp
users.MapPost("/", CreateUser)
    .AddEndpointFilter<ValidationFilter<CreateUserParameters>>()
    .WithName(ApiOperations.CreateUser);
```

**📎 A form endpoint** (`multipart/form-data`, `application/x-www-form-urlencoded`) binds its fields one by one, so
there is no `[AsParameters]` record the filter could validate. The endpoint builds the parameters itself and validates
them with Atc.Rest.MinimalApi's `RequestValidation` (3.1 or later) before the handler runs:

```csharp
var request = new FileAsFormDataRequest(ItemName: itemName ?? string.Empty, File: file, Items: items ?? new List<string>());
var parameters = new UploadFormDataFileParameters(request);
if (await RequestValidation.ValidateAsync(parameters, httpContext) is { } invalid)
{
    return invalid;
}
```

A form is validated as a JSON body of the same model: the same 400, the same keys (`itemName`, not `request.itemName`),
and a registered `IValidator<FileAsFormDataRequest>` runs. The record's path, query and header members keep their
names. With `useValidationFilter` off, a form endpoint validates nothing, as a JSON endpoint does not.

---

## 3️⃣ Option 3: Combined DataAnnotations + FluentValidation (Recommended) ⭐

The specification says what a value looks like - required, lengths, ranges, a pattern, a format - and the generator
turns that into DataAnnotations. Your domain knows the rest: rules across fields, rules that need data (is the name
taken?), rules no schema can state (18 or older). Write those as FluentValidation validators. Both run for every
request and answer in **one** 400.

The [Showcase](Showcase-Demo) does exactly this for its users - run it and try to create a second user with the same
name, or an administrator with an address outside the company domain.

### 🤔 Why Combine Both?

| DataAnnotations (generated from the specification) | FluentValidation (written in the domain) |
|----------------------------------------------------|------------------------------------------|
| 📋 Required, lengths, ranges, patterns, formats     | 🔀 Rules across fields (an Admin's e-mail domain) |
| ⚡ No code: change the YAML, rebuild                | 🔄 Asynchronous rules (a database lookup)  |
| 🌐 The same rules in the clients (TypeScript Zod)   | 🔗 Rules on the whole request (route and body) |
| 📖 In the OpenAPI document and the API browser      | ❓ Conditions (`When`) and your own messages |

### 🔀 How the two run together

What Atc.Rest.MinimalApi's `ValidationFilter<T>` (3.1) does - each statement is a row of the
**DataAnnotations × FluentValidation** matrix in the [test-suite report](Development-Notes#-the-test-suite-report),
run on a real server for a JSON body, a URL-encoded form, multipart, a list body and a route with a body:

| Question | Answer |
|---|---|
| Which runs first? | DataAnnotations, then FluentValidation. One 400 holds the errors of both. |
| Does FluentValidation run when DataAnnotations already failed? | **Yes**, always. An expensive rule (a database lookup) is paid on an invalid request too - guard it with `When` (below). |
| Both report the same field? | Both messages are kept, the specification's first: `"firstName": ["The field firstName must be ... minimum length of '2'.", "FirstName must start with an uppercase letter."]` |
| Which keys? | The same for both: the wire names - `firstName`, `address.city`. A form answers as a JSON body does. |
| A validator for the body *and* one for the whole request? | Both run: `IValidator<UpdateUserRequest>` for the body, `IValidator<UpdateUserByIdParameters>` for the generated parameters record (route and body). The record's error on `Request.LastName` is keyed `lastName`. |
| A body that is a list of the model? | Each item is validated by both: the DataAnnotations and the model's validator (`IValidator<Member>`), keyed by its index - `[0].email`, `[0].firstName`. A validator for the list itself (`AbstractValidator<List<Member>>` with `RuleForEach`) runs instead when one is registered. (Atc.Rest.MinimalApi 3.1.1) |

### 📝 Example: the Showcase's user rules

**📄 The specification** (generates the DataAnnotations):

```yaml
CreateUserRequest:
  type: object
  required: [firstName, lastName, email, dateOfBirth, role, address]
  properties:
    firstName: { type: string, minLength: 2, maxLength: 50 }
    lastName: { type: string, minLength: 2, maxLength: 50 }
    email: { type: string, format: email, maxLength: 254 }
    phone: { type: [string, "null"], pattern: '^\+?[1-9]\d{6,14}$' }
    dateOfBirth: { type: string, format: date }
    role: { $ref: '#/components/schemas/UserRole' }
    address: { $ref: '#/components/schemas/AddressRequest' }
```

**⚙️ The generated model** (excerpt):

```csharp
// Display(Name = ...) on every property names the field by its wire name in a message; left out here
public sealed partial record CreateUserRequest(
    [property: Required, ApiMinLength(2), ApiMaxLength(50)] string FirstName,
    [property: Required, ApiMinLength(2), ApiMaxLength(50)] string LastName,
    [property: Required, ApiMaxLength(254), EmailAddress] string Email,
    [property: Required] DateOnly DateOfBirth,
    [property: Required] UserRole Role,
    [property: Required] AddressRequest Address,
    [property: ApiRegularExpression(@"^\+?[1-9]\d{6,14}$")] string? Phone = null,
    // ... Website, Bio, AvatarUrl, IsActive
    );
```

**🔧 The domain's rules** (`Showcase.Api.Domain/Validators`): one class with the rules both validators share -

```csharp
public static partial class UserRules
{
    public const string CompanyDomain = "example.com";

    public static bool IsAdult(DateOnly dateOfBirth)
        => dateOfBirth <= DateOnly.FromDateTime(DateTime.UtcNow).AddYears(-18);

    public static bool IsCompanyEmail(string? email)
        => email is not null && email.EndsWith("@" + CompanyDomain, StringComparison.OrdinalIgnoreCase);

    // The lookup only for a name that passed the cheap rules: FluentValidation runs even after DataAnnotations failed
    public static bool IsWorthLookingUp(string? firstName, string? lastName)
        => firstName is { Length: >= 2 and <= 50 } && lastName is { Length: >= 2 and <= 50 } &&
           StartsWithUppercase(firstName) && StartsWithUppercase(lastName) &&
           !string.Equals(firstName, lastName, StringComparison.Ordinal);

    // Asynchronous, as a database lookup is (the Showcase waits half a second to show it)
    public static async Task<bool> IsNameFreeAsync(UserInMemoryRepository users, string firstName, string lastName, Guid? exceptUserId, CancellationToken cancellationToken)
    {
        await Task.Delay(TimeSpan.FromMilliseconds(500), cancellationToken);
        return !await users.ExistsWithName(firstName, lastName, exceptUserId);
    }

    // ... StartsWithUppercase, the messages
}
```

- and the validator of the create request's body:

```csharp
public sealed class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator(UserInMemoryRepository users)
    {
        RuleFor(x => x.FirstName)
            .Matches(UserRules.FirstCharacterUpperCase())
            .WithMessage(x => $"{nameof(x.FirstName)} must start with an uppercase letter.");

        RuleFor(x => x.LastName)
            .Matches(UserRules.FirstCharacterUpperCase())
            .WithMessage(x => $"{nameof(x.LastName)} must start with an uppercase letter.")
            .NotEqual(x => x.FirstName)
            .WithMessage("FirstName and LastName must not be the same.");

        // Asynchronous: no other user may have this name - looked up only when the name passed the cheap rules
        RuleFor(x => x.LastName)
            .MustAsync((request, lastName, cancellationToken) => UserRules.IsNameFreeAsync(users, request.FirstName, lastName, exceptUserId: null, cancellationToken))
            .When(x => UserRules.IsWorthLookingUp(x.FirstName, x.LastName))
            .WithMessage(x => $"A user named {x.FirstName} {x.LastName} already exists.");

        RuleFor(x => x.DateOfBirth)
            .Must(UserRules.IsAdult)
            .WithMessage("A user must be 18 or older.");

        // Across two fields: the role decides what the e-mail address may be
        RuleFor(x => x.Email)
            .Must(UserRules.IsCompanyEmail)
            .When(x => x.Role == UserRole.Admin)
            .WithMessage("An administrator must have an @example.com e-mail address.");
    }
}
```

`Matches` leaves a missing value alone: `required` in the specification already reports it.

### 🔗 A rule on the whole request: route and body

An update may keep the user's own name, but not take another user's. The body alone cannot tell - the user's id is in
the route. Validate the generated **parameters record** instead; it holds both:

```csharp
public sealed class UpdateUserByIdParametersValidator : AbstractValidator<UpdateUserByIdParameters>
{
    public UpdateUserByIdParametersValidator(UserInMemoryRepository users)
    {
        RuleFor(x => x.Request.LastName)
            .MustAsync((parameters, lastName, cancellationToken) => UserRules.IsNameFreeAsync(users, parameters.Request.FirstName, lastName, parameters.UserId, cancellationToken))
            .When(x => x.Request is not null && UserRules.IsWorthLookingUp(x.Request.FirstName, x.Request.LastName))
            .WithMessage(x => $"A user named {x.Request.FirstName} {x.Request.LastName} already exists.");
    }
}
```

It runs next to the body's `UpdateUserRequestValidator`, and its error is keyed `lastName` - the same key a client
gets from the body's rules, so a form shows it at the same field.

### 💉 Registration and lifetime

`AddApiValidatorsFromDomain()` is generated as soon as the Domain project holds a validator, and registers each one -
including a parameters-record validator - as a **singleton**:

```csharp
services.AddSingleton<IValidator<CreateUserRequest>, CreateUserRequestValidator>();
services.AddSingleton<IValidator<UpdateUserByIdParameters>, UpdateUserByIdParametersValidator>();
```

A singleton may only depend on singletons. The Showcase's in-memory repository is one. A validator that needs a scoped
service - an EF Core `DbContext` - must not take it in its constructor (the DI container refuses a scoped service in a
singleton, or worse, keeps one instance for the whole application). Create a scope per call instead:

```csharp
public sealed class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator(IServiceScopeFactory scopes)
    {
        RuleFor(x => x.LastName)
            .MustAsync(async (request, lastName, cancellationToken) =>
            {
                await using var scope = scopes.CreateAsyncScope();
                var db = scope.ServiceProvider.GetRequiredService<UsersDbContext>();
                return !await db.Users.AnyAsync(u => u.FirstName == request.FirstName && u.LastName == lastName, cancellationToken);
            })
            .WithMessage(x => $"A user named {x.FirstName} {x.LastName} already exists.");
    }
}
```

### 🖥️ Showing the errors at their fields

The 400 names each field by the key the client sent, whichever kind of validation found it - so a form can put each
message under its field without knowing where it came from. The Showcase's three apps do (try a taken name: the error
appears under *Last Name* after the half-second lookup, while the button shows it is busy):

- **Blazor** - put the errors in a `ValidationMessageStore` of the form's `EditContext`; a key is a field of the form
  model (`firstName` → `FirstName`, `address.city` → `City`), a key without a field goes to the summary.
- **React** - react-hook-form's `setError(field, { type: 'server', message })` for each key; the generated TypeScript
  client gives a 400 as a `ValidationError` whose `errors` are keyed the same way.

### 📋 Complete Setup Example

**1️⃣ Marker file** (`.atc-rest-api-server`):

```json
{
  "useMinimalApiPackage": "Enabled",
  "useValidationFilter": "Enabled"
}
```

**2️⃣ Program.cs:**

```csharp
var builder = WebApplication.CreateBuilder(args);

// ✅ The API: JSON options, ProblemDetails, the policies (generated, named after the specification)
builder.Services.AddShowcaseApiServices();

// ✅ Handlers and validators from the Domain project (both generated)
builder.Services.AddApiHandlersFromDomain();
builder.Services.AddApiValidatorsFromDomain();

// ✅ What the validators use (singletons - see above)
builder.Services.AddSingleton<UserInMemoryRepository>();

var app = builder.Build();

// ✅ The error handler and the middleware the endpoints need, then the endpoints with the ValidationFilter
app.UseShowcaseApiMiddleware();
app.MapShowcaseApiEndpoints();
app.Run();
```

`Add{Project}ApiServices()` / `Use{Project}ApiMiddleware()` wire what validation answers rely on: the ProblemDetails a validation error
is written as, the enum converter and the error handler. `MapEndpoints()` alone maps the endpoints without them - see
[[Working with Error Responses]] for the full list.

---

## 📤 ValidationProblemDetails Response

When validation fails (either DataAnnotations or FluentValidation), the API returns a standardized error response.

### 📦 Generated Types

The client generator creates both `ProblemDetails` and `ValidationProblemDetails` (RFC 9457):

```csharp
public record ProblemDetails(
    string? Type,
    string? Title,
    int? Status,
    string? Detail,
    string? Instance)
{
    [JsonExtensionData]
    public Dictionary<string, JsonElement>? Extensions { get; init; }
}

public record ValidationProblemDetails(
    string? Type,
    string? Title,
    int? Status,
    string? Detail,
    string? Instance,
    Dictionary<string, string[]>? Errors)
    : ProblemDetails(Type, Title, Status, Detail, Instance);
```

`Extensions` holds the members the specification does not name, such as `traceId`.

**📝 Example Error Response:**

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "firstName": ["FirstName must start with an uppercase letter."],
    "lastName": ["FirstName and LastName must not be the same."],
    "address": ["Address is required."]
  }
}
```

### 🎯 Handling Errors in Clients

**EndpointPerOperation mode** - `BadRequestContent.Errors` is keyed by the wire names the request used (`firstName`,
`address.city`), whichever kind of validation found the error. Hand the dictionary to the form rather than joining it
into one line (the Showcase's Blazor gateway):

```csharp
if (result.IsBadRequest)
{
    return result.BadRequestContent?.Errors is { Count: > 0 } errors
        ? (null, "The server did not accept the user - see the marked fields.", errors.AsReadOnly())
        : (null, $"Bad Request: {result.BadRequestContent?.Detail ?? result.BadRequestContent?.Title}", null);
}
```

**TypeScript clients** - a 400 is a `ValidationError` whose `errors` are keyed the same way; see
[Showing the errors at their fields](#️-showing-the-errors-at-their-fields).

---

## ✅ Best Practices

| Practice                                   | Description                                                        |
|--------------------------------------------|--------------------------------------------------------------------|
| 📋 **Use OpenAPI constraints**             | Define basic rules (required, min/max) in YAML for auto-generation |
| 🔧 **FluentValidation for business rules** | Custom logic that can't be expressed in OpenAPI                    |
| 🔄 **Singleton lifetime**                  | `AddApiValidatorsFromDomain()` registers singletons: a validator depends on singletons only, or creates a scope per call |
| 📝 **Partial classes for regex**           | Use `[GeneratedRegex]` for compiled regex patterns                 |
| 🧪 **Test validators**                     | Unit test FluentValidation rules independently                     |
| 📖 **Document errors**                     | Use `.WithMessage()` for clear, user-friendly messages             |
| 🏗️ **Nested validation**                   | Use `When()` for conditional validation of nested objects          |
| ⏱️ **Guard expensive rules**               | FluentValidation runs after a DataAnnotations failure too: `When` the cheap rules passed |
| 🔗 **Route + body rules**                  | Validate the generated parameters record (`IValidator<XParameters>`) |

**⚠️ Anti-patterns to avoid:**

| Don't                                          | Do Instead                                                 |
|------------------------------------------------|------------------------------------------------------------|
| ❌ Duplicate OpenAPI constraints in validators | ✅ Let DataAnnotations handle basic constraints            |
| ❌ An unguarded lookup on every request         | ✅ `When(...)` the name passed the cheap rules first       |
| ❌ A scoped `DbContext` in a validator's constructor | ✅ `IServiceScopeFactory`, a scope per call              |
| ❌ Generic error messages                      | ✅ Provide field-specific, actionable messages             |
| ❌ Skip null checks                            | ✅ Use `When(x => x.Field is not null)` for nested objects |
