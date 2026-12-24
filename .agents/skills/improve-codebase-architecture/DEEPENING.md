# Deepening

A **module** is usually a class, a function, or a small set of these that work together. Its **interface** is the public API plus every other surface callers depend on: the remote calls and synced state it exposes, the events it raises, and the schema of the data or config it reads. Authored data files are callers too, so changing a schema is an interface change with one call site per file.

## Dependency categories

When assessing a candidate for deepening, classify its dependencies. The category determines how the deepened module is structured and verified across its seam.

### 1. In-process

Pure computation, in-memory state, no I/O. Always deepenable — merge the modules and verify through the new interface directly. No adapter needed. Mind the cost: merging plain classes is free; merging modules that stored data refers to (framework components, persisted types) requires a data migration — weigh that in the candidate write-up.

### 2. Runtime and data dependencies

Dependencies on runtime or framework services (time, randomness, input, filesystem, engine or physics queries) and on config data. A config seam is real when several authored data sets vary behaviour across it — each data set is an adapter. A runtime service is a real seam only when something actually substitutes it (a test fake, a replay or simulation system); otherwise call it directly.

### 3. Networked but owned

The boundary between processes you own: server and client, service and worker. When one side holds the source of truth, the authoritative logic should live in one deep module on that side; the transport (requests, messages, state replication) is the adapter that carries intent across the wire.

Keep the deep module's decision logic independent of *how* the request arrived. The remote entry point validates the request, then delegates to the authoritative method that applies the state change, with the pure decision rules factored out so they can be exercised without the transport.

Recommendation shape: *"Authoritative entry point over pure decision rules; the remote entry point is a thin validation adapter."*

### 4. True external (wrap behind a port)

Third-party services you don't control — payments, auth providers, analytics, cloud storage, platform SDKs. The deepened module takes the external dependency as an injected port (an interface you define); production wires the real SDK adapter, and any offline/dev build can provide a fake adapter. Never let the third-party SDK type leak into the deep module's interface — wrap it.

## Seam discipline

- **An owned networked seam is real when the logic is reached both locally and remotely:** the two invocation paths are two genuine adapters.
- **Internal seams vs external seams.** A deep module can have internal seams (private to its implementation — a swapped strategy, an object pool behind a create method) as well as the external seam at its interface (its public API and remote surface). Don't expose internal seams through the interface just because the implementation uses them. In particular, don't make a remote call or synced state public solely to enable substitution — that widens the networked interface unnecessarily.

## Sanctioned seams (do not flag)

Some patterns look shallow under the deletion test but are intentional: the ones below and those the project's Architecture guidance lists. If one genuinely accumulates friction, raise it to the user in prose — never surface it as a deepening candidate.

- **Deliberately thin pipelines.** Test only the *ends* when the project's Architecture guidance sanctions the links or you can cite a constraint that requires them (e.g. a framework callback). Otherwise apply the deletion test to the links too.
- **Generated code.** Never flag generated wrappers as shallow or propose consolidating them.

## Verification strategy: through the interface, not the internals

- **Verify observable outcomes, not internal state.** Confirm what a caller or remote peer *sees* — the returned or synced value, the created object, the rejected request. When state reaches observers asynchronously (batching, replication intervals), account for that lag.
- **Respect notification timing.** When observers fire synchronously on assignment, set all related state *before* assigning the observed field to avoid re-entrancy.
- **Prefer logic you can exercise without the full running system.** Keep decision rules pure and drive them directly; use the multi-process or multi-instance setup in the project's Verification guidance only to confirm the entry point and replication.
- **Keep the interface small enough to review by reading.**
