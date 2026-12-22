# KMP — Multiplatform engineering

## MUST

- **KMP-001** — Before implementation, identify source sets, target constraints and the exported API. Do not use `java.*`, `javax.*`, or other platform-only APIs in commonMain or commonTest. This includes imports, aliases and fully qualified references. Use only APIs supported by every target of the source set. Keep platform-specific APIs in compatible source sets.
- **KMP-002** — Prefer common abstractions with injected platform adapters. Use expect/actual only if platform behavior requires compile-time substitution.
- **KMP-003** — Keep implementation details internal. If changes affect iOS consumers, check Kotlin-to-Swift/Objective-C exports, nullability, error translation and asynchronous and lifecycle contracts.
- **KMP-004** — Run common tests and compile at least the available applicable targets. Do not claim iOS or native verification from Linux if it is unavailable.
- **KMP-005** — Select libraries for the supported targets and pinned project versions. Do not assume API availability. Do not add platform-only dependencies to common source sets.
- **KMP-006** — Preserve the ownership of each source set. Test platform adapters separately from shared behavior.
- **KMP-009** — Where applicable, verify public API changes with Swift callers and native resource lifetimes. Include Kotlin Flow and async wrappers and cancellation ownership.
- **KMP-012** — Document shared contracts once in common code. Record unavoidable target differences, unsupported operations and limitations without duplicating common text.
- **KMP-013** — For exported libraries, document supported targets, consumer setup, initialization, error mapping, observation, cancellation and cleanup. Verify examples on applicable consumers.

## SHOULD

- **KMP-007** — Design APIs for consumers. Do not expose platform objects unnecessarily. Use narrow interfaces for clocks, storage, transport, dispatchers and device access where justified.
- **KMP-008** — Use versioned publishing and compatibility checks for public libraries. Describe how consumers initialize and close resources.
- **KMP-010** — Specify library artifacts, dependency versions, publishing configuration and platform capabilities. Do not require iOS consumers to know internal DI details.

## MAY

- **KMP-011** — Use a thin Swift observation wrapper if the consumer needs it. Verify cancellation.
