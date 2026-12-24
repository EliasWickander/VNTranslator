---
name: cleanup-code
description: Audits code for convention violations, duplication, dead code, hygiene issues, and local refactoring opportunities, then applies approved fixes, flagging any that change behavior. Use when the user wants to clean up code, enforce project conventions, remove dead code, consolidate duplication, or tidy a folder or the current diff before committing.
---

# Clean Up Code

List findings that cross into architecture under **Escalate to architecture**, and point the user to `/improve-codebase-architecture` when it is installed. Read [REFACTORING.md](REFACTORING.md) when evaluating local refactors or deciding whether a finding crosses that boundary.

## Sources of truth

- The project's instructions (`AGENTS.md` or equivalent) — conventions, and the paths they exclude (generated, vendored, third-party). Check against them; don't restate them in findings beyond naming the rule.
- The project's Code Quality guidance and the documents it points to — checks, detection hints and pitfalls for its stack.
- The project's design docs (see its Domain Knowledge guidance) — intended behavior, for checking hardcoded content.
- Formatter and linter config (`.editorconfig` or equivalent) — the tool-enforced subset of the conventions. If it disagrees with the written conventions, the Code Quality guidance says which wins; if it doesn't say, put the affected findings under **Decide first**.

## Scope

Use the scope the user names, or infer it from the request:

- **Diff** — default before a commit or pull request. On the default branch list only uncommitted changes with `git --no-pager diff --name-only HEAD`; elsewhere include branch commits with `git --no-pager diff --name-only --merge-base <comparison ref>`. Add untracked files from `git --no-optional-locks status --porcelain --untracked-files=all`.
- **Path** — a folder or file the user names.
- **Codebase** — use the default source roots the project's instructions or Code Quality guidance name, otherwise all project source code.

Skip paths the project excludes, `*.PLAN.md`, `*.DECISIONS.md` and the planning artifact directories named in Documentation or Git Workflow guidance (default `.plans/`). Search the whole repository for references, including excluded paths. Keep findings and edits in scope except for required migration edits approved in Step 3 and the plan updates Step 3 requires. Project exclusions and editing restrictions still apply.

**Default branch** (for Diff and commits): use the ref named in Git Workflow guidance, otherwise `git --no-pager symbolic-ref --short refs/remotes/origin/HEAD`. Keep the full comparison ref (e.g. `origin/trunk`); strip only `origin/` when comparing with the current local branch. Stop and ask if the branch is uncertain or a required ref or merge base cannot be resolved.

When splitting a codebase sweep by folder or category, have each sub-agent read the project's instructions, Code Quality guidance and linked documents, [CHECKLIST.md](CHECKLIST.md), [REFACTORING.md](REFACTORING.md) and [SAFETY.md](SAFETY.md). Pass the scope rules above, assigned paths/categories, [finding bar and Step 2 fields](#2-present-findings-in-chat) and [Risk tiers](#risk-tiers). Ask for findings only in its assignment, with those fields, or `None`. Sort them into batches yourself.

## Risk tiers

Every finding gets exactly one tier:

- **Mechanical** — behavior-preserving by inspection and local: formatting, member order, explicit access modifiers, unused imports, braces, attribute placement. Safe to batch.
- **Judgment** — behavior-preserving by argument: extract method, deduplication, dead-code removal, hot-path fixes. Each needs review.
- **Migration** — touches anything resolved by name, ID or stored value outside the compiler's view: serialized fields and data files, config, reflection or string lookups, bindings, persisted schemas, type or file renames that data refers to, removing or reordering stored enum members, and public interfaces used by code outside this codebase. When reporting or applying a `Migration` finding, read [SAFETY.md](SAFETY.md) and include the required migration steps.

A finding that also fixes a real bug — a missing unsubscribe, unvalidated input from an untrusted caller, static state that leaks between runs — is additionally labelled **Behavior change**. Call these out; never hide them inside a cleanup batch.

## Process

### 1. Sweep

Read the project's Code Quality guidance, then [CHECKLIST.md](CHECKLIST.md), and work through every category for the chosen scope. When the invocation says the change was already reviewed, skip categories 5, 6 and 9, which that review covered, but report a bug you come across. Grep for mechanical patterns; read files for judgment calls. Run the reference checks in [SAFETY.md](SAFETY.md) before reporting anything in “Dead code and orphaned files” or proposing a rename.

