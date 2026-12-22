# Changelog

Historical entries describe the toolkit at the indicated version. Not every historical version has a public Git tag or release.

## 1.5.2 — Unreleased

The owner identified missing SDD and change log maintenance in the ToDoPilot workflow. The following change strengthens the documentation acceptance gate.

- Move DOC-005 and DOC-020 from SHOULD to MUST. Require an SDD or approved equivalent, applicable interface contracts and an authoritative engineering log.
- Require planned creation of missing documents, design-impact review and change log evidence before implementation acceptance.
- Apply the documentation gate to implementation, defects, refactoring, phased delivery, visual corrections and independent review.
- Align project forms and portable snapshot instructions. Add smoke specifications E46 through E49.

The candidate preserves all 243 rule IDs and paths (156 MUST, 70 SHOULD, 17 MAY). Initial static validation preserved the rule IDs and paths. Local links and rule references resolved. Four Bash snapshot checks passed with 21 selected files. Final release validation and a live WeatherPilot trial are pending. Do not infer completed trials from the smoke specifications.

## 1.5.1 — 2026-12-22

- Clarify KOT-011 for cohesive sealed hierarchies and small private implementations.
- Clarify CONC-002 and CONC-010 for owned timeouts, external cancellation and retry safety.
- Define regression RED, GREEN and related checks in WF-DEBUG. Obtain approval before correcting behavior. Submit corrections for independent review.
- Define review severity and mandatory approval gates in RULE-POLICY.md. Align review workflows and forms.
- Protect existing project instructions and report skipped snapshot destinations. Include the rule policy in portable snapshots for on-demand review.
- Update source references and smoke specifications E38 through E45.

Release validation: 59 Markdown content files; 18 specialist modules; nine workflows; 243 unique rule IDs (154 MUST, 72 SHOULD, 17 MAY); 45 smoke scenario specifications. Rule paths and priorities match v1.5.0. Only KOT-011, CONC-002 and CONC-010 definitions changed. Local Markdown links, profile paths and referenced rule IDs passed static checks. The Quick start copy procedure passed eight local Bash checks, including preservation of existing rule policy files.

The typical Android implementation context increased from 3,597 to 3,690 whitespace-delimited words. This comparison uses the baseline, eight specialist modules and the implementation prompt. Rule policy and DEBUG are loaded on demand. The comparison is not a provider token measurement.

Live assistant discovery, the AI smoke scenarios, a new Android project trial and full ASD-STE100 conformance remain unverified.

## 1.5.0 — 2026-12-22

This release applies lessons from the Android feasibility pilot with v1.4.0. It preserves all 243 canonical rule IDs, priorities and source paths. The universal baseline changes only its version label.

- Strengthen TEST-010 and the verification form for distinct RED, GREEN and regression evidence.
- Clarify CONC-003 and CONC-009 for observation loss and older operation results.
- Refine UI-004, UI-007 and AND-011 for UI states, visual inspection and backup policy.
- Extend DOC-003 and DOC-012 for evidence provenance and controlled review exports.
- Compact selected rules, workflows and adapters. Treat profiles as candidate modules.
- Add smoke scenarios E31 through E37, the [ToDoPilot case study](case-studies/android-todo-pilot.md), [contribution guidance](CONTRIBUTING.md) and the [MIT license](LICENSE.md).

During context optimization, the typical Android implementation selection changed from 3,674 to 3,597 whitespace-delimited words. This selection includes the baseline, eight applicable modules and the implementation prompt. The comparison excludes project-specific content and optional templates. It is not a provider token measurement. Total repository size includes new on-demand documentation.

Release validation: 59 Markdown content files; 18 specialist modules; nine workflows; 243 unique rules (154 MUST, 72 SHOULD, 17 MAY); 37 smoke scenario specifications. Local links, profile module paths, references and rule identity checks passed. The existing repository support file is not toolkit content.

Live client discovery, the new smoke scenarios and full ASD-STE100 conformance remain unverified for this release. The case study preserves the limits of the reported Android results and the independent review.

## 1.4.0 — 2026-12-22

Integrated reusable patterns from the owner's prior Markdown workflows. Added UI design and reference-driven visual verification modules, a Copilot custom-agent adapter, phased delivery and project review workflows, and optional report, log and commit forms. Added phase gates, evidence reconciliation and device-test policy checks. Expanded interface and data-model KDoc coverage. Preserved existing rule IDs and priorities. No project-specific evidence or identifiers are distributed. The global baseline remains unchanged except for the version. The new workflows have not been run on a live AI client or project.

## 1.3.0 — 2026-12-22

Expanded documentation guidance from official Kotlin, Android, AndroidX, Ktor, Spring and related references. Added backend rules, six optional Markdown forms and a source-to-rule reference map. Extended public KDoc coverage and documented platform differences, API contracts and operations. Integrated documentation checks into planning, implementation and review. The baseline text remains unchanged apart from the version. All existing rule IDs and priorities remain. Live client and project tests remain unverified.

Clarified KMP-001 for commonMain and commonTest: prohibit java.* and javax.* APIs, including aliases and fully qualified references. Updated scenario E05 and source references. No new rule IDs or priorities.

## 1.2.0 — 2026-12-22

Shortened the universal baseline, workflows and project entry templates. Made on-demand context loading explicit. Preserved all 186 rule IDs and priorities. Specialist definitions and verification forms remain unchanged. No provider token measurement or live client trial has results.

## 1.1.0 — 2026-12-22

ARCH-015 (KISS) is now MUST. ARCH-016 requires established design patterns for actual needs. KOT-011 requires separate files for named interfaces and implementations. KOT-012 requires KDoc for public functions and properties. KOT-013 requires explicit internal visibility for module-only declarations. TEST-014 requires TDD for behavior changes and defect corrections.

The revision retains narrower private and protected visibility. It preserves existing public contracts and required override visibility. The existing approved TEST-007 exception remains. Prompts, the README, the Copilot template and smoke cases reflect the new rules. The toolkit contains 186 canonical rules.

## 1.0.0 — 2026-12-22

The toolkit now uses a personal hub and project spokes. The universal baseline is separate from specialist rules. Generic profiles replace project-specific profiles. Workflow procedures are reusable prompts.

All 181 existing rule IDs and priorities remain. Universal rule definitions move to global/CLAUDE.md. The specialist modules retain their definitions. The controlled technical English guide remains.

The release removes the Python and JSON source blocks, materializer, generator, scoring implementation and duplicate generated catalog. Manual validation replaces the executable toolkit checks. The twelve earlier evaluation cases become compact smoke scenarios.

There are no project secrets, actual project commands, schemas, endpoints or architecture definitions in the hub. Earlier versions are documented as historical entries.

## Previous releases

- 0.3.0: Controlled technical English rewrite and style guide.
- 0.2.2: DRY and KISS.
- 0.2.1: Markdown distribution with embedded Python and JSON.
- 0.2.0: Stable rule IDs, specialist modules and evaluation tooling.
- 0.1.0: Initial independent toolkit.
