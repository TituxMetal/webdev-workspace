# VCS conventions

> **Template.** These are the workspace defaults for a project tracked on GitHub. Tune
> them here, in the project, and record every accepted deviation in `## Deviations` at
> the end of this file.

These are the project's own Git and GitHub rules. The integration audit reads this
file; it never reads the workspace's `WORKFLOW.md` for them. A project on another
tracker writes its equivalents here and says so in `AGENTS.md`.

## Two tiers

A rule is tunable only if what consumes it is named. Otherwise `## Deviations` is
decoration.

**Tier 1 — consumed by a tool.** A skill parses it, or GitHub stops behaving as
expected. Not freely relaxable: changing one means changing its consumer, and saying so
in `## Deviations`.

| Rule                                                       | What consumes it                                                                         |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Triage labels and their three families                     | the triage skill, `docs/agents/triage-labels.md`                                         |
| `Closes #<number>` as the last line of a pull-request body | GitHub closes the issue; nothing else does                                               |
| A milestone carries the workflow unit's slug               | it replaces `docs/agents/workflow/<slug>.md`; dropping milestones reinstitutes that file |

**Tier 2 — convention only.** Wording and habits, relaxable per project with the
reason recorded.

| Rule                      | Default                                  |
| ------------------------- | ---------------------------------------- |
| Branch prefix, type words | the work type in full words              |
| Commit subject length     | at most 72 characters                    |
| Assignee                  | every issue and pull request is assigned |

## Branches

The name is the work type in full words, a slash, a hyphen, then a
short description.

```text
feature/shared-date-input
```

Allowed types: `feature`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`. Never the
abbreviation `feat` in a branch or an issue title: the full word is `feature`.

## Issue titles

The work type in full words, the area in parentheses, then the outcome.

```text
feature(groups): allow renaming a group
```

A specification issue uses the workflow unit's slug followed by the outcome, without a
type prefix.

## Pull requests

The title is the issue's title. The body has three parts: what changes, why, and how it
was verified. The last line is `Closes #<number>`.

## Assignee

Every issue and every pull request is assigned. By default, the repository owner. No
orphan work.

## Labels

Three families, created in advance in the repository:

| Family    | Labels                                                                        | Applied                          |
| --------- | ----------------------------------------------------------------------------- | -------------------------------- |
| Category  | `bug`, `enhancement`                                                          | by the triage skill              |
| Work type | `feature`, `bug`, `refactor`, `docs`, `chore`, `deploy`                       | at issue creation                |
| State     | `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix` | by the triage skill or the human |

One category, one work type, one state.

A bug carries `bug` for both the category and the work type, so it is one label. An
enhancement carries `enhancement` plus its work type (`feature`, `refactor`, `docs`,
`chore` or `deploy`).

The **work type is mandatory at creation**. The state is optional: a skill may add it,
otherwise the human adds it during triage. The category is applied by the triage skill;
`to-spec` and `to-tickets` do not apply one.

Any other label is removed. The exact `gh` commands are in `docs/agents/issue-tracker.md`.

## Milestones

A GitHub **milestone** carries the workflow unit's slug and groups its issues and pull
requests. It replaces `docs/agents/workflow/<slug>.md`. The state lives in GitHub;
there is no file to maintain.

## Commits

Conventional Commits: the prefix is `feat:`, `fix:`, `docs:`, and so on. The subject is
imperative, in English, at most 72 characters. No `wip`, `fix` or `update`. The body is
short: why the change, and how it was verified. A longer body is allowed only when the
trade-off is non-obvious.

## Default branch protection

By default, an automated check refuses direct commits on the derived default branch —
never `main` hardcoded. A project may relax this, with the reason recorded below.

## Deviations

One line per accepted deviation: the rule, what this project does instead, and why.
An empty section means the defaults above hold. A declared deviation is a PASS in the
audit; a silent one is a FAIL.

- _{none yet}_
