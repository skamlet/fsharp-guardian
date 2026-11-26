# Architecture, I/O, Serialization and Async

Sources: DMMF = *Domain Modeling Made Functional* (ch.2–3, ch.9–12); SF = *Stylish F#* (ch.10); FIA = *F# in Action* (Isaac Abraham, 2024; ch.6, ch.10–15).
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
Source: DMMF ch.3, ch.12; FIA ch.13–14 (also called ports and adapters, hexagonal or onion architecture)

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
In an F# project, file order matters: domain types (and simple types) first, then workflow implementations, then infrastructure (DTOs, database, API), then the composition root. The domain never depends on infrastructure. Don't import the "one type per file" habit from other languages: several small records and unions in one file is normal in F#; let dependency order, not type count, drive the file layout.
Source: DMMF ch.3, ch.9; FIA ch.6, ch.15

### ARC-06 — Keep transport concerns out of application logic
**Severity: high**
An HTTP handler (Giraffe, Falco, ASP.NET Core minimal API…) reads the request, calls an application function, and maps its result to a response. The application function knows nothing about `HttpContext`, query strings or status codes: it takes plain values and returns a domain value or a `Result`. The same applies to other transports (message handlers, CLI commands).
```fsharp
// Application logic: no HTTP concepts
let tryGetDeviceStatus (rawId: string option) : Result<DeviceStatus, DeviceError> = ...

// Adapter: HTTP in, HTTP out
let deviceStatusHandler : HttpHandler =
    fun next ctx ->
        match tryGetDeviceStatus (ctx.TryGetQueryStringValue "id") with
        | Ok status -> json status next ctx
        | Error e -> RequestErrors.BAD_REQUEST (DeviceError.describe e) next ctx
```
Source: FIA ch.13

### ARC-07 — Validate input with types and functions, not validation attributes
**Severity: medium**
Attribute-based validation (Data Annotations and similar) is appealing for simple cases but breaks down with real rules. Bind the request to a record that mirrors it 1:1, then validate it into domain types with ordinary functions and smart constructors (DTO-02), returning a `Result`.
Source: FIA ch.13; DMMF ch.11

### ARC-08 — MVU (Elmish): business logic in a pure `update`, effects as commands
**Severity: medium**
In a Model-View-Update application, `update` is the one place where state changes are decided, and it stays pure: it returns the new model plus a `Cmd` describing any effect, instead of performing I/O itself. `view` only renders the model and dispatches messages; it doesn't decide business outcomes. Data flows one way: message → `update` → model → `view`.
```fsharp
// ❌ effect performed inside update
| SaveClicked ->
    Api.save model.Draft |> Async.RunSynchronously |> ignore
    model, Cmd.none

// ✅ effect described as a command, result comes back as a message
| SaveClicked ->
    { model with IsSaving = true }, Cmd.OfAsync.either Api.save model.Draft SaveFinished SaveFailed
    // ASY-06: merge SaveFailed into SaveFinished when both are handled the same way
```
Source: FIA ch.13; see also NAM-14 and ASY-06

---

## Serialization and DTOs

### DTO-01 — Never serialize domain types directly
**Severity: high**
Create simple DTOs (primitives, records, arrays) and `toDomain` / `fromDomain` conversion functions in a dedicated module.
**Why**: the domain can evolve freely while the external contract stays stable and explicit.
Source: DMMF ch.11; FIA ch.10

### DTO-02 — Deserializing to the DTO always succeeds; validation happens on the way to the domain
**Severity: medium**
The `Dto -> Domain` conversion returns a `Result` and applies the smart constructors. JSON → DTO deserialization should only fail on corrupt data. Use System.Text.Json into a DTO record that mirrors the JSON 1:1. Helper libraries such as FSharp.SystemTextJson are fine for the basics (null → `None`), but don't put validation or domain logic in custom converters or rely on the serializer to produce rich domain types directly.
```fsharp
// result { } comes from FsToolkit.ErrorHandling (see UPD-03)
module CustomerDto =
    let toDomain (dto: CustomerDto) : Result<Customer, string> = result {
        let! id = CustomerId.create dto.Id
        let! email = EmailAddress.create dto.Email
        return { Id = id; Email = email }
    }
```
Source: DMMF ch.11; FIA ch.10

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

### DTO-05 — Data access: simple types first, then map
**Severity: medium**
Whatever the database library (ADO.NET, Dapper, an ORM), read rows into simple record types and only then map them into the rich domain, exactly as with JSON. Use `[<CLIMutable>]` on those row records when a .NET library needs a parameterless constructor and setters; never put it on domain types.
Source: FIA ch.10

### DTO-06 — Type providers for exploration and prototyping
**Severity: low**
Type providers (FSharp.Data's CSV/JSON/HTML providers, SQL providers) are excellent for scripts, exploration and quick prototypes. In long-lived production code, weigh their build-time dependency on a schema sample or live source against explicit DTOs.
Source: FIA ch.10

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

For example, a delete command can send both API results and transport failures to the same Elmish update branch. Here `deleteItem` returns the item ID with the API result, and `unknownError` is the project's safe fallback error:

```fsharp
let finished = DeleteFinished

Cmd.OfAsync.either deleteItem itemId finished (fun _ ->
    finished (itemId, Error unknownError))
```

Keep the distinction explicit when it affects the state transition, displayed message, retry policy, cancellation, or diagnostics not already handled at the boundary. A distinct typed error case or message may then be appropriate. Do not catch exceptions that the application's policy requires to propagate merely to reuse a completion message.

Source: General F# guidance from code-review practice (Elmish); not a rule attributed to the books.

### ASY-07 — Default to `task { }`, know when `async { }` fits
**Severity: low**
`Task` is the standard asynchronous type in .NET, so `task { }` is a good general-purpose default, especially at boundaries with .NET libraries (ASP.NET Core, EF Core, HTTP clients). `async { }` remains useful for its cold, composable workflows, implicit cancellation and Fable/Elmish (`Cmd.OfAsync`). Pick one per layer or project and convert explicitly at the seams (ASY-03).
Source: FIA ch.12

### ASY-08 — Expect async to spread; keep the pure core synchronous
**Severity: low**
An asynchronous call at the bottom of a call chain makes every caller asynchronous ("viral" effect); `Option` and `Result` behave the same way. This is normal. Limit its reach by loading data asynchronously at the edges and keeping decision logic in synchronous pure functions (ARC-01, FUN-17), rather than by blocking (ASY-02).
Source: FIA ch.12, ch.15

---

## Updates since the books (2018)

These points do **not** come from SF or DMMF (2018); they reflect how the language has evolved.

- **UPD-01 — `task { }`** (F# 6+): now covered by ASY-07, sourced from FIA.
- **UPD-02 — Nullable reference types** (F# 9+): with `<Nullable>enable</Nullable>`, `string | null` makes nulls from .NET explicit. Don't let them into the domain (OPT-02 still applies).
- **UPD-03 — FsToolkit.ErrorHandling** (also used throughout FIA ch.9–10): the go-to library for `result { }`, `validation { }`, `asyncResult { }`, `taskResult { }`, rather than hand-writing these computation expressions.
- **UPD-04 — Typed string interpolation** (`$"Total: %.2f{total}"`, F# 5+) rather than `sprintf` in new code.
