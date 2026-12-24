---
name: execute-plan
description: Builds an implementation plan (`*.PLAN.md`), one commit per step when authorized, and stops for the user's review, hands-on work and final checks. Use when the user says to start or continue a plan or do step N, gives review feedback on the last run, or brings review findings to fix.
disable-model-invocation: true
---

# Execute plan

Invocation: `/execute-plan <plan-path> [step-number | validate]`. A run builds every code step up to the next `(manual)` step or the end of the steps, then stops for review. Never start the next run in the same turn.

**What the plan fixes:** Structure, Contracts, Decisions, Traps and each step's constraints. Stop and ask before departing from any of them. Everything else is yours to choose, following the code and the project instructions.

**What the boxes mean:** a code step is checked when it is committed, a `(manual)` step when the user confirms it is done, a Validate check when it has passed, and the criteria line when every criterion is confirmed. The plan is validated when every box under Validate is checked.

## Workflow

1. **Read** the plan, the spec or design doc it names, and the project's Git Workflow guidance. Missing or ambiguous path → ask. If the current branch isn't the one Git Workflow calls for, ask before switching. If the worktree has uncommitted changes, ask whether they belong to an unfinished step or are unrelated.
   - If the plan uses the older format (a `Status` on each step), offer to convert it with `/create-implementation-plan` when installed, and stop.

