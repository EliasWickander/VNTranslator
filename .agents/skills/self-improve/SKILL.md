---
name: self-improve
description: Turns a user's correction into a durable fix in the skill, doc, or check that should have steered the agent, or proposes a new one when none fits. Use when the user rejects, reverts, or overrides the agent's output or approach on something a skill, doc, or check covers or should cover, or states a standing preference.
---

# Self-Improve

"Skill/doc" means any standing instruction (`SKILL.md`, `AGENTS.md`, convention doc, rules file); a "check" is a lint rule, hook, or CI job.

## Workflow

1. **Capture the lesson.** Finish the user's current task first. State in one line the principle the feedback implies, so the incident is one case of it ("Mock external HTTP in unit tests", not "the agent mocked the wrong call"). Keep a lesson only if it changes what the agent does by default and is likely to recur beyond this task; otherwise fixing the output was enough. Move on when each kept lesson is one durable rule.

2. **Locate the target.** Search skills, `AGENTS.md` and the docs it points to, then decide in this order, applying every case that fits:
	1. **Rule already exists but did not fire:** find why (buried, in a doc the agent would not open for this action, scoped or worded too narrowly, unenforced) and fix that cause.
	2. **Mechanical lesson** (any fixed pattern: banned API, import shape, file location): read the repo's analyzer and lint config, check scripts and CI, and propose a check when one of them can host it, extending or fixing an existing check before adding one. Otherwise, or if the user declines the check, write a prose rule.
	3. **Scope:** would the lesson hold in an unrelated project?
		- **Yes, for all work in every repository** → the user's personal instructions.
		- **Yes, when a skill's workflow runs** → that shared skill, changed in its source repo. An installed shared skill (listed in `skills-lock.json`, or a copy a sync or symlink maintains): never edit the installed copy.
		- **No** → project knowledge, never a shared skill. A standing rule that applies even when no skill runs goes in the general instructions of `AGENTS.md`. Knowledge a skill needs goes under the matching heading of its `## Agent Skills` section (Domain Knowledge, Architecture, Impact Areas, Code Quality, Verification, Git Workflow, Documentation), or in a doc that heading points to; follow the project's Documentation guidance for where documents belong.
	4. **No fitting target** → propose a new skill (recurring workflow), rule (standing constraint), or the closest doc. Grow an existing section or doc before creating one. A new doc needs a pointer under the `AGENTS.md` heading whose skills need it, saying when to read it.

	**Context cost:** always-loaded docs hold mostly pointers; a review-only rule goes in a review-time doc.

	**Approval:** with several lessons or an uncertain target, propose all placements in one table and wait for the user to accept them; otherwise go straight to step 3. Move on when every lesson has one target.

3. **Draft the edit.** Write the least text that fully captures the rule: agent-agnostic ("the agent", never a vendor name), no process narration. Tighten, replace or merge an existing rule before adding one, and remove any line the new rule makes redundant. Lessons sharing a target become one diff. For a new or changed skill, follow `/write-agent-skills` when installed. For any agent instruction, follow `/writing-for-agents` when installed for its wording and pruning. Draft a check outside the repo and run it on a reproduction of the mistake (must fail) and on the corrected case (must pass). Move on when each proposal is filled in per the template below.

4. **Apply on approval.** After applying a change to an installed shared skill's source, offer to commit and push it, then update the project's installed copy, following each repository's Git Workflow guidance; say the update also pulls every other unsynced source change. Without the user's go-ahead, tell them the project gets the change with its next update. Done when every lesson is applied, declined, already covered, or waiting on the user.

5. **Report** with the closing template below.

## Report Template

Proposal, one per target:

````markdown
### <one-line lesson>

**Target:** `<path>` — <existing | new, linked from `AGENTS.md` § <heading>> <; source `<repo and path>` when it is an installed shared skill>
**Why the rule did not fire:** <only when the rule already existed>
**Reverses:** <old rule> → <feedback> → <replacement> <only when it reverses a rule>
**Status:** not applied — awaiting approval
**Net change:** <+n / −n lines in the target>

```diff
<change>
```

**Check proof:** fails on mistake: <result>; passes on fix: <result> <or: untested — reason> <only for a check>
````

Placement table, when there are several lessons or an uncertain target:

```markdown
| Lesson | Target | Existing / new |
| ------ | ------ | -------------- |
```

Closing report:

```markdown
| Lesson | Result | File |
| ------ | ------ | ---- |
| <lesson> | applied / declined / already covered / awaiting user | `<path>` |
```

## Stop Conditions

- Never edit a skill, doc, or check without approval of the concrete diff.
- If a lesson reverses an existing rule, stop and show the old rule, the feedback, and the replacement; the feedback may be context-specific rather than a true reversal.
- If you are unsure whether a lesson is durable, where it belongs, or whether a new target is needed, ask before drafting.
- If the target is not writable or its canonical source cannot be found, propose the text for its owner and ask; continue the others.
- If a check cannot be run here, label it untested; never claim it passes.
