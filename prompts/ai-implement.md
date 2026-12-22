# WF-IMPLEMENT — Approved implementation

Mode: IMPLEMENT. Read approved plan, project context and applicable rules.

1. Inspect current state. Preserve user changes.
2. Follow TEST-014: run RED before changing behavior. If unavailable, stop for TEST-007 approval. For pure refactoring, test before edits.
3. Implement minimum behavior. Apply ARCH-015, ARCH-016 and Kotlin rules KOT-011 through KOT-013 when applicable. Check consumers, contracts, migration, lifecycle and cancellation.
4. Run GREEN, refactor within scope, and rerun tests.
5. Apply documentation.md when documentation or contracts change. Update affected documents and fixtures. Run applicable documentation and quality checks. Record unavailable checks.
6. Complete the verification report with evidence, failures, risks and next actions. Update the agreed engineering log if applicable. Obtain developer acceptance.

Do not commit, push or release without explicit approval. Apply CORE-003, CORE-007 and TEST-010.
