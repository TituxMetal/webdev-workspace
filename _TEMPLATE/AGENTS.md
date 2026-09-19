# {PROJECT NAME}

> **Template.** Replace every `{…}`, then delete this line.

## Mission

{Three lines at most: what this project does, for whom, and what would be true if it
succeeded.}

A mission you cannot write means the project is not ready to leave the incubator — back
to the brainstorm. Doctrine without a mission produces generic docs.

## Stack

{Language, framework, package manager, database. One line.}

## Verify

Before a task is called done, these pass:

| What | Command |
|---|---|
| Build | `{…}` |
| Tests | `{…}` |
| Lint / types | `{…}` |

An agent that cannot run them **says so**. It does not call a task done on a reading of
the code alone.

## Language

- This project's docs: **{EN|FR}** — locked at the start, and it wins over the
  workspace rule.
- Code is English: identifiers, comments, code filenames.
- One language per document.

## Conventions

Run `setup-matt-pocock-skills` once, when the project starts: it writes the tracker
conventions below, and the spine reads them through this list.

| File | What it holds |
|---|---|
| `docs/agents/issue-tracker.md` | the tracker and its conventions |
| `docs/agents/triage-labels.md` | the triage roles mapped onto this repo's labels |
| `docs/agents/domain.md` | where the glossary and the ADRs are read from |
| `docs/git-workflow.md` | this project's git posture |

## Where artifacts go

| Folder | Written by | What |
|---|---|---|
| `docs/plans/` | `ce-brainstorm` | the requirements-only unified plan — the WHAT |
| `docs/ideation/` | `ce-ideate` | ranked directions, HTML by default |
| `docs/solutions/` | `ce-compound` | one solved problem, as a durable learning |
| `docs/agents/workflow/<slug>.md` | `orchestrator` (`ticket`, `ship`) | the workflow index: stable identifiers only, never state |
| `CONTEXT.md`, `docs/adr/` | `domain-modeling` | the glossary and the decisions, created when the first one lands |
| `CONCEPTS.md`, `STRATEGY.md` | `ce-compound`, `ce-strategy` | created when they have a reason to exist — never by hand |

The workflow index sits at `docs/agents/workflow/`; the spine is its only writer.

Categories inside `docs/solutions/` are emergent: a sub-folder appears when a theme does.

**The spine** needs an ssh remote, `gh` authenticated, and signed commits from the
global `commit.gpgsign`. It touches the default branch only for its own index entry.

## Definition of done

A task is done when:

- [ ] the verification commands above pass;
- [ ] {criterion specific to this project};
- [ ] what was learned and will serve again is banked (`ce-compound`) — once really
      implemented **and** tested, not before.

## Discipline

Skill routing, folder conventions and adoption rules live at the workspace root:
[`../AGENTS.md`](../AGENTS.md). **Do not copy them here** — they change in one place.
