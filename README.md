# kpstack

kpstack is a software factory for coding agents: an [`AGENTS.md`](AGENTS.md)
workflow plus a set of agent skills that take work from an idea to a reviewed
pull request. It's written for Claude Code first and uses the portable
`AGENTS.md` + `SKILL.md` format, so Codex and Cursor can load it too.

Inspired by [michaelshimeles/rstack](https://github.com/michaelshimeles/rstack).

## The pipeline

| # | Step | Skill | Comes from |
|---|---|---|---|
| 1 | Grill the idea | `ideate` | kpstack |
| 2 | Spec | `to-spec` | kpstack |
| 3 | Tickets | `to-tickets` | kpstack |
| 4 | Isolate | `isolate` | kpstack, after rstack's `new-feature` |
| 5 | Implement | `implement` | kpstack, after Matt Pocock's `implement` |
| 6 | Prove | `prove` | kpstack, after rstack's `evidence-driven-testing` |
| 7 | Review | `review-loop` | kpstack |
| 8 | Open the PR | `open-pr` | kpstack |
| 9 | Clean up | `cleanup` | kpstack |
| – | Writing for humans | `unslop` | vendored from [cursor/plugins (pstack)](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop); body unchanged, frontmatter made agent-invocable |

`AGENTS.md` decides which steps a task needs. A docs fix skips planning and
review; a new feature runs all of them.

## Install

```bash
npx skills add Okarla/kpstack
```

### Companion skills

The Build skills call three skills that kpstack doesn't ship. Install them for the full behavior:

```bash
npx skills add mattpocock/skills --skill tdd --skill code-review --skill codebase-design
```

| Skill | Used by | For |
|---|---|---|
| `tdd` | `implement` | red, green, refactor for each acceptance criterion |
| `codebase-design` | `implement` | choosing a new module boundary or interface |
| `code-review` | `review-loop` | the standards and spec review each round |

Without them the Build skills still work: each one says which skill is missing and follows written-out steps in its `references/` folder instead.

Then copy [`AGENTS.md`](AGENTS.md) into the root of the repo you want agents
to work in and replace its "Checks in this repo" section. Claude Code reads
`CLAUDE.md`, so add one containing `@AGENTS.md`.

## Repo layout

```
AGENTS.md        workflow and multi-agent rules
CLAUDE.md        @AGENTS.md, for Claude Code
<name>/          one folder per skill at the root, e.g. ideation/: SKILL.md,
                 plus references/ or scripts/
```

See [CONTRIBUTING.md](CONTRIBUTING.md) to add a skill.
