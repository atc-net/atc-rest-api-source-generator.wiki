# 🧩 Working with Extensible Enums

From **v3**, the generated **clients** treat string enums as *extensible*: a value the specification does not list
is kept, not rejected. In C# a string enum is a small `readonly record struct` over the value on the wire instead
of a C# `enum`; in TypeScript a union keeps its literals but also accepts any string. **Servers keep strict C#
enums** - unless their marker sets `"extensibleEnums": true` (see [below](#️-servers-keep-strict-enums)).

> 💡 An overview of the enums of every target - server, C# clients, TypeScript client - with every setting and when to
> choose an extensible or a classic enum: [[Working with Enums]].

The short version:

```csharp
// Known values work as before
if (device.Status == DeviceStatus.Online) { … }

// A value the server added after this client was built no longer fails the response
if (!device.Status.IsKnown)
{
    logger.LogInformation("Device {Id} has a status this app does not know yet: {Status}", device.Id, device.Status);
}
```

## 📑 Contents

- [❓ Why: the problem with a plain enum in a client](#-why-the-problem-with-a-plain-enum-in-a-client)
- [🧱 What is generated (C#)](#-what-is-generated-c)
- [🛠️ Using it (C#)](#️-using-it-c)
- [🟦 TypeScript](#-typescript)
- [🖥️ Servers keep strict enums](#️-servers-keep-strict-enums)
- [🔢 Integer enums](#-integer-enums)
- [🔧 Turning it off](#-turning-it-off)
- [⬆️ Migrating from v2](#️-migrating-from-v2)
- [❔ FAQ](#-faq)

---

## ❓ Why: the problem with a plain enum in a client

An enum in an API is a list **the server owns and keeps growing**. A client is compiled against the list as it was
on the day it was built. A C# `enum` is closed - it can only hold the values it was compiled with - so the day the
server adds a value, every client that has not been rebuilt meets a value it cannot represent.

Take a Contoso fleet API whose specification has:

```yaml
DeviceStatus:
  type: string
  enum: [online, offline, in-maintenance]
```

A v2 client was built with:

```csharp
public enum DeviceStatus { Online, Offline, InMaintenance }
```

Then the Contoso team ships a new server version that also sends `rebooting`:

```json
[
  { "id": "d-1", "status": "online" },
  { "id": "d-2", "status": "rebooting" },
  …48 more devices…
]
```

What happens in the v2 client:

- **The whole response fails, not just the field.** `System.Text.Json` throws a `JsonException` while reading the
  body (the EndpointPerOperation client passes it on as `RestClientDeserializationException`), so the caller gets an error instead of the 50 devices it asked for - because *one* of them has a new
  status. A stream (`IAsyncEnumerable<T>`) breaks halfway through.
- **It happens in production, not in the build.** Nothing fails when the server ships; the clients break the moment
  the first new value is actually returned - often in an application nobody touched.
- **Adding a value becomes a breaking change.** Every client has to be rebuilt and released *before* the server may
  send the new value, so a backwards-compatible change forces lock-step releases.
- The usual workarounds - an `Unknown` member the server must remember to send, or a hand-written converter per
  enum - are manual, easy to forget, and lose the value that was actually sent.

The extensible enum keeps the value instead: known values work exactly as before, a new value arrives as
`status.Value == "rebooting"` with `status.IsKnown == false`, the rest of the response is intact, and the
application decides what an unknown value means (show it as it is, skip it, retry later). Adding a value on the
server is a non-breaking change again - which is how most API guidelines treat it, and why the Azure .NET SDKs use
the same shape for their *extensible enums*. The trade-offs side by side, and which to choose when:
[Extensible enums vs classic enums](Working-with-Enums#️-extensible-enums-vs-classic-enums) and
[When to use which](Working-with-Enums#-when-to-use-which).

---

## 🧱 What is generated (C#)

For the `DeviceStatus` schema above, every generated C# client (`TypedClient` and `EndpointPerOperation`) gets:

```csharp
/// <summary>
/// Where a device is in its life.
/// </summary>
[JsonConverter(typeof(DeviceStatusJsonConverter))]
public readonly record struct DeviceStatus : IParsable<DeviceStatus>
{
    public static class Names
    {
        public const string Online = "online";
        public const string Offline = "offline";
        public const string InMaintenance = "in-maintenance";
    }

    public static DeviceStatus Online { get; } = new(Names.Online);
    public static DeviceStatus Offline { get; } = new(Names.Offline);
    public static DeviceStatus InMaintenance { get; } = new(Names.InMaintenance);

    public static IReadOnlyList<DeviceStatus> KnownValues { get; } = new[] { Online, Offline, InMaintenance };

    public DeviceStatus(string value) { … }      // a listed value in another casing becomes the listed one

    public string Value { get; }                 // the value on the wire
    public bool IsKnown { get; }                 // true for a value the specification lists
    public DeviceStatus KnownOr(DeviceStatus fallback);   // the value if listed, else the fallback

    public static explicit operator DeviceStatus(string value);   // (DeviceStatus)"rebooting"
    public string ToWireValue();                 // = Value
    public override string ToString();           // = Value

    public static DeviceStatus Parse(string s);
    public static bool TryParse(string? s, out DeviceStatus result);
    // plus the IParsable<T> overloads with an IFormatProvider
}

public sealed class DeviceStatusJsonConverter : JsonConverter<DeviceStatus> { … }

public static class DeviceStatusExtensions
{
    public static string? ToWireValue(this DeviceStatus? value);
    public static DeviceStatus KnownOr(this DeviceStatus? value, DeviceStatus fallback);   // absent: the fallback
}
```

| Member | What it is |
|---|---|
| `DeviceStatus.Online` | A listed value - use it like an enum member: compare, assign, pass |
| `DeviceStatus.Names.Online` | The same value as a `const string` - for `switch` and `case`, which need constants |
| `KnownValues` | Every listed value, in the specification's order - for drop-downs, validation, tests |
| `Value` | The value as it is on the wire (`"in-maintenance"`); `null` only for `default(DeviceStatus)` |
| `IsKnown` | Whether the value is one the specification lists |
| `KnownOr(fallback)` | The value when the specification lists it, otherwise the fallback - also for `default` and, on a `DeviceStatus?`, for no value. From 3.5.0 |
| `ToString()` / `ToWireValue()` | The value on the wire (empty for `default`) |
| explicit conversion from `string`, `Parse`, `TryParse` | Accept **any** value; `IsKnown` tells you whether it is listed. `TryParse` fails only for `null` |

On the wire it is the plain JSON string, also as a dictionary key (`Dictionary<DeviceStatus, int>` reads and writes
`{"online": 3}`). Reading is case-insensitive for the listed values, as `JsonStringEnumConverter` was: `"ONLINE"` is
read as `DeviceStatus.Online` and written back as `"online"`. A casing two listed values share (`ACTIVE` when the
specification lists `active` and `Active`) names neither and is kept as it was sent. An unknown value is kept exactly as it was sent and
written back unchanged. A JSON **number** - what a C# server writes for an enum when its host registers no string
converter - is read as the listed value at that position (`1` is `DeviceStatus.Offline`, as a C# enum read it), and
any other number is kept as an unknown value (`"99"`). Path, query, header, cookie and form values, and XML, use the same value.

The generated struct is the same for an inline enum (a `type: string, enum: […]` on a property or a parameter) - it
is named after its owner, as before (`ListDevicesParametersSortOrder`). How a value becomes a member name (`in-progress`
→ `InProgress`, `""` → `Empty`): [Wire names and C# member names](Working-with-Enums#wire-names-and-c-member-names).

---

## 🛠️ Using it (C#)

### Compare and assign - unchanged

```csharp
if (device.Status == DeviceStatus.Online) { … }

var request = new UpdateDeviceRequest(Status: DeviceStatus.InMaintenance);

var devices = await client.ListDevicesAsync(status: DeviceStatus.Offline, cancellationToken);
```

### `switch`: on `.Value`, with `Names`

A `case` needs a constant, and `DeviceStatus.Online` is a static property - so switch on the value and use the
constants in `Names`:

```csharp
var colour = device.Status.Value switch
{
    DeviceStatus.Names.Online => "green",
    DeviceStatus.Names.Offline => "grey",
    DeviceStatus.Names.InMaintenance => "orange",
    _ => "blue",                       // a status this app does not know yet
};
```

For a nullable value - an optional property is one - switch on `status?.Value`: `status.Value` is
`Nullable<DeviceStatus>.Value`, the struct, not the wire string, and does not compile in a `case`. The `_` arm is not optional any more: it is where a value the
server added later ends up - which is exactly the case the compiler could not warn you about with a C# enum.

### List the values: `KnownValues`

```razor
<MudSelect T="DeviceStatus" @bind-Value="filter" Label="Status">
    @foreach (var status in DeviceStatus.KnownValues)
    {
        <MudSelectItem Value="@status">@status</MudSelectItem>
    }
</MudSelect>
```

### Handle a value you do not know: `IsKnown`

```csharp
foreach (var device in devices)
{
    if (!device.Status.IsKnown)
    {
        // Show it as it is, log it, skip it - or treat it as "try again later"
        logger.LogInformation("Unknown status {Status} on {DeviceId}", device.Status, device.Id);
    }
}
```

Where a value you do not know should become one you choose - a value read from text, a file or another system -
`KnownOr` keeps a listed value and gives the fallback for any other (from 3.5.0). `default` and, on a
`DeviceStatus?`, no value give the fallback too:

```csharp
var status = new DeviceStatus(text).KnownOr(DeviceStatus.Offline);
var previous = device.PreviousStatus.KnownOr(DeviceStatus.Offline);   // an optional property
```

Think about the places where a fallback used to be implicit. A `!= DeviceStatus.Online` check is now also true for
`rebooting`, so code like `if (status != Online) MarkAsBroken()` compiles unchanged and turns every value a server
adds later into "broken" - for good, if the decision is stored. Treat an unknown value as *not decided yet*, not as
*not Online*: check `IsKnown` first, then skip it, try again later or show it as it is. The compiler cannot find these
places; read the `==` and `!=` checks against one member. More before-and-after code (`switch`, `is` patterns,
parsing, generic helpers, `int` casts): [Before and after](Working-with-Enums#before-and-after).

### Create a value: from a string, from another enum

```csharp
var status = (DeviceStatus)"rebooting";                  // written out - any value
var parsed = DeviceStatus.Parse(input);                  // the same
var fromServer = new DeviceStatus(serverStatus.ToWireValue());   // from a generated server enum
var fromMine = new DeviceStatus(mine.ToString());        // from an enum of your own, named like the values
```

From a generated server enum, use `ToWireValue()`: it gives the value on the wire (`in-maintenance`). `ToString()`
gives the C# member name (`InMaintenance`), so every value the specification does not write like its member would
become an unknown value. An enum of your own has no `ToWireValue()`: `ToString()` works when its members are named
like the specification's values (`Online` for `online` - a listed value in another casing is taken as the listed
one); otherwise map it with a small `switch`.

### Back to an enum of your own

`status.Value` is the value on the wire. Map it onto your own enum with Atc's string helpers (Atc 4.6.0 or later;
`ToEnumByNameOrDefault` is in 4.5.0 already). The generated client needs no Atc, so this is a reference of your own.
Pass the member that a value your enum does not have falls back to:

```csharp
var byName = status.Value.ToEnumByNameOrDefault(Mine.Unknown);            // "online" → Mine.Online
var byWireValue = status.Value.ToEnumByWireValueOrDefault(Mine.Unknown);  // "in-maintenance" → Mine.InMaintenance

public enum Mine
{
    Unknown,
    Online,
    [EnumMember(Value = "in-maintenance")]   // or [JsonStringEnumMemberName("in-maintenance")]
    InMaintenance,
}
```

- `ToEnumByNameOrDefault` matches a member name: use it when the specification's values are written like your
  members. `ToEnumByWireValueOrDefault` matches the `[JsonStringEnumMemberName]` or `[EnumMember]` value, and the
  member name too.
- Neither reads a number as the member with that value: `"3"` gives the fallback (unless a member's wire value is
  `"3"`). `Enum.TryParse<Mine>("3", …)` gives whichever member has the value 3, and `Enum.IsDefined` lets it
  through.
- Case is ignored by default; pass `ignoreCase: false` for an exact match. An exact match wins, and a text that
  matches members with different values only when case is ignored gives the fallback.
- When your enum has no member to fall back to, `TryParseEnumByName` and `TryParseEnumByWireValue` return `false`
  instead.

Without Atc, switch over the `Names` constants. The compiler checks each name, and a value the server adds later
reaches the `default` arm:

```csharp
var mine = status.Value switch
{
    DeviceStatus.Names.Online => Mine.Online,
    DeviceStatus.Names.InMaintenance => Mine.InMaintenance,
    _ => Mine.Unknown,
};
```

A server's enums are C# enums ([Servers keep strict enums](#️-servers-keep-strict-enums)). Map one onto your own
with `serverStatus.MapTo(Mine.Unknown)`, which also matches by name (with Atc 4.5.0, write
`MapTo<Mine>(Mine.Unknown)`). To check that the two enums stay in step, see [Tests](#tests).

### Default and null

- `default(DeviceStatus)` has no value: `Value` is `null`, `ToString()` is `""`, `IsKnown` is `false`, and it is
  written as JSON `null`. A C# enum's default was its first member. The client only produces it for a property
  that is missing from a response, or `null` in it.
- `DeviceStatus? x = null` is a nullable struct, as before.
- `new DeviceStatus(null!)` and `(DeviceStatus)(string)null!` throw `ArgumentNullException`. The conversion from a
  string is explicit, so a `null` never turns into one by accident: `condition ? null : DeviceStatus.Online` is a
  `DeviceStatus?` that is `null` (an implicit conversion took the `null` for a string and threw).
- An optional enum property is a `DeviceStatus?` (a `Nullable<DeviceStatus>`), like every optional property. When the
  response leaves it out, `x.Status.ToString()` is `""`; v2's property was a non-nullable enum, whose missing value
  was the first member, so it gave that member's name. An extension method on `this DeviceStatus value` cannot be
  called on a `DeviceStatus?` (an extension receiver takes no nullable conversion) - call it after a
  pattern (`if (x.Status is { } status) { status.Describe(); }`), or write it for `DeviceStatus?`. It changes back when the property becomes `required`.
- `Enum.TryParse<DeviceStatus>`, `Enum.Parse<DeviceStatus>` and `Enum.IsDefined` **compile** - their constraint is
  only `struct` - and throw `ArgumentException` ("Type provided must be an Enum") at run time;
  [ATC_API_CLT003](Analyzer-Rules#atc_api_clt003) reports each call (in a project that references the generator -
  see [Migrating from v2](#️-migrating-from-v2)). Keep a fallback for an unlisted value with `KnownOr`:
  `new DeviceStatus(s).KnownOr(DeviceStatus.Offline)` (before 3.5.0:
  `new DeviceStatus(s) is { IsKnown: true } status ? status : DeviceStatus.Offline`). Do not swap in
  `DeviceStatus.TryParse` one for one - it accepts every value, an unlisted one too, so the fallback would never run.
  `Enum.IsDefined` becomes `new DeviceStatus(s).IsKnown`.
- `status != DeviceStatus.Online` compiles unchanged, and a value the specification adds later is "not Online"
  there - for good, if the code stores the outcome. Treat an unknown value as *not decided yet*, not as *not X*:
  check `IsKnown` in the same condition (`status.IsKnown && status != DeviceStatus.Online`), or `switch` with a
  `default` that says what to do. [ATC_API_CLT004](Analyzer-Rules#atc_api_clt004) (off by default) lists every
  comparison with one listed value, to go through them once.
- Back to an enum of your own: not with `Enum.TryParse<Mine>(status.Value, …)`, which also takes a number (`"3"`
  gives the member with the value 3, and `Enum.IsDefined` lets it through) - see
  [Back to an enum of your own](#back-to-an-enum-of-your-own).

### Tests

A struct cannot be an attribute argument, so `[InlineData(DeviceStatus.Online)]` does not compile (CS0182, an
attribute argument must be a constant). Use the wire string (`[InlineData("online")]`, converted in the test) or
`MemberData` with a `TheoryData<DeviceStatus>`:

```csharp
public static TheoryData<DeviceStatus> AllStatuses => [.. DeviceStatus.KnownValues];

[Theory]
[MemberData(nameof(AllStatuses))]
public void Every_status_has_a_colour(DeviceStatus status) { … }

[Fact]
public void An_unknown_status_is_shown_as_it_is()
    => Assert.Equal("blue", ColourOf(new DeviceStatus("rebooting")));
```

`new DeviceStatus("rebooting")` replaces `(DeviceStatus)999` - and is a value a server can actually send. Give the
unknown value to code that handles the type: an unknown `DeviceStatus` passed to a converter that has no branch for
`DeviceStatus` at all ends in its default branch and passes for the wrong reason.

When you map onto an [enum of your own](#back-to-an-enum-of-your-own), a test can check that every listed value has
a member there, so no listed value takes the fallback by mistake (Atc 4.6.0 or later):

```csharp
[Fact]
public void Every_listed_status_has_a_member_of_ours()
    => Assert.Empty(EnumHelper.GetWireValueDifferences<DeviceStatus, Mine>(DeviceStatus.KnownValues).OnlyInSource);
```

`GetWireValueDifferences` matches as `ToEnumByWireValueOrDefault` does. For a `ToEnumByNameOrDefault` mapping, use
`EnumHelper.GetNameDifferences` with the same arguments, and pass `ignoreCase: false` to the check when the mapping
does. `OnlyInSource` lists the values that would fall back; `OnlyInTarget` lists your members that no value maps to,
such as `Unknown`. The test fails when an updated client lists a new value - the moment to decide where it goes.

---

## 🟦 TypeScript

The TypeScript client (`atc-rest-api-gen generate client-typescript`) opens its union types the same way:

```ts
// v2
export type DeviceStatus = 'online' | 'offline' | 'in-maintenance';

// v3
export type DeviceStatus = 'online' | 'offline' | 'in-maintenance' | (string & {});
```

`(string & {})` keeps the listed values in autocomplete (a plain `| string` would swallow them), while any other
string type-checks. With `--zod`, the schema accepts any string too:

```ts
// v2: a value the server adds later fails the whole call with a parseError
export const DeviceStatusSchema = z.enum(['online', 'offline', 'in-maintenance']);

// v3
export const DeviceStatusSchema = z.union([z.enum(['online', 'offline', 'in-maintenance']), z.string()]);
```

What it means for your code:

- A `switch` needs a `default` - or a function that returns from each `case` is typed `… | undefined`. A `never`
  check in `default` (`const unreachable: never = status`) no longer compiles: handle the unknown value there.
- A lookup table typed `Record<DeviceStatus, Colour>` still requires every listed key, but `table[status]` is typed
  `Colour` and is `undefined` at run time for an unknown value - `tsc` does not say so. Check
  `isKnownDeviceStatus(status)` first (every component enum has its `isKnown{Enum}` guard, which narrows to the listed
  values), or add a fallback: `table[status] ?? table.offline`. `noUncheckedIndexedAccess` in `tsconfig.json` types
  the lookup `Colour | undefined`, so a missing fallback no longer compiles.
- An inline enum on a parameter (`sortOrder: { type: string, enum: [ascending, descending] }`) is open the same way
  (`sortOrder?: 'ascending' | 'descending' | (string & {})`), so a value read from a response can be passed back as
  a filter. (The Showcase React apps hit exactly this: a `UserRole` from a user passed to the `role` query filter.)
- `--enum-runtime-values` (`DeviceStatusValues`) is unchanged - use it for drop-downs.
- `--enum-style Enum` generates TypeScript `enum` declarations, which cannot be opened; they are unchanged.
- The plain Fetch and Axios clients never validated enums at run time, so the change there is in the types: they now
  say what can actually arrive.

Every TypeScript enum flag and what each one generates (integer enums, `--zod-runtime-validate`):
[TypeScript client](Working-with-Enums#-typescript-client).

---

## 🖥️ Servers keep strict enums

The server contracts keep C# `enum` types. From v3 a server's string enum also carries its string converter, so it is
written as its value (`"Running"`) even in a host that registers no `JsonStringEnumConverter` (v2 wrote the member's
number there unless a value needed `[EnumMember]`); a converter the host registers still decides. A server is always built from the current specification, so it
knows every value - and a value it does not know in a request is an error the client should hear about (a 400 with
a validation message), not something to store. A listed value in another casing is not unknown: the server reads
`OUTOFSTOCK` as `outOfStock` everywhere a value arrives (see
[Any casing on the way in](Working-with-OpenAPI#-any-casing-on-the-way-in)). The asymmetry is deliberate: **be strict in what you accept from
callers, tolerant in what you read from a server you do not control.** What a server generates for an enum, in a body
and in each kind of parameter, and what it answers to a value it does not list:
[Server](Working-with-Enums#️-server).

### Opting a server in

Some servers do not own the list: a gateway that passes a device's status on, or an API whose values come from a
catalogue that grows faster than the specification is shipped. Their server marker can make the string enums
extensible too:

```json
{
  "extensibleEnums": true
}
```

The server's string enums are then the same `readonly record struct` the clients have, everywhere a value is read or
written:

- **A request** with a value the specification does not list reaches the handler with `IsKnown` false instead of a
  `400` - in the path, the query (alone, as a list, in a `deepObject`), a header, a cookie, a JSON or XML body and a
  form field (URL-encoded or multipart). A value whose wire form is no C# name (`dark-blue`) arrives as it was sent.
- **A response** can carry any value - in its body and in a typed response header - written as it is.
- A required value that is missing is still a `400`; an integer enum stays a C# enum.

Handler code that switches over the enum uses its constants, as a client does - a `case Status.Active:` on the
member does not compile (it is no constant), and `Enum.*` calls on it throw (`ATC_API_CLT003` says so):

```csharp
switch (parameters.Status.Value)
{
    case DeviceStatus.Names.Online:
        ...
        break;
    default:
        // A value the specification does not list (yet): parameters.Status.IsKnown is false
        break;
}
```

---

## 🔢 Integer enums

Integer enums (`type: integer, enum: [1, 2, 3]`) stay C# enums in the clients too. A C# enum already holds any
number - an unknown `7` is read as `(Level)7` without an exception - so there is nothing to fix there. The TypeScript
client types an integer enum as a closed number union; its Zod schema is open
([The options](Working-with-Enums#the-options)).

---

## 🔧 Turning it off

Extensible enums are on by default. To get C# enums (and closed TypeScript unions) back:

| Where | Setting |
|---|---|
| `.atc-rest-api-client` marker | `"extensibleEnums": false` |
| `ApiGeneratorOptions.json` (CLI, written to the marker) | `"client": { "extensibleEnums": false }` |
| `atc-rest-api-gen generate client` (written to the marker) | `--no-extensible-enums` |
| `atc-rest-api-gen generate client-typescript` | `--no-extensible-enums` |

Every other enum setting - the server marker, `readEnumMemberNames`, `inlineParameterEnums`, the TypeScript flags - is
in [Every enum setting](Working-with-Enums#️-every-enum-setting).

```json
{
  "$schema": "https://raw.githubusercontent.com/atc-net/atc-rest-api-source-generator/main/schemas/atc-rest-api-client.schema.json",
  "generationMode": "EndpointPerOperation",
  "extensibleEnums": false
}
```

With the setting off, the generated code is exactly what v3 generates for enums without this feature, including
`ToWireValue()`. A value the client does not know then fails the **whole response** with a `JsonException` (the
EndpointPerOperation client: `RestClientDeserializationException`), not just the property - also the C# member name a
server built on 2.x writes (`Rtsp` for `rtsp`). For a server still on 2.x, add `"readEnumMemberNames": true`: the
member name is then read as its value, in either kind of enum.

> 💡 The setting belongs to the project that **generates** the client. If you publish a client as a NuGet package,
> your choice applies to every application that uses it - turning it off means a value you add later breaks all of
> them again. Prefer migrating the consuming code.

---

## ⬆️ Migrating from v2

Everything that compares, assigns or passes a value keeps compiling. These patterns need a change:

| v2 (C# enum) | v3 (extensible enum) |
|---|---|
| `x == DeviceStatus.Online`, `Status = DeviceStatus.Online` | unchanged |
| `x.ToWireValue()` | unchanged - the value on the wire |
| `x.ToString()`, `$"{x}"` | **changed, and nothing tells you**: a C# enum gave the member name (`TopLeft`), the extensible enum gives the value on the wire (`topLeft`). They agree only where the specification writes its values as the members are named. Review every place that uses it as a key, compares it or shows it - a drop-down selected by name, a text compared with another source, a label. Compare values instead (`x == Position.TopLeft`), and show a text of your own |
| `Enum.TryParse<Mine>(x.ToString(), …)` onto an enum of your own | **compiles and goes wrong**: it now reads the wire value (`in-maintenance` names no member, so it falls back) and still takes a number. Atc's `x.MapTo(Mine.Unknown)` no longer compiles: it takes an `Enum`. Use `x.Value.ToEnumByWireValueOrDefault(Mine.Unknown)` or a `switch` over `Names` - see [Back to an enum of your own](#back-to-an-enum-of-your-own) |
| `case DeviceStatus.Online:` / `DeviceStatus.Online => …` | `switch (x.Value) { case DeviceStatus.Names.Online: … }` |
| `x is DeviceStatus.Online` / `is DeviceStatus.A or DeviceStatus.B` | `x == DeviceStatus.Online` / `x.Value is DeviceStatus.Names.A or DeviceStatus.Names.B` |
| `Enum.GetValues<DeviceStatus>()` / `Enum.GetNames<…>()` | `DeviceStatus.KnownValues` / `DeviceStatus.KnownValues.Select(v => v.Value)` |
| `Enum.TryParse<DeviceStatus>(s, out var v)` - **compiles, throws at run time**; the build reports it, [ATC_API_CLT003](Analyzer-Rules#atc_api_clt003) | `new DeviceStatus(s).KnownOr(fallback)` (before 3.5.0: `new DeviceStatus(s) is { IsKnown: true } v ? v : fallback`) - `DeviceStatus.TryParse` accepts every value, so it keeps no fallback for an unlisted one |
| `Enum.IsDefined(typeof(DeviceStatus), s)` | `new DeviceStatus(s).IsKnown` |
| `x.Status.ToString()` of an optional property the response left out | `""` (the property is `DeviceStatus?`; v2 gave the first member's name) |
| an extension method on `this DeviceStatus` called on an optional property | it takes no `DeviceStatus?`: `if (x.Status is { } status) { status.Describe(); }` |
| `switch (x.Status)` on an optional (nullable) property | `switch (x.Status?.Value)` - `.Value` alone is the `Nullable<T>` value |
| `cond ? null : DeviceStatus.Online` | unchanged, and now a `DeviceStatus?` |
| a helper constrained `where T : struct, Enum` | relax it to `where T : struct` when it only uses `ToString()` |
| `(int)x`, `(DeviceStatus)999`, `x.HasFlag(…)` | not available - use `new DeviceStatus("…")` for an unknown value |
| `[InlineData(DeviceStatus.Online)]` | `[MemberData]` with a `TheoryData<DeviceStatus>` |
| `default(DeviceStatus)` is the first member | `default` has no value (`IsKnown` is `false`) |
| an unknown value from the server throws | it is read; decide what `IsKnown == false` means |

The compiler finds every place in the first group: **CS9135** ("A constant value of type 'DeviceStatus' is
expected" - a `case`, and `x is DeviceStatus.Online`), **CS0315** (`Enum.GetValues<T>()`, a helper constrained
`struct, Enum`), **CS0030** (a cast), **CS0182** (`[InlineData(DeviceStatus.Online)]`). The
behaviour changes in the last rows are the ones to review by hand. Each compiler error with the code before and after:
[Before and after](Working-with-Enums#before-and-after); the analyzer rules that find the rest:
[Analyzer rules](Working-with-Enums#-analyzer-rules).

Two analyzer rules help with that review:

- **Turn on [ATC_API_CLT004](Analyzer-Rules#atc_api_clt004) while you migrate.** It is off by default, and lists
  every comparison with one listed value (`x != DeviceStatus.Online`) - now also true for every value the server adds
  later. Go through each once (add `x.IsKnown &&`, or keep it where "not Online" is what you mean), then turn it off
  again:

  ```ini
  # .editorconfig
  [*.cs]
  dotnet_diagnostic.ATC_API_CLT004.severity = warning
  ```

- **[ATC_API_CLT003](Analyzer-Rules#atc_api_clt003) and CLT004 run only where the generator package is
  referenced.** A project that uses a generated client only as a NuGet package - another team's client, say - gets
  no warning: its `Enum.TryParse<DeviceStatus>(…)` compiles and throws at run time. Reference the generator package
  there too, without a marker file (it then generates nothing), and the analyzers check the calls on the client's
  enums:

  ```xml
  <PackageReference Include="Atc.Rest.Api.SourceGenerator" Version="..." PrivateAssets="all" />
  ```

### A real example: the Showcase Blazor app

The repository's Showcase Blazor app was migrated in the same release. Before:

```csharp
private static Color GetTypeChipColor(NotificationType type) => type switch
{
    NotificationType.System => Color.Primary,
    NotificationType.User => Color.Secondary,
    NotificationType.Alert => Color.Warning,
    _ => Color.Default
};
```

```razor
@foreach (var topic in Enum.GetValues<NotificationType>())
```

After:

```csharp
private static Color GetTypeChipColor(NotificationType type) => type.Value switch
{
    NotificationType.Names.System => Color.Primary,
    NotificationType.Names.User => Color.Secondary,
    NotificationType.Names.Alert => Color.Warning,
    _ => Color.Default
};
```

```razor
@foreach (var topic in NotificationType.KnownValues)
```

A nullable value switches on `severity?.Value`, and a query filter built from a text box became
`string.IsNullOrEmpty(selectedRole) ? (ListUsersParametersRole?)null : new ListUsersParametersRole(selectedRole)`.

---

## ❔ FAQ

**Why a struct and not a C# enum with an `Unknown` member?**
An `Unknown` member loses the value that was sent: the application cannot show it, log it or send it back, and two
different new values look the same. It also needs a custom converter per enum and still breaks every `switch` that
forgot the member. The struct keeps the value and costs nothing on the wire.

**Does it change the JSON?**
No. A value is the same JSON string as before - in bodies, as dictionary keys, in paths, query strings, headers,
cookies, forms and XML.

**Is it slower?**
No measurable difference: it is a struct with one string field; comparisons are string comparisons, and the listed
values are cached instances.

**Can I still use the old enum?**
Yes - `"extensibleEnums": false` (see [Turning it off](#-turning-it-off)). Consider the trade-off first: you are back
to clients that break when the server adds a value. The pros and cons of each, and the cases where a classic enum is
the better choice: [Pros and cons](Working-with-Enums#pros-and-cons) and
[When to use which](Working-with-Enums#-when-to-use-which).

**My server project also references the client package - which type do I get?**
Each project generates into its own namespace (`{Project}.Generated…`), so the server project's contracts and the
client package's models are different types: a C# enum for the server, an extensible enum for the client. Map between
them by the value on the wire: `new DeviceStatus(serverValue.ToWireValue())` one way (not `ToString()`, the C# member
name), and back with a `switch` over `DeviceStatus.Names` or, with Atc 4.6.0 or later,
`clientValue.Value.ToEnumByWireValueOrDefault(ServerStatus.Offline)` - the server enum's members carry their wire
values, and a value the server enum does not have gets the fallback you pass. See [Back to an enum of your own](#back-to-an-enum-of-your-own).

See also [[Working with Enums]], [[FAQ and Troubleshooting]], [[Upgrading to v3]], [[Working with C# Client|Working-with-CSharp-Client]],
[[Working with TypeScript Client]] and [[Marker Files]].
