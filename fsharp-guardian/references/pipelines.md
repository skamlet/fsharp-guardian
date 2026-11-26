# Pipelines

Sources: SF = *Stylish F#* (ch.3, ch.4, ch.5, ch.7, ch.9); DMMF = *Domain Modeling Made Functional* (ch.7–9); FIA = *F# in Action* (Isaac Abraham, 2024; ch.6–7).
Rules are paraphrased; examples are original.

Pipelines of small functions are the default shape of F# code: most data processing should read top to bottom as a series of transformations (SF ch.4). The rules below keep them readable. Related rules elsewhere: FUN-05 (parameter order), FUN-10 (workflow steps), FUN-11 (`>>` in moderation), FUN-13 (intermediate bindings), COL-01 (loops → pipelines), OPT-03 (option pipelines), ERR-04 (result pipelines), NAM-06 (one `|>` per line).

---

### PIPE-01 — Pass functions directly instead of wrapping them in a lambda
**Severity: low**
`fun x -> f x` is just `f`.
```fsharp
// ❌
customers |> List.map (fun c -> normalizeName c)
// ✅
customers |> List.map normalizeName
```
Source: SF ch.4

### PIPE-02 — `choose` instead of `map` + `filter` + unwrapping options
**Severity: medium**
Filtering for `Some` and then calling `.Value` or `Option.get` is verbose and relies on a partial function (see OPT-04).
```fsharp
// ❌
rawLines
|> List.map tryParseOrder
|> List.filter Option.isSome
|> List.map Option.get
// ✅
rawLines |> List.choose tryParseOrder
```
Source: SF ch.4

### PIPE-03 — `collect` instead of `map` + `concat`
**Severity: low**
```fsharp
// ❌
orders
|> List.map (fun o -> o.Lines)
|> List.concat
// ✅
orders |> List.collect (fun o -> o.Lines)
```
Source: SF ch.4

### PIPE-04 — Extract long lambdas into named functions
**Severity: medium**
Beyond two or three lines, a lambda mixes the logic of one step with the logic of the pipeline as a whole. Give it a name: the pipeline then reads like a summary.
```fsharp
// ❌
invoices
|> List.filter (fun inv ->
    inv.Status = Unpaid
    && inv.DueDate < today
    && not (customerIsExempt inv.CustomerId))
|> List.map sendReminder

// ✅
let isOverdue today (inv: Invoice) =
    inv.Status = Unpaid
    && inv.DueDate < today
    && not (customerIsExempt inv.CustomerId)

invoices
|> List.filter (isOverdue today)
|> List.map sendReminder
```
Source: SF ch.4

### PIPE-05 — Break up over-long pipelines with a named intermediate value
**Severity: low**
More than a handful of `|>` steps (roughly 6–8) is hard to read and debug. Bind a meaningful intermediate value, then start a second pipeline from it.
```fsharp
// ✅
let activeOrders =
    allOrders
    |> List.filter isActive
    |> List.sortBy (fun o -> o.PlacedAt)

let summary =
    activeOrders
    |> List.groupBy (fun o -> o.CustomerId)
    |> List.map summarizeCustomer
```
Source: SF ch.4; FIA ch.7 (in a script, run a prefix of the pipeline to see each intermediate step)

### PIPE-06 — No tuples of more than 2–3 values flowing between steps
**Severity: medium**
Tuples are fine for short hops (`groupBy`, `countBy`, `pairwise`), but `(a, b, c, d)` passed from step to step forces the reader to remember positions. Use a small local record.
```fsharp
// ❌
|> List.map (fun o -> o.Id, o.Customer, o.Total, o.PlacedAt)
|> List.filter (fun (_, _, total, _) -> total > 100m)

// ✅
type OrderSummary = { Id: OrderId; Customer: CustomerId; Total: decimal; PlacedAt: DateTime }

|> List.map (fun o -> { Id = o.Id; Customer = o.Customer; Total = o.Total; PlacedAt = o.PlacedAt })
|> List.filter (fun s -> s.Total > 100m)
```
Source: SF ch.4

### PIPE-07 — Make your own functions pipeline-friendly
**Severity: medium**
The value being processed (collection, record to "update") is the **last** parameter, like the built-in collection functions. This applies to collection helpers and to functions that return a copy with `with`.
```fsharp
// ❌
let withStatus (order: Order) status = { order with Status = status }
// ✅
let withStatus status (order: Order) = { order with Status = status }

order
|> withStatus Shipped
|> withTrackingNumber tracking
```
Source: SF ch.4, ch.7; DMMF ch.8

### PIPE-08 — Prefer the right specialized function over a generic one
**Severity: low**
`sumBy` instead of `map` + `sum`, `exists` instead of `filter` + `isEmpty`, `tryFind` instead of `filter` + `tryHead`, `countBy`/`groupBy` instead of manual dictionaries, `averageBy`, `maxBy`… Each saves a step and states the intent.
```fsharp
// ❌
let hasOverdue = invoices |> List.filter (isOverdue today) |> List.isEmpty |> not
// ✅
let hasOverdue = invoices |> List.exists (isOverdue today)
```
Source: SF ch.4–5

### PIPE-09 — End a pipeline with `iter` for side effects, not `map` + `ignore`
**Severity: low**
If the last step only performs an action (logging, sending), use `iter`. A `map` whose result is thrown away hides the intent.
```fsharp
// ❌
reminders |> List.map sendEmail |> ignore
// ✅
reminders |> List.iter sendEmail
```
Source: SF ch.5

### PIPE-10 — Domain workflows are pipelines too; adapt mismatched steps
**Severity: medium**
A workflow is written as a pipeline of business steps. When one step's output doesn't fit the next step's input (a `Result`, an `option`, a different error type), insert an adapter (`Result.bind`, `Result.map`, `Result.mapError`, `Option.map`) rather than rewriting the steps or breaking the pipeline into nested `match` expressions.
```fsharp
let placeOrder unvalidatedOrder =
    unvalidatedOrder
    |> validateOrder                       // Result<ValidatedOrder, ValidationError>
    |> Result.mapError PlaceOrderError.Validation
    |> Result.bind (priceOrder >> Result.mapError PlaceOrderError.Pricing)
    |> Result.map acknowledgeOrder
    |> Result.map createEvents
```
Source: DMMF ch.9–10

### PIPE-11 — Don't force everything into a pipeline
**Severity: low**
A single call is often clearer without `|>` (`List.length orders` reads fine). A pipeline should help the reader follow the data; when it forces awkward lambdas or argument juggling (`|> fun x -> f x y`), write the call directly or use a `let`.
Source: SF ch.9, ch.13; FIA ch.6 (use `|>` when there is a logical flow of operations, not dogmatically for every call)
