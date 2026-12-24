# Plan: <Name>

Spec: `<path>`.

Without a spec, name the design doc instead, or describe the change and its non-goals in one to three sentences. Add `Base: <short hash>` only when the plan is built on the default branch.

## Structure

- **`<Owner>`** <what it owns or decides after this change>. <Mark it "(new)" when the change adds it.>

```text
<Flow>: <source> → <owner> → <result>
```

One line for each owner the change adds or gives a different job. Add a flow only when the owners alone don't show how the parts connect.

## Contracts

- `<name>`: <its shape>.

Only what other code, stored data or people will depend on, so it is costly to change later, and that the spec or design doc doesn't settle. Omit when empty.

## Decisions

- <The choice>: <why, in a few words>.

Only choices the builder can't find in the spec, design doc or code and might undo. Include a rejected option only when the builder would plausibly try it, and any approved exception to a project rule. Omit when empty.

## Traps

- <What to do or avoid>, or <what goes wrong>.

Only mistakes the builder would plausibly make and that the spec, code and project instructions wouldn't warn about. Omit when empty.

## Steps

- [ ] 1. <Imperative title, used as the commit subject>
- [ ] 2. <Title>
  - <Optional: code to reuse, or a constraint without which the result could surprise the user>

Add `(manual)` after the title of a step the agent can't do, such as work in an editor or dashboard. Building stops there until the user confirms it's done.

## Validate

- [ ] <Automated check>
- [ ] <AC range>. Confirmed so far: none
- [ ] <Existing behavior the change could break>

Without a spec, list each criterion as `AC-n` with its setup tag instead of the range.
