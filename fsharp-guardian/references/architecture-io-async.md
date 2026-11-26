# Architecture, I/O, Serialization and Async

Sources: DMMF = *Domain Modeling Made Functional* (ch.2–3, ch.9–12); SF = *Stylish F#* (ch.10).
Rules are paraphrased; examples are original.

---

## Architecture

### ARC-01 — Push I/O to the edges
**Severity: high**
Split a workflow into: (1) load the data it needs, (2) **pure** business logic, (3) write/publish the results. Business logic runs no SQL query and no HTTP call; it takes data and returns decisions/events.
```fsharp
// ❌ logic and I/O interleaved
let payInvoice invoiceId amount = async {
    let! invoice = Db.loadInvoice invoiceId
    if invoice.Remaining - amount <= 0m then do! Db.markPaid invoiceId
    else do! Db.updateRemaining invoiceId (invoice.Remaining - amount) }

// ✅ pure core + imperative shell
type PaymentResult =
    | FullyPaid
    | PartiallyPaid of remaining: decimal

let applyPayment (invoice: Invoice) amount =
    let remaining = invoice.Remaining - amount
    if remaining <= 0m then FullyPaid else PartiallyPaid remaining

let payInvoice invoiceId amount = async {
    let! invoice = Db.loadInvoice invoiceId
    match applyPayment invoice amount with
    | FullyPaid -> do! Db.markPaid invoiceId
    | PartiallyPaid remaining -> do! Db.updateRemaining invoiceId remaining }
```
Source: DMMF ch.3, ch.12

### ARC-02 — The domain is persistence-ignorant
**Severity: medium**
Domain types carry no ORM attributes and no database constraints.
Source: DMMF ch.3, ch.12

### ARC-03 — Separate commands (writes) from queries (reads)
**Severity: low**
A function that changes state doesn't return read data; a read function changes nothing. Read and write models may differ.
Source: DMMF ch.12

### ARC-04 — Autonomous bounded contexts
**Severity: low (design)**
Each bounded context owns its data; nobody else accesses its store directly. Contexts communicate through events/DTOs. An anti-corruption layer translates external concepts.
Source: DMMF ch.2–3, ch.12

### ARC-05 — Code organization: types first, then implementation
**Severity: low**
In an F# project, file order matters: domain types (and simple types) first, then workflow implementations, then infrastructure (DTOs, database, API), then the composition root. The domain never depends on infrastructure.
Source: DMMF ch.3, ch.9

---

## Serialization and DTOs

### DTO-01 — Never serialize domain types directly
**Severity: high**
Create simple DTOs (primitives, records, arrays) and `toDomain` / `fromDomain` conversion functions in a dedicated module.
**Why**: the domain can evolve freely while the external contract stays stable and explicit.
Source: DMMF ch.11

### DTO-02 — Deserializing to the DTO always succeeds; validation happens on the way to the domain
**Severity: medium**
The `Dto -> Domain` conversion returns a `Result` and applies the smart constructors. JSON → DTO deserialization should only fail on corrupt data.
```fsharp
// result { } comes from FsToolkit.ErrorHandling (see UPD-03)
module CustomerDto =
    let toDomain (dto: CustomerDto) : Result<Customer, string> = result {
        let! id = CustomerId.create dto.Id
        let! email = EmailAddress.create dto.Email
        return { Id = id; Email = email }
    }
```
Source: DMMF ch.11

### DTO-03 — Domain type → DTO mappings
**Severity: medium**
- Single-case union → underlying primitive.
- `option` → `null` (reference types) or `Nullable<_>` (value types).
- Lists, sequences, sets → arrays.
- Map → JSON object, or an array of key/value records.
- Enum-like union (no data) → string (or enum).
- Union with data → record with a "tag" field plus one nullable field per case.
- Tuple → named record.
Source: DMMF ch.11

