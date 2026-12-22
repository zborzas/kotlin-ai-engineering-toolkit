# PROTO — Binary protocols and connected-device interfaces

## MUST

- **PROTO-001** — Follow protocol specifications, firmware capabilities and wire compatibility contracts. Distinguish transport framing, message codec, domain mapping and business acknowledgement.
- **PROTO-002** — Before mapping, verify lengths, field boundaries, opcode or type, byte order, signedness, counters and input bounds. Verify checksums or authentication where specified. Reject malformed data without corrupting session state.
- **PROTO-003** — For each command, specify the expected response, correlation strategy, timeout, retry safety and terminal outcomes. Do not assume that transport success proves device action success.
- **PROTO-004** — Do not invent unknown opcodes, framing, cryptographic inputs or firmware timing. Use approved interface documentation and verified traces. Ask the device owner if necessary.
- **PROTO-005** — Test known synthetic vectors, truncated payloads, invalid discriminators, incorrect response identity, duplicate messages, incorrect message order and error recovery.
- **PROTO-006** — Keep proprietary protocol specifications and actual traces within approved project boundaries. Use redacted or synthetic inputs in shared examples.

## SHOULD

- **PROTO-007** — Define independent, deterministic codecs. Use named constants or schema definitions in place of unexplained numeric offsets.
- **PROTO-008** — If IR or out-of-band exchange assists BLE pairing, specify separate transport and authentication states. Specify the handoff and rollback. Check noise and incomplete frames without assuming a particular device implementation.

## MAY

- **PROTO-009** — Use a protocol simulator or state-machine diagram to show firmware and application boundaries.