Group repeated mechanical violations into one finding with a file count and a few examples.

### 2. Present findings in chat

Report everything that meets the checklist, numbered once and grouped into batches in the order to apply them. Skip empty batches. Word the findings with `/writing-for-humans` when installed; the template and checklist terms take precedence.

A finding names the convention or checklist item it breaks, or a concrete cost, at a file and line. "Could be clearer" or "could be shorter" is not a cost: name what a reader would get wrong today, or what the fix removes. No findings is a normal result for clean code; never lower the bar to produce one.

Batches:

1. **Mechanical**
2. **Judgment** — hot-path fixes first; findings that change the same code go together.
3. **Behavior change**
4. **Migration**
5. **User work** — fixes only the user can make, e.g. in a tool the agent cannot drive, or in data files the project forbids hand-editing.
6. **Decide first** — findings that need a user decision or a change to the project's conventions before any fix.

Use this template:

```markdown
## Batch <n>: <name>
**Why this batch here:** <one line on its risk and why it comes at this point in the order>

**#<n>. <title>**
- **Files:** <paths, with line numbers>
- **Fix:** <the concrete change>
- **Why address:** <what's wrong, and the rule it breaks or the risk it carries>
- **Why safe:** <behavior-preservation argument; for Behavior change, the observable difference and what to check by hand>
- **Tier:** <Mechanical | Judgment | Migration> <+ Behavior change>
- **Migration:** <Migration only: the SAFETY.md steps and each required edit outside scope, by path>
```

Then give one line per checklist category with no findings, naming what was checked (patterns grepped, files read).

After the batches:

- **Minor / optional** — borderline Judgment items that still meet the finding bar, one line each, instead of dropping them.
- **Escalate to architecture** — findings beyond cleanup scope, one line each.
- **Promote to tooling** — recurring mechanical violations a formatter or linter config could enforce, and any conflicts between that config and the written conventions.

Omit any of these three sections that is empty.

Do not edit anything yet. End by asking the user: "Which of these should I apply?" If there are no batches, say the scope is clean, give the per-category lines, list any Minor / optional items, and stop.

### 3. Apply approved fixes

Only after the user approves:

- Before starting a batch, get explicit approval for each migration edit outside scope. If another path is needed, stop and ask before continuing.
- Apply one batch at a time so each can become its own commit. Never mix Mechanical and Judgment changes in one batch.
- Keep finding numbers stable for the whole session, so the user can approve single findings by number.
- Re-run the [SAFETY.md](SAFETY.md) reference checks immediately before any deletion or rename.
- After each batch, run the checks in "Verification" in [SAFETY.md](SAFETY.md), then report with the template below.
- If a check fails, fix what the batch broke within its approved findings. If you can't, leave the batch uncommitted, report the failing check and stop before the next batch.
- When the Diff scope includes a `*.PLAN.md`, or the invocation names a plan (`plan: <path>`), after each applied batch other than Mechanical, remove from the plan's "Confirmed so far" each acceptance criterion whose behavior the batch's changes can affect (when unsure, remove it), and uncheck every Validate box they can affect. When Git ignores the plan (`git check-ignore <plan-path>`), only save those edits. Otherwise commit them separately; off the default branch, with `git commit --fixup=<commit that added the plan>`, folded in right away with `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash --autostash <that commit>^`.
- If a fix turns out to need more than the finding described, stop and report instead of expanding scope.
- Before committing, follow Git Workflow guidance and resolve the [default branch](#scope). On another branch, commit each batch once the user accepts it. On the default branch, commit only when asked. Use one commit per batch. If a commit is blocked or not permitted, report it and stop before the next batch.

```markdown
**Batch <n> applied:** findings <numbers>
- Files: `<path>` — <one-line change>
- Checks: <command or diagnostics> — <result>
- Check by hand: <flows, or None>
- Behavior change: <observable difference, or None>
- Plan checks to redo: <criterion IDs and other checks, and when `/execute-plan` is installed: revalidate with `/execute-plan <plan-path>` | None>
- Commit: `<hash>` | not committed: <reason>
```
