---
name: writing-for-agents
description: Writes, edits and reviews instructions agents read, placing each rule where it applies and cutting lines that don't change what the agent does. Use when working on a skill, AGENTS.md, CLAUDE.md or another agent instruction file, or a document agents reach through a pointer.
---

# Write for agents

For a skill, also follow `/write-agent-skills` when installed for its structure, format and report; this skill's Rules and Pruning cover the wording. For a review, report findings without editing.

## Workflow

1. **Collect the rules.** List each rule to add, change or review. Read the target file and every document it points to on the same subject. Done when you know each rule and where it already lives, if anywhere.
2. **Place each rule** in the narrowest place that is loaded whenever the rule applies:

   | The rule applies | Put it in |
   |---|---|
   | In every repository | The user's personal instructions |
   | To all work in this repository | The main instructions of the repository's `AGENTS.md` |
   | Whenever a skill runs, in any project | That skill, changed at its source |
   | Only when skills work in this project | The matching heading of the project's `## Agent Skills` section, or a document it points to |

   If the rule already lives somewhere, change it there; anywhere else, point to it instead of restating it. A skill that must work when installed alone keeps its own instruction for each decision it makes, instead of pointing to another skill. Done when each rule has exactly one place, apart from that case.
3. **Draft** each change with the [Rules](#rules).
4. **Prune** every line you added or changed with the [Pruning](#pruning) test. List no-ops in untouched lines as proposals.
5. **Verify.** Check that every link and pointer target exists. For each rule, name one situation where it applies and confirm the agent has it loaded at that moment: in an always-loaded file, or behind a pointer it would follow before that decision.
6. **Report** with the [template](#report).

## Rules

- **Instruct, don't describe.** Write what the reader does ("Follow X for when to read it"), not what a file contains or what the agent does ("X says when…").
- **State the behavior you want.** Write the target ("It enforces this itself"), not a ban on its opposite. Keep a prohibition only as a guardrail you can't phrase positively, and pair it with the target.
- **Say what a pointer leads to and when to follow it** ("Before renaming a serialized field, read `docs/serialized-data.md`").
- **Inline what every case needs; point to what only some cases need.**
- **Group related rules.** Add a rule beside the rules on the same subject, under their heading.
- **Leave lookups to the environment.** Write down only what the agent can't find by looking: unwritten conventions, reasons behind choices, gotchas. Leave scripts, config, folder layout and `--help` output where they are.
- **Keep terms consistent.** Use one term per thing, matching the surrounding file, and say what a new term means.

## Pruning

For each line, ask: **would the agent act differently without it?**

- **No**, because the agent does it by default, or the line only explains: cut it. A reason stays when it changes what the agent does or how carefully.
- **Stale**, because the files, tools or behavior it describes changed: fix it or cut it.

Prune always-loaded files hardest: every line costs attention in every session.

## Stop and ask

- **The place is out of reach** (personal instructions, another repository, an installed copy of a shared skill): propose the text for its owner instead of editing.
- **Two places state conflicting versions** of a rule: ask which one wins before editing either.
- **A cut would drop a rule** that no remaining line or loaded file states: list it for the user instead of cutting.

## Report

```markdown
**File:** `<path>` — <updated | reviewed>

| # | Change or finding | Rule | Before → after |
|---|---|---|---|
| 1 | <what> | <rule or Pruning> | <old line> → <new line, or cut> |

**Placed elsewhere:** <rule> → <owner and proposed text>, or None
**For your decision:** <proposed cut or conflict>, or None
**Checks:** <links and pointers checked; load check per rule; what couldn't be checked>
```