### DTO-04 — Version DTOs deliberately
**Severity: low**
DTOs are a public contract: change them carefully, keeping compatibility or versioning.
Source: DMMF ch.11

---

## Async

### ASY-01 — Async for I/O waits, all the way down
**Severity: medium**
Operations that wait (disk, network, database) are asynchronous, and the asynchrony propagates up to the top ("async all the way down") rather than being blocked in the middle.
Source: SF ch.10

### ASY-02 — No synchronous blocking in the middle of the code
**Severity: high**
`Async.RunSynchronously`, `.Result`, `.Wait()`, `.GetAwaiter().GetResult()` (same blocking, different spelling), and synchronous waits on primitives such as `SemaphoreSlim.Wait()`: only at the entry point (or in a script). Elsewhere use `let!`/`do!`/`match!`.
**Exception**: an API that is deliberately synchronous by design (e.g. required by an ADR) and is called off the UI thread. Report it as a suggestion, not a violation.
Source: SF ch.10

### ASY-03 — `async` is "cold", `Task` is "hot"
**Severity: medium**
An `Async<_>` value runs only when started; a `Task` starts as soon as it's created. Convert explicitly at the boundary (`Async.StartAsTask`, `Async.AwaitTask`). Beware of running a reused `async` twice, or creating a `Task` too early.
Source: SF ch.10

### ASY-04 — I/O parallelism: `Async.Parallel`, throttled if needed
**Severity: low**
To run several independent calls, use `Async.Parallel` (with `maxDegreeOfParallelism` if the resource is limited). For CPU work, use `Array.Parallel` (see PERF-04).
Source: SF ch.10

### ASY-05 — Combine `Async` and `Result` cleanly
**Severity: low**
For `Async<Result<_,_>>` workflows, use an `asyncResult { }` / `taskResult { }` computation expression rather than manual nesting.
Source: DMMF ch.10

### ASY-06 — Use one completion message for equivalent failure paths
**Severity: low (readability and maintenance)**
When an asynchronous operation already completes with a `Result`, avoid adding a separate `Failed` message solely for exceptions if both failure paths have the same downstream handling. Normalize the exception at the effect boundary according to the project's error policy and dispatch the existing completion message. Preserve returned typed errors unchanged and carry the same resource or request identifiers on both paths. Keep diagnostics where the application normally records them; do not put raw exception details into UI state.

For example, the chapter deletion command can send both API results and transport failures to the same Elmish update branch. Here `send` returns the chapter ID with the API result, and `unknownError` is the project's safe fallback:

```fsharp
let finished = Finished >> DeleteChapter

Cmd.OfAsync.either send chapterId finished (fun _ ->
    finished (chapterId, Error unknownError))
```

Keep the distinction explicit when it affects the state transition, displayed message, retry policy, cancellation, or diagnostics not already handled at the boundary. A distinct typed error case or message may then be appropriate. Do not catch exceptions that the application's policy requires to propagate merely to reuse a completion message.

Source: General F# guidance motivated by a user-approved Elmish refactoring; not a rule attributed to either book.

---

## Updates since the books (2018)

These points do **not** come from the two books; they reflect how the language has evolved.

- **UPD-01 — `task { }`** (F# 6+): in code that talks mostly to .NET APIs (ASP.NET Core, EF Core), `task { }` is often preferable to `async { }` (performance, interop). `async { }` remains relevant for its cold composition and implicit cancellation. Choose consistently per project.
- **UPD-02 — Nullable reference types** (F# 9+): with `<Nullable>enable</Nullable>`, `string | null` makes nulls from .NET explicit. Don't let them into the domain (OPT-02 still applies).
- **UPD-03 — FsToolkit.ErrorHandling**: the go-to library for `result { }`, `validation { }`, `asyncResult { }`, `taskResult { }`, rather than hand-writing these computation expressions.
- **UPD-04 — Typed string interpolation** (`$"Total: %.2f{total}"`, F# 5+) rather than `sprintf` in new code.
