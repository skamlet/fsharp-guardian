# State and Concurrency

Source: general guidance from code-review practice on components that own mutable state shared between threads (coordinators, background workers, services wrapping native or UI callbacks). These rules are not attributed to the books, except where noted. Where a project's accepted ADR or instructions set a more specific rule, the project wins.

First choice, before any of these rules: avoid shared mutable state. Immutable data removes most concurrency bugs (FIA = *F# in Action*, ch.4, ch.12). When state must change over time, give it a single owner that processes requests one at a time (for example a `MailboxProcessor` or a service with one lock). The rules below apply to that owner.

---

### STA-01 — Every exit path leaves a consistent state
**Severity: high**
A method that moves a state machine to an intermediate state (`Stopping`, `Starting`) must leave it in a final or recoverable state on every path, including an exception it did not expect. Otherwise the owner is stuck: every later call is refused as an invalid transition, and the resources it holds are never released.
**Flag**: an operation that can throw (file system, process, native call) between the transition and the final assignment, outside any `try`; a new early return that skips the cleanup the other branches do.
```fsharp
// ❌ a throw from tryFlush leaves state = Stopping and activeJob = Some
setState JobState.Stopping
let flushed = tryFlush current          // can throw
lock gate (fun () -> activeJob <- None; state <- JobState.Stopped)

// ✅ the risky step returns a Result, so every branch reaches a final state
setState JobState.Stopping
match tryFlush current with
| Ok _ -> lock gate (fun () -> activeJob <- None; state <- JobState.Stopped)
| Error _ -> lock gate (fun () -> activeJob <- None; state <- JobState.Failed)
```

### STA-02 — Shared mutable state is read and changed under its one lock
**Severity: high**
State that several threads touch (a worker, a UI command, a native callback) is read and written only under the lock that owns it. Reading under the lock and then acting outside it on the assumption that nothing changed (check-then-act) is a race, unless a coordinator already serializes those calls; say which one in a comment.
**Flag**: a `mutable` field read without the lock in one place and written under it in another; two separate `lock` blocks that together are meant to be atomic.

### STA-03 — No I/O or callback while holding a lock
**Severity: medium**
Holding a lock across file, process, or native calls, or while invoking a callback, risks a deadlock (the callback takes another lock) or a stalled UI thread. Compute under the lock, release it, then do the I/O.

### STA-04 — Transitions are decided in one place
**Severity: medium**
Which transitions are allowed is one function (for example `transitionState action currentState` returning a `Result`), not a set of scattered assignments that each re-check flags. See also DOM-06.

### STA-05 — A read does not change state
**Severity: medium**
A property or getter that reports state does not also move it (for example by reaping a finished worker). Callers, tests, and the debugger read it freely and expect no effect. See also the command/query separation in `architecture-io-async.md` (ARC-03).
