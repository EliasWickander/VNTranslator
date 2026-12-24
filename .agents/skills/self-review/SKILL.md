---
name: self-review
description: Reviews a finished change once with two independent reviewers, fixes what is worth fixing and checks those fixes. Use when a plan has been built, or a branch, bug fix or other change is finished, and the user wants it reviewed before the manual checks or a pull request.
disable-model-invocation: true
---

# Self-review

Invocation: `/self-review [plan-path | commit range] [what the change is for]`

This is one pass: review unchanged code, decide, fix, check the fixes, done. Run a second full review only when the user asks for one.

## The test

A finding is worth raising or fixing only if it passes this test:

> Name what will concretely go wrong or get harder if this stays, and why that outweighs the cost and risk of changing finished code.

Leaving the code alone is the default: a change needs a reason, leaving it doesn't. Any kind of problem may pass, and finding nothing is a good result.

- **Usually passes:** wrong behavior someone will meet; lost or exposed data; a test that would pass with the feature broken, or that can fail at random, even rarely; structure that makes a designed follow-up clearly harder; duplication that later code will copy or that must change together; a broken project rule whose reason applies here.
- **Usually fails:** "could be cleaner"; a rule broken only on paper, such as a named constant nobody would misread; an optimization with no noticeable effect; an abstraction for a case nobody designed.

**Small fixes** skip this test. A problem is a small fix only when all of these hold:

- It breaks a written project rule, or repeats several lines of logic that exist elsewhere in the change or the project.
- The fix is local, keeps behavior the same and touches no stored data, public interface or name used outside the compiler's view.
- Nobody would need to discuss it. A matter of taste is never a small fix.

## Workflow

1. **Pin the change.** If this thread wrote the change, recommend running this in a new thread and stop, unless the user already chose to continue here.
   - Read the project's Git Workflow guidance. Use the range the user names. Otherwise resolve the default branch from that guidance, else `git symbolic-ref --short refs/remotes/origin/HEAD`. On it, use the plan's `Base` commit when it has one, else review `git diff HEAD`. On another branch use `git diff --merge-base <default branch ref>`. Include untracked files.
   - Exclude generated, vendored and third-party paths the project names, and planning artifacts (`*.PLAN.md`, `*.SPEC.md`, `*.DECISIONS.md` and the plans folder, default `.plans/`).
   - State in one or two sentences what the change is for, from the user's words, the spec or design doc, else the commits.
   - If the change is empty or its base is unclear, ask. If uncommitted edits may not belong to it, ask.
   - Record `HEAD` and `git status --short`.

