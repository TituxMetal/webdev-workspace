# webdev-workspace

Private meta-repo for the `~/webdev` workshop layout.

## What this tracks

| Path | Role |
|---|---|
| `AGENTS.md` | Cross-project agent discipline |
| `_TEMPLATE/` | Scaffold copied into new dated projects |
| `_INCUBATOR/` | Pre-project idea seeds |

## What this deliberately ignores

Dated project directories (`YYYYMMDD-kebab-name/`, year-scoped meta challenges, etc.). Each live project is its own git repository and is cloned independently on each machine.

## Machines

This repo is the shared doctrine layer. Project code lives beside it as sibling directories, not as submodules.

```text
~/webdev/
  AGENTS.md          ← this repo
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
