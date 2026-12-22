# MED — Optional regulated software profile

This profile gives engineering guidance for regulated software. It does not give regulatory advice or certification. It does not replace the project quality management system.

## MUST

- **MED-001** — Use only approved requirements, agreed risk controls, architecture and change procedures. Do not infer clinical requirements. Obtain authorized review before you change safety-related behavior.
- **MED-002** — Maintain trace links from each requirement or change ID to the design decision, implementation, test case and verification evidence. Use the existing SRS, SDD and IDD templates.
- **MED-003** — Identify possible effects on safety, security, usability and data integrity. Refer unclear requirements, hazard effects or changes to safety classifications to the responsible reviewers.
- **MED-004** — Distinguish exploratory, unit and integration tests from formal verification and validation. Record the environment, versions, data, expected results and actual results. Do not invent evidence.
- **MED-005** — Protect confidential and patient-related data. Use synthetic or authorized deidentified test fixtures. Follow the project data procedures.
- **MED-006** — Keep independently reviewed risk controls and verification results under change control. Do not claim IEC 62304, ISO 14971, ISO 13485 or FDA compliance from code generation alone.
- **MED-009** — Inform the authorized project owner of changes to alarms, communication reliability, authentication, device control or risk controls. Do not change acceptance criteria without notice.
- **MED-010** — Preserve the requirement ID, design reference, test scenario and versioned evidence in the approved process. Mark AI-created SDD, IDD or verification content as draft until human review.

## SHOULD

- **MED-007** — Prepare draft impact analysis and traceability matrix entries for QA and the responsible technical owner.
- **MED-008** — Prefer deterministic, reproducible tests for critical transitions, faults, communication loss and recovery.
- **MED-011** — Give QA and firmware or device collaborators a change-impact summary. Include protocol assumptions and unavailable verification environments.

## MAY

- **MED-012** — Prepare a draft traceability table and review checklist. Mark placeholder IDs as proposed, not approved.
