# `~/webdev` — the project workspace

One dated directory per live project, plus `_INCUBATOR/` for seeds, `_TEMPLATE/` for
the scaffold, `_DOCTRINE/` for the reference behind the pointers below. No application
code at this root.

## Golden rule

**Run the skill; write no equivalent.** A situation matching a row in *Which skill,
when* runs that skill — not a hand-rolled faster version of it. A situation matching no
row is a question: ask, and leave the gap visible.

## Precedence

This file loads in every project; a project's own `AGENTS.md` is more specific, so
where the two disagree, **the project wins**.

## The spine

`orchestrator <phase>` is the build chain. Phases: `spec | ticket | implement | review
| ship | status` — a bare `orchestrator` runs `status`.

- `spec` opens a unit as **one issue** and gates it: a report-only review settles the WHAT.
- `ticket` splits the gated spec into issues and writes the **index**.
- `implement` chains its **tail** in one session: simplify → independent review → committed PR → babysit.
- The human rebase-merges each PR; `ship` closes the merged work and returns the repo to the default branch.

**The human is the gate between phases.** `ship` never auto-chains.

State is derived from git and GitHub, never written; the one artifact is
`docs/agents/workflow/<slug>.md`.

## Which skill, when

| Situation | Skill |
|---|---|
| An idea to generate and weigh — a direction, a feature not yet shaped | `ce-ideate` |
| An idea, a doc, or an old project to think through | `ce-brainstorm` |
| Product direction, roadmap, `STRATEGY.md` | `ce-strategy` |
| Build work that needs tracked state | `orchestrator <phase>` |
| A bug, a stack trace, a failing test | `ce-debug` |
| A hard bug or a performance regression | `diagnosing-bugs` |
| Code review before shipping | `ce-code-review` |
| Review of a spec, a plan, a brainstorm | `ce-doc-review` |
| A measurable metric to move | `ce-optimize` |
| Browser testing a page | `ce-test-browser` |
| Adopt or reject a technology, a library, a platform | `ce-pov` |
| How and why something got its shape | `ce-explain` |
| A learning worth keeping, after implementation and test | `ce-compound` |

## Language

- **Docs: English.** Code: English — identifiers, comments, code filenames.
- **A project's own `AGENTS.md` may lock another language** for its docs, and that rule
  wins over this one. The project names its language there, once, at its start.
- **One language per document**, start to finish.

## Folders

| Element | Form | Meaning |
|---|---|---|
| Project | `YYYYMMDD-kebab-name/` | a live project, dated at its entry into this space |
| Meta-challenge | `YYYY-{challenge}/` | governance or accountability, not application code — the year *is* the date |
| `_INCUBATOR/` | uppercase + `_` | seeds, before project |
| `_TEMPLATE/` | uppercase + `_` | the scaffold, copied into a new project |
| `_DOCTRINE/` | uppercase + `_` | reference behind the pointers in this file |

## The three doors

A project starts with an `AGENTS.md` and a `docs/` tree; `_TEMPLATE/` provides both, by
copy:

```sh
cp -r _TEMPLATE/ YYYYMMDD-name/
```

| Door | Situation | Path |
|---|---|---|
| **1** | A new, vague idea | `ce-ideate` → germination → `cp _TEMPLATE/` → `orchestrator spec` |
| **2** | Live code to take over | `git clone` → merge the template **by hand** → `setup-matt-pocock-skills` → `orchestrator spec` |
| **3** | Code whose mission was never really thought through | `cp _TEMPLATE/` → `ce-brainstorm` (reincubate) → `orchestrator spec` |

Door 2 **merges** the template into what exists; it never overwrites. Mechanics:
[`_DOCTRINE/adoption.md`](_DOCTRINE/adoption.md).

## Seeds

`_INCUBATOR/` holds ideas that are not projects yet; its doctrine and triggers live in
[`_INCUBATOR/AGENTS.md`](_INCUBATOR/AGENTS.md).

**A germinated seed keeps a journal.** Append a dated entry to
`_INCUBATOR/{slug}/README.md` at every **datable milestone** — a release, a shipped
slice, a change of direction. Datable means a date: write it the day it happens.

## Not done here

- Application code lives in a dated project, never at this root.
- Germination leaves `_INCUBATOR/`; a project is never created from that folder.
- `~/archived/webdev/` is a frozen reference — read-only.
- Old projects are taken over one at a time, the day they are worked on: pull, never push.

## See also

- [`_INCUBATOR/AGENTS.md`](_INCUBATOR/AGENTS.md) — the seed cycle
- [`_DOCTRINE/harness.md`](_DOCTRINE/harness.md) — what OMP and Pi each read
- [`_DOCTRINE/adoption.md`](_DOCTRINE/adoption.md) — doors 2 and 3
