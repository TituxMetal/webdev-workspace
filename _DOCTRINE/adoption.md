# Adopting existing work

Reference behind the pointers in [`../AGENTS.md`](../AGENTS.md). Reach for it when
picking up something that already exists: an old project, a prototype, an archive.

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
adoption starts with `git clone`).

## Door 2 — an existing project

1. `git clone` into a dated directory.
2. **Merge** `_TEMPLATE/` by hand, in place. A project coming back usually has a README
   and conventions already: the template completes what is missing and overwrites
   nothing.
3. Run `setup-matt-pocock-skills` to write the tracker conventions the spine reads.
4. Check the spine's preconditions: an ssh remote, `gh` authenticated, the global
   `commit.gpgsign`. The project says in its own `AGENTS.md` what is missing.
5. `orchestrator spec` on the first unit.

An old project arrives with whatever state its previous workflow wrote — a
`PROGRESS.md`, a tree of slice issues. Converting that state into an index and tickets
is work of its own, done when the project is actually picked up.

## Door 3 — a prototype

1. `cp -r _TEMPLATE/ YYYYMMDD-name/` and fix the mission.
2. `ce-brainstorm` on the old code as *material*: it is read as context, never resumed.
3. The old repository switches nature to **reference** and sleeps.
4. `orchestrator spec` on the first unit.

## Reference material

`~/archived/webdev/` is a frozen reference: read-only, never modified, never copied
from. An adoption starts at the remote, not in the archive.
