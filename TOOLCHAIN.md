# Toolchain

The workspace's **defaults** for tooling: what a new project starts from, why, and
when the choice is revisited. This is the lowest layer of the doctrine — a project
that diverges says so in its own `AGENTS.md`, never silently.

**This file holds no version pin.** Pins live in the project: `package.json`, the
lockfile, the CI workflow, and the project's `## Verify` table. The integration
scorecard's Toolchain layer compares those actual values *against* this file; it is
a diff, not a copy.

Style rules never belong here: they are in [`CODE_STYLE.md`](CODE_STYLE.md), in a
stack profile, or in the project's `CODING_STANDARDS.md`.

## Status

Deliberately incomplete: the concerns below are not defaulted yet, so this file claims
only what its table says.

## Defaults

What is settled, and nothing more:

| Tool | Default | Why | Revisit when |
|---|---|---|---|
| GitHub CLI | `gh` | every tracker command in `_TEMPLATE/docs/agents/issue-tracker.md` is written for it | a project's tracker is not GitHub |

## Not defaulted yet

No default is claimed for the runtime, the package manager, the bundler and task
runner, lint and format, the test runner, or the monorepo layout. Live projects run
more than one family for each of these, and the choice is not measured yet.

A project scoring “no default declared” for one of them is **not** a failure: its own
choice stands for itself. An open question is workspace tracker work, not a default,
so it is not carried here.

## Review

About yearly, or as soon as a measurement lands. The Status section above is the last
review.
