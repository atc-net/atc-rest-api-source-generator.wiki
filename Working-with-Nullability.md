# 🕳️ Working with Nullability

How to say "this value may be null" in an OpenAPI specification, why the spelling changed between
3.0 and 3.1, and what this generator does with each form.

---

## 📋 What is generated

`required` is about the **key** (it must be in the JSON); nullable is about the **value** (it may be `null`). The two
are independent, and each combination is generated as below - for a property `name` of `type: string`:

| In the schema | C# model | Checked on the server | TypeScript |
|---|---|---|---|
| in `required`, not nullable | `string Name` | `[Required]`: missing or `null` is a 400 | `name: string` |
| in `required`, nullable | `string? Name` (no default) | `[JsonRequired]`: missing is a 400, `null` is a value | `name: string \| null` |
| not in `required` | `string? Name = null` | may be missing or `null` | `name?: string \| null` |
| not in `required`, with a `default` | `string Name = "dog"` (a nullable schema keeps `?`) | missing is the default | `name?: string \| null` |

Nullable is written `nullable: true` in OpenAPI 3.0 and `type: [string, 'null']` in 3.1 and later - the rest of this
page is about that spelling. A C# client checks `required` only with `strictRequiredProperties` in its marker.

---

## 🧭 The short answer

**OpenAPI 3.0** had its own keyword:

```yaml
email:
  type: string
  nullable: true
```

**OpenAPI 3.1 deleted it** and uses the JSON Schema way instead — a list of types:

```yaml
email:
  type: [string, "null"]
```

Same meaning, different spelling. And one rule that catches almost everyone: **`nullable: true` only
works when there is a `type` right next to it.** That rule is the subject of most "nullable isn't
working" reports, and the generator now warns about it — see [[Analyzer Rules]], rule
`ATC_API_VER001`.

---

## 🤔 Why it changed

> Nobody at Microsoft decided this. The **OpenAPI Initiative** deleted the keyword from the
> specification in February 2021. Parsers kept honouring it anyway for another four years, and a
> 2025 release of `Microsoft.OpenApi` finally stopped. The rule being enforced is five years older
> than the release that started enforcing it.

### Who changed it

| When | Who | What |
|------|-----|------|
| Oct 2019 | OpenAPI Initiative | Publishes the proposal *Clarify Semantics of `nullable`* — states in writing that `nullable` applies **only** when `type` is in the same Schema Object, and does **not** reach through `allOf` / `oneOf` |
| Feb 2021 | OpenAPI Initiative | Releases **OpenAPI 3.1.0**. `nullable` is **removed from the specification entirely** — not deprecated, removed |
| 2021–2025 | `Microsoft.OpenApi` | Keeps honouring `nullable` in places the specification never allowed. Lenient, not correct |
| 2025 | `Microsoft.OpenApi` 3.10.x | Aligns the parser with the specification. The leniency ends |

### Why the OpenAPI Initiative removed it

**1. It made OpenAPI incompatible with JSON Schema.** `nullable` was never a JSON Schema keyword —
OpenAPI 3.0 invented it. That meant an OpenAPI schema was not quite a JSON Schema, and the very
large ecosystem of JSON Schema validators, editors and code generators could not read OpenAPI
documents correctly. OpenAPI 3.1 set out to make the Schema Object a **true superset of JSON Schema
2020-12**, and a private keyword stood in the way.

**2. JSON Schema already had a way to say it.** Once 3.1 adopted JSON Schema's `type`,
`type: [string, "null"]` made `nullable` pure redundancy.

**3. Removed rather than deprecated — on purpose.** Leaving a non-standard keyword lying around
would have defeated the point. A JSON Schema validator meeting `nullable: true` ignores it silently,
and then accepts a null where the author meant to forbid one, or rejects one where the author meant
to allow it. A keyword that is quietly wrong is worse than a keyword that is gone.

**4. It broke a JSON Schema design rule.** JSON Schema keywords are *independent*: each one only
ever **adds** a constraint, and the result is the intersection of all of them. `nullable: true`
**removes** a constraint — it widens `type: string` to also permit null. That is why it could never
be made to compose sensibly with `allOf` and friends, and why its semantics needed a whole
clarification document in the first place.

