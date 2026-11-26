# fsharp-guardian

An [Agent Skill](https://agentskills.io) that makes Claude and GitHub Copilot act as an experienced F# lead developer: starting new projects, designing domain types and workflows, implementing features, refactoring, and reviewing F# code against a consistent set of best practices.

The skill follows the open Agent Skills format (`SKILL.md` plus reference files), so the same folder works with Claude Code and with GitHub Copilot (agent mode in VS Code, Copilot CLI, Copilot cloud agent).

## Sources

The rules are distilled from three books, paraphrased with original examples:

| Abbreviation | Book |
|---|---|
| **SF** | *Stylish F#*, Kit Eason (Apress, 2018) |
| **DMMF** | *Domain Modeling Made Functional*, Scott Wlaschin (Pragmatic Bookshelf, 2018) |
| **FIA** | *F# in Action*, Isaac Abraham (Manning, 2024) |

Each rule cites its source chapter. Rules that come from code-review practice rather than the books say so explicitly. The skill is no substitute for the books: read them for the full reasoning.

## Contents

```
fsharp-guardian/
├── SKILL.md                     # role, decision order, workflows, core rules, review format
└── references/                  # loaded only when the code needs them
    ├── domain-modeling.md       # DOM-*  types, smart constructors, state machines
    ├── error-handling.md        # ERR-*  Result, exceptions, validation
    ├── functions-and-composition.md  # FUN-*  signatures, dependencies, composition
    ├── pipelines.md             # PIPE-* |> chains and collection pipelines
    ├── missing-data-and-pattern-matching.md  # OPT-*, PAT-*
    ├── collections-immutability-performance.md  # COL-*, IMM-*, REC-*, PERF-*
    ├── architecture-io-async.md # ARC-*, DTO-*, ASY-*, Elmish/MVU
    ├── naming-and-layout.md     # NAM-*
    ├── state-and-concurrency.md # STA-*  shared mutable state, locks
    ├── testing.md               # TST-*
    └── project-setup.md         # SET-*  starting a new project
```

Every rule has an ID (e.g. `DOM-04`), a severity, the reasoning, a before/after example where useful, and its source. Reviews cite these IDs so findings can be looked up.

## Installation

Copy the `fsharp-guardian` folder (the one containing `SKILL.md`) into one of these locations:

| Scope | Claude Code | GitHub Copilot |
|---|---|---|
| One repository | `.claude/skills/fsharp-guardian/` | `.github/skills/fsharp-guardian/` or `.claude/skills/fsharp-guardian/` |
| All your projects | `~/.claude/skills/fsharp-guardian/` | `~/.copilot/skills/fsharp-guardian/` or `~/.claude/skills/fsharp-guardian/` |

Copilot also reads `.claude/skills`, so a single copy in `.claude/skills/` serves both tools in a repository. At the time of writing, GitHub documents personal skills (`~/.copilot/skills`, `~/.claude/skills`) for Copilot CLI and the cloud agent; check the current Copilot documentation for VS Code.

```bash
# from the root of your F# repository
git clone https://github.com/skamlet/fsharp-guardian /tmp/fsharp-guardian
mkdir -p .claude/skills
cp -r /tmp/fsharp-guardian/fsharp-guardian .claude/skills/
```

## Usage

The skill is picked up automatically when you work on F# code. Typical requests:

- "Start a new F# web API for managing orders" — models the domain first, asks for the key decisions, then scaffolds (see `project-setup.md`).
- "Review `Orders/Workflow.fs`" — produces a report grouped by severity, citing rule IDs.
- "Refactor this module to push I/O to the edges" — keeps behavior and contracts, adds focused tests.
- "Add a cancel-order workflow" — follows the repository's conventions and ADRs first.

## Always-on conventions

Detailed rules load only when needed. For the few conventions that apply to every F# edit, paste this into the repository's `CLAUDE.md` and/or `.github/copilot-instructions.md`:

```markdown
## F# conventions

- Model domain concepts with types: single-case unions instead of raw `string`/`int`, unions to make illegal states unrepresentable.
- No `null` in F# code: use `option` or a union; convert .NET nulls at the boundary.
- Expected business failures return `Result` with a union of error cases; exceptions are for bugs and panics only.
- Avoid partial functions (`List.head`, `Option.get`, `.Value`); use `try…` variants.
- Keep business logic pure; do I/O (database, HTTP, files, clock) at the edges.
- Immutable by default; prefer collection functions over loops with `mutable`.
- Use `decimal` for money.
- Never block on async (`.Result`, `.Wait()`, `Async.RunSynchronously`) except at the entry point.
- Formatting is handled by Fantomas; check it with `dotnet fantomas --check .`.
- For F# design, implementation, refactoring and reviews, use the `fsharp-guardian` skill.
```

## Precedence

The skill applies its rules as defaults. A repository's accepted ADRs and instructions take priority, then the conventions visible in its code, then the skill's general guidance. Where the books disagree (for example on Railway Oriented Programming at architecture scale, or on type annotations), the reference files state the arbitration chosen.

## Evolving the rules

When real code reveals a missing or misleading rule, the agent proposes a change (context, impact, wording, exceptions) instead of editing the skill silently. Project-specific decisions belong in that project's instructions or ADRs; only guidance that is useful across F# projects is added here, through a pull request.
