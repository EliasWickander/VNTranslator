# Language

## Terms

**Module**
_Avoid_: unit, component, service.

**Interface**
_Avoid_: API, signature.

**Implementation**
Distinct from **Adapter**: a thing can be a small adapter with a large implementation (a thin request handler over real order-processing logic) or a large adapter with a small implementation (a framework component wrapping a pure system, or an in-memory fake of a data source). Reach for "adapter" when the seam is the topic; "implementation" otherwise.

**Seam** _(from Michael Feathers)_
Choosing where to put the seam is its own design decision, distinct from what goes behind it. Common seams are language-level interfaces, event channels, and change-notification hooks.
_Avoid_: boundary (overloaded with DDD's bounded context); say **seam** or **interface**.

**Adapter**
Describes *role* (what slot it fills), not substance (what's inside). Examples: a request listener that validates input before handing it to the domain module, or a create handler backed by an object pool.

## Principles

- **Depth is a property of the interface, not the implementation.** A deep module can be internally composed of small, swappable parts — they just aren't part of the interface.

## Relationships

- A **Module** has exactly one **Interface** (the surface it presents to callers and reviewers).

## Rejected framings

- **Depth as ratio of implementation-lines to interface-lines** (Ousterhout): rewards padding the implementation. We use depth-as-leverage instead.
- **"Interface" as the language's `interface` keyword or a class's public methods**: too narrow — interface here includes every fact a caller must know (invariants, authority rules, message ordering, sync timing, required config).
