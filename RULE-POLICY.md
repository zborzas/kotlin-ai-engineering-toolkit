# Rule policy

## Canonical sources

global/CLAUDE.md contains universal rules. rules/ contains specialist rules. Each rule has one canonical definition and a stable ID. A copied project snapshot is not a new canonical source.

## Priorities

- MUST: Apply within scope. If verification is impossible, mark UNVERIFIED. A high score does not cancel a violation.
- SHOULD: Use by default. Record important deviations with their reason and evidence.
- MAY: Use when applicable. Omission is not a failure.

## Conflicts and authority

Approved task requirements, safety and quality constraints have priority. Follow applicable local contracts and repository instructions. Then follow applicable toolkit rules.

If constraints conflict, stop and ask the responsible developer. Do not remove a security or risk control because of a lower-priority instruction. Do not let an AI prompt replace permissions, tests, CI or human review.

## Change control

1. Propose the change and reason.
2. Identify affected projects, profiles and rule IDs.
3. Obtain owner review.
4. Change the canonical definition. Preserve the rule ID.
5. Record the release in CHANGELOG.md.
6. Review the change before you update project snapshots.

Do not reuse IDs. Do not edit a project snapshot to change a universal rule. Record local deviations in AGENTS.md.
