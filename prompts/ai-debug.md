# WF-DEBUG — Defect investigation

Mode: DEBUG. Read project context and applicable rules. Obtain approval for corrections outside scope.

1. Record symptom, expected behavior, versions, targets, preconditions and sanitized evidence. Correlation is not proof.
2. Reproduce with a deterministic fake or the smallest safe scenario if possible. Record steps and frequency.
3. List hypotheses, locations and distinguishing evidence. Check callbacks, order, lifecycle, cancellation, protocols and timing when applicable.
4. Propose focused diagnostics and minimum correction. Obtain approval for risky production or security changes.
5. Write a regression test. Follow TEST-014 and TEST-007 for RED and GREEN. Check related failures and cleanup.
6. Record confirmed or suspected cause, mitigation, evidence, exact commands, limits and remaining risk.

Apply TEST-010, DOC-006 and relevant specialist rules.
