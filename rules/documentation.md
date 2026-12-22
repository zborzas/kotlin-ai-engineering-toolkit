# DOC — Requirements, design and engineering evidence

## MUST

- **DOC-001** — Keep approved requirements separate from assumptions and proposed changes. If an important requirement is unclear, identify its owner. Ask the owner before implementation.
- **DOC-002** — For changes across components or protocols, identify the affected interface. Specify inputs, outputs, preconditions, state transitions, failures, timing assumptions and compatibility effects.
- **DOC-003** — Link applicable requirements, design contracts, decisions, changed files, tests and verification results. Record the actual revision, target, environment and evidence origin for each result. Distinguish historical results from current verification and reported results from independently checked evidence. Do not invent SRS, SDD or IDD identifiers or test results.
- **DOC-004** — In the handoff, record changed scope, unresolved dependencies, assumptions and evidence. Apply this rule particularly to developer, firmware and QA handoffs.
- **DOC-009** — Update affected documentation with the code change. Check requirements, contracts, examples, configuration, migrations and release notes. Record no impact when applicable.
- **DOC-010** — Maintain one authoritative source per fact. Link to it from other documents. Keep generated references synchronized with their sources.
- **DOC-011** — Verify changed documentation against code, approved contracts and tests. Run applicable link, sample, lint and generation checks. Record unavailable checks.
- **DOC-012** — Use synthetic examples. Do not include secrets, personal data or confidential production values. Mark placeholders and unverified examples. For shared review exports, include only approved paths. Exclude Git metadata, private local configuration and caches. Keep sensitive raw evidence private. Share approved redacted copies. Inspect archive contents before sharing.
- **DOC-018** — For an approved phased plan, record exit criteria, evidence and blockers per phase. Do not mark incomplete or unverified acceptance criteria complete.
- **DOC-019** — Before acting on a prior review, check its revision, original evidence and current applicability. Reconcile contradictory findings before implementation.

## SHOULD

- **DOC-005** — Use project templates to prepare short, reviewable SDDs, IDDs, defect reports, impact analyses or decision records. Do not replace approved documents.
- **DOC-006** — Identify each finding as observed, inferred or unverified. Give the intended reader sufficient information to reproduce the finding.
- **DOC-013** — Maintain a short project README with purpose, prerequisites, setup, verification and links. Keep exact commands in the project.
- **DOC-014** — Separate learning tutorials, task procedures, API references and design explanations when useful. Do not create empty document hierarchies.
- **DOC-015** — Record important architecture decisions with context, alternatives, decision, consequences, status and owner. Supersede accepted records through approved change control.
- **DOC-016** — Include module responsibilities, dependency direction, state ownership and external interfaces in architecture descriptions. Use diagrams only when they clarify these facts.
- **DOC-017** — Check documentation in the existing CI workflow where possible. Do not add tools or change acceptance gates without approval.
- **DOC-020** — Maintain a concise engineering change log with date, scope, affected files and verification. Record the newest entries first when the project uses this convention.
- **DOC-021** — Derive management summaries from engineering evidence. Separate delivered behavior, open decisions, verification gaps and release status. Do not duplicate detailed logs.

## MAY

- **DOC-007** — Use an editable state diagram or sequence diagram if it clarifies complex interactions.
