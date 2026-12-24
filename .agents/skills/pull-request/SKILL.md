---
name: pull-request
description: "Prepares a pull request using the project's template and, with approval, pushes the branch, opens or updates the PR and requests review. Use when the user asks to open, create, or update a pull request or its description."
disable-model-invocation: true
---

# Pull request

Invocation: `/pull-request [plan-path]` authorizes preparation only. Never commit or rewrite local history. Pushing, creating or editing a PR and requesting review require explicit approval in step 4.

## Workflow

1. **Resolve the inputs.** First read the project's Git Workflow guidance and its referenced instructions. Follow its restrictions, prerequisites, title, template, push and review rules.
   - Verify GitHub access (`gh auth status`) and identify the source push remote and target repository separately (`git remote -v`). Stop and ask on missing access or ambiguity. Use `-R <target>` for all `gh pr` commands and the target's owner/repo for API calls.
   - Resolve the default branch from the project, else `gh repo view <target> --json defaultBranchRef`. Compare its local name with `git branch --show-current`; stop on the default branch or detached `HEAD`. Ask if unknown.
   - Find the open PR with `gh pr list -R <target> --state open --head <branch> --json number,title,body,url,baseRefName,headRepository,headRepositoryOwner`. Match the source repository too. Update a unique match; stop on lookup failure. For creation use `<branch>` within one repo or `<source-owner>:<branch>` for a supported fork. Stop before pushing if the source can't be addressed unambiguously or multiple PRs match.
   - Use the existing PR's base, else the intended base or target default. Resolve its tip with `git ls-remote --heads <target-url> refs/heads/<base>`. Use that exact commit for `git diff --merge-base <base-id> HEAD` and `git log <base-id>..HEAD --oneline`. Stop and ask if unavailable locally, unclear or without a common ancestor.
   - Read the project's template, else `.github/pull_request_template.md` if present. Without a plan path, check the branch's changes and history for an associated plan using Documentation and Git Workflow guidance, dedicated plan directories and `*.PLAN.md`. Ask if unclear; use the no-plan workflow only when none applies. Read the plan if applicable.

2. **Check it is ready.** Stop and report:
   - `git status --short` shows uncommitted or untracked files the change needs: they would be missing from the pull request.
   - A required project prerequisite is missing (including cleanup or review without its skill). Ask for confirmation when the evidence is unclear; don't bypass required checks.
   - With a plan: any step or Validate box is unchecked → name the gaps. Ask whether to open anyway only when project rules allow it.

3. **Write the title and description.** Default to a short imperative title. Without a template, use Summary and How to verify. Otherwise follow the template's section order and comments, remove the comments and omit optional sections only when inapplicable. Fill the Summary per [Summary](#summary). Take acceptance criteria and which passed from the plan (their text and setups from the spec when the plan lists only IDs; include both, because the spec is deleted before merging), and changes the user made by hand from the plan's `(manual)` steps. Use the terms of the project's glossary (Domain Knowledge guidance), and follow `/writing-for-humans` when installed for the wording. Never mention the plan, the spec or their folder; link the design doc instead. Updating → rewrite the whole description from the current change, not only the parts that moved.

4. **Preview the actions and wait for explicit approval.**
   - Check the source tip with `git ls-remote --heads <source-push-url> refs/heads/<branch>`. Skip the push if already current. Use a normal push for a new branch or fast-forward. Otherwise inspect `git log HEAD..<remote-tip> --oneline`; stop on unknown or unexpected remote work. Propose a force push only if project rules allow it and a verified rewrite of published history requires it.
   - Use the project's reviewer, otherwise only one the user names. Request review only for a new pull request or when `HEAD` differs from the `commit_id` of that reviewer's latest review (`gh api repos/{owner}/{repo}/pulls/<number>/reviews --paginate`); otherwise request none.
   - Show the push destination and mode (or no push), source and target repos, branches and tips, exact `--head` for creation, `HEAD` ID, PR number for edits, reviewer or none, and full title and body. For a force push show why, which commits it replaces and the exact flags. Ask for explicit approval of the actions, including any force push, not just the text. Apply edits and show the revised preview for approval. Never infer permission from a rebase, project flags or missing guidance.

5. **Run only the approved actions.** Recheck the current branch, `HEAD`, source push URL and tip, target and base tip against the preview. If anything changed, stop and refresh approval. On any command failure stop and report the output. Never retry a rejected push or escalate to force.
   - Normally `git push -u <source-remote> <branch>`. For an explicitly approved force push, use the project's safer lease flags (such as `--force-with-lease --force-if-includes`), otherwise `--force-with-lease=refs/heads/<branch>:<reviewed-remote-tip>`. Never use blind `--force`.
   - Stop unless the source branch now points to the approved commit and any existing PR still matches the approved source and base. New → `gh pr create -R <target> --base <base> --head <approved-head>`; open → `gh pr edit -R <target> <number>`. Pass `--title` and `--body-file` with the approved text, using a file outside the repository. Request the approved review as the project directs, otherwise use `--reviewer <reviewer>` on create or `--add-reviewer <reviewer>` on edit.

6. **Report:**

   ```markdown
   **Pull request <opened | updated>:** <url>

   - Title: <title>
   - Pushed: <n> commits
   - Review requested: <reviewer, or "none">
   - Still open: <unconfirmed criteria and other gaps, or "none">
   ```

## Summary

Write the template's sentences first. Skip visuals if the text is clear. Otherwise put the smallest useful visuals beside the sentences they support. Use real names and only the details a reviewer needs. Where boundaries matter, label nodes with the owning class and which side runs it. For example, show runtime flow as a call tree:

```text
PlaceOrder                 (OrdersController, server)
  ValidateOrder
  ChargeCard               (PaymentService, server)
  NotifyCustomer           (Mailer, worker)
```

- UI: component tree with the state each part shows. Messages or events: Mermaid sequence diagram.
- File responsibilities or refactor: shallow file tree, one comment per entry. Changed structure or flow: `diff` of that representation.
- Logic: short pseudocode. Show code only if mostly new, omissions would hide ownership or order, or the exact shape matters (such as an interface or event payload).
