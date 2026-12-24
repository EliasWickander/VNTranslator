---
name: write-agent-skills
description: Creates, edits, and reviews agent skills. Use when writing a new skill, changing a SKILL.md or its supporting files, or reviewing a skill's triggers, workflow, or instructions.
---

# Write Agent Skills

## Workflow

1. **Locate the owner.** Read the project's instructions and check existing skills. A skill listed in `skills-lock.json`, or one the instructions say comes from another repository, is shared: edit it only in its source repository, never in the installed copy, and report review findings as proposals for that source. If only the project needs a rule, extend its guidance instead of copying a shared workflow. For a project-only workflow, use the project's skill directory (default `.agents/skills/<name>/`). Ask if the owner or target is unclear.
2. **Define the contract.** Read the existing skill and its supporting files when present. Identify the user requests it should and shouldn't match, required inputs, decisions, outputs, handoffs and stop conditions. Resolve consequential gaps before writing.
3. **Apply the rules below.** Follow `/writing-for-agents` when installed for the wording and placement of each instruction: its placement table (Workflow step 2), Rules and Pruning, not the rest of its Workflow or Report. If it isn't installed, continue and report that under Checks. For a review, report findings without editing. Otherwise create or change only the requested files. Keep names unique across categories. Set `disable-model-invocation: true` for manual-only skills and preserve it on existing ones.
4. **Verify.** Check the frontmatter, folder name and links. Walk through a representative request, a nearby request it shouldn't handle and a stopping case; for a manual-only skill, check that its description still lets the user find it. Check what the agent can actually read in the installed layout. Report any check you couldn't run.
5. **Report** with this template. For moved or removed instructions, add the preservation table below.

   ```markdown
   **Skill:** `<path>` (source: `<repository and path>`, for a shared skill) — <created | updated | reviewed>

   | # | Finding or change | Rule | Evidence | Proposal |
   |---|---|---|---|---|
   | 1 | <what> | <rule name> | <quoted line> | <edit, or applied> |

   **Checks:** <what ran and the result; what couldn't run and why>
   ```

## Format

### Structure

```
my-skill/
├── SKILL.md          # Required: frontmatter + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
└── assets/           # Optional: templates, resources
```

### Name

- Max 64 characters; lowercase letters, numbers, and hyphens only
- No leading, trailing, or consecutive hyphens
- Matches the parent directory name
- Specific to the task (`write-agent-skills`), never generic (`helper`, `utils`); follow the naming pattern of the existing skills

### Description

- Non-empty; max 1,024 characters; no XML tags
- 1–3 sentences: first what the skill does, in third person, then `Use when...` with the specific triggers
- Add `Do not use for...` only when a similar task could be confused with it

### Supporting files

- Move content to `references/` when `SKILL.md` nears 500 lines, or when only some tasks need it; keep the essential instructions in `SKILL.md`
- Link files in `references/`, `scripts/`, and `assets/` directly from `SKILL.md`, never from other references, and state when to read, run, or use each one

## Principles

### Declare an exact scope

The frontmatter description is the discovery surface. Focus it on user intent, not implementation: put the main use case first and name the relevant tasks, tools, file types, or outputs that should load it.

### Own one workflow

A skill has one clearly defined responsibility. If a task requires multiple distinct workflows, split it across separate skills rather than folding them into one. Keep skill boundaries clean and never create delegation loops between skills.

### Sequence the workflow into steps

Write the workflow as explicitly numbered steps rather than an unordered list. Each step states one action and the condition that must hold before moving on. State the required inputs and expected outputs, and make each decision point and its condition explicit.

### Define the output format

When a skill reports findings, proposals, or summaries back to the user, give it a concrete Markdown template or table schema to fill in.

### Define each rule once

A rule lives in exactly one skill or instruction file. Search existing files before adding guidance; if another file could apply to the same decision, explicitly defer to the owning file rather than stating another version of the rule.

### Link to the source of truth

When a skill references commands, paths, options, versions, or conventions that can change, link to the file or authority that defines them rather than copying them inline. Link to the specific file, not an open-ended reference. Keep a short example only when stable and necessary to perform the workflow.

If a required external source or tool is unavailable, stop and ask the user for guidance. If it is explicitly optional, skip it and report that limitation.

### Keep instructions minimal

Write only what the agent needs to complete the task correctly, in short, direct instructions with consistent terms. Do not restate context or concepts the agent already knows, and do not add defensive instructions for edge cases that are not expected to occur. Give exact steps for fragile tasks and allow flexibility elsewhere. Explain non-obvious rules briefly, and add examples only when they clarify an instruction.

### Account for every cut

When trimming, rewriting, merging, or deleting skill content, map each removed instruction to the place that still states it, or list it for the user as dropped. It counts as covered only when the same instruction, not a related description or example, is in a file the agent loads at the same point or earlier.

### Define the stopping conditions

Specify when the agent must stop, revert, or ask for guidance rather than continuing to force a failing workflow. Do not let the agent guess through cascading errors or unexpected failures.

## Preservation table

For a check moved into project guidance, verify the skill reads its new owner before the decision. Preserve settled decisions, acceptance-criterion IDs, setup requirements, progress, review findings and next-session prompts across handoffs. Each workflow must also work when started on its own.

| Original check | New owner or dropped | When the skill reads it | How verified |
|---|---|---|---|
