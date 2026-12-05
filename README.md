# webdev-workspace

Private meta-repo for the `~/webdev` workshop layout: the doctrine layer only.

## What this tracks

| Path | Role |
|---|---|
| `WORKSPACE.md` | Cross-project agent discipline. Not discovered from a project: a doctrine session names it |
| `WORKFLOW.md` | The process contract: tracks, sizing, documentation, instrument binding |
| `CODE_STYLE.md` | The code-level invariants, shared by every project |
| `TOOLCHAIN.md` | Dated tooling defaults. Holds no version pin |
| `STACKS/` | One profile per technology (`astro`, `hono`, `nest`, `react`) |
| `_DOCTRINE/` | Reference behind the pointers in `WORKSPACE.md`: harness portability, adoption, integration |
| `_TEMPLATE/` | Scaffold copied into new dated projects |
| `_INCUBATOR/` | Idea seeds, plus the journal of each germinated seed |

## What this deliberately ignores

Dated project directories (`YYYYMMDD_kebab-name/`, year-scoped meta challenges, etc.). Each live project is its own git repository and is cloned independently on each machine.

## Not done here

- Application code lives in a dated project, never at this root.
- Germination leaves `_INCUBATOR/`; a project is never created from that folder.
- `~/archived/webdev/` is a frozen reference — read-only.
- Old projects are taken over one at a time, the day they are worked on: pull, never push.

## Machines

This repo is the shared doctrine layer. Project code lives beside it as sibling directories, not as submodules.

```text
~/webdev/
  WORKSPACE.md       ← this repo, the entry point
  WORKFLOW.md        ← this repo
  CODE_STYLE.md      ← this repo
  TOOLCHAIN.md       ← this repo
  STACKS/            ← this repo
  _DOCTRINE/         ← this repo
  _TEMPLATE/         ← this repo
  _INCUBATOR/        ← this repo
  20260602-…/        ← separate repo (ignored here)
```

## Clone on a new machine

```sh
mkdir -p ~/webdev && cd ~/webdev
git clone git@github.com:TituxMetal/webdev-workspace.git .
# then clone individual projects into dated folders as needed
```

Cloning into a non-empty directory only works if the directory has no conflicting tracked files; prefer an empty `~/webdev` on first setup.
