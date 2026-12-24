# Local Refactoring

The project's Code Quality guidance may add refactors, escalation triggers and pitfalls for its stack; apply them with the lists below.

## In scope

- **Guard clauses** — flatten nested conditionals with early returns.
- **Extract method** — a long method doing several steps, or a block that needs a comment to explain it. Name the new method by intent; the comment usually becomes the name.
- **Extract pure logic** — calculations tangled with framework, I/O or network calls move to a pure function, where the conventions put such code, so they can be checked without running the whole system.
- **Name a condition** — replace a complex boolean expression with a well-named local or a question-phrased method (`IsInRange()`).
- **Inline** — private methods or locals called once that add no naming value.
- **Remove dead parameters** — parameters never read, or always passed the same value. Only when every caller is in this codebase and nothing invokes the method by name, through data or bindings, or as a framework entry point.
- **Consolidate conditional fragments** — identical code at the start or end of every branch moves outside the branch.
- **Remove dead branches** — conditions that are always true or false given the code's own invariants.
- **Introduce named constant or config field**
- **Rename for clarity** — names that don't clearly describe what the code does. Migration tier if the name is stored, bound, looked up by string, or a framework entry point.
- **Replace a discouraged async pattern** — with the one the conventions prescribe, preserving cancellation and lifetime.
- **Split a class** — a class doing two unrelated jobs, where both halves stay together for their callers and no other module's interface changes. Migration tier when data refers to the class: stored references and values must be split too.

## Escalate when

Stop and list the finding under **Escalate to architecture** if the refactor would:

- Move a responsibility between systems.
- Introduce or remove an interface, seam, adapter, or cross-system event.
- Change an interface other processes consume (network messages, remote calls, replicated or persisted state, a published API) beyond a rename.
- Change a module's public interface, except through a rename, a fix `CHECKLIST.md` calls for, or a refactor in the "In scope" list.
- Fix duplication whose real cause is a missing module that should own the concept.
- Be easier to justify in terms of depth, seams, or locality than in terms of readability.

## Behavior-preservation argument

Every Judgment refactor states why behavior is unchanged: same outputs for the same inputs, same side effects in the same order, and same timing relative to framework callbacks, lifecycle and incoming data.

Pitfalls that break "obviously safe" refactors:

- **Assignment order** — observers that fire on assignment (change hooks, property-changed handlers) see different state when assignments are reordered, for example by a helper that runs them in another order.
- **Lifecycle placement** — moving code between lifecycle callbacks changes ordering relative to other objects and to incoming data.
- **Subscription timing** — moving a subscription out of its paired lifecycle method changes behavior when the object is disabled and re-enabled.
- **Guards** — a helper extracted from a guarded method (authority, permission, thread) must keep the guard or be private and only reachable from guarded paths.
- **Short-circuit order** — reordering conditions changes which side effects run and whether a validity check happens first.
- **Merging near-duplicates** — check that the copies don't differ in where they run (server or client, thread), in null handling, or in edge cases before merging.
- **Allocation** — extracting into a lambda or query chain can add allocations on a hot path.
