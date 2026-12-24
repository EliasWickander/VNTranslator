---
name: cleanup-commit-history
description: Splits, reorders, squashes, or rewords local commits and uncommitted work into isolated, easy-to-review commits without changing the final code, or confirms the history is already clean. Use when asked to clean up, split, tidy, or restructure commit history, or to turn a working tree into reviewable commits before a PR.
argument-hint: 'a base commit or branch, or "since <ref>"'
user-invocable: true
disable-model-invocation: true
---

# Clean Up Commit History

Rewrite local history so each commit holds one idea a reviewer can follow alone, and the last commit's tree is byte-identical to what the user had before. Never push.

## Workflow

1. **Check the rules and state.** First read the project's instructions (`AGENTS.md`), its Git Workflow guidance and the documents they point to. Their branch, staging, commit message, file grouping and editing rules take precedence. Invocation permits only the commits described here, subject to project rules. It doesn't authorize rewriting history or discarding work. Stop if a required action is forbidden; ask if permission is unclear.

	Check `git status` and `git branch --show-current`. Stop on a detached `HEAD` or a rebase, merge, cherry-pick or bisect in progress. Record the branch and original commit ID (`git rev-parse HEAD`) as `<original>`.

2. **Set the scope.** Use the base ref the user names. Otherwise identify the intended target, such as a release branch, or use the default branch. Resolve the default from the project first, else `git symbolic-ref --short refs/remotes/origin/HEAD`. Strip `origin/` for the local name. If the target is unknown or is the current branch, ask for an explicit base.

	For an inferred base, run `git merge-base HEAD <target-ref>` with `origin/<name>` when available, else the verified local ref. Never infer the branch's own tracking branch; it leaves out pushed commits. Record the base commit ID as `<base>`. Stop and ask unless it resolves to an ancestor of `HEAD`. Include every commit after it and uncommitted changes.
	- If `git rev-list --merges <base>..HEAD` prints anything, stop: a rebase drops merge commits. Offer a base after the last merge instead.
	- Check `*.PLAN.md` and plans in dedicated directories named in Documentation or Git Workflow guidance. Stop if any box in the plan is unchecked: `/execute-plan` still needs the original commits.
	- If the oldest commit in scope is already on a remote (`git branch -r --contains <oldest>`), explain that replacing published history would require a force push. Stop until the user explicitly agrees to rewriting those commits locally.

3. **Freeze the target.** Read how the project's Verification guidance builds a commit other than the current tree.
	- Before staging anything, inspect `git status --short`, the entire index (`git diff --cached`) and unstaged changes (`git diff`). List uncommitted work, including untracked files, and flag unexpected edits such as tool rewrites. Stop on unrelated staged work, even in a wanted file. Don't unstage it or fold it into the snapshot.
	- Confirm which paths and changes to keep. Leave out only clearly unrelated untracked files, such as notes or logs. If tracked edits don't belong in the snapshot, stop for the user to preserve or discard them first. If staging whole paths would erase a partial staging split, explain that and wait for consent. Confirm creation of the local backup branch, its removal if no rewrite is needed, and the temporary recovery ref below.
	- Stop if the branch or original `HEAD` changed. With nothing to commit, record `<original>` and its tree ID as `<snapshot>` and `<tree>` and go straight to the backup. Otherwise stage only approved paths with `git add -- <paths>`, never `git add -A`. From the root, review `git diff --cached --name-status` and the **entire** `git diff --cached`. Stop unless paths and content match approval and no tracked edits remain unstaged.
	- Record `git write-tree` as `<tree>`. Before commit hooks run, protect it with `git update-ref refs/cleanup-history/<branch> <tree> ""` (create only). Stop if that fails. Run `git commit -m "Temporary snapshot"` with hooks enabled. Record `git rev-parse HEAD` as `<snapshot>`; verify the same branch, sole parent `<original>`, `git rev-parse HEAD^{tree}` and `git write-tree` both equal to `<tree>`, and no unexpected edits.
	- Create `git branch backup-<branch>-history <snapshot>`, never with `-f`. Replace `/` in the backup name with `-`; if taken, list `git branch --list "backup-<branch>-history*"` and use the next free suffix. Verify the backup points to `<snapshot>` before deleting this run's recovery ref, if any, with `git update-ref -d refs/cleanup-history/<branch> <tree>`.
	- On any failure or mismatch stop immediately. Keep the recovery ref or backup and hook edits intact. Report IDs and changes; show how to recover the approved files separately (`git show <tree>:<path>` to a new file outside the repo), never reset automatically.

