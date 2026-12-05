# Integrating existing work

Reference behind the pointers in [`../WORKSPACE.md`](../WORKSPACE.md). Reach for it
when bringing an already-developed project into conformance with the doctrine: an old
project, a prototype, an archive.

Nothing in `~/webdev` is discovered from a project: this file, `WORKFLOW.md` and the
doctrine are loaded by naming them, and the sessions below say which.

**Integration is not adoption.** Adoption is a birth: a project that exists nowhere yet
takes a date, a mission and a journal, and starts from `_TEMPLATE/`. That is door 1,
and it lives in [`adoption.md`](adoption.md). Integration starts from something that
already runs somewhere else.

## Triage by nature

Not by the folder it came from.

| Nature | Criterion | Verb |
|---|---|---|
| **Shipped** | online and versioned, alive | **adopt** — door 2, it keeps its date |
| **Prototype** | code, but the mission was never really thought through | **reincubate** — door 3, new date |
| **Meta-challenge** | governance or accountability, not application code | **adopt, separately** — `YYYY-{challenge}/` |
| **Reference** | archives, abandoned predecessors, raw material | **sleep** — untouched |

Two rules sit above the table: **pull, not push** (a project is taken over the day it is
really worked on, never in a batch), and **clone, not copy** (git history survives; an
integration starts with `git clone`).

## Door 2 — an existing project

1. Verify the working clone is **level** on its derived default branch. Push any local
   commits, or record why they stay local.
2. `git clone` from GitHub into a dated directory.
3. **Merge** `_TEMPLATE/` by hand, in place. A project coming back usually has a README
   and conventions already: the template completes what is missing and overwrites
   nothing.
4. Run the three sessions below: bootstrap, audit, alignment.
5. The project's own `AGENTS.md` spells out what is missing.

An old project arrives with whatever state its previous workflow wrote — a
`PROGRESS.md`, a tree of slice issues. Converting that state into an index and tickets
is work of its own, done when the project is actually picked up.

## Door 3 — a prototype

1. `cp -r _TEMPLATE/ YYYYMMDD_name/` and fix the mission.
2. `ce-brainstorm` on the old code as *material*: it is read as context, never resumed.
3. The old repository switches nature to **reference** and sleeps.
4. Run the three sessions below.

## Reference material

`~/archived/webdev/` is a frozen reference: read-only, never modified, never copied
from. An integration starts at the remote, not in the archive.

## The gates

An integrating project climbs these gates in this order. The order is not negotiable.

1. **Truth.** The project builds, its tests pass, and its docs have been checked
   against the code.
2. **Structure.** `AGENTS.md` is a map, `CODING_STANDARDS.md` exists, the `docs/`
   tree follows the project's taxonomy, and agent residue has been audited.
3. **Walking skeleton.** One vertical slice runs end to end.
4. **Package updates.** Batched, after the project is green.
5. **Features.**

Why this order:

- A project that does not run cannot be updated: a break could come from the
  update or from the existing rot, and nobody can tell which.
- A feature added before the skeleton stacks new work on an unverified base.

Vocabulary:

- **Horizontal development**: one layer across every feature — schema, then
  repositories, then services, then controllers, then the UI.
- **Vertical slice**: one feature through every layer.
- **Walking skeleton** (Cockburn) / **tracer bullet** (Hunt & Thomas): the
  thinnest path that crosses every layer and runs, before widening.

## The three sessions

### Session 1 — bootstrap, at the workspace root

- Read `WORKSPACE.md` and `WORKFLOW.md` here: nothing in `~/webdev` is discovered from
  a project, so the doctrine is loaded by naming it.
- Verify that the existing working clone is **level** on its derived default
  branch. If local commits are not pushed, push them or record why not.
- Clone from GitHub into `~/webdev/YYYYMMDD_kebab-name/`.
- Add the files missing from `_TEMPLATE/`, without overwriting anything. This
  includes `docs/vcs.md`: the project's Git and GitHub rules are the project's own
  from now on.
- Delete nothing. `.claude/`, `CLAUDE.md`, `.principal/`, `.pi/pi-daddy/` stay in
  place; the audit will decide what to keep.
- Fill only what is mechanically verifiable: the stack from the dependencies,
  the commands from `package.json`, the derived default branch. Mission,
  invariants and boundaries stay `TODO`; the audit proposes them, the human and
  session 3 write them.
- Write a temporary **Doctrine references** block in `AGENTS.md` or
  `CODING_STANDARDS.md`: the exact paths of the four global files, and only the
  stack profiles the project actually uses.
- Nothing of the project is committed or pushed at this stage. The doctrine files
  live in `webdev-workspace` and follow their own cycle.

### Session 2 — audit, at the project root

Read-only on the code and the existing docs.

- Load the doctrine by name — `../WORKSPACE.md`, `../WORKFLOW.md`, `../CODE_STYLE.md`,
  the selected `../STACKS/*.md`, `../TOOLCHAIN.md`.
- Run the verification commands **before** judging style.
- Produce a **scorecard** (see below): PASS or FAIL per check, with the evidence.
- Classify every finding:
  - `auto-fix` — mechanical and safe;
  - `decide` — needs the human's arbitration;
  - `issue` — a real defect outside the audit scope;
  - `ignore` — not worth fixing.
- Write one **definition of done** per layer.
- The only write allowed during the audit is the scorecard, the definitions of
  done and the proposed mission/invariants, in one or more files under
  `docs/agents/`. No edit to the code, the existing docs, `AGENTS.md` or
  `CODING_STANDARDS.md`.

### Session 3 — alignment, at the project root

- Apply the `auto-fix` findings first.
- Then the `decide` findings, with the human.
- Record the project's **`docs/vcs.md` deviations**. A deliberate removal is a
  deviation with a reason, not a failure — without this section an audit can only
  read a deliberate choice as rot.
- Open issues for the `issue` findings.
- If the project has no working vertical slice, build the walking skeleton here
  (gate 3).
- Remove the temporary **Doctrine references** block before the first commit.
- The project's `CODING_STANDARDS.md` must be self-sufficient: a clone on
  another machine must not depend on `~/webdev`.
- The project's first commit happens at the end of this session and does not
  contain the doctrine block.
- If the project has a legacy `CONTEXT.md`, rename it during this session:
  `git mv CONTEXT.md GLOSSARY.md`, then update every reference.

Mapping to the gates: sessions 1–3 cover gates 1 and 2, and gate 3 when needed.
Gates 4 (package updates) and 5 (features) are later work, outside integration.

## The scorecard

A scorecard is a list of checks, each **PASS or FAIL**, each with the evidence —
the command output, not an opinion. It covers five layers:

| Layer | What the audit looks at | Evidence |
|---|---|---|
| Process | the project's own `docs/vcs.md`: repository settings, labels, branch protection, issue and pull-request conventions | `gh` output, `docs/vcs.md` |
| Code style | the rules in `CODE_STYLE.md` | linter and test output |
| Stack profile | the rules in the selected `STACKS/*.md` files | tree, linter |
| Toolchain | the project's actual versions and commands against the defaults in `TOOLCHAIN.md` | lockfile, `--version` |
| Project | `AGENTS.md`, `CODING_STANDARDS.md`, doc truth, mission, verification | commands, doc-to-code check |

The Process layer reads `docs/vcs.md`, never `WORKFLOW.md`. A declared deviation is a
PASS; a silent one is a FAIL.

Each finding is classified `auto-fix`, `decide`, `issue` or `ignore`. Each layer
gets a definition of done. The scorecard lives in `docs/agents/`; the exact file
name is the project's choice.
