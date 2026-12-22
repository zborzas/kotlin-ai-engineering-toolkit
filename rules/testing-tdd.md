# TEST — Acceptance-driven TDD

Apply TEST-014 and TEST-007. For changes that do not affect behavior, run applicable verification checks. Do not invent a failing test.

## MUST

- **TEST-004** — Use commonTest for shared logic where applicable. Use platform tests for adapters. Use integration tests for boundaries. Use actual devices to verify hardware and lifecycle behavior.
- **TEST-005** — Use the project's test libraries. Prefer deterministic fakes for stateful protocols. Inject time or the scheduler. Do not use arbitrary delays.
- **TEST-006** — Where applicable, test errors, cancellation, concurrency, invalid input, retry limits, cleanup, platform boundaries and regressions.
- **TEST-010** — Before RED, add only necessary test scaffolding, not the tested behavior. For each RED, GREEN or regression run, record the criterion, expected assertion, command, revision, actual result and evidence. Preserve evidence from each run. Compilation failures and already passing tests are not behavioral RED. Do not reconstruct missing evidence. Follow TEST-007 when RED is unavailable.
- **TEST-011** — Do not use mock verification alone as proof of correct protocol state or behavior. Check observable outputs, order and cleanup.

## SHOULD

- **TEST-008** — Use descriptive test names and simple setup. When models or public APIs change, include contract, migration and serialization tests.
- **TEST-009** — Static checks and passing unit tests give evidence. They do not prove device or production behavior.
- **TEST-012** — For TEST-005, consider kotlin.test, kotlinx.coroutines.test, Mokkery or Mockito where compatible. Prefer fake ports for protocol and state tests.

## MAY

- **TEST-013** — Use property-based tests for binary codec boundaries or state sequences if justified and deterministic.
