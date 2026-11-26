# Missing Data and Pattern Matching

Sources: SF = *Stylish F#* (ch.3, ch.6); DMMF = *Domain Modeling Made Functional* (ch.4); FIA = *F# in Action* (Isaac Abraham, 2024; ch.8–9, ch.11).
Rules are paraphrased; examples are original.

---

## Missing data

### OPT-01 — No `null` in F# code: use `option` or a union
**Severity: high**
Use `option` when the only question is "present or absent" and the reason is obvious from context. Use a union when absence has several causes or meanings ("not provided", "not applicable", "unknown").
```fsharp
// ❌
let middleName : string = null
// ✅ simple absence
type Person = { FirstName: string; MiddleName: string option }
// ✅ absence with business meaning
type Delivery =
    | Standard of Address
    | PickupInStore of StoreId
    | Digital
```
Source: SF ch.3; DMMF ch.4; FIA ch.9

### OPT-02 — Convert `null` from .NET at the entry point
**Severity: medium**
At the boundary with .NET/C# APIs, convert immediately with `Option.ofObj` / `Option.ofNullable` (or a `match` on `null`), and never handle `null` after that. Don't mix `Nullable<_>`, raw `null` and `option` inside F# code: `option` everywhere inside, conversion back (`Option.toObj`, `Option.toNullable`) only on the way out.
Source: SF ch.3; FIA ch.9

### OPT-03 — Use the `Option` module rather than repetitive `match`
**Severity: low**
`Option.map`, `Option.bind`, `Option.defaultValue`, `Option.defaultWith` make option handling pipeline-friendly.
```fsharp
// ❌
match tryFindCustomer id with
| Some c -> c.Name
| None -> "Unknown"
// ✅
tryFindCustomer id
|> Option.map (fun c -> c.Name)
|> Option.defaultValue "Unknown"
```
Source: SF ch.3, ch.6

### OPT-04 — Never `Option.get` / `.Value` without proof
**Severity: high**
They throw on `None`. Flag every use and replace it with a `match`, `defaultValue` or a restructuring.
Source: SF ch.3 (partial-function principle, ch.4)

### OPT-05 — Don't expose `option` or unions in APIs consumed from C#
**Severity: medium**
For a library called from C#, expose types C# understands (nullable values, overloads, classes) and keep F# types internal. In particular, don't expose an F# `list` to C#: use arrays or `seq` (`IEnumerable<_>`). For a substantial API, consider a thin façade layer designed for C# callers.
Source: SF ch.3; FIA ch.11

### OPT-06 — `try` prefix for functions that return an `option`
**Severity: low**
`tryParseDate`, `tryFindCustomer`: the name announces that the result may be missing.
Source: SF ch.13

---

## Pattern matching

### PAT-01 — Use pattern matching widely
**Severity: low**
Not just `match`: also destructuring in `let`, parameters, lambdas and loops (`for (name, count) in pairs do`). Often clearer than an `if/elif` cascade.
Source: SF ch.6

### PAT-02 — Be wary of the `_` wildcard
**Severity: high** (on a domain union)
A `_` on a domain union stops the compiler from warning when a new case is added. List the cases explicitly unless the wildcard is truly intended (and then comment it).
```fsharp
// ❌ a new PaymentMethod case will go unnoticed
match payment with
| Card c -> chargeCard c
| _ -> ()
// ✅
match payment with
| Card c -> chargeCard c
| Cash | Check _ -> ()
```
Source: SF ch.6; FIA ch.14

### PAT-03 — Never ignore an "incomplete pattern match" warning
**Severity: high**
Ideally, set `<WarningsAsErrors>FS0025</WarningsAsErrors>` in the project.
Source: SF ch.6 (exhaustiveness). The project setting is this skill's recommendation.

### PAT-04 — `when` guards: yes, but not in cascades
**Severity: low**
Many complicated `when` guards suggest an active pattern or a better data model would be clearer. Keep guards about data: no I/O or expensive calls inside `when`. Guards also stop the compiler from proving exhaustiveness, which forces a wildcard. Often you can compute the values first and match on them:
```fsharp
// ❌ guards with calls; needs a trailing wildcard
match order with
| o when isVip o.CustomerId && o.Total > 1000m -> FreeShipping
| o when o.Total > 1000m -> Discounted
| _ -> Standard

// ✅ compute first, then match on data
let vip = isVip order.CustomerId
let large = order.Total > 1000m
match vip, large with
| true, true -> FreeShipping
| false, true -> Discounted
| _, false -> Standard
```
Source: SF ch.6; FIA ch.8

### PAT-05 — Active patterns to classify open-ended data
**Severity: low**
Active patterns turn a string or a number into a typed classification. Use them when the team is comfortable with them, without obscuring the code (a complete active pattern is limited to 7 cases).
Source: SF ch.6

### PAT-06 — Care with matching on enums and arrays
**Severity: medium**
A `match` on an enum or an array can't be exhaustive without a wildcard, so a new value or length can slip through. Prefer a union, or a list with `::` for recursive processing.
Source: SF ch.6

### PAT-07 — Destructuring in parameters: with restraint
**Severity: low**
Destructuring a record or single-case union directly in a parameter declaration is concise but can confuse less experienced colleagues. Fine for single-case unions that will stay single-case.
Source: SF ch.6

### PAT-08 — Name union case fields and use the names
**Severity: low**
`| MultiOpposition of FirstYear: int * LastYear: int` rather than `of int * int`. When constructing, `MultiOpposition(FirstYear = fy, LastYear = ly)` prevents swapping values.
Source: SF ch.6, ch.13

### PAT-09 — Type-test patterns only when facing an OO hierarchy
**Severity: low**
`:? T as t` is essential with object-oriented APIs, but a warning sign when it's used to simulate a union in pure F# code.
Source: SF ch.6

### PAT-10 — Match on list shapes instead of indexing
**Severity: medium**
`items.[0]` or `List.item 1 items` fails at run time when the list is too short, and the length check is easy to forget. A list pattern checks the shape and extracts the values in one step, and the compiler warns about the shapes you didn't handle.
```fsharp
// ❌
if List.length parts = 2 then Ok (parts.[0], parts.[1]) else Error "bad format"
// ✅
match parts with
| [ key; value ] -> Ok (key, value)
| _ -> Error "bad format"
```
Source: FIA ch.8; see also COL-04

