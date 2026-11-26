# Error Handling

Sources: DMMF = *Domain Modeling Made Functional* (ch.10); SF = *Stylish F#* (ch.4, ch.11); FIA = *F# in Action* (Isaac Abraham, 2024; ch.9–10).
Rules are paraphrased; examples are original.

> **Where the two books disagree**: DMMF builds the whole workflow around `Result` ("Railway Oriented Programming"). SF recommends it for short, well-bounded pipelines but advises against it as a general architectural principle, because it hurts readability. Rule adopted here: **`Result` for domain errors inside a workflow; exceptions for panics; ROP is not imposed across the whole architecture.** (Adjust to your team.) FIA takes the same middle position: it recommends ROP reading but warns about its limits (see ERR-14).

---

### ERR-01 — Classify each error: domain, infrastructure or panic
**Severity: high**
- **Domain error** (unknown product code, rejected order): expected by the business, so modeled in the types and returned via `Result`.
- **Panic** (bug, inconsistent state, out of memory): exception, caught at the very top (application entry point).
- **Infrastructure error** (timeout, authentication): either approach depending on the architecture. Be consistent within the project.
**Flag**: an expected business error thrown with `failwith`/`raise`, or conversely a `Result` that carries programming bugs.
Source: DMMF ch.10; FIA ch.9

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
Source: DMMF ch.10; SF ch.11; FIA ch.9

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
Source: DMMF ch.10; SF ch.11; FIA ch.9

### ERR-05 — Keep `Result` pipelines short and bounded
**Severity: low**
Beyond a single workflow, avoid stacking layers of adapters and home-made operators (`>>=`, `<!>`, `<*>`) that make the code opaque to the team. Prefer explicit names or a computation expression.
Source: SF ch.11

### ERR-06 — Validation: accumulate errors when it helps the user
**Severity: low**
`bind` stops at the first error. To validate a form and return *all* errors, use an applicative style (FsToolkit's `validation { }`, or `Result` over an error list).
Source: DMMF ch.10; FIA ch.10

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
All three books agree: `Result` is for expected, targeted errors, not for eradicating exceptions. Don't wrap every trivial I/O operation if the architecture already handles those failures higher up.
Source: SF ch.11 (quoting the official F# conventions); DMMF ch.10; FIA ch.9

### ERR-11 — Stay inside `Option`/`Result` until you know what replaces the failure
**Severity: medium**
Don't unwrap an `option` or `Result` early just to get back to "plain" values. Keep working inside it with `map`/`bind` (or a computation expression) until you reach a point that can answer "what should `None`/`Error` become?" — typically the boundary of the workflow (HTTP response, UI message, log). Unwrapping too early leads to invented defaults (`Option.defaultValue 0`) that hide the failure.
```fsharp
// ❌ the failure is silently turned into a misleading value
let discount = tryFindCustomer id |> Option.map (fun c -> c.Discount) |> Option.defaultValue 0m
let total = computeTotal discount order

// ✅ the absence travels until someone can decide
let total =
    tryFindCustomer id
    |> Option.map (fun c -> computeTotal c.Discount order)
// the HTTP handler decides: None -> 404, Some t -> 200
```
Source: FIA ch.9

### ERR-12 — Keep core functions free of the effect; let the caller unwrap
**Severity: medium**
A calculation that needs three numbers takes three numbers, not three options or results. The caller combines the effects (with `option { }`, `result { }`, `map`, `bind`) and passes plain values in. The core function stays simple, testable and honest about what it needs.
```fsharp
// ❌
let applyRate (rate: decimal option) (amount: decimal option) = ...
// ✅
let applyRate (rate: decimal) (amount: decimal) = amount * rate

let result = option {
    let! rate = tryGetRate country
    let! amount = tryParseAmount input
    return applyRate rate amount
}
```
Source: FIA ch.9

### ERR-13 — Turn a list of results into a result of a list
**Severity: medium**
When each element of a collection is validated or parsed into a `Result`, don't carry a `Result<_,_> list` around and inspect it by hand. Convert it once: `List.traverseResultM` / `List.sequenceResultM` (stop at the first error) or `List.traverseResultA` / `List.sequenceResultA` (collect all errors), from FsToolkit.ErrorHandling.
```fsharp
// ❌
let parsed = lines |> List.map parseLine
if parsed |> List.forall Result.isOk then ... // then unwrap each one again

// ✅
let parsed : Result<Line list, string list> = lines |> List.traverseResultA parseLine
```
Source: FIA ch.10

### ERR-14 — Don't thread a `Result` through many layers just to produce a generic failure
**Severity: low**
If an error is created deep in the call stack, passed unchanged through every layer, and finally turned into a generic failure (HTTP 500, "something went wrong"), the `Result` adds code and types without adding decisions. An exception is simpler there. Keep `Result` for errors that some caller actually inspects, branches on or reports specifically. Never use exceptions for ordinary control flow.
Source: FIA ch.9; consistent with SF ch.11 and the arbitration at the top of this file

