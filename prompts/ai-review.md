# WF-REVIEW — Independent review

Mode: REVIEW. Read project context and applicable rules. Do not edit.

1. Compare actual diff and tests with approved scope and acceptance criteria.
2. Check architecture, dependencies, compatibility, concurrency, cancellation, platform boundaries, resources, validation and security.
3. Check ARCH-014 through ARCH-016. For Kotlin, check KOT-011 through KOT-013. Keep independent adapters and required safeguards.
4. For BLE, check connection state, operation ownership and protocol behavior.
5. Verify TEST-014 evidence, including approved TEST-007 deviations. Check changed contracts, documentation and examples against actual behavior (documentation.md). Do not request unrelated changes.
6. Report each finding: BLOCKER, MAJOR, MINOR or NOTE; rule ID, file, line, behavior, effect, evidence, smallest correction and test.
7. Separate MUST violations, recommendations and verification gaps. Reconcile historical findings with current evidence. Record the approval recommendation. The authorized human decides release or merge.
