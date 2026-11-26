# Error Handling

Sources: DMMF = *Domain Modeling Made Functional* (ch.10); SF = *Stylish F#* (ch.4, ch.11).
Rules are paraphrased; examples are original.

> **Where the two books disagree**: DMMF builds the whole workflow around `Result` ("Railway Oriented Programming"). SF recommends it for short, well-bounded pipelines but advises against it as a general architectural principle, because it hurts readability. Rule adopted here: **`Result` for domain errors inside a workflow; exceptions for panics; ROP is not imposed across the whole architecture.** (Adjust to your team.)

---

### ERR-01 — Classify each error: domain, infrastructure or panic
**Severity: high**
- **Domain error** (unknown product code, rejected order): expected by the business, so modeled in the types and returned via `Result`.
- **Panic** (bug, inconsistent state, out of memory): exception, caught at the very top (application entry point).
- **Infrastructure error** (timeout, authentication): either approach depending on the architecture. Be consistent within the project.
**Flag**: an expected business error thrown with `failwith`/`raise`, or conversely a `Result` that carries programming bugs.
Source: DMMF ch.10

### ERR-02 — Domain errors are a union, not a `string`
**Severity: medium**
```fsharp
// ❌
let validate order : Result<ValidatedOrder, string> = ...
// ✅
type PlaceOrderError =
    | Validation of ValidationError
    | Pricing of PricingError
    | RemoteService of RemoteServiceError
```
**Why**: the possible errors are documented and the compiler forces you to handle them. No need to anticipate everything up front; add cases as the implementation goes.
Source: DMMF ch.10; SF ch.11

### ERR-03 — Signatures must tell the truth
**Severity: high**
A function that can fail in an expected way returns `Result<_,_>` (or `option`). A signature `A -> B` that throws for a business case is "lying".
Source: DMMF ch.9–10

### ERR-04 — Compose with `bind` / `map` / `mapError`, not nested `match`
**Severity: medium**
- A step that can fail: `Result.bind`.
- A step that cannot fail: `Result.map`.
- Aligning different error types to the common error: `Result.mapError`.
- A `result { }` computation expression (e.g. FsToolkit.ErrorHandling) is fine and often clearer beyond 2–3 steps.
```fsharp
// ❌ match pyramid
match validate input with
| Ok v ->
    match price v with
    | Ok p -> Ok (acknowledge p)
    | Error e -> Error (Pricing e)
| Error e -> Error (Validation e)

// ✅
input
|> validate
|> Result.mapError Validation
|> Result.bind (price >> Result.mapError Pricing)
|> Result.map acknowledge
```
Source: DMMF ch.10; SF ch.11

### ERR-05 — Keep `Result` pipelines short and bounded
**Severity: low**
Beyond a single workflow, avoid stacking layers of adapters and home-made operators (`>>=`, `<!>`, `<*>`) that make the code opaque to the team. Prefer explicit names or a computation expression.
Source: SF ch.11

### ERR-06 — Validation: accumulate errors when it helps the user
**Severity: low**
`bind` stops at the first error. To validate a form and return *all* errors, use an applicative style (FsToolkit's `validation { }`, or `Result` over an error list).
Source: DMMF ch.10

### ERR-07 — Convert expected exceptions to `Result` at the boundary, and only those
**Severity: medium**
Around an external call (HTTP, database, file), catch **the specific exceptions** you expect and turn them into error cases. Let everything else propagate.
```fsharp
// ❌ swallows everything, bugs included
try Ok (callService x) with _ -> Error ServiceFailed
// ✅
try Ok (callService x)
with
| :? System.Net.Http.HttpRequestException as ex -> Error (ServiceUnavailable ex.Message)
| :? System.TimeoutException -> Error ServiceTimeout
```
Source: DMMF ch.10

### ERR-08 — Partial functions: prefer the `try...` variant
**Severity: medium**
`List.head`, `List.find`, `Array.max`, `Seq.exactlyOne`, `int "abc"`… throw on some inputs (empty collection, missing element). Prefer `tryHead`, `tryFind`, `Int32.TryParse`…, or handle the case explicitly **where it can occur**, without relying on the caller to supply clean input. If needed, write your own `tryX` (in a module named after the collection, e.g. `Array.tryAverage`).
Source: SF ch.4

### ERR-09 — Make functions total
**Severity: medium**
Every possible input should have a documented output: either constrain the input (a constrained type such as `NonZeroInteger`) or widen the output (`option`/`Result`).
Source: DMMF ch.8; SF ch.2

### ERR-10 — Don't use `Result`/`option` to replace *all* exceptions
**Severity: low**
Both books agree: `Result` is for expected, targeted errors, not for eradicating exceptions. Don't wrap every trivial I/O operation if the architecture already handles those failures higher up.
Source: SF ch.11 (quoting the official F# conventions); DMMF ch.10
