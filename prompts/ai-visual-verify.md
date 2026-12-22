# WF-VISUAL — Reference-driven verification

Inputs: a target screen and selected image. Optional: fixture, viewport, theme, locale, font scale and iteration limit.

Mode: REVIEW unless scoped corrections are approved. Only implement approved refinements. Read visual-verification.md, ui-design.md, relevant platform rules and the visual report form.

1. Resolve target, original reference, design constraints, source revision and tools. Verify actual image-inspection capability.
2. Establish comparable test conditions. Run baseline checks. Capture and inspect the existing screen.
3. Compare reference and actual. Record findings before edits. In REVIEW mode, stop after the report.
4. In IMPLEMENT mode, follow the documentation preparation step in ai-implement.md. Correct the smallest authorized differences. Follow TDD for behavior changes. Preserve contracts and accessibility.
5. Rebuild, test, capture and inspect against the original reference. Record each iteration. Use the VIS-010 limit or approved alternative.
6. Verify relevant alternate states and shared-component regressions. Report preview-only or unavailable runtime evidence.
7. Complete the visual report. In IMPLEMENT mode, complete the documentation and reporting steps in ai-implement.md. Leave approval to the human reviewer.

Required report status:
- Awaiting manual visual approval: applicable checks passed, no actionable mismatch remains, and comparable final evidence was visually inspected.
- Partially verified: evidence exists but checks, states or nonblocking mismatches remain unresolved.
- Blocked: required image inspection or target identification fails, or blocking conflicts or defects remain.

A review with findings is not approved implementation. Never change a reference or golden image to make a result pass.
