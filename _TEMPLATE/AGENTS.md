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

## Agent skills

### Issue tracker

{Issues live in GitHub, or name the tracker.} See `docs/agents/issue-tracker.md`.

### Triage labels

Five state roles, two categories and six work types. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/`. See `docs/agents/domain.md`.

### Surfaces

{Where this project declares its visible surfaces, or delete this section: a project
with no user-facing surface has none.} A ticket touching a declared surface carries
that profile's checks as acceptance criteria. See `WORKFLOW.md` §2.

## Where artifacts go

| Path | Written by | What |
|---|---|---|
| `GLOSSARY.md` | `domain-modeling` | the product's vocabulary |
| `docs/adr/` | `domain-modeling` | decisions that are expensive to undo |
| `docs/architecture.md` | the integration audit, then the project | the product's shape and constraints |
| `docs/agents/` | integration, then the project | tracker, labels, domain rules, integration scorecard |
| `WORKFLOW.md` | the scaffold, then the project | agent sizing, implement order, review triage |
| `docs/ideation/` | `ce-ideate` | ranked directions, when they have lasting value |
| `docs/solutions/` | `ce-compound` | a recurring problem and its fix |
| `docs/vcs.md` | the project, from integration | the Git and GitHub conventions, and the deviations it declares |
| `docs/deployment.md` | the project | the deploy runbook, when the project deploys |
| `STRATEGY.md` | `ce-strategy` | product direction, when it has a reason to exist |

A plan lives in its issue; there is no `docs/plans/` by default. A workflow unit's
state lives in a tracker milestone, not in a file.

Categories inside `docs/solutions/` are emergent: a sub-folder appears when a theme does.

## Definition of done

A task is done when:

- [ ] the verification commands above pass;
- [ ] {criterion specific to this project};
- [ ] what was learned and will serve again is banked in `docs/solutions/` — once
      really implemented **and** tested, not before.

## Discipline

Agent process — sizing, grill depth, implement/review/push order, review triage:
[`WORKFLOW.md`](WORKFLOW.md). Those rules override skill defaults when they conflict.

Git and GitHub conventions are this project's own: [`docs/vcs.md`](docs/vcs.md). A
deviation from it is declared in its `## Deviations` section, never silent.
