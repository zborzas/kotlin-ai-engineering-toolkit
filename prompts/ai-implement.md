# WF-IMPLEMENT — Approved implementation

Mode: IMPLEMENT. Read approved plan, project context and applicable rules.

1. Inspect current state. Preserve user changes. Confirm approved SDD, applicable IDD and change log paths. Establish missing required documents within approved scope (DOC-005, DOC-020).
2. Run RED before behavior changes (TEST-014). If RED cannot run, stop for TEST-007 approval. Test before pure refactoring.
3. Implement minimum behavior. Apply ARCH-015, ARCH-016 and applicable KOT-011 through KOT-013. Check consumers, contracts, migration, lifecycle and cancellation.
4. Run GREEN, refactor within scope, and rerun tests.
5. Apply DOC-005 and DOC-009. Update affected SDD, IDD, other documents and fixtures. Run applicable documentation and quality checks. Record unavailable checks.
6. Complete the verification report. Update the engineering change log (DOC-020), including documentation impact and evidence links. Record blockers. Obtain developer acceptance only when required documentation is complete.

Do not commit, push or release without explicit approval. Apply CORE-003, CORE-007 and TEST-010.
