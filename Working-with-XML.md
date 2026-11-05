# 🧾 Working with XML

An operation can offer its body as XML: next to JSON (the client chooses by `Accept`), or as XML only (typical for
third-party APIs). The generator honours the OpenAPI `xml` keyword and generates the mapping for each model, so XML is
read and written by the specification - not by `XmlSerializer` conventions - on the server, the C# clients and the
TypeScript clients alike.

> 💡 The Showcase sample answers `GET /users/{userId}` as JSON or XML. Its user details page has a **View as XML**
> button (Blazor, React Fetch, React Axios) that asks for `application/xml` and reads the answer back with the generated
> mapping - see [[Showcase Demo]].

---

## 📑 Table of Contents

- [📄 What is mapped](#-what-is-mapped)
- [🧬 The generated mapping](#-the-generated-mapping)
- [⚙️ Server](#️-server)
- [🔌 C# clients](#-c-clients)
- [🟦 TypeScript client](#-typescript-client)
- [🚨 Errors: problem+xml and XML error models](#-errors-problemxml-and-xml-error-models)
- [⚠️ Limits](#️-limits)

---

## 📄 What is mapped

A body is XML when its media type is `application/xml`, `text/xml` or ends in `+xml`, and its schema is a **component
model** or an **array of one**:

```yaml
/pet:
  put:
    operationId: updatePet
    requestBody:
      content:
        application/json:
          schema: { $ref: '#/components/schemas/Pet' }
        application/xml:
          schema: { $ref: '#/components/schemas/Pet' }
    responses:
      '200':
        content:
          application/json:
            schema: { $ref: '#/components/schemas/Pet' }
          application/xml:
            schema: { $ref: '#/components/schemas/Pet' }
```

An XML body whose schema is `type: string` stays a text body (see
[[Plain Text / CSV / XML|Working-with-OpenAPI#-return-200---plain-text--csv--xml]]). An XML body the generator cannot
map - an inline or polymorphic schema, or an XML variant that is not the JSON body's model - is reported by
[[ATC_API_OPR031|Analyzer-Rules]] rather than dropped without notice.

The `xml` keyword is honoured as the OpenAPI XML Object examples describe it:

| Keyword | Effect |
|---|---|
| `name` | the element (or attribute) name; `'##default'` is ignored |
| `namespace`, `prefix` | the element's namespace and prefix; unqualified children stay in the parent's default namespace |
| `attribute: true` | the property is an attribute |
| `wrapped: true` | an array is wrapped in an element named after the property; without it the items repeat in place |

```yaml
Pet:
  type: object
  required: [name, photoUrls]
  properties:
    id: { type: integer, format: int64 }
    name: { type: string }
    category: { $ref: '#/components/schemas/Category' }
    photoUrls:
      type: array
      xml: { wrapped: true }
      items:
        type: string
        xml: { name: photoUrl }
    tags:
      type: array
      xml: { wrapped: true }
      items: { $ref: '#/components/schemas/Tag' }
    status:
      type: string
      enum: [available, pending, sold]
  xml:
    name: pet
```

is written and read as:

```xml
<pet><id>10</id><name>doggie</name><category><id>1</id><name>Dogs</name></category><photoUrls><photoUrl>a.png</photoUrl></photoUrls><tags><tag><id>2</id><name>t</name></tag></tags><status>available</status></pet>
```

Reading matches elements by local name, so another producer's prefixes are fine. Enums are read by their specification
value (case-insensitively), a dictionary is one element per (XML-encoded) key, and a missing required element or a
value that does not parse is a `FormatException` naming the element.

---

## 🧬 The generated mapping

Each model reachable from an XML body gets a static `{Model}Xml` class next to it, in the server and in both C# client
styles; one `XmlModelSupport` class holds the shared helpers.

| Member | Purpose |
|---|---|
| `ToXml(Pet)` / `ToUtf8Bytes(Pet)` | an XML document as a string / as UTF-8 bytes (no BOM, no declaration) |
| `FromXml(string)` / `ReadAsync(Stream, ct)` | read a document |
| `Read(XElement)` / `Write(XmlWriter, Pet)` | read or write the element, for composing documents |
| `ListToXml`, `ListToUtf8Bytes`, `ListFromXml`, `ReadListAsync`, `ReadList`, `WriteList` | the same for a list; the root is the array's `xml.name`, else `ArrayOfPet` |

| `XmlModelSupport` | Purpose |
|---|---|
| `Parse(string)` / `LoadAsync(Stream, ct)` | parse a document - DTDs prohibited, no resolver |
| `ParseContent(object?)` | parse a body that arrived as bytes or text |
| `TryRead(text, read, out value)` | read a body that may not be the model (a proxy's page) |
| `ToContent(byte[], mediaType)` | an `HttpContent` with `; charset=utf-8` |
| `IsXmlMediaType(string?)` | `application/xml`, `text/xml`, `+xml` |

```csharp
// The Showcase Blazor "View as XML": a raw request, read back by the generated mapping
var xml = await response.Content.ReadAsStringAsync(ct);
var user = UserXml.Read(XmlModelSupport.Parse(xml));
```

---

## ⚙️ Server

### Responses: negotiated by `Accept`

A response offered as JSON **and** XML is JSON unless the request's `Accept` rates one of the response's declared XML media
types higher than every JSON one (`application/json`, `+json`, `application/*`, `*/*`). A tie, or no `Accept`, is JSON - never `406`. The
handler returns the model as before:

```csharp
public static UpdatePetResult Ok(Pet response)
    => new(new NegotiatedHttpResult(TypedResults.Ok(response), mediaType => new XmlHttpResult(200, mediaType, PetXml.ToUtf8Bytes(response)), "application/xml"));
```

```csharp
.Produces<Pet>(StatusCodes.Status200OK, "application/json", "application/xml")
```

An XML-only response is always XML, with the declared media type and `; charset=utf-8`.

### Request bodies: by `Content-Type`

A model offered as XML gets a generated `BindAsync` (the record becomes `sealed partial`): XML is read by the mapping,
JSON by the host's JSON options. The validation filter runs as for JSON; malformed XML, XML with a DTD, or a value
the specification does not list is a `400` problem - also on a hand-wired `MapEndpoints()` host, whose
`UseExceptionHandler()` would otherwise answer the reader's exception with a 500 (the endpoint's
`WithRequestBodyProblems()` answers it first).
A validation error is keyed by the names the client sent: an XML request by the XML names (`surname` for a property
written `<surname>`), a JSON request by the JSON names; a missing body is the `""` key. The message names the XML name
as well when only XML requests carry the model; one that JSON requests carry too keeps the JSON name in the message.

```csharp
public partial record Pet
{
    public static async ValueTask<Pet?> BindAsync(HttpContext context, ParameterInfo parameter) { ... }
}
```

```csharp
.Accepts<Pet>("application/json", "application/xml")   // any other Content-Type is a 415
```

A **list** offered as XML is bound the same way, into a generated `RequestBodyList<T>` - a `List<T>` with a
`BindAsync` (an ASP.NET Core binder cannot be added to `List<T>` itself). The handler reads it as the list it is; each
item is validated, and an error names the item (`[1].name`):

```yaml
requestBody:
  content:
    application/json:
      schema: { type: array, items: { $ref: '#/components/schemas/Pet' } }
    application/xml:
      schema: { type: array, xml: { name: pets }, items: { $ref: '#/components/schemas/Pet' } }
```

```csharp
public sealed record AddPetsParameters(
    [property: Required] RequestBodyList<Pet> Request);

.Accepts<List<Pet>>("application/json", "application/xml")
```

```csharp
public Task<AddPetsResult> ExecuteAsync(AddPetsParameters parameters, CancellationToken cancellationToken = default)
{
    List<Pet> pets = parameters.Request;   // a RequestBodyList<Pet> is a List<Pet>
    ...
}
```

The items are read by the item model's element name, so `<pets><pet>…</pet></pets>` and another producer's
`<ArrayOfPet><pet>…</pet></ArrayOfPet>` both bind. A test builds the parameters with
`new AddPetsParameters(new RequestBodyList<Pet>(pets))`.

### Host wiring

When the specification has XML, `Add{Project}ApiServices()` registers the generated `XmlProblemDetailsWriter` ahead of the JSON
writer (see [errors](#-errors-problemxml-and-xml-error-models)), as part of its ProblemDetails wiring - on by
default, off with `options.UseProblemDetails = false`. Nothing else is needed. It is registered once, however often
`Add{Project}ApiServices()` runs; a host that registered it itself as an (unkeyed) `IProblemDetailsWriter` keeps its own
registration, and keyed registrations in the host's service collection are skipped:

```csharp
if (!services.Any(d => d.ServiceType == typeof(global::Microsoft.AspNetCore.Http.IProblemDetailsWriter) && !d.IsKeyedService && d.ImplementationType == typeof(global::PetStoreFull.Generated.XmlProblemDetailsWriter)))
{
    services.Insert(0, ServiceDescriptor.Singleton<global::Microsoft.AspNetCore.Http.IProblemDetailsWriter, global::PetStoreFull.Generated.XmlProblemDetailsWriter>());
}
```

---

## 🔌 C# clients

Both styles send an `Accept` header and read the response by its `Content-Type`:

| Operation | `Accept` (default) | With `"preferXml": true` |
|---|---|---|
| JSON and XML | `application/json, application/problem+json` | `application/xml, application/problem+xml;q=0.9, application/problem+json;q=0.8` |
| XML only | the XML media types, the declared error media types and `application/problem+json` | the same |

`preferXml` is a client marker option (see [[Marker Files]]) for third-party APIs that answer XML better. With it, a
request body offered as JSON and XML is sent as XML too. Either way the client reads whatever comes back:

```csharp
// TypedClient (generated)
requestMessage.Headers.Accept.ParseAdd("application/json, application/problem+json");
// ...
if (response.IsSuccessStatusCode && XmlModelSupport.IsXmlMediaType(response.Content.Headers.ContentType?.MediaType))
{
    return PetXml.Read(XmlModelSupport.ParseContent(await response.Content.ReadAsByteArrayAsync(cancellationToken)));
}
```

The TypedClient reads XML from the bytes, so a document's own encoding declaration is honoured. The EndpointPerOperation
`OkContent` is the model whichever format answered.

---

## 🟦 TypeScript client

A client generated from a specification with XML gets `helpers/xml.ts`: `read{Model}` / `write{Model}` (and the
`List` variants) per model, by the same rules as the C# mapping. The generic part - `parseXml`, `isXmlMediaType`,
`readProblemXml`, `setXmlParser` and the primitives the mapping is written with - is in `helpers/xmlRuntime.ts`, the
same in every client, and `helpers/xml.ts` re-exports it. The client methods pass them to `ApiClient.request`:

```typescript
async getPetById(petId: number): Promise<GetPetByIdResult> {
  return this.api.request<Pet>('GET', `/pet/${petId}`, {
    xml: { read: readPet, accept: 'application/json, application/problem+json' },
    // ...
  }) as Promise<GetPetByIdResult>;
}
```

The `ok` arm's `data` is the model whether JSON or XML answered. XML bodies skip the JSON-only steps (property renaming,
Zod).

Parsing uses the global `DOMParser` - present in browsers. In Node, set one once:

```typescript
import { DOMParser } from '@xmldom/xmldom';
import { setXmlParser } from './api/helpers/xml';

setXmlParser(() => new DOMParser());
```

The TypeScript client asks for JSON first for a JSON-and-XML operation; it has no `preferXml`.

---

## 🚨 Errors: problem+xml and XML error models

### `application/problem+xml`

ProblemDetails stay `application/problem+json` by default - also for clients that ask for `application/xml`. The server
answers `application/problem+xml` ([RFC 9457 Appendix B](https://www.rfc-editor.org/rfc/rfc9457#appendix-B)) only
when the request's `Accept` rates it above every JSON media type. That covers every source of a problem: a handler's
error factory, an unhandled exception, the validation filter, a body that does not bind, and an unknown route.

```xml
<problem xmlns="urn:ietf:rfc:7807"><type>https://tools.ietf.org/html/rfc9110#section-15.5.5</type><title>Not Found</title><status>404</status><traceId>0HNOVLDUQFEE7:0000002D</traceId></problem>
```

Validation `errors` use the RFC's generic mapping - an element per field, an `<i>` per message:
`<errors><name><i>…</i><i>…</i></name></errors>`.

On the client side:

- **EndpointPerOperation** reads `application/problem+xml` into the typed `ProblemDetails` /
  `ValidationProblemDetails` accessors.
- **TypedClient** keeps the error body as text (it has no typed problem).
- **TypeScript** reads it into the error arms: `error.message`, and `ValidationError` field errors.

### Declared XML error models

A third-party API may declare its own XML error:

```yaml
'404':
  description: Not found
  content:
    application/xml:
      schema: { $ref: '#/components/schemas/ApiFault' }
```

- **Server:** the factory takes the model and writes its XML with the declared media type.
- **EndpointPerOperation:** `NotFoundContent` is the `ApiFault`. A `default` XML error is checked with
  `XmlModelSupport.TryRead`, so a proxy's HTML page is not taken for it.
- **TypeScript:** the arm's `error.body` is the `ApiFault`, and `result.response` is the server's response.

See [[Working with Error Responses]] for the error contract.

---

## ⚠️ Limits

- The EndpointPerOperation client reads `text/xml` as text: a document that declares an encoding other than the
  `charset` parameter (or UTF-8) is not honoured there. The TypedClient reads the bytes.
- Inline and polymorphic (`oneOf` / `anyOf` / discriminator) XML schemas are not mapped (OPR031).
