# BLE — Connected device reliability

## MUST

- **BLE-001** — Keep the protocol codec, session policy and platform-specific GATT transport separate. Do not use Android or iOS GATT objects as shared domain models.
- **BLE-002** — Define connection states, valid transitions and operation ownership. Distinguish adapter off, permission denial, disconnect, operation failure and invalid remote data.
- **BLE-003** — Serialize platform GATT operations as required. Use the applicable completion callbacks and a bounded queue. Define timeout, cancellation and failure behavior. Do not use unlimited retries.
- **BLE-004** — Associate each callback and operation with a session identity or generation. Do not let a late callback complete an operation in a later session. Make disconnect and cleanup idempotent.
- **BLE-005** — For each request, specify the expected response, maximum length, byte order, framing, signedness and timeout. Verify response identity and bounds before parsing. Test malformed and truncated input.
- **BLE-006** — Distinguish local link completion from device or application acknowledgement. Do not assume that a retry of a non-idempotent device command is safe.
- **BLE-007** — Keep pairing, bond state, application authentication and session security separate. Do not log keys, pairing secrets or sensitive payloads.
- **BLE-008** — Implement the reconnect policy, retry limits, backoff, user cancellation and resource cleanup. Test these functions. Do not enable automatic reconnection without a policy.
- **BLE-009** — Verify behavior on supported operating systems and devices before you claim integration reliability. Record platform differences.
- **BLE-013** — Define a GATT operation queue contract. Permit one active operation per serialized transport boundary. Specify the expected callback identity. Define safe release after a terminal event. Define the policy for a transport timeout.
- **BLE-014** — Define the scanning and advertising boundaries. Distinguish advertisement data from scan response data where applicable. Verify lengths, types, optional fields, manufacturer data and service data. Reject malformed input safely.
- **BLE-015** — Preserve traceable framing, byte order, request and response identity, and pairing state transitions. Use compatible versioning for protocol changes. Obtain approval from the device team.
- **BLE-016** — If connection loss interrupts a potentially non-idempotent device command, return an explicit uncertain outcome. Follow the approved reconciliation policy. Do not assume that replay is safe.

## SHOULD

- **BLE-010** — Use a deterministic fake transport to simulate callbacks, state transitions, failures, duplicate events and stale responses. Include physical device traces as additional evidence.
- **BLE-011** — Test advertising and scan parsing, connection and discovery, queue order, notifications, indications, connection loss and reconnection.
- **BLE-012** — Set device timing parameters from measured protocol and firmware requirements. Do not use assumed values.
- **BLE-017** — Use sanitized nRF Sniffer or platform traces to correlate ATT/GATT and advertisement events with app state. Distinguish observed facts from assumed stack behavior.
- **BLE-018** — Make the emulator or fake follow the specified device protocol. Permit fault injection and deterministic timing.

## MAY

- **BLE-019** — If the platform and device protocol permit it, add a Raspberry Pi or dedicated peripheral simulator for integration tests.
