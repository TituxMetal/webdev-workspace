# `_INCUBATOR` — ideas before they are projects

Seeds. No code, ever.

## One skill

A seed comes out of `ce-ideate`: it generates and weighs directions when there is
nothing to explore yet. Everything downstream happens in a project.

## The seed file

`_INCUBATOR/YYYY-MM-DD-{slug}.md`, flat, in markdown:

```yaml
---
title: "…"
date: YYYY-MM-DD
participants: [titux, …]
related:            # optional
  - …
---
```

**The work comes from `ce-ideate`; the path comes from here.** In a repo, the skill
writes `<root>/ideation/YYYY-MM-DD-<topic>-ideation.<ext>`, HTML by default — and
`_INCUBATOR/` sits *inside* the `webdev-workspace` repo. Three deliberate deviations:
the folder, the filename, the format. The artifact lands at the path above.

No skeleton is imposed on the body, and there is no `status` key: the file's position
*is* its state.

## The invariant: the tree is the state

| What you see in `_INCUBATOR/` | What it means |
|---|---|
| `YYYY-MM-DD-{slug}.md` | a **dormant** seed |
| `{slug}/` (no date) | a **germinated** seed |
| `{slug}/README.md` | the germinated seed's append-only journal |

`grimoire-arch/` predates this invariant — it holds two dormant seeds and no journal.
It is left as it is: the invariant governs germinations from 2026-09-19 onward.

## Germination is a manual act

No agent germinates a seed on its own initiative. Germinating:

1. create the dated project `~/webdev/YYYYMMDD_{slug}/` by copying the scaffold, and
   fix its mission;
2. create `_INCUBATOR/{slug}/`, move the seed's artifacts into it, and write
   `README.md` — the frozen head, then the first journal entry.

The incubator folder stays **undated** (the identity); the project is **dated** (its
birth). That asymmetry is the point.

## The journal

A frozen head that does not perish, then dated entries that are never rewritten:

```markdown
---
germinated: YYYY-MM-DD
project: YYYYMMDD_{slug}
repo: git@github.com:…
---

Origin: <seed file> — <the idea in one line>.

## Journal

- **YYYY-MM-DD** — germination. Scaffold copied, mission fixed.
- **YYYY-MM-DD** — <datable fact: a release, a shipped slice, a change of direction>
```

Write on a **datable milestone**, never "when I think of it". The obligation has a
mechanical home: [`../WORKSPACE.md`](../WORKSPACE.md).

## Rules

- Seeds only: no scaffold, no dependencies, no project created from this folder.
- At the root: seed files only. `{slug}/` means germinated.
- A dormant seed stays. Sleeping is a valid state, not an oversight.
- An idea born inside an advanced project never moves up here: it stays in that
  project's `docs/ideation/`, and the incubator stays a cold room.
- `grill-with-docs` is a project skill: it writes `GLOSSARY.md` and `docs/adr/` at the
  repo root, which here would be the doctrine repo.
