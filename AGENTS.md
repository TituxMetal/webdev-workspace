# `~/webdev` — the project workspace

One dated directory per live project, plus `_INCUBATOR/` for seeds, `_TEMPLATE/` for
the scaffold, `_DOCTRINE/` for the reference behind the pointers below. No application
code at this root.

The process contract is [`WORKFLOW.md`](WORKFLOW.md). Read it before any work.

## Golden rule

**Run the skill; write no equivalent.** A situation matching a row in the instrument
binding table of [`WORKFLOW.md`](WORKFLOW.md#instrument-binding) runs that skill — not a
hand-rolled faster version of it. A situation matching no row is a question: ask, and
leave the gap visible.

## Precedence

This file loads in every project; a project's own `AGENTS.md` is more specific, so
where the two disagree, **the project wins**.

## Process

The process contract is [`WORKFLOW.md`](WORKFLOW.md): tracks, sizing, documentation
rules, and the instrument binding. This file does not restate them.

Two things it does not carry:

- **Integration** — the gates an existing project climbs, the three sessions and the
  scorecard. That is [`_DOCTRINE/integration.md`](_DOCTRINE/integration.md).
- **Git and GitHub conventions** — the project's own, in its `docs/vcs.md`, seeded from
  `_TEMPLATE/docs/vcs.md`. A project declares its deviations there, never silently.

## Direct skills

For the workflow steps, see the instrument binding table in
[`WORKFLOW.md`](WORKFLOW.md#instrument-binding). This table covers the direct skills
outside those steps.

| Situation | Skill |
|---|---|
| Product direction, roadmap, `STRATEGY.md` | `ce-strategy` |
| A bug, a stack trace, a failing test | `ce-debug` |
| A hard bug or a performance regression | `diagnosing-bugs` |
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
| Project | `YYYYMMDD_kebab-name/` | a live project, dated at its entry into this space |
| Meta-challenge | `YYYY-{challenge}/` | governance or accountability, not application code — the year *is* the date |
| `_INCUBATOR/` | uppercase + `_` | seeds, before project |
| `_TEMPLATE/` | uppercase + `_` | the scaffold, copied into a new project |
| `_DOCTRINE/` | uppercase + `_` | reference behind the pointers in this file |

## The three doors

A project starts with an `AGENTS.md` and a `docs/` tree; `_TEMPLATE/` provides both, by
copy:

```sh
cp -r _TEMPLATE/ YYYYMMDD_name/
```

| Door | Situation | Path |
|---|---|---|
| **1** | A new, vague idea | `ce-ideate` → germination → `cp _TEMPLATE/` → adoption |
| **2** | Live code to take over | `git clone` from GitHub → bootstrap → audit → align (the three sessions) |
| **3** | Code whose mission was never really thought through | `cp _TEMPLATE/` → `ce-brainstorm` (reincubate) → the three sessions |

**Door 1 is adoption** — the project is born here, and starts from the scaffold alone.
**Doors 2 and 3 are integration** — the project already exists somewhere and is brought
into conformance.

Door 2 **merges** the template into what exists; it never overwrites. The three
sessions, the gates and the scorecard are in
[`_DOCTRINE/integration.md`](_DOCTRINE/integration.md). Door 1:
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

- [`WORKFLOW.md`](WORKFLOW.md) — the process contract
- [`_INCUBATOR/AGENTS.md`](_INCUBATOR/AGENTS.md) — the seed cycle
- [`_DOCTRINE/harness.md`](_DOCTRINE/harness.md) — the harness notes
- [`_DOCTRINE/adoption.md`](_DOCTRINE/adoption.md) — door 1, the birth of a project
- [`_DOCTRINE/integration.md`](_DOCTRINE/integration.md) — doors 2 and 3, the gates, the
  sessions, the scorecard
