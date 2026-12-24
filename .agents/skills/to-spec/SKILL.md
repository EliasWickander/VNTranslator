---
name: to-spec
description: "Writes a feature spec from the feature's design without interviewing the user: a short list of checks, grouped by setup, that show the feature is done. Use before writing or updating a feature's spec, whether the user asked for it or agreed to it."
---

# To spec

The spec is the agreement on what "done" means, written so someone can check it by using the product. It comes before the plan and the code, so it describes what was asked for, not what was built. The design doc stays the lasting description of the feature; the spec lives beside the plan and is deleted with it.

Write only the spec: don't build, interview the user, or propose test code.

Use the paths the user names (including `overview:` in a handoff), then the project's Documentation (spec, plans and design-doc folders) and Domain Knowledge (overview and glossary) guidance, then repository evidence. By default the spec is `<slug>/<slug>.SPEC.md` in the plans folder (default `.plans/`), with the kebab-case slug of the design doc's filename. As a last resort use `docs/design/`, and for the glossary the root `GLOSSARY-MAP.md` when present, else `GLOSSARY.md`; ask if the context is unclear. **The design** means the feature's design doc together with the overview, when present.

## Process

1. **Gather context** without switching branches.
   - Read the design doc, its `Builds on` references, the overview, and the overview's full-design link for the feature. If a source can't be resolved, stop and ask for it.
   - If neither a design doc nor an overview section covers the feature, report with the No design template and stop.
   - Read the code the feature touches only to confirm that the checks can be carried out as written, and to find real names, labels, keys and settings.
   - Read the project's Verification guidance for setup tags and how checks run, and its Impact Areas guidance for cases the checks must cover.

2. **Look for undecided items** (see [Undecided items](#undecided-items)), going through every rule and how the rules combine, so that one report names them all. If a blocking one remains, don't write or update the spec, even if you find it while writing. Report with the Stopped template and stop.

3. **Prepare the branch.** Read the project's Git Workflow guidance and follow its branch rules. Resolve the default branch when it matters: the one the project names, else `git symbolic-ref --short refs/remotes/origin/HEAD` without `origin/`; ask if unresolved. Ask before any Git write not already authorized. If HEAD or the worktree changes, recheck steps 1–2.

4. **Write the spec** with [the template](assets/spec-template.md) and the rules below. If the feature already has a spec, update that file: keep the ID of each check whose meaning stays the same, and never reuse a removed ID.

5. **Check it:**
   - Go through the design rule by rule. Each rule has a check that would fail if the rule were broken, or is out of scope. Grouping by setup hides gaps, so do this against the design, not from memory.
   - Remove each check that wouldn't catch a problem the others miss.
   - Remove each setup whose checks could run in another group.
   - Each check can be followed as written, by someone who has never seen the code, using only what stands above it.
   - Nothing contradicts the design or the project's instructions.

6. **Commit** only the spec when permitted: `Add <slug> spec`. When Git ignores the spec (`git check-ignore <spec-path>`), leave it uncommitted. For an update off the default branch, use `git commit --fixup=<commit that added the spec>`, folded in right away with `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash --autostash <that commit>^`; on it, `Update <slug> spec`. If the commit fails, keep the file, report the blocker and stop.

7. **Report** with the Written template.

## Undecided items

Anything the design doesn't settle about what the feature does is undecided, including a term, a value or a visible rule that a check needs. An inference counts as undecided, however likely it seems. Never settle one with a default or write it into the spec as a question: the design doc owns those decisions. If the feature doesn't need it, leave it out of scope.

- **Blocking:** the possible answers differ in what someone can do, gains, loses or sees of others, or in what gets built.
- **Minor:** they differ only in a detail, such as which of two rejection messages wins. Write no check that depends on it, and name it in the report.

Facts about the current code and data, such as key bindings or label text, are not undecided: look them up. Before calling something undecided, search the glossary and design docs for the idea, not only for your word for it.

## Rules

- **Group by setup.** The tester prepares once and runs every check in the group. Reuse a setup before adding one, and combine setups that don't affect each other's checks. Say what to undo afterwards when a setup changes something that stays changed.
- **Tag each group** with how it is checked, using the tags the project's Verification guidance defines, else `[Manual]` when a person must use the product and `[Automated]` otherwise.
- **Combine what one run shows.** In a manual group, one check can follow a short scenario and name several results. Split it when one failure would stop the tester from seeing the rest. In an automated group, keep one result per check so a failure points to its cause.
- **Write instructions:** do this, see that. Skip Given/When/Then. When a check can't start from where the setup or the previous check leaves off, say where it starts, such as "in a new match" or "before signing in".
- **Give concrete results:** real numbers, labels and keys. Two people must agree on pass or fail. Replace words like smooth, fast or properly with what you would accept as evidence.
- **Describe what the product or its tools show,** never classes, events or data types. Name code only where the tester must look at it, such as a setting or log message.
- **Look past the main flow:** the design's edge cases, exact limits, rejected actions, missing data, who may see what, and the project's Impact Areas. Add a check only where one of the design's rules applies.
- **Don't restate the design.** Use its numbers in results, but don't add a check that only confirms a default value. Use its terms, and define none of your own except to explain how to carry out a check.

<example>
Too many checks for one run:
- Given a cart total of 40, when the checkout page opens, then the Apply button is enabled.
- Given a cart total of 40, when the user clicks Apply, then the total becomes 36.
- Given SAVE10 is applied, when the user views the button, then it is disabled.

Better:
## Cart at the limit `[Manual]`
Sign in and add items worth exactly 40, the minimum for SAVE10.
- **AC-1** Open checkout. Apply is enabled next to SAVE10. Click it: the total becomes 36 and Apply is disabled.
</example>

## Report

Leave out each mention of `/to-design-doc` or `/create-implementation-plan` when that skill isn't installed. Use project-relative paths, and include `overview: <overview path>` in commands when known.

**No design:**

```
Spec not written: no design for <feature>. Where is it written? Write it first with `/to-design-doc`.
```

**Stopped:** sort rows by impact: scope > fairness, security or privacy > user experience. List minor items below the table, marked as not blocking.

```
Spec not written. These decisions are missing:

| Decision missing | Affects | Impact |
|---|---|---|
| <decision> | <checks or scope it blocks> | <scope / fairness, security or privacy / user experience> |

Settle these in the design doc with `/to-design-doc <design-doc path>`, then run `/to-spec <design-doc path> [overview: <overview path>]` again.
```

**Written:**

````
Spec ready: `<spec path>` (created | updated), committed on `<branch>` | not committed: <reason>

<n> checks in <n> setups. Left out of scope: <items, or none>
Minor details the design leaves open: <items; omit if none>

Plan the implementation in a new thread:

```
/create-implementation-plan <spec path> [overview: <overview path>]
```
````
