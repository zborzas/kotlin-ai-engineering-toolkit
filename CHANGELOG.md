# Changelog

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

There are no project secrets, actual project commands, schemas, endpoints or architecture definitions in the hub. Earlier releases remain available as historical versions.

## Previous releases

- 0.3.0: Controlled technical English rewrite and style guide.
- 0.2.2: DRY and KISS.
- 0.2.1: Markdown distribution with embedded Python and JSON.
- 0.2.0: Stable rule IDs, specialist modules and evaluation tooling.
- 0.1.0: Initial independent toolkit.
