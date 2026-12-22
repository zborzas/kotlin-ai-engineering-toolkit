# WF-PHASED — Incremental delivery

Use for a large approved change. Read the phased plan, AGENTS.md and applicable rules.

1. Discover architecture, contracts, dependencies and tests. Record baseline evidence. Do not modify production behavior during discovery.
2. Resolve material decisions with the developer. Update the proposed plan only when authorized. Obtain approval for implementation scope.
3. Select one approved phase. Confirm entry and exit criteria.
4. Follow ai-implement.md. Record the phase status, decisions and risks. Link the engineering change log and verification evidence instead of duplicating them.
5. Check each exit criterion (DOC-018). Separate implemented, verified, partial and blocked work. Mark a phase complete only after all required exit criteria pass.
6. Stop dependent work when a required gate fails. Continue independent approved work only if safe. Propose the next phase for review.

Use DOC-018 and the phased implementation form. Keep all project-specific facts and evidence in the project. No automatic commit, push or release.