2. **Handle the user's message.**
   - A question → answer it and stop. It approves nothing.
   - Requested changes or review findings → [Fixes](#fixes).
   - A manual step reported done → verify what you can and run the checks from step 4, check its box, commit the files it names under its title, and go to step 3. Reported unfinished → leave it unchecked and stop.
   - Start, continue, `validate` or a step number → step 3.

3. **Pick the run.** A named step is the whole run; if an earlier unchecked step must come first, say so and stop. Otherwise start at the first unchecked step:
   - Code step → step 4.
   - `(manual)` step → step 5.
   - No unchecked step → [Validate](#validate) if the user asked for it or says the review is finished, else [Before Validate](#before-validate). If every Validate box is checked too, say the plan is finished and stop.

4. **Build one step at a time.**
   - Load any available skill that matches the work, for how to do it only; it can't widen the scope or authorize a Git write.
   - Keep to the step. Report a problem outside it instead of fixing it.
   - When following existing code, reuse its approach, but check that each setting and assumption in it fits here.
   - Settle what the code can settle by reading it. Ask one question, with your recommendation, about anything else that matters. When the user's answer, here or in review, is one a later thread could undo, add it to Decisions.
   - If the code contradicts the plan, or the step needs a change to something the plan fixes, stop: keep the edits uncommitted, and report the problem with a proposed change to the plan. Once the user approves, update the plan's lines that later steps rely on and continue. Never revert without approval.
   - Once the step's code is complete, reread its diff once, before the checks below. Look for code that repeats itself or something the project already has, leftovers, and broken project rules. Fix what you find without reporting it.
   - Run every check the project's Verification guidance requires after a step. If it requires none, run the cheapest relevant one it names, else the repository's scripts. Fix what the step broke; report failures that were there before. Never claim a pass you didn't see.
   - Commit the step with its title as the subject, then check its box. Put the reason for a choice the user might question in the commit body.
   - Continue with the next code step. Stop building at a `(manual)` step and go to step 5, or after the last step, or when context is getting long.

5. **Hand over a manual step.** Write its instructions as unchecked sub-items under the step, from the finished code: each exact action, where to do it, and the names as they now exist. Leave out what is already in place. Commit the plan, then report and stop.

## Fixes

Apply only the changes or findings the user chose. Given a pull request instead of its comments, read them (`gh pr view <number> --comments` and `gh api repos/{owner}/{repo}/pulls/<number>/comments`), list them numbered, recommend fix or skip for each, and ask which to fix. Recommend a fix only when leaving the problem has a concrete consequence that outweighs the cost and risk of changing finished code.

1. Ask first about any finding that contradicts the spec or something the plan fixes. If the user approves a change in behavior, update the design doc and the spec with it: the spec is deleted later, so the design doc must be right.
2. Fix them directly, without adding plan steps, and run the checks from step 4. If a fix needs work from the user, add a `(manual)` step at the end of the steps with its instructions.
3. Remove from "Confirmed so far" each criterion the fixes may affect, and uncheck every affected Validate box.
4. Commit with a subject that names the fix, one commit per unrelated fix. Report and stop. If the review hasn't run yet, repeat its prompt from [Before Validate](#before-validate); otherwise point to `/execute-plan <plan-path> validate`.

If the same step needs a second round for the same problem, suggest reverting its commits and changing the plan instead of patching again.

## Before Validate

The review changes code, which invalidates manual checks, so it comes first. When `/self-review` is installed, print this label and prompt, then stop:

"Review the change in a new thread:"

```
/self-review <plan-path>
```

It fixes what it finds. Name any other review the project's Git Workflow requires, then say to run `/execute-plan <plan-path> validate` once the review is finished.

## Validate

1. **Run the automated checks** in the plan's Validate section and the project's Verification guidance. Check a box only on a pass you saw, and add each criterion a passing check covers to "Confirmed so far".
2. **Compare the full change with the plan:** `git diff <base>` plus untracked files, without the plan, spec, design doc and uncommitted changes the user said are unrelated. Report where Structure, Contracts or Decisions don't match the code, any step whose change is missing, and any behavior nothing asked for.
3. **Hand the manual checks to the user:** each unconfirmed criterion by number, with its setup and exact actions, grouped by setup, plus the other unchecked items. List automated criteria that no check covers separately, and ask whether to add a check or confirm them by hand. Commit the results so far, then report and stop.
4. **Record manual results only when the user confirms them**, in "Confirmed so far" and the boxes. "Continue" confirms nothing. A failure or mismatch goes to [Fixes](#fixes) once the user chooses to fix it; note an accepted difference in Decisions.
5. **Finish** when every box is checked. Commit the plan. Say so if the review was skipped.
   Off the default branch, when `/pull-request` is installed, print:

   "Open or update the pull request:"

   ```
   /pull-request <plan-path>
   ```

   Once the user says the pull request is ready to merge, offer to delete the plan and its spec, unless Git Workflow says to keep them. First check that the pull request lists the checks and their setups.

### Base

Resolve the default branch from Git Workflow, else `git symbolic-ref --short refs/remotes/origin/HEAD`; strip `origin/` for the local name only. On the default branch, `<base>` is the plan's base commit; elsewhere it is `--merge-base <default branch ref>`. Unresolved → ask.

## Report

```markdown
**Run: <steps built, fixes or Validate>** — stopped for <your review | manual step n | question | Validate results | long context>

- **Committed:** `<hash>` <subject>, one per commit, or none
- **Checks:** <command> — <result>
- **Worth a look:** <choices the user might question, and problems found outside the steps; omit if none>
- **Your turn:** <review, actions, checks by criterion, or the question>
- **Next:** <what the next run does>
```

If the run stopped for long context, add: "Continue in a new thread:" with `/execute-plan <plan-path>` in a code block.

## Boundaries

- When Git ignores the plan (`git check-ignore <plan-path>`), only save plan and spec edits, and skip every step that commits them. Otherwise commit them apart from code. Off the default branch, use `git commit --fixup=<commit that added the file>`, one per file, and fold each in right away with `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash --autostash <that commit>^`. Report hashes from after the fold, and say when the next push must be a force-push. On the default branch, use `Update <slug> plan` or `Update <slug> spec`.
- Commit only what this workflow calls for, when Git Workflow and the user's permissions allow it; otherwise stop before staging and ask. Never include unrelated edits. Push only when the user asks.
- If a commit fails, keep the edits, leave the box unchecked, report the blocker and stop.
- Don't update the plan to describe finished code. Edit only its boxes, confirmed criteria, manual-step instructions and changes the user approved.
