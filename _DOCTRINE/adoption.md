# Adoption — door 1

Reference behind the pointers in [`../WORKSPACE.md`](../WORKSPACE.md). Adoption is the birth
of a project: it exists nowhere yet, so it takes a date, a mission and a journal, and
starts from the scaffold.

Doors 2 and 3 are not adoption — they bring an already-developed project into
conformance. That is **integration**, in [`integration.md`](integration.md).

## Door 1 — a new, vague idea

1. `_INCUBATOR/` holds the seed. Its triggers, its journal and its exit rule are in
   [`../_INCUBATOR/AGENTS.md`](../_INCUBATOR/AGENTS.md) — read it, do not restate it.
2. Germination leaves `_INCUBATOR/`. The project is created from the scaffold, never
   from the incubator folder:

   ```sh
   cp -r _TEMPLATE/ YYYYMMDD_name/
   ```

3. The new project has an `AGENTS.md` and a `docs/` tree from the first minute.
   Mission, stack and verification commands are written at birth, not `TODO`: nothing
   had to be reconstructed, so nothing is a hypothesis.
4. The seed keeps a journal. A dated entry in `_INCUBATOR/{slug}/README.md` at every
   datable milestone.

## Provisional

Two things are not decided yet, and this file is short because of them:

- Whether a brand-new project runs the **audit** session. The audit exists to check
  claims against code that was written before the doctrine; a fresh project has no
  such claims.
- The first "new idea" session started from `../..` instead of `_INCUBATOR/` will make
  this door real, and will contradict two rules of `_INCUBATOR/AGENTS.md` — "the tree
  is the state" and no germination on an agent's own initiative. Adapt then.

Until one of them happens in a real session, this file claims no more than the four
steps above.
