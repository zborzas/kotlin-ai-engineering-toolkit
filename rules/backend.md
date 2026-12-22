# BACKEND — Kotlin server documentation and contracts

Apply to server work with Ktor, Spring Boot or another approved framework. Use networking.md for transport behavior. Do not choose a new framework for documentation.

## MUST

- **BACK-001** — Identify the authoritative HTTP contract. Document operations, request fields, response schemas, status codes, authorization and error responses.
- **BACK-002** — For applicable operations, document pagination, idempotency, timeouts, retry limits, rate limits and compatibility. Match the implemented behavior.
- **BACK-003** — Keep OpenAPI or the approved API description synchronized with the implementation. Validate examples and contract changes with tests.
- **BACK-004** — Document configuration keys, types, defaults, required values and secret references. Never include secret values. Keep sensitive infrastructure details in authorized project documentation.
- **BACK-005** — Document affected persistence invariants, transaction boundaries, migrations and recovery procedures. Identify destructive changes and rollback limitations.
- **BACK-006** — Document service startup, shutdown, dependency readiness, health checks and diagnostics where applicable. Preserve access controls on operational endpoints.
- **BACK-007** — Test new and changed server contracts for successful requests, invalid input, access denial and expected failures. Follow TEST-014.

## SHOULD

- **BACK-008** — For REST APIs, prefer the approved OpenAPI version and generation workflow. For Ktor, consider OpenAPI and testApplication. For Spring, consider Spring REST Docs.
- **BACK-009** — Document observable asynchronous behavior, event contracts, delivery guarantees and resource ownership. Use applicable networking and concurrency rules.
- **BACK-010** — Provide reproducible local verification, safe example requests, release notes and an operations guide. Link to actual project configuration.

## MAY

- **BACK-011** — Use generated API reference or test-generated examples when the project supports them. Do not maintain a competing manual contract.
