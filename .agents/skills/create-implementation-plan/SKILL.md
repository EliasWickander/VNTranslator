---
name: create-implementation-plan
description: Turns a spec, design doc, or written description into a one-page implementation PLAN.md that the user can review and a fresh session can build from. Planning only — decides the "how", not the "what". Use before writing or updating an implementation plan, whether the user asked for it or agreed to it.
---

# Create Implementation Plan

Decide the **"how", never the "what"**: the input owns scope. **Never guess:** settle what the codebase can settle by reading it; ask the user only what it cannot.

The plan fixes what is expensive to get wrong and leaves the rest to the builder, the session that runs it. The builder reads the plan, the spec and design doc, the code and the project instructions, so write down only what those don't tell it.

Use the paths the user names (including `overview:` in a handoff), then the project's Documentation (spec, design-doc and plans folders) and Domain Knowledge (overview) guidance, then repository evidence. Only as a last resort use `docs/design/` and `.plans/`. A spec is `<slug>/<slug>.SPEC.md` in the plans folder unless the project says otherwise.

## Steps

1. **Read the input.** If the path is ambiguous, ask. Follow the spec's `Design` and `Overview` links and the design doc's `Builds on` references. Read the overview even if only the user or a reference identifies it.
   - **Spec**: its Out of Scope constrains the plan.
   - **Design doc**: also read the feature's spec if one exists. The design doc's rules are decided; never reopen them. With no spec and `/to-spec` installed, recommend `/to-spec <design-doc path> [overview: <overview path>]` and stop if the user agrees; continue only if they decline.
   - **Written description**: first look for the feature's own spec or design doc. Several plausible → ask which applies; one → use it as the input above; none → plan from the description.
   - Use the kebab-case slug of the spec filename (without `.SPEC`), else the design doc's, else the feature name. If `<slug>/<slug>.PLAN.md` exists in the plans folder, ask whether to update that plan or use a new slug.

2. **Investigate the codebase** without switching branches.
   - For each system the feature touches, find the owning code and data, entry points, data flow and extension points. Investigate independent systems in parallel with sub-agents when available. Read the design doc of each touched area and the project's Architecture guidance.
   - Find similar features and earlier attempts. Before following a pattern, check that it is current and sound: no newer replacement, known bug or conflict with a documented rule. A documented rule outranks existing code.
   - Verify each technical claim the plan rests on against a doc, the source, a compile or a test, never by what similar code happens to do.

3. **Choose the structure**: who owns what, how data flows, what to reuse and what to add.
   - Before settling on one, name the option that follows the current pattern and at least one credible alternative with a different owner or data flow. If there is none, say so in the report; never invent a weak one. If one option clearly wins, take it. If none does, run `/compare-designs` when installed, else compare the credible options against the checks below, and settle ties with the user.
   - Test the chosen structure. Each piece of state and each rule has one owner, in the system it belongs to. No new part only passes calls along, unless the project's guidance sanctions it. No existing part gets an unrelated second job. If the current owner is already the wrong place, propose the refactor as a first step instead of building on it.
   - Check the structure for correctness, compatibility of stored data and public interfaces, security, performance and verification, plus every area in the project's Impact Areas guidance. Change the structure where a check fails. Write a finding down only when it belongs in Contracts, Traps or Validate.
   - For each follow-up the design docs or the spec's Out of Scope describe, trace it through the code and name every part it would change. If it would reopen what this plan builds rather than extend it, rethink the structure. Don't plan for anything the design doesn't describe, and never claim in the plan that a follow-up is covered without this trace.
   - When steps change live state in stages (a deploy, a migration), settle what each possible stop or restart leaves behind.
   - When the structure adds an owner, a data flow or a contract, have one fresh sub-agent check it, on a different model than yours when the harness offers one. Give it the input's paths, the project instructions and the proposed structure, without your reasons or the options you rejected. Ask it to read the code without changing anything and answer: what will concretely go wrong or get harder with this structure, and is there a clearly better one? Tell it that "nothing" is a good answer. Check each point against the code, adopt what holds up, and take a choice to step 4 only when it belongs there. Do this once: don't send the revised structure back. Without sub-agents, skip it and say so under Missing helpers.