4. **Read the whole change.** Use recorded IDs, not moving refs. Run `git diff <base> <snapshot>`, `git log <base>..<snapshot>`, and the repository's recent `git log` for its message style.

5. **Judge the existing history.** Check each commit against the [Rules](#rules), and keep every commit that passes unchanged. The temporary commit always fails the message rule. If all pass, delete the approved backup only if still at `<snapshot>`, report that the history is already clean, and stop.

6. **Plan the smallest fix.** Pick the lightest operation that fixes what failed:
	- Only `fixup!` or `squash!` commits: `GIT_SEQUENCE_EDITOR=true git rebase -i --no-update-refs --autosquash <base>`.
	- Messages are wrong, commits are in the wrong order, or a commit (such as the temporary one) belongs inside another commit: edit a rebase todo file (see [Git without an editor](#git-without-an-editor)).
	- A commit mixes ideas, or no reorder makes every commit build: rebuild, starting at the first commit that needs it.

	List each resulting commit with its subject, its files, and what it changes, and mark which commits stay unchanged. Show the operations, including any amend, rebase, reset and [restore](#restore) steps. Require explicit approval for the proposed rewrite before running it. Ask again if the scope or the plan changes, including when step 7 or 8 revises it. If the user rejects the plan, offer to restore the original state and delete the unchanged backup after a successful restore.

	Before rewriting, verify the same branch, `HEAD` and backup at `<snapshot>`, `git write-tree` at `<tree>`, and a clean worktree except for agreed untracked files. Stop and ask on drift. Check later operations against the expected result of the last approved step.

7. **Rebuild, one commit at a time** (only when step 6 chose a rebuild). Run `git reset --hard <first-rebuilt-commit>^`. Never run `git clean`; it deletes the untracked files left out in step 3. Then for each planned commit:
	- **Rebuild the files.** Take a file whose final state belongs to this commit from the snapshot with `git checkout <snapshot> -- <path>`. Write a file that later commits change again by applying only this commit's edits to its current state. Never hand-edit a file the project's instructions forbid editing by hand: take it whole, as an existing commit has it, with `git checkout <commit> -- <path>`, and if the plan needs a state no commit has, merge those commits instead. Keep files the project's instructions say belong together in the same commit. Delete or rename files with `git rm` or `git mv`. The working tree must hold only this commit's state, so the check tests the commit itself.
		- **Script repeated edits** that several commits need, and dry-run the script on checked-out files, not `git show` output, whose line endings can differ under `core.autocrlf`.
	- **Format** text you wrote by hand, so later diffs carry no formatting noise. Never reformat a file taken from the snapshot.
	- **Check** with the project's build check, the way its Verification guidance says to build a commit other than the current tree, else with the cheapest build check, such as compiling the touched source files or parsing the edited data files. If it fails, move the missing change into this commit or merge it with its neighbor and update the plan, then get approval for the updated plan as in step 6 before continuing. If that doesn't fix it, [restore](#restore) and report.
	- **Commit.** Stage this commit's paths with `git add -- <paths>`, never `git add -A`. Check the entire staged diff against this planned commit as in step 3. Then run `git commit -F <message-file>`, never multi-paragraph `-m`.

	For a commit the plan keeps unchanged, including every commit after the last rebuilt one, run `git cherry-pick <commit>` instead. First, `git diff <commit>^ HEAD` must print nothing. If it prints something, rebuild that commit instead. If the cherry-pick conflicts, run `git cherry-pick --abort` before rebuilding it.

8. **Review every new commit as a reviewer would.** Read each `git show --color-moved=dimmed-zebra <commit>`, looking for:
	- A block moved, then moved again in a later commit.
	- A block that appears to turn into a different one, because git matched lines across a move. Compare with `--diff-algorithm=histogram` when unsure.
	- Code written in one commit and replaced in the next.
	- Lines unrelated to the commit's subject.

	Fix what you find by rebuilding from the first affected commit. If that changes the plan, get approval as in step 6 first.

9. **Verify.** The backup must still point to `<snapshot>`, `git rev-list --count <base>..HEAD` must match the plan, and `git status` must be clean apart from the agreed untracked files. Stop on drift. Compare `git rev-parse HEAD^{tree}` with `<tree>`. On mismatch inspect `git diff <tree> HEAD` and fix once; if still different, [restore](#restore) and report.

10. **Report** using the [template](#report-template). Keep the backup branch.

## Rules

- **One idea per commit.** Keep these kinds apart, in this order:
	1. Renames and moves.
	2. Refactors that change no behavior.
	3. The behavior change.
	4. New tests.
	5. Docs and changelogs.

	Put a test fix that the behavior change forces into the commit that forces it. Follow the project's convention if it keeps new tests with the change. Keep `*.PLAN.md`, `*.DECISIONS.md` and everything in the dedicated plan directories from step 2 with the commits they came with.
- **Split only when each part is worth reviewing on its own.** A small refactor that exists only to enable the change, or a few lines of test, can stay with the change.
- **Every commit builds and works without later commits.** If no reorder achieves that, propose merging the commit with its neighbor.
- **Each block moves once.** When declaration order forces a move, move the block straight to its final position, in the first commit that needs the move.
- **Write the final shape early.** Prefer a helper's final name, signature and position in the first commit that adds it, unless that needs a concept a later commit introduces.
- **No churn.** Don't add code that a later commit in the series deletes. Merge such pairs into one commit.
- **Messages.** Write the subject in the imperative, capitalized, without a period, and at most 50 characters. Add a body, wrapped at 72 characters, only when it says something the subject and diff don't. Match the repository's existing style.

## Git without an editor

Git can't open an interactive editor here:
- Prefix commands that may open one with `GIT_EDITOR=true`.
- To reword only `HEAD`, run `git commit --amend -F <message-file>`.
- For anything else, write a rebase todo file with `git log --reverse --format="pick %H %s" <base>..HEAD`, then edit it:
	- To reorder, move lines.
	- To fold a commit into the one above it, change its `pick` to `fixup`.
	- To reword, write the new message to its own file, and add `exec git commit --amend -F "<absolute-path-to-its-message-file>"` after the commit's line, or after the last `fixup` line that follows it.

	Then run `GIT_SEQUENCE_EDITOR="cp <todo-file>" git rebase -i --no-update-refs <base>`. A commit missing from the todo file is dropped, so the step 9 check must pass. If the rebase stops on a conflict, [restore](#restore) and plan a rebuild instead, with approval as in step 6.
- Run hooks even for the snapshot. Never bypass them (`--no-verify` or otherwise) without explicit user approval and permission under project rules. If a hook fails, stop and report it. After backup creation, [restore](#restore) only if safe and authorized.
- Keep temporary files in `cleanup-history/<original>/` inside the directory `git rev-parse --git-dir` prints; if that folder already exists, use the next free `-2`, `-3` suffix. At the end delete only the folder this run created.

## Restore

Before any abort or reset, verify the expected branch, operation, `HEAD`, backup, index and worktree. Proceed only if approved and safe for all other work, including untracked files. Otherwise stop, keep the backup and ask.

1. Run `git rebase --abort` or `git cherry-pick --abort` if one is in progress.
2. On the recorded branch run `git reset --hard <snapshot>`.
3. If step 3 made a temporary commit, run `git reset --mixed <original>` to leave the work uncommitted.

## Report Template

```markdown
# Commit History: <branch>, <base>..HEAD

**Result:** <N> commits → <M> commits; or `Already clean, no changes`. Final tree identical to `<tree>`: <yes, verified by tree ID>

| # | Commit | Subject | Files | Diff | Status |
|---|--------|---------|-------|------|--------|
| 1 | `<hash>` | <subject> | <files> | +<a> −<d> | <unchanged, reworded, reordered, squashed, or rebuilt> |

**Checked per commit:** <check run> → <result you saw>
**Not checked:** <what couldn't be built or run, and why>; or `None`
**Untracked files left out:** <paths>; or `None`
**Backup:** `<backup branch>` at `<snapshot>`; original HEAD `<original>`. To undo after the Restore checks: `git reset --hard <snapshot>`<, then `git reset --mixed <original>` if a temporary commit was made>. When no longer needed and still at `<snapshot>`, delete with `git branch -D <backup branch>`.
```
