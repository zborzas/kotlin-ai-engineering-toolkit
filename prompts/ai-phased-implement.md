# WF-PHASED — Incremental delivery

Use for a large approved change. Read the phased plan, AGENTS.md and applicable rules.

1. Start with discovery. Inspect actual architecture, contracts, dependencies and tests. Record baseline evidence. Do not modify production behavior during discovery.
2. Resolve material decisions with the developer. Update the proposed plan only when authorized. Obtain approval for implementation scope.
3. Select one authorized phase. Confirm entry requirements and exit criteria.
4. Follow ai-implement.md. Record actual test results, changed files, decisions and risks in the phase log.
5. Check every exit criterion. Separate implemented, verified, partial and blocked work. Do not mark an unverified phase complete.
6. Stop dependent work when a required gate fails. Continue independent approved work only if safe. Propose the next phase for review.

Use DOC-018 and the phased implementation form. Keep all project-specific facts and evidence in the project. No automatic commit, push or release.
