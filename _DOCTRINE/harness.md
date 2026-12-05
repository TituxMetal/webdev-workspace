# Harness notes

Reference behind the pointers in [`../WORKSPACE.md`](../WORKSPACE.md). Reach for it when
adding a mechanism to the doctrine, or when a harness reads something different from
what the doctrine assumes.

## What each harness reads

| Mechanism | OMP | Pi |
|---|---|---|
| `AGENTS.md` (cwd + ancestors) | ✅ walk bounded at the repo root, home excluded | ✅ walk **unbounded**, up to the filesystem root |
| `~/.agents/skills/` | ✅ provider `agents` | ✅ exposed as symlinks under `~/.pi/agent/skills/` |

## The consequence for what is discovered

A dated project is its own repository, so OMP, bounded at the repo root, never reaches
`~/webdev` from inside one. Pi's unbounded walk would reach it every time — which is why
the workspace entry point is named `WORKSPACE.md` and not `AGENTS.md`.

The result is one mechanism for both harnesses: **no workspace file is discovered from
a project**. A doctrine session names `WORKSPACE.md`, then `WORKFLOW.md` and whatever
else it needs. An autonomous project's session loads nothing from here, so its own
`AGENTS.md` is the law without a precedence clause to say so.

## The skill store

66 skills in `~/.agents/skills/`, one directory each, all tracked by
`~/.agents/.skill-lock.json` (lock v3, 13 agents). OMP loads them through the provider
`agents`, Pi through symlinks — the same files, so neither harness owns them.

**Hidden skills.** 25 of the 66 carry `disable-model-invocation: true`: loaded, never
announced to the model. The spine reaches them by reading `skill://<name>` and
executing the content. This is why the doctrine names phases, not instruments — a route
written as "call `to-spec`" cannot fire. Hidden set includes `to-spec`, `to-tickets`,
`implement`, `grill-with-docs`, `grill-me`, `setup-matt-pocock-skills`, `ce-setup`.

The registry of hidden skills is a property of the installed set, not of the doctrine:
read a SKILL.md's frontmatter when it matters.

