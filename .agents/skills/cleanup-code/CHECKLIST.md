# Cleanup Checklist

Rules come from the project's conventions — this file says how to find violations, not what the rules are. In each category, also apply the detection hints and checks the project's Code Quality guidance adds.

Hot-path code is code that runs often: per frame or tick, per request or message, per item in a large collection, or in an inner loop. The Code Quality guidance may name the project's hot paths.

## 1. Convention violations

Check every section of the project's conventions. Detection hints:

- **Forbidden constructs** — grep for each construct, API and call the conventions forbid.
- **Style rules** — grep for violations of each style rule (expression bodies, access modifiers, attribute placement, braces, explicit or inferred types, …); read files only for what a pattern can't catch.
- **Member order** — members out of the order the conventions define.
- **Naming** — prefixes, suffixes, casing and naming patterns the conventions require (booleans, events, async methods, type suffixes); made-up terms where the project's glossary (see its Domain Knowledge guidance) has a term or a plain word exists; names that use a word the glossary says to avoid for the concept they model.
- **Structure** — file name ≠ type name where the language or conventions require a match; file in a folder that doesn't match its system.

## 2. Duplication

- Same logic in two or more places — a non-trivial expression or ~5+ lines. Extract into a shared private method, a pure function, or a shared utility, where the conventions put such code.
- Repeated boilerplate: identical lookup chains, null guards, validation preambles at request entry points.
- Parallel `switch`es over the same enum or ID in different files.
- The same constant or string ID defined or written as a literal in several files.
- Duplicate data types with the same meaning (event payloads, messages, DTOs).

Before merging, ask: *if one copy changes, must the other?* If not, it's coincidental duplication — leave it. For small snippets, wait for a third copy.

Duplication that exists because a responsibility has no home (several systems each re-implement part of a concept) is an architecture finding — escalate it.

## 3. Local refactoring opportunities


- **Unclear names** — Unclear abbreviations, misleading, or hiding a side effect the caller should know about. Read a suspect name at a call site, predict what it means, then check that prediction against the implementation. Flag it when you can name a concrete case where they differ. Fix with **Rename for clarity**.

## 4. Dead code and orphaned files


- Unused private members, parameters, locals, and imports.
- Unused public types and members, and source files, data files or assets that nothing references (by name, path or ID).
- Fields filled from data or config (serialized, injected, bound) that code never reads.
- Commented-out code.
- Empty framework callbacks and lifecycle methods — some runtimes still call them, at a cost.
- Rename aliases and compatibility mappings whose migration looks complete — report only; removing one is safe only after every stored record or file that used the old form has been rewritten.

## 5. Event wiring

- Every subscription, and every registration into a registry, list or message handler, has a matching removal of the same handler in the paired lifecycle method: enable → disable, start → stop, construct → dispose. Missing removals are **Behavior change** (leaks, double handling after re-enable).
- Lambdas and other anonymous handlers subscribed where they must later be removed — they can't be unsubscribed.
- An event mechanism the conventions don't allow between the systems it connects. Replacing it adds or removes a seam, so escalate it.
- Event payloads, names and assets that don't follow the conventions' event rules.

## 6. State ownership and untrusted input

Fixes here are usually **Behavior change**.

- State changed outside its owner (the authoritative process, service or module), including writes to replicated or shared state from a side that doesn't own it.
- Entry points for untrusted callers (network, other processes, user input) that don't validate at the top, apply state before validating, or don't check who sent the request.
- Change handlers that aren't idempotent, or that miss the initial state (a late subscriber never sees the current value).
- Initialization that callbacks depend on but that may run after them.
- Polling state to detect changes where a change notification already exists.

## 7. Hot-path hygiene

In hot-path code:

- Repeated expensive lookups (searches, reflection, service or component lookups) — cache them.
- Allocations: new collections or arrays, string concatenation or formatting, closures capturing locals, iterator or query chains, boxing.
- Frequent creation and destruction of objects that could be pooled.
- Redundant work: recomputing unchanged values, repeating checks that could be validated once at setup.

State the hot-path impact in the finding (what runs how often, what allocation or call is removed).

## 8. Hardcoded values and content

- Numeric literals that are tunables (ranges, speeds, costs, timings, counts, limits) — move to config. Fixed facts get a named constant unless the value is self-evident in context (`100` as a percent base, `0.5` for half) — leave those as literals.
- Where the conventions or design docs make content data-driven: code that branches on specific content IDs or hardcodes them as string literals, and enums that enumerate content rather than mechanics.
- Code writing to static config data at runtime.
- Duplicate IDs across data files.

## 9. Language and runtime pitfalls

Check the pitfalls the project's conventions and Code Quality guidance name, plus:

- Mutable static state that outlives the run, session or test it belongs to, without a reset. Missing resets are **Behavior change**.
- Fire-and-forget async methods whose exceptions are lost (e.g. `async void`) outside event handlers.
- Async continuations that run after their owner is disposed or destroyed, without cancellation or a guard.

## 10. Logging and comments

- Debug logging left over from debugging, logs in hot paths, wrong severity (info for what is a warning or error), inconsistent message formats.
- Comments that fail the project's comment conventions (if it has none: comments that restate the code): delete them; never reword one to keep it. Likely suspects: type-level summary blocks, long comments, and comments that repeat a rule from the project's docs or conventions.
- Comments that pass the bar but run longer than their point: cut to the shortest wording.
- Stale comments that no longer match the code.
- TODOs without enough context to act on.