4. **Settle open choices with the user before writing.** Ask about gaps or conflicts in the input, conflicts with a documented rule, and choices that are costly to reverse: ownership, anything other code, stored data or people will depend on, or work the user redoes by hand. Ask with `/grill-me` when installed, passing only those choices, else in rounds, each with your recommended answer. Leave reversible choices to the builder.
   - When an answer settles or changes what the feature does, update the design doc, and the spec if a check changes: the plan and spec are deleted later. Commit those edits with the plan.
   - When the design doc has a rule that no spec criterion covers and Out of Scope doesn't exclude, recommend updating the spec first.
   - Without a spec, propose the acceptance criteria, and for a description also the non-goals, for the user to confirm. Tag each criterion with the project's Verification tags, else `[Manual]` or `[Automated]`.

5. **Order the steps.**
   - Each step is one kind of change: refactor (no behavior change), behavior, cleanup or docs. It leaves the project compiling and becomes one commit the user can review in one sitting. Split a bigger step, and merge tiny neighbors of the same kind.
   - Put refactors that make the change easy first, then behavior in the smallest units that work on their own, then cleanup and docs.
   - Include the tests an automated criterion needs in the step that meets it.
   - Mark work the agent can't do, such as in a tool it can't drive, with `(manual)`. Give it a title only: the builder writes its instructions from the finished code. Building stops at a manual step, so group manual work after the code. Put a manual step earlier only when later code depends on it or trying the result could change what is built next.

6. **Prepare the branch.** Read the project's Git Workflow guidance and follow its branch rules. Resolve the default branch when it matters: the one the project names, else `git symbolic-ref --short refs/remotes/origin/HEAD` without `origin/`; ask if unresolved. Ask before any Git write not already authorized. If HEAD or the worktree changes, recheck your findings. If the plan will be built on the default branch, its base is the commit after this step.

7. **Write the plan** as `<slug>/<slug>.PLAN.md` in the plans folder, using [the template](assets/plan-template.md). Word it with the Rules of `/writing-for-agents` when installed; the template takes precedence. Then check:
   - The user can judge who owns what from Structure alone.
   - Every criterion is met by some step, and every step serves a criterion or a project rule.
   - No line gives a method body, private name or other detail the builder can choose, or repeats the spec, design doc or project instructions.
   - No step could be followed and still produce something that surprises the user. Where one could, add the missing constraint, not the implementation.
   - It fits on about one page. If it doesn't, cut detail first, then propose splitting the feature.

8. **Commit** the plan, and any design doc or spec edits from step 4, when permitted: `Add <slug> plan`. When Git ignores the plan (`git check-ignore <plan-path>`), leave it and the spec uncommitted, and commit only design doc edits. For an update off the default branch, use `git commit --fixup=<commit that added the file>`, one per file, each folded in right away with `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash --autostash <that commit>^`; on it, `Update <slug> plan`. If the commit fails, keep the file, report the blocker and stop.

**Updating a plan:** keep decisions, step numbers, checked steps and confirmed criteria. Insert steps with a letter (`3a`). Uncheck only what the update invalidates.

**Converting an older plan** (a `Status` on each step): plan again from the spec with this skill, using the old plan and any `<slug>.DECISIONS.md` beside it as input; the log wins where they differ. Keep the choices the user made, the finished steps and the confirmed criteria. Drop everything the template has no place for.

## Stop conditions

- The input or a document it links can't be read → ask for it; never reconstruct it from search results.
- The input's core goal is still ambiguous after reading it → ask before investigating.
- The feature conflicts with a rule in the overview or a design doc → report the conflict and stop.
- The scope grows beyond the input → name the extra scope and ask.
- The feature is too large to review as one pull request → propose separately planned parts and ask which to plan first.

## Report

Write only the plan and the edits step 4 calls for; don't start building. Use project-relative paths.

```markdown
**Plan ready:** `<plan path>` (created | updated), committed on `<branch>` | not committed: <reason>

**Check first:** <the one to three structure choices or decisions most worth the user's attention>
**Runner-up:** <the best alternative structure, why it lost, and what would make it better; or why there was none>
**Structure check:** <what the sub-agent found and what you changed, or "nothing"; omit if it didn't run>
**Follow-ups:** <each designed follow-up and the parts it would change; omit if none>
**Missing helpers:** <helper needed and fallback used; omit if none>
```

Tell the user they can edit the file before it is built. When `/execute-plan` is installed, end with this label and prompt:

"Build it in a new thread:"

```
/execute-plan <plan path>
```
