---
name: fresh-eyes-review
description: Reviews a changeset with a fresh-context agent that never saw how it was made, catching what the authoring context reads past. Use when the user asks for a fresh-eyes or independent review of a change, or when another skill hands over a changeset to review.
disable-model-invocation: true
---

# Fresh-eyes review

A context that produced a change reads its intent, not its text, so same-context review misses what a fresh reader would catch.

## Workflow

1. **Resolve the inputs.** The changeset: whatever the invocation names — a branch, a commit, a diff range, a draft vs its original. Given none, infer it from the session — usually the work just finished, committed or not; no VCS required. With no session context to draw on, fall back to Git. Resolve the default branch from Git Workflow guidance, else `git symbolic-ref --short refs/remotes/origin/HEAD`. Strip `origin/` for the local name, not the comparison ref. On that branch review `git diff HEAD`, otherwise `git diff --merge-base <ref>`. Include untracked files. If the branch or base is unclear or the diff and untracked list are empty, ask what to review.

   Pin the changeset as concretely as the environment allows — a diff or commit range where one exists, otherwise the touched files, with their prior state when reconstructable. Planning artifacts (step 3) are never part of it, tracked or not.

   Alongside it, give a short statement of what the change is supposed to achieve, when one exists (the task as stated, or the spec or design doc it implements). When this session authored the change, never include the session's own reasoning, plan, or messages — leaked rationale recreates the blindness the fresh context exists to remove. Strip what the change deliberately leaves for later, whatever its source: naming it walls off the omissions lens in the [Default mandate](#default-mandate).

   Done when changeset and intent are pinned down and free of authoring context.
2. **Confirm the prompt.** Assemble the reviewer prompt — changeset, intent, the [Default mandate](#default-mandate) (or the mandate the invocation gives) and the exclusions in step 3, and any further reviewer instructions the invocation supplies (e.g. what to report back). When the invocation supplied changeset, intent, and mandate explicitly (e.g. a driving skill), nothing was inferred, so skip the confirmation and proceed. Otherwise show the prompt to the user verbatim and wait for approval; fold any doubt about an inferred changeset into the proposal rather than asking separately. Text emitted before a tool call may not be displayed, so end the turn with the prompt and a plain-text ask, or embed the prompt in a question tool.

   Done when the user has approved the prompt, as shown or amended — or the explicit-inputs skip applied.
3. **Spawn one fresh-context reviewer** (a subagent or equivalent isolated session, e.g. a non-interactive run of the agent's own CLI with the prompt) with the prompt, free to read any surrounding project material — except the paths the prompt lists as excluded:
   - any exclusions the invocation supplies;
   - when this session authored the change, session-authored files that are not part of it (plans, notes, scratch), since a fresh context cannot tell them apart;
   - always the task's planning artifacts (`*.PLAN.md`, `*.DECISIONS.md` and any dedicated plan directories named in Documentation or Git Workflow guidance). They carry authoring reasoning whichever session wrote them. Exempt only an artifact itself under review, and the feature's spec (`*.SPEC.md`): it is never part of the changeset, but the reviewer may read it, since it states what was asked for.

   Keep the review read-only as described in [Read-only check](#read-only-check). If the harness cannot isolate a context, fall back to an adversarial pass over the same inputs in the main session.

   Done when an isolated reviewer has returned its findings, or the fallback pass ran and its result is flagged as same-context (weaker) — and each repo or directory the reviewer may run in has been checked against the starting state. Remove only files confirmed created by the review; report modified, deleted or unattributed files and any Git changes.
4. **Report back** with the [template](#report). Relay every finding intact — location and failure scenario included — plus whatever else the reviewer was instructed to return. When there are findings, add the session's own assessment: recommend fix or skip for each, weighing how likely its failure is here against what the fix costs to build and maintain. Word it with `/writing-for-humans` when installed. Never silently drop or soften a finding. What to do with the findings is the caller's decision, not this skill's.

   Done when every reviewer finding appears in the report.

## Read-only check

The review changes no project or Git state. Disable test and probe outputs or direct them to scratch space. Before spawning, save a marker and each working directory's file list there: `git ls-files -co --exclude-standard` (skip ignored caches), otherwise `find <dir> -type f -not -path '*/.git/*'`. In Git also record HEAD, staged and unstaged diffs. Afterwards compare those snapshots, file lists and files newer than the marker. Report unexplained changes; timestamps alone don't show who wrote a file.

## Default mandate

Use these lenses unless the invocation redirects them (e.g. security only); the finding standard and return requirements below apply to every mandate. The reviewer looks for:

- **Regressions and correctness**, in every area the project's Impact Areas guidance names, including contradictions with surrounding code, rules, or docs. Matching surrounding code is not correctness: verify any pattern the change extends or mirrors is itself sound, since completing a broken rollout inherits its breakage.
- **Ambiguities** a reader without context would trip on.
- **Intent**: when an intent statement was given, whether the change does what it says.
- **Omissions**: what the change should have touched and didn't. An altered contract (file format, payload, schema, config or CLI surface) has counterparts that must move with it — templates, samples, fixtures, seed data, docs. Find those by content, not location: they often sit outside the changed tree and its stack, and a literal a changed file copies from a shipped artifact (a header row, a sample payload) names one. A deferral the submission itself states — a commit subject or the intent statement — is a claim to test, not scope conceded.

Be tough but grounded, aimed at mistakes that matter: every finding names its location and a concrete failure scenario. Mark each finding **Blocker** (wrong behavior, or lost or exposed data) or **Worth fixing**. Style nits, speculation, and padding are out of scope, and zero findings is a valid outcome. Out of scope bounds what is reported, never what is investigated: a pre-existing anomaly in the mechanism the change touches is a reason to audit it.

Besides what the invocation asks, the reviewer returns its findings numbered and what in scope it did not read, by name (or that it read everything).

## Report

```markdown
**Fresh-eyes review of:** <changeset> — <isolated reviewer | same-context fallback (weaker)>
**Intent given:** <statement, or none>

| # | Severity | Location | Finding | Failure scenario | Proposed fix |
|---|---|---|---|---|---|
| 1 | <Blocker / Worth fixing> | <path:line> | <what is wrong> | <concrete case that fails> | <the correction, and any migration> |

or `No findings`.

**Not read:** <what in scope the reviewer did not read, by name, or "read everything">
**Unexpected changes:** <modified, deleted or unattributed files and Git changes, or None>
**Other requested output:** <whatever the invocation asked the reviewer to return, or None>
**Assessment:** <fix or skip for each finding, with the reason for each skip; omit when there are no findings>
```
