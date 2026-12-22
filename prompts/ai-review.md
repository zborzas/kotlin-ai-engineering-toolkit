# WF-REVIEW — Independent review

Mode: REVIEW. Read project context and applicable rules. Do not edit.

1. Check the diff and tests against approved scope and acceptance criteria.
2. Check architecture, dependencies, compatibility, concurrency, cancellation, platform boundaries, resources, validation and security.
3. Check ARCH-014 through ARCH-016. For Kotlin, check KOT-011 through KOT-013. Keep independent adapters and required safeguards.
4. For BLE, check connection state, operation ownership and protocol behavior.
5. Verify TEST-014 evidence and approved TEST-007 deviations. Check required SDD, applicable IDD, and engineering change log (DOC-005, DOC-020). Verify affected documents and examples against actual behavior (DOC-009). Do not approve a missing mandatory document or unsupported no-impact claim. Avoid unrelated changes.
6. Apply the severity definitions in RULE-POLICY.md. Report each finding: severity, rule ID, file, line, behavior, effect, evidence, smallest correction and test.
7. Separate MUST violations, recommendations and verification gaps. Reconcile historical findings with current evidence. Recommend acceptance or rejection. Follow the approval gates in RULE-POLICY.md.
