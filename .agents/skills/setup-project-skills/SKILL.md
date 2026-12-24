---
name: setup-project-skills
description: Sets up the Agent Skills section of a project's AGENTS.md so shared skills know its specifics. Run after installing skills, or again when the project changes.
disable-model-invocation: true
---

# Set up project skills

Read [project-conventions.md](project-conventions.md) first. Edit only the `## Agent Skills` section of `AGENTS.md`, creating the file if needed. This skill authorizes no Git writes.

## Workflow

1. **Explore** before asking anything. Look for existing guidance under each heading:
   - **Installed skills** — what each one reads from the headings.
   - **Instructions** — `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` and `.github/instructions/`.
   - **Docs** — README, docs folders, glossary, design docs, decision records, contributing guide, pull request template.
   - **Stack and layout** — manifests, source roots, generated and third-party folders.
   - **Build, test and CI** — scripts, CI workflows and test folders. A command that can't run here is an environment limitation for Verification.
   - **Git** — documented branch, commit and review rules. Branch names and history are clues, not policy.

   Done when each heading has evidence, a conflict or nothing found.

2. **Classify the evidence** per heading:

   | Class | Example | Treatment |
   |---|---|---|
   | Existing rule | `AGENTS.md` says to build with `make check` | Preserve. Point to it; never copy it. |
   | Verified fact | CI runs `npm test`; specs live in `docs/specs/` | Use as evidence; may be stated as fact. |
   | Inferred convention | Most branches are named `feature/<slug>` | Never write as a rule. Ask when an installed skill acts on it (commit style when a skill commits); otherwise leave it out. |
   | Suggested guidance | The project uses a networking library, so late-join checks could be an impact area | Propose; write only once the user approves. |

3. **On a rerun,** keep the section's decisions. Update only what new evidence or answers change, and fix pointers that no longer resolve. If new evidence conflicts with a settled decision, explain the conflict and ask before changing it.

4. **Ask** about unresolved choices that affect installed skills, such as which checks need a person or whether plans reach the default branch. Ask one heading at a time, lead with your recommended answer, and skip what exploration settled. In an empty repository, skip the questions and preview the template. Leave unanswered questions out of the edits and list them in the report.

5. **Preview the diff and wait for approval.** Show the evidence for each new or changed line. With no `AGENTS.md`, create a concise one with the section. Otherwise add the section after the main instructions, or update it in place. With nothing to change, go straight to the report.

6. **Apply and verify:** every heading in the conventions table appears once, in order, under `## Agent Skills`; every pointer resolves; the diff contains only the approved edits. Fix a failed check once within the approved edits; otherwise report it.

7. **Report** with the template. For an unchanged rerun, say in one sentence that the section is current.

## Report

```markdown
## Agent Skills setup: <created | updated | unchanged>

| Heading | Content | Sources |
|---|---|---|
| <heading> | <pointer, inline guidance, or none defined> | <existing rule, verified fact, user answer, approved suggestion, or no evidence> |

**Open questions:** <unanswered choices and unresolved conflicts, or None>
```

## Stop conditions

- The user declines the preview → change nothing; report what you found.
- Sources conflict → ask which one wins before writing either.
- An instruction file can't be read or edited → stop and say which.
