---
name: improve-codebase-architecture
description: Finds deepening opportunities in a codebase. Use when the user wants to improve architecture, find refactoring opportunities, consolidate tightly-coupled modules, or make a codebase more verifiable and AI-navigable.
---

# Improve Codebase Architecture

Surface architectural friction and propose **deepening opportunities** — refactors that turn shallow modules into deep ones. The aim is verifiability and AI-navigability.

## Glossary

Use these terms exactly in every suggestion. Don't drift into "component," "service," "API," or "boundary." When a term's boundary is ambiguous (e.g. distinguishing an **adapter** from an **implementation**, or internal vs. external **seams**), read [LANGUAGE.md](LANGUAGE.md).

- **Module** — anything with an interface and an implementation (function, class, package, slice).
- **Interface** — everything a caller must know to use the module: types, invariants, error modes, ordering, config, performance.
- **Implementation** — the code inside.
- **Depth** — leverage at the interface: a lot of behaviour behind a small interface. **Deep** = high leverage. **Shallow** = interface nearly as complex as the implementation.
- **Seam** — where an interface lives; a place behaviour can be altered without editing in place.
- **Adapter** — a concrete thing satisfying an interface at a seam.
- **Leverage** — what callers get from depth.
- **Locality** — what maintainers get from depth: change, bugs, knowledge, and verification concentrated in one place.

Key principles:

- **Deletion test**: imagine deleting the module. If complexity vanishes, it was a pass-through. If complexity reappears across N callers, it was earning its keep.
- **The interface is the verification surface.** If you need to verify past it, the module is probably the wrong shape.
- **One adapter = hypothetical seam. Two adapters = real seam.** Don't introduce a seam unless something actually varies across it.

## Process

### 1. Explore

Before evaluating candidates, read [DEEPENING.md](DEEPENING.md) and the project's Architecture guidance with the documents it points to. The guidance says what modules and interfaces look like in this stack, which seams are sanctioned, which compatibility the project must keep (published APIs, network protocols, stored data), and any extra friction to look for. Without it, keep compatibility for published APIs, protocols and stored data.

Explore the codebase without following rigid heuristics; note any friction you experience. Questions to check:

- Where does understanding one concept require bouncing between many small modules?
- Where are modules **shallow**?
- Where has a manager or singleton accumulated unrelated responsibilities — a god module whose interface keeps growing because everything routes through it?
- Where does logic poll state instead of reacting to change notifications or events the system already provides, hiding the real data flow?
- Where do tightly-coupled modules leak across their seams — e.g. one module reaching through chains of lookups into the internals of several others?
- Where does a module work for the single case today but fail at the volume the design docs imply — hardcoded for one item where the docs call for many?
- Which parts of the codebase are hard to verify through their current interface — i.e. you can't exercise the behaviour without poking at internals or standing up the full running system?

Apply the **deletion test** to anything you suspect is shallow: if complexity vanishes, it is a pass-through and a candidate; if it reappears across its callers, it earns its keep. Keep a candidate only if deepening would concentrate complexity, not just move it.

Project constraints while exploring:

- Exclude the paths the project's instructions exclude (generated, vendored, third-party).
- Read the project's design docs (its Domain Knowledge guidance) when evaluating modules that implement product behavior: scale for what they describe, and never invent seams for behavior they do not describe.

### 2. Present candidates in chat

Return a concise Markdown architecture review in chat, worded with `/writing-for-humans` when installed; the template and the glossary terms take precedence.

A candidate names concrete friction in specific files and what deepening would delete or concentrate. If no candidate qualifies, say there are no deepening candidates worth their cost, list the modules you examined, and stop. This is a valid result for a well-structured codebase.

For each candidate, use the same template:

- **Files** — which files/modules are involved
- **Problem** — why the current architecture is causing friction
- **Solution** — plain English description of what would change
- **Benefits** — explained in terms of locality and leverage, and how verification would improve
- **Before / After** — short diagram or bullet comparison illustrating the shallowness and the deepening
- **Hot-path impact** — whether the module runs on a hot path (per frame, per request, per item in an inner loop), and what the refactor does to allocations and dispatch there (omit if not on a hot path)
- **Migration cost** — affected stored data, data files, config, bindings or external consumers and their migration, per the project's Impact Areas guidance; `None` when untouched
- **Recommendation strength** — `Strong` or `Worth exploring`

End the review with a **Top recommendation** section: which candidate you'd tackle first and why.

Do NOT propose interfaces yet. End by asking the user: "Which of these would you like to explore?"

### 3. Follow-up design conversation

Once the user picks a candidate, walk the design tree with them — constraints, dependencies, the shape of the deepened module, what sits behind the seam, what verification survives.

When the user wants to design or compare concrete interface alternatives for the chosen candidate:

1. Compare interfaces using the candidate write-up as the brief. Run `/compare-designs` if installed, adding depth, locality and seam placement to its criteria. Otherwise note the missing skill and compare up to four credible options inline in one table: `Option | Entry points | Depth | Locality | Seam placement | Migration cost`.
   - In either case try the smallest interface (1–3 entry points), a trivial default for the most common caller, flexibility for the scale the design docs describe, and ports & adapters when a dependency crosses a seam. Keep only credible options and list each one's entry points (methods, remote calls or messages, synced state).
   - One feasible option is enough. Recommend it or the clear winner. If none meets the constraints or a tie remains unresolved, report the blocking constraint or decision and stop without choosing.
2. When a recommendation is settled, sketch that interface only:
   - **Interface** — types, methods, invariants, ordering, and error modes; for a module on a networked seam, its remote surface (requests or messages, synced state and its change notifications)
   - **Usage** — a short example of a caller using it
   - **Hidden** — what the implementation hides behind the seam
   - **Dependencies** — their category from [DEEPENING.md](DEEPENING.md) and the adapters at each seam

Do not edit project files during this conversation unless the user explicitly asks for implementation changes.
