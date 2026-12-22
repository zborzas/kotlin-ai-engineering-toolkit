# SEC — Security and sensitive data

## MUST

- **SEC-002** — Use established, reviewed cryptographic libraries and protocol specifications. Do not invent cryptographic schemes. Do not hardcode keys.
- **SEC-003** — Treat network, BLE and file data as untrusted. Verify bounds, format, identity and integrity at trust boundaries.
- **SEC-004** — Follow authentication, authorization, key lifecycle, secure storage and least-privilege requirements. Where possible, keep secrets out of shared domain models.
- **SEC-006** — For applicable changes, review the threat model and failure handling. Test verification failures, specified replay protection and invalid input.
- **SEC-007** — Report suspected vulnerabilities with affected scope and mitigation. Do not expose sensitive evidence in generated output.
- **SEC-010** — If the protocol specifies authenticated encryption, follow the approved algorithm, parameter layout, nonce uniqueness, key lifecycle and authentication-failure policy. Run known-answer and negative tests. Do not change the cryptographic design to correct integration failures.
- **SEC-011** — Sanitize protocol logs and packet captures before you share them with an AI service. Do not include key material, device identifiers or confidential firmware data in prompts.

## SHOULD

- **SEC-008** — Pin dependencies and audit them according to the project process. Redact diagnostic data. Use synthetic test fixtures.

## MAY

- **SEC-012** — Use synthetic protocol vectors, local mocks or offline trace analysis if you cannot safely share actual material.