2. **Start both reviewers at the same time**, as sub-agents. Give each the diff command and untracked files, what the change is for, the spec and design doc paths, the exclusions, [The test](#the-test), [For both reviewers](#for-both-reviewers) and its own section, all word for word. Leave out the plan and any reasoning about how the change was made. Without sub-agents, do the two reviews yourself one after the other, and call them weaker in the report.

   Change nothing until both have returned. If one left files in the change unread, send it back for them. If `HEAD` or the worktree changed, report it and stop.

3. **Decide.** Merge the two lists and remove duplicates. Read the code behind each finding and apply the test yourself: a reviewer's claim is evidence, not a verdict. When two findings conflict, correctness wins. Then read the plan, if there is one. Drop a finding about something the plan already accepted, unless it shows a consequence the plan didn't consider. Sort the rest:
   - **Fix:** passes the test.
   - **Small fix:** meets the small-fix conditions. When in doubt, drop it.
   - **Ask:** passes the test, but the fix would change intended behavior, depart from the plan's Structure, Contracts, Decisions or Traps, need a major restructuring, or need work only the user can do.
   - **Left alone:** a real bug that fails the test. Drop every other finding that fails it without mentioning it.

4. **Fix** everything under Fix and Small fix without asking, with the smallest change that resolves it.
   - When removing duplication, search for every copy and replace them all.
   - Before renaming or deleting anything, search for references by name, ID or stored value outside the compiler's view, using the project's Code Quality guidance.
   - Run every check the project's Verification guidance requires, else the repository's own build and tests. Never claim a pass you didn't see.
   - If a fix turns out to belong under Ask, undo only your edits for it and move it there.

5. **Check the fixes.** Send each reviewer the diff of the fixes and its findings that were fixed, or use a new sub-agent if it can't be resumed. It answers only: is each finding resolved, and did a fix break anything? Repair what it finds and check that repair the same way. If the same fix fails twice, undo it and move it to Ask.

6. **Commit** the fixes when Git Workflow and the user's permissions allow it, one commit per unrelated fix, with a subject that names the fix, and all small fixes together in one commit. Stage by path. When the change itself is uncommitted, leave the fixes uncommitted too. On the default branch, commit only when the user asks. Never push.

   With a plan, remove from its "Confirmed so far" each criterion the fixes may affect, and uncheck each affected Validate box. If Git ignores the plan (`git check-ignore <plan-path>`), only save it. Otherwise commit it apart from the code.

7. **Report** with the [template](#report) and stop. When the user answers an Ask item, do it with steps 4 to 6. If the answer changes what the feature does, update the design doc and the spec too. If it changes what the plan fixes, update those lines of the plan.

## For both reviewers

Copy this section into both prompts.

- Only read. Don't edit files, change Git state or run anything that writes to the project.
- Read the project's instructions, then every changed file in full and the code it calls or is called by.
- This is the only review. Report everything that passes the test now, however long the list, and nothing to fill it.
- Check each finding against the code before reporting it. Existing code that does the same thing doesn't prove it right.
- Return a numbered list. For each finding give the location, what is wrong, what happens if it stays, the smallest fix and what that fix could break.
- List small fixes separately, one line each: location, the rule or the code it repeats, and the fix.
- List separately any real bug that fails the test, with the reason.
- End with the changed files you didn't read, or "read everything".

## Correctness reviewer

Your subject is whether the change works. The other reviewer covers structure and code quality.

Read the project's Impact Areas and Verification guidance and the documents they point to. Look for:

- **Behavior:** cases where the result differs from the spec, design doc or purpose. Trace real inputs through the code: limits, rejected actions, repeated or simultaneous actions, order of events, interruption and cleanup.
- **Regressions:** existing behavior the change breaks.
- **Data and trust:** input from untrusted callers that isn't validated, data that reaches someone who shouldn't see it, stored data that no longer loads.
- **Tests:** a test that would still pass with its rule broken, that can fail at random, or that doesn't check what its name says.
- **Omissions:** what should have changed with this and didn't, such as callers, config, sample data and docs.

## Structure and code quality reviewer

Your subject is whether the change is in the right shape. The other reviewer covers whether it works.

Read the project's Architecture and Code Quality guidance and the documents they point to, plus every project document with rules for the kinds of files changed, such as the testing guide when tests changed. You are responsible for all of those rules: check each changed file against them. Look for:

- **Ownership:** state or a rule with two owners or in the wrong system, and feature logic inside shared code.
- **Needless complexity:** a part that only passes calls along, flags and special cases a simpler model would remove, and generic code hiding a simple shape. Propose a restructuring only when you can name what it deletes.
- **Follow-ups:** one described in the design docs or the spec's Out of Scope that would have to reopen this change instead of extending it.
- **Duplication:** logic repeated within the change, or that existing code already provides, tests included.
- **Performance:** in code that runs often, such as per frame, per request or per item in a large collection, repeated lookups, allocations or recomputed work with a noticeable cost. Say how often it runs.
- **Leftovers:** dead code, debugging output, and comments that are wrong or break the project's comment rules. Before calling code unused, check references by name, ID or stored value.
- **Project rules:** broken conventions, and names a reader would misunderstand.

## Report

Word it with `/writing-for-humans` when installed; the template takes precedence.

```markdown
**Self-review of:** <change> — <two independent reviewers | same thread (weaker)>

**Fixed:**
- <problem and what it would have caused> — `<hash>` | not committed: <reason>

**Small fixes:** <one line summing them up> — `<hash>` | not committed: <reason>

**Your decision:**
1. <problem, why it needs you, and your recommendation>

**Bugs left alone:**
- <bug> — <why it isn't worth fixing>

**Checks:** <command> — <result>
**Fixes checked:** <all resolved | what isn't>
**Next:** <next step>
```

Write `None` under an empty heading. For Next, once no decision is open: with a plan, give `/execute-plan <plan-path> validate` when installed; without one, name the manual checks the change needs, then `/pull-request` when installed.
