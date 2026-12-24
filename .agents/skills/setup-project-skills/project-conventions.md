# Project conventions

Projects give shared skills their guidance in the `## Agent Skills` section of `AGENTS.md`, under fixed headings.

## The headings

Use exactly these level-three headings, in this order, under `## Agent Skills`, even in an empty project:

| Heading | What belongs here |
|---|---|
| Domain Knowledge | Terminology, domain rules and authoritative sources |
| Architecture | Responsibilities, dependencies and state ownership |
| Impact Areas | Consequences to investigate when making a change |
| Code Quality | Coding conventions, specialized checks and pitfalls |
| Verification | Builds, tests, manual checks and environment limitations |
| Git Workflow | Branches, staging, commits, reviews and permissions |
| Documentation | Where documents belong and how to maintain them |

Put rules that restrict editing (generated folders, files only a tool may change) in the main instructions, not under a heading: they apply even when no skill runs. A heading may point to them.

## Writing under a heading

Under each heading, write one of these:

- brief inline guidance;
- pointers to other parts of `AGENTS.md` or to documents, with when to read each;
- an explicit statement that the project defines nothing for it yet, such as "No project-specific impact areas defined yet", instead of creating an empty document.

Organize a new document by subject, not by the skill that reads it.

## Reading the guidance

A skill reads the heading it needs before the decision it affects, not all of them up front.

| Situation | What the skill does |
|---|---|
| The heading has guidance or points to a document or another part of `AGENTS.md` | Apply it, reading the referenced material first. |
| The heading says nothing is defined | Use only the skill's own checks. |
| The heading or `AGENTS.md` is absent | Use repository evidence and sensible defaults. Never require setup just to use a skill. |
| Essential information is missing, stale or conflicting | Resolve it from authoritative evidence when possible. Ask before a consequential decision. Skip an optional input that is unavailable and report the limitation. |

Permissions:

- Project guidance adds to a skill's own checks; it never replaces them.
- Missing guidance grants no permission.
- Invoking a skill authorizes only the commits its workflow calls for, where project rules allow them.
- Get explicit approval before pushing, rewriting history or discarding work.
- A skill cannot override editing restrictions.

Within the project's instructions and the user's permissions, follow, in order: the user's explicit directions, documented project rules, established repository patterns, then the skill's defaults. A pattern seen in the code is evidence, not a rule: when you rely on one, say so.

## Template

Copy this into `AGENTS.md`, then replace each "defined yet" line the project has guidance for.

```markdown
## Agent Skills

Project guidance adds to each skill's own checks; missing guidance grants no permission. Where a heading defines nothing, use only the skill's own checks. Keep project knowledge here or in the documents it points to. Edit shared skills at their source, never in installed folders: updates overwrite them.

### Domain Knowledge

No project-specific domain knowledge defined yet.

### Architecture

No project-specific architecture guidance defined yet.

### Impact Areas

No project-specific impact areas defined yet.

### Code Quality

No project-specific code quality guidance defined yet.

### Verification

No project-specific verification defined yet.

### Git Workflow

No project-specific Git workflow defined yet.

### Documentation

No project-specific documentation guidance defined yet.
```
