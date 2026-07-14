# `.claude/` conventions

This directory follows a small, strict contract so the pieces stay discoverable,
composable and adoptable by another project. Three artifact types, three rules.

## The three types — and when to use which

| Type | Lives in | Is | Loaded |
|---|---|---|---|
| **Skill** | `skills/<name>/SKILL.md` | Knowledge the model *consults* | Auto-discovered by its `description` trigger |
| **Agent** | `agents/<name>.md` | A specialist *persona* with scoped tools | Invoked via delegation (`Task`) |
| **Command** | `commands/<name>.md` | A procedure the user *runs* as `/<name>` | Explicit `/<name>` invocation |

Rule of thumb: if the model should *read it when a situation arises* → skill. If a
human *runs it on demand* → command. If it *does work autonomously with a defined
scope* → agent. A long runbook that is both consulted and invoked is kept as a skill
(canonical procedure) with a **thin command wrapper** that points to it — see
`commands/pr-preflight.md` → `skills/pr-preflight/SKILL.md`. Never duplicate the body.

## Frontmatter contract (required)

**Skill** — `skills/<name>/SKILL.md`:
```yaml
---
name: <kebab-case, matches folder>
description: <what it covers + an explicit "Use when/whenever …" trigger>
---
```
Supporting files (`CHECKLIST.md`, `layout.md`, …) sit beside `SKILL.md` and need no
frontmatter; reference them from the skill body.

**Agent** — `agents/<name>.md`:
```yaml
---
name: <kebab-case>
description: <role + "Use proactively when …">
tools: <least-privilege list — reviewers get Read, Grep, Glob only>
model: <opus | sonnet | haiku>
---
```

**Command** — `commands/<name>.md`:
```yaml
---
description: <one line>
argument-hint: <shown at the prompt; omit if no args>
allowed-tools: <restrict when the command touches the shell/git>
model: <opus | sonnet | haiku>
---
```
Body may use `$ARGUMENTS`, `@path/to/file` references, and `!`​`shell`​`` inline execution.

## Model tiering (deliberate, not incidental)

- **`opus`** — planning and decomposition (`orchestrator`, `/plan-feature`,
  `/implement-feature`). Where judgment and cross-cutting reasoning pay off.
- **`sonnet`** — review and implementation specialists. The workhorse tier.
- **`haiku`** — mechanical, well-specified tasks (`/commit`).

## Least privilege

Read-only reviewers (`code-reviewer`, `security-reviewer`) declare `tools: Read,
Grep, Glob` and cannot edit. A reviewer that can write is not a reviewer. Commands
that touch git/shell declare a narrow `allowed-tools` (see `commands/commit.md`).

## Adapting this to another project

Portable as-is: the *shapes* — invariant-driven `CLAUDE.md`, anti-pattern-paired
skills, read-only reviewers, the plan → implement → preflight command flow, model
tiering, the skill-vs-command rule above.

Project-specific (treat as worked examples, not literals): table names, migration
numbers, component names, the domain glossary (`forecast-domain`), and the exact
file paths in `scope-guard` / `code-reviewer`. Swap these for your own; keep the
structure. The value of a rule is the anti-pattern it encodes, not the identifier.
