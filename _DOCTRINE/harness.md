# Harness notes

Reference behind the pointers in [`../AGENTS.md`](../AGENTS.md). Reach for it when
adding a mechanism to the doctrine, or when a harness reads something different from
what the doctrine assumes.

## What each harness reads

| Mechanism | OMP | Pi |
|---|---|---|
| `AGENTS.md` (cwd + ancestors) | ✅ walk bounded at the repo root, home excluded | ✅ walk **unbounded**, up to the filesystem root |
| `~/.agents/skills/` | ✅ provider `agents` | ✅ exposed as symlinks under `~/.pi/agent/skills/` |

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