> 💬 **If someone says "but it worked before":** it did, in the same way an unlocked door works until
> someone checks. The affected properties have been no-ops since OpenAPI 3.0 was published; the
> generated code was more permissive than the contract the API actually published.

---

## 📐 The old format (OpenAPI 3.0)

### The rule

From the OpenAPI Initiative's clarification proposal:

> "A `true` value adds `"null"` to the allowed type specified by the `type` keyword, **only if
> `type` is explicitly defined within the same Schema Object**."

Two consequences people routinely miss:

1. **No `type` in the same object → `nullable` does nothing.** Not an error. Just nothing.
2. **It does not reach through `allOf` / `oneOf` / `anyOf`.** The specification is explicit: it
   "does not 'override' or otherwise compete with" schemas brought in by an applicator.

### ✅ What works

```yaml
# scalar
name:
  type: string
  nullable: true

# number
score:
  type: number
  format: double
  nullable: true

# array (the array itself may be null)
tags:
  type: array
  nullable: true
  items:
    type: string

# array whose *items* may be null
tags:
  type: array
  items:
    type: string
    nullable: true
```

### ❌ What does not work

```yaml
# no `type` in this Schema Object - the nullable is a no-op
address:
  nullable: true
  allOf:
    - $ref: '#/components/schemas/Address'

# same problem with oneOf
customer:
  nullable: true
  oneOf:
    - $ref: '#/components/schemas/IdName'

# and a bare $ref cannot be made nullable either;
# sibling keywords next to $ref were ignored in 3.0
address:
  $ref: '#/components/schemas/Address'
  nullable: true
```

Every one of these is reported as `ATC_API_VER001`.

### 🔧 The 3.0 way to make a `$ref` nullable

Put the nullability *inside* the composition, as a branch:

```yaml
address:
  oneOf:
    - $ref: '#/components/schemas/Address'
    - type: object
      nullable: true
```

It is awkward, and that awkwardness is exactly why 3.1 changed the design. The `NexusSample` sample
specification uses this form for its nullable references.

---

## ✨ The new format (OpenAPI 3.1+)

`type` takes a list. Nullability is just another member of it.

```yaml
# scalar
name:
  type: [string, "null"]

# number
score:
  type: [number, "null"]
  format: double

# array that may itself be null
tags:
  type: [array, "null"]
  items:
    type: string

# array whose items may be null
tags:
  type: array
  items:
    type: [string, "null"]

# nullable $ref - a null branch in the composition
address:
  oneOf:
    - $ref: '#/components/schemas/Address'
    - type: "null"
```

> 💡 **Quote `"null"`.** In YAML, a bare `null` is the null *value*, not the string `"null"`. Some
> parsers cope; not all do. `type: [string, "null"]` is unambiguous.

### Also worth knowing in 3.1

`$ref` gained the ability to carry sibling keywords, so this is legal in 3.1 where it was ignored in
3.0:

```yaml
address:
  $ref: '#/components/schemas/Address'
  description: Where the invoice goes
```

Nullability still belongs in a `oneOf` branch rather than as a `$ref` sibling.

---

## 📊 Side by side

| Intent | OpenAPI 3.0 | OpenAPI 3.1+ |
|--------|-------------|--------------|
| Nullable string | `type: string`<br>`nullable: true` | `type: [string, "null"]` |
| Nullable integer | `type: integer`<br>`nullable: true` | `type: [integer, "null"]` |
| Nullable enum | `type: string`<br>`enum: [a, b]`<br>`nullable: true` | `type: [string, "null"]`<br>`enum: [a, b, null]` |
| Nullable array | `type: array`<br>`nullable: true` | `type: [array, "null"]` |
| Nullable array items | `items:`<br>`  type: string`<br>`  nullable: true` | `items:`<br>`  type: [string, "null"]` |
| Nullable `$ref` | `oneOf:`<br>`  - $ref: ...`<br>`  - type: object`<br>`    nullable: true` | `oneOf:`<br>`  - $ref: ...`<br>`  - type: "null"` |

> ⚠️ **The enum row has a trap.** In 3.1, adding `"null"` to `type` is not enough on its own — `null`
> also has to be a permitted `enum` value, because `enum` is an independent constraint. This is the
> keyword-independence principle in action.

---

## 🛠️ What this generator accepts

Both spellings, wherever the information survives parsing:

