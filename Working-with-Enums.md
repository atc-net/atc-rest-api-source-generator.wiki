# 🔢 Working with Enums

An `enum` in the specification becomes a different type in each place the generator writes code: a C# `enum` on
the **server**, an **extensible enum** (a `readonly record struct`) in the **C# clients**, and an **open union type**
in the **TypeScript client**. This page shows what each target generates, every setting that changes it, and how
to choose between extensible and classic enums.

The deep dive on the extensible enum itself - every member, `default` and `null`, the JSON number fallback, the full
v2 migration table - is [[Working with Extensible Enums]].

## 📑 Contents

- [🗺️ At a glance](#️-at-a-glance)
- [⚙️ Every enum setting](#️-every-enum-setting)
- [🖥️ Server](#️-server)
- [🔌 C# client](#-c-client)
- [🟦 TypeScript client](#-typescript-client)
- [📊 Analyzer rules](#-analyzer-rules)
- [⚖️ Extensible enums vs classic enums](#️-extensible-enums-vs-classic-enums)
- [🧭 When to use which](#-when-to-use-which)

---

## 🗺️ At a glance

| Target | String enum (`type: string, enum: [...]`) | Integer enum (`type: integer, enum: [1, 2, 3]`) | A value the specification does not list |
|---|---|---|---|
| Server (`.atc-rest-api-server`) | C# `enum` (default) - or an extensible enum with `"extensibleEnums": true` | C# `enum` | C# `enum`: the request is a **400**. Extensible: it reaches the handler with `IsKnown` false |
| C# client, `TypedClient` and `EndpointPerOperation` (`.atc-rest-api-client`) | extensible enum (default) - or a C# `enum` with `"extensibleEnums": false` | C# `enum` | Extensible: kept, `IsKnown` false. C# `enum`: the **whole response** fails with a `JsonException` |
| TypeScript client (`generate client-typescript`) | open union `'a' \| 'b' \| (string & {})` (default) - closed with `--no-extensible-enums`, or a TypeScript `enum` with `--enum-style Enum` | closed number union `1 \| 2 \| 3` | Open: the value type-checks, and a Zod schema accepts it. Closed: with `--zod-runtime-validate` the response is a `schemaMismatch`; without it nothing checks the value at run time |

The specification is the same for every target. A Contoso order API:

```yaml
components:
  schemas:
    OrderStatus:
      type: string
      description: Where an order is.
      enum: [pending, in-progress, shipped]
    Shade:
      type: string
      enum: [LIGHT, DARK_BLUE]
    Priority:
      type: integer
      enum: [1, 2, 3]
      x-enum-varnames: [Low, Medium, High]
```

---

## ⚙️ Every enum setting

| Setting | Where | Default | What it does |
|---|---|---|---|
| `extensibleEnums` | `.atc-rest-api-server` | `false` | String enums become extensible enums on the server too: a request with an unlisted value reaches the handler instead of a 400 ([Opting a server in](Working-with-Extensible-Enums#opting-a-server-in)). Only in the marker - no CLI flag or options-file key |
| `extensibleEnums` | `.atc-rest-api-client` | `true` | `false` generates C# `enum`s instead of extensible enums |
| `client.extensibleEnums` | `ApiGeneratorOptions.json` | `true` | Written to the client marker by `atc-rest-api-gen generate client` |
| `--no-extensible-enums` | `atc-rest-api-gen generate client` | - | Writes `"extensibleEnums": false` to the client marker |
| `--no-extensible-enums` | `atc-rest-api-gen generate client-typescript` | - | Closes the union types and the Zod enum schemas to the listed values |
| `--enum-style <Union\|Enum>` | `atc-rest-api-gen generate client-typescript` | `Union` | `Enum` generates TypeScript `enum` declarations (always closed) |
| `--enum-runtime-values` | `atc-rest-api-gen generate client-typescript` | off | Adds a `{Enum}Values` `as const` array next to each Union enum |
| `--zod` / `--zod-runtime-validate` | `atc-rest-api-gen generate client-typescript` | off | Adds a Zod schema per enum - open unless `--no-extensible-enums`; `--zod-runtime-validate` also checks each response against it |
| `readEnumMemberNames` | `.atc-rest-api-server`, `.atc-rest-api-client` | `false` | Also read a string enum by its C# member name (`InProgress` for `in-progress`) - for a rollout next to a peer built on 2.x. Needed only for a value that differs from its member name by more than casing - `rtsp` / `Rtsp` mix with 2.x without it ([the enum break](Upgrading-to-v3#behavior-changes-you-cannot-see-at-compile-time)). Reports `ATC_API_GEN023` while it is on |
| `inlineParameterEnums` | `.atc-rest-api-server` | `"Enum"` | `"String"` keeps an inline enum on a path, query or header parameter a plain `string` (the shape before `1.0.252`) |
| `x-enum-varnames` | the specification, on an enum schema | - | Names the C# members by position (TypeScript does not read it) |

The TypeScript settings are command-line flags only - `ApiGeneratorOptions.json` has no TypeScript section, and
`client.extensibleEnums` there applies to the C# client. The marker keys are listed with the rest in [[Marker Files]].

---

## 🖥️ Server

### What is generated

```csharp
[JsonConverter(typeof(global::Contoso.Orders.Generated.EnumWireConverterFactory))]
public enum OrderStatus
{
    [EnumMember(Value = "pending")]
    [JsonStringEnumMemberName("pending")]
    Pending,

    [EnumMember(Value = "in-progress")]
    [JsonStringEnumMemberName("in-progress")]
    InProgress,

    [EnumMember(Value = "shipped")]
    [JsonStringEnumMemberName("shipped")]
    Shipped,
}

/// The values of OrderStatus as the specification writes them.
public static class OrderStatusExtensions
{
    public static string ToWireValue(this OrderStatus value) => ...;    // InProgress -> "in-progress"
    public static string? ToWireValue(this OrderStatus? value) => ...;
}

[JsonConverter(typeof(JsonNumberEnumConverter<Priority>))]
public enum Priority
{
    Low = 1,
    Medium = 2,
    High = 3,
}
```

Every string enum names the generated `EnumWireConverterFactory` itself, so it is written and read as the
specification writes it in every host - also one that registers its own `JsonStringEnumConverter` or builds its own
JSON options. An integer enum is its number on the wire.

### Wire names and C# member names

The **value** in the specification is what travels; the **member** is a C# name derived from it:

| The specification lists | The C# member | Note |
|---|---|---|
| `Pending` | `Pending` | a value that already is a PascalCase identifier is used as it is |
| `LIGHT` | `LIGHT` | the same - it is a valid identifier |
| `pending` | `Pending` | a value that starts lowercase is PascalCased |
| `in-progress`, `DARK_BLUE`, `with space` | `InProgress`, `DarkBlue`, `WithSpace` | `-`, `_`, ` ` and `:` separate words |
| `2nd`, a C# keyword | a valid identifier (`Value2nd`) | the value stays on the wire through `[EnumMember]` |
| `active` and `Active` | `Active` and `Active2` | two values, two members, each keeps its value |
| `""` (empty) | `Empty` | travels as `""` - the generated enum converter writes and reads it (System.Text.Json takes no empty `[JsonStringEnumMemberName]`) |
| `1`, `2` (integer enum) | `Value1`, `Value2` | or the names from `x-enum-varnames` |

`ToWireValue()` gives the value for a path, a query string or a header (`Shade.DarkBlue.ToWireValue()` is
`"DARK_BLUE"`); `ToString()` is still the member name of a C# enum.

### Enums in parameters

```yaml
paths:
  /orders:
    get:
      operationId: listOrders
      parameters:
        - name: status          # a component enum
          in: query
          schema:
            $ref: '#/components/schemas/OrderStatus'
        - name: shades          # a list of a component enum
          in: query
          schema:
            type: array
            items:
              $ref: '#/components/schemas/Shade'
        - name: sortOrder       # an inline enum
          in: query
          schema:
            type: string
            enum: [ascending, descending]
            default: ascending
```

```csharp
public sealed record ListOrdersParameters(
    [property: FromQuery(Name = "status")] OrderStatus? Status = null,
    [property: FromQuery(Name = "shades")] ParsableEnumList<Shade> Shades = null,
    [property: FromQuery(Name = "sortOrder"), DefaultValue(ListOrdersParametersSortOrder.Ascending)]
    ListOrdersParametersSortOrder? SortOrder = ListOrdersParametersSortOrder.Ascending);
```

(abridged)

- An inline enum on a parameter gets its own type, `{Operation}Parameters{Name}` (`ListOrdersParametersSortOrder`);
  on a property it is `{Model}{Property}`.
- A list in the query, a path or a header is a `ParsableEnumList<T>` (a `List<T>` read by the values on the
  wire); with `"extensibleEnums": true` it is a `ParsableList<T>`.
- `"inlineParameterEnums": "String"` makes an inline enum on a path, query or header parameter a `string` instead.
- An enum in a header, a cookie, a form field or an XML body is read and written by its value the same way.

### A value in a request

```bash
curl "https://localhost/orders?status=IN-PROGRESS"   # 200 - the handler gets OrderStatus.InProgress
curl "https://localhost/orders?status=cancelled"     # 400 - a validation problem naming 'status'
```

- **Any casing** of a listed value is read as that value, wherever it arrives - `IN-PROGRESS` is `in-progress`.
  Only the casing is free, not the spelling (`inProgress` matches nothing). A casing that two listed values share
  (`ACTIVE` when the list has `active` and `Active`) names neither and is a 400. Details:
  [Any casing on the way in](Working-with-OpenAPI#-any-casing-on-the-way-in).
- **A value that matches nothing is a 400** - a validation problem that names the parameter or the property - in the
  path, the query, a header, a cookie, a JSON, form or XML body. A JSON number for a string enum (`{"status": 1}`) is
  a 400 too.
- With `"readEnumMemberNames": true` a JSON body may also carry the C# member name (`InProgress`).
- With `"extensibleEnums": true` an unlisted value reaches the handler instead, with `IsKnown` false. A required
  value that is missing is still a 400. See [Opting a server in](Working-with-Extensible-Enums#opting-a-server-in).

The server is strict on purpose: it is built from the current specification, so it knows every value, and a value
it does not know is a mistake the caller should hear about.

### The enum wire converter, step by step

`Add{Project}ApiServices()` puts a generated `EnumWireConverterFactory` first in the server's JSON options (only when the
specification has an enum):

```csharp
services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.Converters.Insert(0, new Contoso.Orders.Generated.EnumWireConverterFactory()));
```

**Why, when the host already registers `JsonStringEnumConverter`?** That converter has one rule for every enum:
write it as a string, read anything that looks like one. It does not know the specification, which is stricter.
Take

```yaml
Severity: { type: string, enum: [low, high] }
Priority: { type: integer, enum: [1, 2, 3] }
```

| The request or response | A host-wide `JsonStringEnumConverter` | `EnumWireConverterFactory` |
|---|---|---|
| `{"severity": 42}` sent | read as `(Severity)42`, a member that does not exist - it reaches the handler | 400 - a string enum is never read from a number |
| a `Priority` written | its member name (`"priority": "Value2"`), against the specification | `"priority": 2` |
| `{"severity": "LOW"}` sent | read, in any casing | read, because only one value has that casing (`ACTIVE` is a 400 when the list has `active` and `Active`) |

The host's converter is a convenience for every enum; the generated one keeps the contract of each enum in the
specification. `Atc.Serialization.JsonSerializerOptionsFactory.Create()` registers a `JsonStringEnumConverter`, so
a host that copies those options into its `JsonOptions` is exactly this case.

**Only the enums from the specification.** The factory is generated with the fixed list of the enums the project
generates (simplified: `CanConvert(t) => t == typeof(Severity) || t == typeof(Priority)`). Every other enum in the
app - a domain model, a stored document - is not on the list, so it goes on to the host's own converter, unchanged.
The two live side by side.

**The first converter that says yes wins.** For each type, System.Text.Json goes down `Converters` in order and
uses the first one whose `CanConvert` is true; the later ones are never asked. That list comes before a
`[JsonConverter]` on the type:

```text
Severity (in the specification)
  [0] EnumWireConverterFactory   yes -> reads and writes it
  [1] JsonStringEnumConverter    never asked

SomeDomainEnum (not in the specification)
  [0] EnumWireConverterFactory   no
  [1] JsonStringEnumConverter    yes -> reads and writes it

  then the type's own [JsonConverter], then the built-in default
```

So without `Insert(0, ...)` a host-wide `JsonStringEnumConverter` would answer first for every enum and win over
the `[JsonConverter(typeof(JsonNumberEnumConverter<Priority>))]` an integer enum carries. Because the generated
code inserts at the front and a host adds to the end (`Converters.Add`, as
`JsonSerializerOptionsFactory.Create()` does), it does not matter whether `Add{Project}ApiServices()` runs before or after
the host's own JSON setup. A setup that clears `Converters` has to run before
`Add{Project}ApiServices()`. A string enum also names the factory in its own `[JsonConverter]`, so it keeps its
values in JSON options that have no enum converter at all.

**Where it runs.** Not before binding, but **during** it: binding a JSON body is deserializing it.

```text
HTTP request
   │
Middleware (Use{Project}ApiMiddleware): error handler, status code pages, authentication, ...
   │
Routing picks the endpoint
   │
Wire-binding step (generated, WithWireBinding) - path, query string, header, cookie:
   ?severity=LOW  -> handed to the binder as Severity's member name
   ?severity=x    -> 400 naming 'severity', STOP
   │
Parameter binding
   JSON body: System.Text.Json deserializes it with the HTTP JSON options
     "severity": "low" -> EnumWireConverterFactory -> Severity.Low
     "severity": 42    -> EnumWireConverterFactory throws -> 400, STOP
   │
Validation filter: [Required], [Range], ... -> 400 if invalid
   │
Handler (gets a valid model)
   │
Response: the same JSON options and converters, the other way
   Severity.Low -> "low"
```

- On the way in, the converter turns JSON into C# while the body is read. A value it rejects ends the request
  with a 400 before validation and the handler run.
- On the way out, the same converter turns C# back into JSON after the handler.
- A path, query, header or cookie value is text, not JSON, so it never reaches the converter: the generated
  wire-binding step reads it by its value in the specification before the framework binds the parameters.

---

## 🔌 C# client

`TypedClient` and `EndpointPerOperation` generate the same enum types - the files are identical.

### Extensible enum (default)

```csharp
[JsonConverter(typeof(OrderStatusJsonConverter))]
public readonly record struct OrderStatus : IParsable<OrderStatus>
{
    public static class Names
    {
        public const string Pending = "pending";
        public const string InProgress = "in-progress";
        public const string Shipped = "shipped";
    }

    public static OrderStatus Pending { get; } = new(Names.Pending);
    public static OrderStatus InProgress { get; } = new(Names.InProgress);
    public static OrderStatus Shipped { get; } = new(Names.Shipped);

    public static IReadOnlyList<OrderStatus> KnownValues { get; }   // in the specification's order

    public OrderStatus(string value);          // a listed value in another casing becomes the listed one
    public string Value { get; }               // the value on the wire; null only for default(OrderStatus)
    public bool IsKnown { get; }               // whether the specification lists the value

    public static explicit operator OrderStatus(string value);     // (OrderStatus)"cancelled"
    public string ToWireValue();               // = Value
    public override string ToString();         // = Value (not a member name)

    public static OrderStatus Parse(string s);                     // accepts any value
    public static bool TryParse(string? s, out OrderStatus result); // fails only for null
}

public sealed class OrderStatusJsonConverter : JsonConverter<OrderStatus> { ... }
```

(abridged - the members with an `IFormatProvider` are left out; every member is explained in
[What is generated (C#)](Working-with-Extensible-Enums#-what-is-generated-c), and the JSON reading - casing, a JSON
number, a dictionary key - right below it)

```csharp
var orders = await client.ListOrdersAsync(
    new ListOrdersParameters(Status: OrderStatus.InProgress), cancellationToken);

foreach (var order in orders)
{
    if (order.Status == OrderStatus.Shipped) { ... }

    if (!order.Status.IsKnown)
    {
        // A status the server added after this client was built: shown as it is, not an exception
        logger.LogInformation("Order {Id} has status {Status}", order.Id, order.Status);
    }
}
```

The conversion from `string` is **explicit**: write `new OrderStatus(text)` or `(OrderStatus)text`. An inline enum
is the same struct, named after its owner (`ListOrdersParametersSortOrder`). Integer enums stay C# enums - a C#
enum already holds any number (`(Priority)7`), so an unknown number is read without an exception.

Using it day to day - `switch`, `KnownValues`, `IsKnown`, `default` and `null`, tests:
[Using it (C#)](Working-with-Extensible-Enums#️-using-it-c).

### Classic C# enum (`"extensibleEnums": false`)

```json
{
  "generationMode": "TypedClient",
  "extensibleEnums": false
}
```

The client then generates a C# `enum` with `ToWireValue()`, like the server's (see [What is generated](#what-is-generated)).
A value the client does not know fails the **whole response**: a `JsonException`, which the EndpointPerOperation
client passes on as `RestClientDeserializationException`. Every place to switch it off:
[Turning it off](Working-with-Extensible-Enums#-turning-it-off).

### The producer decides

The setting lives in the marker of the project that **generates** the client. When that project is published as a
NuGet package, its choice applies to every application that uses the package - the consumers cannot switch it.
Turning it off for a package means every consumer breaks again on the day the server adds a value.

`"readEnumMemberNames": true` in the client marker also reads the C# member name from a response (`InProgress` for
`in-progress`), for a server still on 2.x.

---

## 🟦 TypeScript client

### Open union (default)

```ts
/** Where an order is. */
export type OrderStatus = 'pending' | 'in-progress' | 'shipped' | (string & {});

/** Whether the value is one of the OrderStatus values this client knows - a server may send one added since. */
export function isKnownOrderStatus(value: OrderStatus | null | undefined): value is 'pending' | 'in-progress' | 'shipped' {
  return value != null && (['pending', 'in-progress', 'shipped'] as readonly string[]).includes(value);
}
```

`(string & {})` keeps the listed values in autocomplete (`| string` would swallow them), while any other string
type-checks. Every component enum gets its `isKnown{Enum}` guard; an inline enum on a parameter or a property is an
open union too (`sortOrder?: 'ascending' | 'descending' | (string & {})`) but has no guard.

```ts
const label: Record<OrderStatus, string> = { pending: 'Pending', 'in-progress': 'In progress', shipped: 'Shipped' };

function statusLabel(status: OrderStatus): string {
  return isKnownOrderStatus(status) ? label[status] : status;   // a new status is shown as it is
}

switch (order.status) {
  case 'pending': ...; break;
  case 'shipped': ...; break;
  default: ...;   // required: a value the server added later ends up here
}
```

A `never` exhaustiveness check in `default` no longer compiles, and `label[status]` is `undefined` at run time for an
unknown value without `tsc` saying so - use the guard, or a `??` fallback. `noUncheckedIndexedAccess` in
`tsconfig.json` makes such a lookup `string | undefined`. What changed from v2 for TypeScript code:
[TypeScript](Working-with-Extensible-Enums#-typescript).

### The options

| Flags | Enum type | Zod schema (`--zod`) |
|---|---|---|
| default | `'a' \| 'b' \| (string & {})` + `isKnown{Enum}` | `z.union([z.enum(['a', 'b']), z.string()])` |
| `--no-extensible-enums` | `'a' \| 'b'` | `z.enum(['a', 'b'])` |
| `--enum-style Enum` | `export enum OrderStatus { Pending = 'pending', Shipped = 'shipped', ... }` - always closed | as for the Union style |
| `--enum-runtime-values` (Union only) | adds `export const OrderStatusValues = ['pending', 'in-progress', 'shipped'] as const;` | - |

```bash
atc-rest-api-gen generate client-typescript -s orders.yaml -o ./src/api --enum-runtime-values --zod
```

- An **integer enum** is a number union (`1 | 2 | 3`), closed even by default; its Zod schema is open
  (`z.union([z.literal(1), z.literal(2), z.literal(3), z.number()])`) unless `--no-extensible-enums`.
- `--enum-style Enum` closes the component enum types only. Inline enums and the Zod schemas still follow
  `--no-extensible-enums`.
- The plain Fetch and Axios clients do not validate enums at run time; what changes is the type, which now says what
  can actually arrive. With `--zod-runtime-validate`, a closed schema turns a response with an unknown value into
  a `schemaMismatch`.

More on the TypeScript enum styles: [Enum Styles](Working-with-TypeScript-Client#-enum-styles).

---

## 📊 Analyzer rules

| Rule | Severity | What it reports |
|---|---|---|
| [ATC_API_CLT003](Analyzer-Rules#atc_api_clt003) | ⚠️ Warning | `Enum.TryParse<T>`, `Enum.Parse<T>`, `Enum.IsDefined(typeof(T), …)`, `Enum.GetValues(typeof(T))`, … on an extensible enum. They compile (the constraint is only `struct`) and throw `ArgumentException` at run time. The message says what to write instead |
| [ATC_API_CLT004](Analyzer-Rules#atc_api_clt004) | 💡 Off by default | An extensible enum compared with one listed value (`status != OrderStatus.Shipped`). A value the specification adds later is "not Shipped" there (see [Handle a value you do not know](Working-with-Extensible-Enums#handle-a-value-you-do-not-know-isknown)). A condition that also reads `IsKnown` is not reported |
| [ATC_API_NAM005](Analyzer-Rules) | ⚠️ Warning | An enum value that is not PascalCase or UPPER_SNAKE_CASE, or one other casing used throughout the document (Strict) |
| [ATC_API_SCH008](Analyzer-Rules) | ⚠️ Warning | An enum name not in the expected casing (Strict) |
| [ATC_API_SCH026](Analyzer-Rules) | ⚠️ Warning | An enum lists a value twice - it is generated once |
| [ATC_API_GEN023](Analyzer-Rules) | ℹ️ Info | `readEnumMemberNames` is on - remove it once no 2.x peer is left |

Both client rules find an extensible enum by its shape, so they also check a server's enums when its marker sets
`"extensibleEnums": true`. They run in a project that references the generator package; a project that only uses a
packaged client adds `<PackageReference Include="Atc.Rest.Api.SourceGenerator" ... PrivateAssets="all" />` to get
them. To review every comparison once, turn CLT004 on as a warning:

```ini
# .editorconfig
[*.cs]
dotnet_diagnostic.ATC_API_CLT004.severity = warning
```

---

## ⚖️ Extensible enums vs classic enums

### What each is

- A **classic enum** is a C# `enum`: a closed list of named numbers, fixed when the code is compiled. The generated
  converter maps each member to its value on the wire.
- An **extensible enum** is a `readonly record struct` around the value on the wire. The listed values are static
  members (`JobStatus.Completed`) and constants (`JobStatus.Names.Completed`); any other value is kept as it was sent,
  with `IsKnown` false.

### Why extensible enums exist

An enum in an API is a list the **server owns and keeps growing**. A client is compiled against the list as it was
on the day it was built. Say the server adds `cancelled` to `JobStatus`:

```json
[
  { "id": "j-1", "status": "completed" },
  { "id": "j-2", "status": "cancelled" }
]
```

- With a **classic enum**, the client cannot hold `cancelled`: `System.Text.Json` throws a `JsonException` and the
  **whole response** fails - not one field, all the jobs. A stream (`IAsyncEnumerable<T>`) breaks halfway. The
  usual workarounds (an `Unknown` member, a converter that maps unknown values to a default) lose the value that
  was sent, or silently turn it into the wrong one.
- With an **extensible enum**, the response reads, `j-2` has `status.Value == "cancelled"` and
  `status.IsKnown == false`, and the application decides what an unknown value means.

So adding a value on the server stops being a breaking change for clients that are already deployed. The full
reasoning: [Why: the problem with a plain enum in a client](Working-with-Extensible-Enums#-why-the-problem-with-a-plain-enum-in-a-client);
why it is a struct and not an `Unknown` member: [FAQ](Working-with-Extensible-Enums#-faq).

### Pros and cons

**Classic enum**

| ✅ Pros | ❌ Cons |
|---|---|
| `case JobStatus.Completed:` and `is JobStatus.A or JobStatus.B` work directly | A value the server adds later fails the **whole response** (a `JsonException`) |
| The compiler can warn about a `switch` that misses a member | Adding a value forces every client to be rebuilt and released first |
| `Enum.GetValues`, `Enum.TryParse`, `(int)x`, `[InlineData(JobStatus.Completed)]` | Nothing in the type says a value can be unknown |
| `default` is the first member | `ToString()` is the member name, not the wire value |

**Extensible enum**

| ✅ Pros | ❌ Cons |
|---|---|
| A new value is read; the rest of the response is intact | A `switch` needs `.Value` and `Names` constants, and a `default` arm |
| `IsKnown` says whether the value is listed; the value is kept, logged, sent back unchanged | `Enum.*` methods compile and throw at run time (ATC_API_CLT003 reports them) |
| The same JSON on the wire; also a dictionary key, a path, a query and a header value | No numeric value, no constant for an attribute argument |
| `KnownValues` for drop-downs, validation and tests | `x != JobStatus.Completed` is also true for every value added later (ATC_API_CLT004 finds them) |
| `ToString()` is the wire value | `default(JobStatus)` has no value (`IsKnown` false) - see [Default and null](Working-with-Extensible-Enums#default-and-null) |

### Before and after

*Before* is code written for a classic enum, *after* the same code for the extensible enum. A change the compiler
finds is marked with its error.

**`switch` statement** (CS9135 - `JobStatus.Completed` is no constant):

```csharp
// Before
switch (job.Status)
{
    case JobStatus.Completed: Archive(job); break;
    case JobStatus.Failed: Retry(job); break;
}

// After: switch on the value, with the constants in Names - and say what an unknown value means
switch (job.Status.Value)
{
    case JobStatus.Names.Completed: Archive(job); break;
    case JobStatus.Names.Failed: Retry(job); break;
    default: Wait(job); break;   // a status this client does not know yet
}
```

**`switch` expression:**

```csharp
// Before
var colour = job.Status switch { JobStatus.Completed => "green", JobStatus.Failed => "red", _ => "grey" };

// After
var colour = job.Status.Value switch
{
    JobStatus.Names.Completed => "green",
    JobStatus.Names.Failed => "red",
    _ => "grey",
};
```

**An optional property** is a `JobStatus?` - switch on `?.Value` (`.Value` of a `Nullable<T>` is the struct, not the
string):

```csharp
switch (job.PreviousStatus?.Value)
{
    case JobStatus.Names.Completed: ...; break;
    case null: ...; break;       // not in the response
    default: ...; break;         // unknown
}
```

**`is` patterns** (CS9135):

```csharp
// Before
if (job.Status is JobStatus.Completed) { ... }
if (job.Status is JobStatus.Completed or JobStatus.Failed) { ... }

// After
if (job.Status == JobStatus.Completed) { ... }
if (job.Status.Value is JobStatus.Names.Completed or JobStatus.Names.Failed) { ... }
```

**Parsing a string** (`Enum.TryParse<JobStatus>` compiles and throws - ATC_API_CLT003):

```csharp
// Before
var status = Enum.TryParse<JobStatus>(text, ignoreCase: true, out var parsed) ? parsed : JobStatus.Pending;
var isListed = Enum.IsDefined(typeof(JobStatus), text);

// After: the constructor takes any value (a listed one in any casing) - KnownOr keeps the fallback
var status = new JobStatus(text).KnownOr(JobStatus.Pending);
var isListed = new JobStatus(text).IsKnown;
```

`KnownOr` is generated from 3.5.0; before that, write
`new JobStatus(text) is { IsKnown: true } listed ? listed : JobStatus.Pending`.

Do not swap in `JobStatus.TryParse` one for one: it accepts every value, so the fallback would never run.

**Mapping to an enum of your own** (compiles and goes wrong - `ToString()` is now the wire value):

```csharp
// Before: ToString() gave the member name, "InProgress"
var mine = Enum.TryParse<MyJobState>(job.Status.ToString(), out var parsed) ? parsed : MyJobState.Unknown;

// After: Value is the wire value, "in-progress" - Atc 4.6.0 or later maps it by
// [EnumMember(Value = "in-progress")] on MyJobState.InProgress, and does not read "1" as a member's value
var mine = job.Status.Value.ToEnumByWireValueOrDefault(MyJobState.Unknown);

// After, without Atc
var mine = job.Status.Value switch
{
    JobStatus.Names.InProgress => MyJobState.InProgress,
    JobStatus.Names.Completed => MyJobState.Completed,
    _ => MyJobState.Unknown,
};
```

When the wire values are written like your members, `ToEnumByNameOrDefault` (Atc 4.5.0 or later) maps by name. More,
with a test that keeps the two enums in step:
[Back to an enum of your own](Working-with-Extensible-Enums#back-to-an-enum-of-your-own).

**Listing the values** (`Enum.GetValues<T>()` - CS0315):

```csharp
// Before
foreach (var status in Enum.GetValues<JobStatus>()) { ... }
var names = Enum.GetNames<JobStatus>();

// After
foreach (var status in JobStatus.KnownValues) { ... }
var names = JobStatus.KnownValues.Select(s => s.Value);   // the wire values
```

**Test data** (`[InlineData(JobStatus.Completed)]` - CS0182, an attribute argument must be a constant):

```csharp
// Before
[Theory]
[InlineData(JobStatus.Completed)]
[InlineData(JobStatus.Failed)]
public void Has_a_colour(JobStatus status) { ... }

// After
public static TheoryData<JobStatus> AllStatuses => [.. JobStatus.KnownValues];

[Theory]
[MemberData(nameof(AllStatuses))]
public void Has_a_colour(JobStatus status) { ... }

[Fact]
public void An_unknown_status_is_grey()
    => Assert.Equal("grey", ColourOf(new JobStatus("cancelled")));   // replaces (JobStatus)999
```

**A generic helper** constrained to `Enum` (CS0315):

```csharp
// Before
static string Label<T>(T value) where T : struct, Enum => value.ToString();

// After: relax the constraint - the struct implements IParsable<T>, if the helper also parses
static string Label<T>(T value) where T : struct => value.ToString() ?? string.Empty;
static T Read<T>(string text) where T : struct, IParsable<T> => T.Parse(text, null);
```

**Casting to and from `int`** (CS0030): an extensible enum has no number. Store and send the wire value
(`status.Value`), or map it yourself where a number is needed:

```csharp
// Before
var code = (int)job.Status;
var status = (JobStatus)code;

// After
var code = job.Status.Value switch
{
    JobStatus.Names.Pending => 0,
    JobStatus.Names.Completed => 1,
    JobStatus.Names.Failed => 2,
    _ => -1,
};
```

**What does not change:** `==`, `!=`, assigning `JobStatus.Completed`, passing it to a client method,
`ToWireValue()`, `JobStatus?` for an optional value, and the JSON. What changes **without a compiler error**:
`ToString()` gives the wire value (`in-progress`) instead of the member name (`InProgress`), `default` has no value,
and `x != JobStatus.Completed` is true for every value added later - check `IsKnown` in the same condition
(`x.IsKnown && x != JobStatus.Completed`) or turn on ATC_API_CLT004 to find them. The complete table, with the
Showcase Blazor app as a worked example: [Migrating from v2](Working-with-Extensible-Enums#️-migrating-from-v2).

---

## 🧭 When to use which

| Situation | Choose |
|---|---|
| A client of an API whose server can add values (the usual case) | **Extensible** - the default |
| A client published as a package that other applications use | **Extensible** - you decide for all of them, and a new value must not break them |
| A client and server released together, from one specification, always | Either - classic gives exhaustive `switch` checks, extensible costs little and survives a skipped release |
| A server that owns the list | **Classic** - the default; a value it does not know is the caller's mistake (a 400) |
| A server that passes values through (a gateway), or whose values come from a catalogue that grows faster than the specification | **Extensible** - `"extensibleEnums": true` in the server marker ([Opting a server in](Working-with-Extensible-Enums#opting-a-server-in)) |
| An integer enum | Classic either way - a C# enum already holds any number |
| A TypeScript app | **Open union** - the default; `--no-extensible-enums` only when the server can never add a value |
| A TypeScript app that wants `OrderStatus.Pending` syntax | `--enum-style Enum` - it is closed, so a new value is typed wrongly; prefer `--enum-runtime-values` for drop-downs |

When in doubt, keep the defaults: strict on the server, tolerant in the clients - **be strict in what you accept
from callers, tolerant in what you read from a server you do not control.**

See also [[Working with Extensible Enums]], [[Working with C# Client|Working-with-CSharp-Client]],
[[Working with TypeScript Client]], [[Marker Files]], [[Analyzer Rules]] and [[Upgrading to v3]].
