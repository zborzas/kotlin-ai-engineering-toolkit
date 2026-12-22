# CONC — Coroutines, Flow and concurrency

## MUST

- **CONC-001** — Define the owner and cancellation lifetime of each scope or job. Do not use GlobalScope without explicit justification.
- **CONC-002** — Preserve structured concurrency. Throw CancellationException again instead of converting it to a regular failure. Use timeouts and bounded retries when necessary.
- **CONC-003** — Expose immutable StateFlow for durable state. Specify event delivery semantics. Do not assume that SharedFlow guarantees delivery. Define failure and unexpected completion behavior for ongoing observations. Expose observation loss. Follow the approved recovery and operation policy.
- **CONC-004** — When necessary, serialize state changes with an appropriate owner, mutex or actor-like queue. Do not hold a lock during external callbacks or blocking I/O unless you verify that this is safe.
- **CONC-005** — Complete operations and release resources on timeout, cancellation, disconnect and failure. Handle late callbacks from earlier sessions.
- **CONC-006** — Make time, dispatchers and external effects controllable in tests. Do not use real delays to verify deterministic timing.
- **CONC-009** — Give each operation exactly one terminal outcome. Serialize owner state to prevent callback, cancellation and timeout races from completing the next operation. Do not let an earlier result overwrite newer owner state, including input and validation.
- **CONC-010** — Do not convert intentional cancellation to a generic failed Result. Do not retry after cancellation.

## SHOULD

- **CONC-007** — Use atomic updates for composite state. Define backpressure and buffer behavior for event streams.
- **CONC-008** — Test competing operations, cancellation, duplicate events, event order and cleanup.
- **CONC-011** — Use virtual time and a deterministic TestScope or dispatcher where supported.
- **CONC-013** — Use a shared test scheduler for injected test dispatchers. Start a test collector when stateIn uses lazy or while-subscribed sharing. Cancel it during cleanup.

## MAY

- **CONC-012** — Use an explicit mailbox or state reducer if it makes asynchronous state ownership clearer.