| Spelling | 3.0 | 3.1 | 3.2 | Note |
|----------|-----|-----|-----|------|
| `type: X` + `nullable: true` | ✅ | ✅ | ✅ | 3.1+ is a deliberate leniency — the keyword is invalid there, but honouring it avoids silently changing your models |
| `type: [X, "null"]` | n/a | ✅ | ✅ | Type arrays do not exist in 3.0 |
| `nullable: true` + `allOf`/`oneOf`, no `type` | ❌ | ✅ | ✅ | See below |
| `oneOf: [$ref, {type: "null"}]` | n/a | ✅ | ✅ | The idiomatic 3.1 nullable reference |
| `oneOf: [$ref, {type: object, nullable: true}]` | ✅ | ✅ | ✅ | The 3.0 nullable reference - 3.0 has no `type: "null"` to write |

### The one case that cannot work

**`nullable: true` with no `type`, in a 3.0 document.**

In a 3.0 document the parser *recognises* `nullable`, consumes it, and then discards it because there
is no `type` in that Schema Object for it to modify. Nothing reaches the generator — not the type
flag, not `UnrecognizedKeywords`, not `Extensions`. There is nothing left to act on, which is why the
`ATC_API_VER001` rule reads the raw specification text rather than the parsed document.

In a **3.1** document the same text is an unknown keyword, so the parser parks it in
`UnrecognizedKeywords` instead of consuming it — which is why the generator can still honour it
there. A quirk of how the two spec versions are parsed, not a design choice.

> Per the specification, those properties were never nullable in the first place. Older parser
> versions were simply lenient about it.

---

## 🔎 How to audit a specification

Build with `"validateSpecificationStrategy": "Strict"` and the generator reports each one with a line
number and a suggested rewrite. To do it by hand, find every `nullable: true` and check whether a
`type:` sits at the **same indentation, in the same mapping block**:

- **Has a sibling `type:`** → valid 3.0, works, nothing to do.
- **No sibling `type:`** → a no-op. Decide whether the property is genuinely nullable:
  - **Yes** → rewrite using the `oneOf` form for your spec version.
  - **No** → delete the `nullable: true`. It was never doing anything.

That second branch matters more than it looks. These declarations have been inert for as long as the
specification has existed, so the API may simply never return null there — in which case translating
them would *widen* a contract that was already correct.

---

## 🚨 Related analyzer rules

Four rules cover the constructs whose meaning depends on the declared version. All of them run under
the **Strict** validation strategy; see [[Analyzer Rules]] for the full descriptions.

| Rule | Fires on | What it catches |
|------|----------|-----------------|
| `ATC_API_VER001` | 3.0 documents | `nullable` with no sibling `type` — inert, and the property is not generated as nullable |
| `ATC_API_VER002` | 3.1+ documents | The `nullable` keyword at a version that removed it |
| `ATC_API_VER003` | 3.1+ documents | Boolean `exclusiveMinimum` / `exclusiveMaximum`, which 3.1 replaced with a numeric bound |
| `ATC_API_VER004` | 3.0 documents | A type array, which 3.0 does not allow |

The design is that a correct document is silent at every version. A 3.0 document only hears about
declarations that are inert *today*; the migration advice arrives once you actually raise
`openapi:`, which is the point at which it becomes actionable.

---

## 📚 Further reading

- [[Upgrading to v2]] — what changed in this generator, and whether your specifications are affected.
- [[Working with OpenAPI]] — supported versions and features.
- [[Analyzer Rules]] — every diagnostic, including the `VER` rules above.
- [Migrating from OpenAPI 3.0 to 3.1.0 — OpenAPI Initiative](https://www.openapis.org/blog/2021/02/16/migrating-from-openapi-3-0-to-3-1-0)
- [Clarify Semantics of nullable — OAI proposal (2019)](https://github.com/OAI/OpenAPI-Specification/blob/main/proposals/2019-10-31-Clarify-Nullable.md)
- [Upgrading from OpenAPI 3.0 to 3.1 — learn.openapis.org](https://learn.openapis.org/upgrading/v3.0-to-v3.1.html) — note it does **not** cover the `$ref` / `allOf` case, which is part of why that mistake is so widespread
- [OpenAPI Specification 3.1.0 — Schema Object](https://spec.openapis.org/oas/v3.1.0.html#schema-object)
