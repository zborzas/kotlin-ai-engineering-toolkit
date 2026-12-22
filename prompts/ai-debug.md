# WF-DEBUG — Defect investigation

Mode: DEBUG for investigation. Read project context and applicable rules. Do not change product behavior before scope approval.

1. Record symptom, expected behavior, versions, targets, preconditions and sanitized evidence. Correlation is not proof.
2. Reproduce with a deterministic fake or the smallest safe scenario if possible. Record steps and frequency.
3. List hypotheses, locations and distinguishing evidence. Check callbacks, order, lifecycle, cancellation, protocols and timing when applicable.
4. Propose focused diagnostics, the smallest correction and acceptance criteria. Obtain approval for correction scope if not already authorized. Obtain approval for risky production or security changes.
5. For approved corrections, switch to IMPLEMENT. Follow the documentation preparation step in ai-implement.md. For a behavior fix, add or strengthen a regression test that reproduces the defect. Run RED and confirm the expected failure (TEST-014). If RED cannot run, stop for TEST-007 approval.
6. Apply the minimum correction. For behavior fixes, run GREEN. Refactor within approved scope if useful. Rerun applicable tests, including the related regression suite, failure paths and cleanup. For nonbehavioral changes, run applicable checks without an artificial RED.
7. Record the confirmed or suspected cause, mitigation, commands, RED/GREEN and regression evidence, limitations and remaining risks. Complete the documentation and reporting steps in ai-implement.md. Submit the correction and evidence for independent REVIEW (ai-review.md).

Apply TEST-010, DOC-006 and relevant specialist rules.
