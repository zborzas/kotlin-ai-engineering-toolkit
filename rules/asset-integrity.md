# ASSET — Local-first assets and verified redundancy

## MUST

- **ASSET-001** — Do not change, delete or move original assets without developer approval of the exact operation. By default, copy and verify assets.
- **ASSET-002** — Record an asset's stable identity and original acquisition separately from its processing lineage. Record the variant specification, storage location and verification record separately.
- **ASSET-003** — Use the approved checksum algorithm to verify a copy. Distinguish verified, missing, mismatch, partial, stale and unreadable copies. Do not use only file size or name as verification evidence.
- **ASSET-004** — Record copy progress, cancellation, partial writes, failure and safe resumption. Use a temporary destination and atomic publication where the filesystem supports them. Do not destroy a verified copy after a failure.
- **ASSET-005** — Count redundant copies on different intended storage devices or failure domains. Do not count multiple paths on one disk as independent backups.
- **ASSET-006** — Do not automatically delete or repair files only because their checksums differ. Show the evidence. Follow the approved recovery policy.

## SHOULD

- **ASSET-007** — Use deterministic fake filesystem or storage ports to simulate failures. Use real temporary directories for file integration tests.
- **ASSET-008** — Test missing drives, access failures, interrupted copies, modified files, checksum mismatches, duplicate content and variant lineage.

## MAY

- **ASSET-009** — Use a read-only dry-run plan for copy, repair, export or deduplication operations.
