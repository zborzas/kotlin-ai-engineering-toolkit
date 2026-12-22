# NET — REST, MQTT and messaging

## MUST

- **NET-001** — Keep transport DTOs and serialization at the boundary. Describe mapping, authentication, timeout and typed failure handling.
- **NET-002** — Do not retry a non-idempotent REST or device operation without an approved idempotency or reconciliation strategy. Distinguish network acknowledgement from business completion.
- **NET-003** — For MQTT, specify topic ownership, subscription lifetime, QoS, duplicate handling, retained messages, reconnect behavior and resource cleanup. Follow the broker and client contract.
- **NET-004** — Treat incoming messages as untrusted. Verify payload schema, bounds, authorization and relevance to the current state. Do not put credentials in logs or examples.

## SHOULD

- **NET-005** — Use the existing Retrofit, Ktor, Paho or HiveMQ approach where applicable. Check target compatibility and existing security settings before you consider a different stack.
- **NET-006** — Test with fakes and protocol contract fixtures. Use a controlled integration broker or server for evidence of delivery and reconnection.

## MAY

- **NET-007** — Use a local mock server or broker for repeatable acceptance tests. Do not contact production systems for these tests.
