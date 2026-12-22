# ARCH — Architecture and contracts

Apply ARCH-014, ARCH-015 and ARCH-016 from the personal baseline. Choose established patterns for demonstrated needs. Examples include Strategy, State, Adapter, Factory and Observer. Do not introduce these patterns without a reason.

## MUST

- **ARCH-001** — Identify dependencies and the components that own the behavior. Do not introduce a generic layer structure that conflicts with the project.
- **ARCH-002** — Where possible, keep domain logic portable. Keep domain logic independent of the UI, framework lifecycle and platform I/O.
- **ARCH-003** — Use ports or interfaces for external dependencies, platform adapters and behavior that requires substitution. Do not add interfaces for all simple classes.
- **ARCH-004** — Inject dependencies through explicit constructors. Give each stateful resource the correct lifetime. Use the existing dependency injection (DI) mechanism. Do not require a DI container.
- **ARCH-005** — Record errors, threading, cancellation, ownership and invariants at each boundary.
- **ARCH-006** — Preserve source, binary, serialization and platform interop compatibility where required. Before you change a signature, check modules, stored data, external clients and tests.
- **ARCH-010** — In an existing ports-and-adapters design, keep ports in a stable business boundary. Keep adapters at external boundaries. Do not change layers or DI because of assistant preference.
- **ARCH-011** — Before implementation, define the observable state machine for shared APIs that change state. Define the event and command contract.

## SHOULD

- **ARCH-007** — Prefer cohesive modules and composition in place of inheritance. Add abstractions only for a demonstrated need.
- **ARCH-008** — For public contract changes, define a migration and deprecation strategy. Include compatibility tests and rollback considerations.
- **ARCH-009** — Keep domain models, transport objects and persistence representations separate if their meaning or evolution differs.
- **ARCH-012** — Use Koin only if the project uses it. Define initialization and scope boundaries. Do not use a service locator in business logic.

## MAY

- **ARCH-013** — Create architecture decision records (ADRs) for important architecture decisions. Do not create ADRs for routine implementation choices.
