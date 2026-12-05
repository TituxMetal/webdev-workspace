# Workflow

The process contract for work on this workspace and for integrating a project into it.
It is not discovered from a project session: a doctrine session names it.

A project's own `AGENTS.md` overrides it where the two disagree, and says why.

This file is one of four global layers:

| Layer | File | Changes |
|---|---|---|
| Process | this file | rarely — a deliberate cut, not a drift |
| Code invariants | `CODE_STYLE.md` | almost never |
| Stack profiles | `STACKS/<technology>.md` | with the stack |
| Toolchain defaults | `TOOLCHAIN.md` | about yearly, dated |

A rule has one home. A stack profile completes `CODE_STYLE.md`; it never repeats
it. A project deviates explicitly, never silently.

**The human is the gate.** No phase auto-chains into the next. A phase ends, the
human reads the result, the next phase starts.

## Tracks

Every piece of work belongs to one track. A project may collapse or add a track
in its own `AGENTS.md`, and says why.

| Track | Use it for | What runs |
|---|---|---|
| **Chore / fix** | a bounded correction, a dependency, a typo | branch → test → pull request → merge. |
| **Feature** | new behaviour | a short WHAT and acceptance → branch → tests → pull request → independent review → merge. |
| **Direction** | a product or architecture choice | the frame step (see Instrument binding) → a short brief → split into features. The brief lives in the issue or an ADR, not in a long plan. |

### Sizing

A pull request targets **400 changed lines and 10 files**, excluding generated
files and the dependency lockfile. The hard ceiling is **800 lines**.

One pull request carries one subject. Above the ceiling, split; do not explain.

The 10-file limit is deliberately tight: it forces better-sized features. Revisit
it after real use, not before.

## Documentation

**A doc is a claim, not a fact.** Until verified against the code, a test or the
runtime, it is a hypothesis. An agent never builds on an unverified claim.

When auditing an existing doc, classify each statement:

| Statement | Treatment |
|---|---|
| Stale form — a command, a path, a tool name, a version | mechanical correction, checked against the tooling |
| Stale intent — the mission changed | ask the human; never infer |
| False claim — a feature described that does not exist | mark `unverified`; fix or delete, never keep “for later” |

Other rules:

- **One fact, one home.** A rule lives in `CODE_STYLE.md` or the project's
  `CODING_STANDARDS.md`; the why in an ADR; the vocabulary in `GLOSSARY.md`; the
  procedure in `docs/deployment.md`. Duplication is a defect.
- **A doc describes the current state.** No *target*, *retrofit*, *today still*
  or *will move*. If the code and the doc disagree, one of them is wrong and is
  fixed in the same pull request.
- **A plan is not a durable artifact.** It lives in the issue and dies with it.
  An existing `docs/plans/` is triaged during the audit; whether it survives is a
  project decision, made once.
- **Rot is triaged, not rewritten.** Files above 300 lines excluding generated
  code, several components per file, repeated inline types, functions above 50
  lines, nesting deeper than three levels, unjustified `any`/`as`, dead code:
  these become issues, not a refactor mandate.
- **Architecture is a project document.** A project's architecture lives in its
  `docs/architecture.md`, created from `_TEMPLATE/docs/architecture.md` and adapted
  during the audit. The selected `STACKS/<technology>.md` profiles define the idiom
  and the shape. There is no global architecture file: it would leak a backend
  shape into a simple frontend.
- **Old agent-era docs are audited, not trusted.** `PROGRESS.md` is a state file and
  has no place here: extract open items into issues, then delete it. `MVP.md` and
  other specs are audited for durable intent; keep the intent, not the old workflow.
  `CLAUDE.md`, `.claude/`, `.principal/` and old skill standards are audited for
  unique knowledge, then removed.
- **Transfer discipline.** A reference project is read for its constraints, never
  copied. Every structural choice cites a constraint of this product. A framework
  name in `docs/architecture.md` is a smell unless the sentence is “unlike X,
  because Y”.
- **Language.** Follow the workspace rule in `AGENTS.md`; a project may lock
  another language in its own `AGENTS.md`, and that choice wins.

## Instrument binding

| Step | Today's instrument | If absent or replaced |
|---|---|---|
| Frame | `ce-ideate`, `ce-brainstorm` | conversation plus a short brief |
| Shape | `grill-with-docs` | `grilling` |
| Specify | `to-spec`, or by hand | write the issue by hand |
| Split | `to-tickets` | split by hand |
| Build | `implement` | direct agent work |
| Review | `code-review` | `ce-code-review` |
| Ship | `gh pr merge` plus the project's deployment runbook | manual merge and deploy |

Changing the skill stack is a one-line edit, not a doctrine rewrite.

## What this file does not do

- It does not define code style. That is `CODE_STYLE.md`.
- It does not define a stack's idiom. That is `STACKS/<technology>.md`.
- It does not set the workspace's tooling defaults. That is `TOOLCHAIN.md` — which
  holds defaults, never pins: a pin is a fact about one project and lives in it.
- It does not state a project's mission, stack or verification commands. That is
  the project's `AGENTS.md`.
- It does not name a skill as mandatory outside the binding table.

## See also

- `CODE_STYLE.md` — the code invariants.
- `STACKS/` — one profile per technology.
- `TOOLCHAIN.md` — dated tool defaults.
- `_DOCTRINE/integration.md` — gates, the three sessions and the scorecard.
- `_DOCTRINE/adoption.md` — door 1, the birth of a project.
- `_TEMPLATE/` — the scaffold copied into a new project.
