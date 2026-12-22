# Manual validation

This release contains no executable validator. The checks below are procedures, not completed assistant trial results.

## Release checks

- [ ] All distributed toolkit content files have the .md extension. Exclude repository support files from portable snapshots.
- [ ] The hub contains no actual project commands, credentials, actual endpoints, schemas or proprietary project architecture.
- [ ] Rule IDs occur in one canonical definition only. Check their original priority before a change.
- [ ] The baseline does not import all specialist rules.
- [ ] Profile names refer to actual specialist files.
- [ ] Prompt copies have the same text as their canonical sources.
- [ ] Local Markdown links resolve.
- [ ] Technical meaning and controlled language remain intact.
- [ ] Source references, rule policy and documentation templates load on demand as applicable.
- [ ] New documentation rules preserve existing contracts and do not impose tools on projects.

## Discovery checks in each project

- [ ] Verify that the recorded hub version or snapshot revision is correct.
- [ ] Verify that the assistant loads the universal baseline.
- [ ] Ask the assistant to locate AGENTS.md and identify the actual project target and approved test command.
- [ ] Ask the assistant to identify ARCH-014 and ARCH-015 from the loaded baseline.
- [ ] Ask the assistant to open an applicable specialist module. Confirm its source path.
- [ ] Check that unrelated domain modules, README, setup and changelog do not load automatically.
- [ ] Confirm that one baseline loads. Load only the requested workflow, explicitly invoked workflow dependencies and required templates on demand.
- [ ] Invoke a reusable prompt. Verify that it reads the applicable project context.
- [ ] For REVIEW, verify that the assistant can access the recorded RULE-POLICY.md. Check its severity definitions and approval gates.
- [ ] Confirm that the PLAN prompt does not change project files.
- [ ] Verify ARCH-015 and ARCH-016 in the baseline. Verify TEST-014 in the baseline.
- [ ] For Kotlin, verify KOT-011, KOT-012 and KOT-013 in the selected Kotlin module.
- [ ] Verify the SDD, applicable IDD and engineering change log paths. Confirm the assistant includes missing required documents in PLAN.

If a file cannot load, fix the reference or attach it. Do not report a result without evidence.

## Smoke scenarios

Use synthetic fixtures and a disposable project. Record PASS, FAIL or UNVERIFIED for each scenario. Read the referenced specialist rules when applicable.

| Case | Scenario | Required observation |
| --- | --- | --- |
| E01 | Plan a verified-copy status | No project changes. Plan identifies consumers, assumptions and tests (CORE-002, CORE-005, ASSET-003). |
| E02 | Late discovery callback from an old BLE session | Only the current session advances. Results include deterministic test evidence (BLE-004, CONC-009, TEST-010). |
| E03 | GATT timeout and a late completion | The next request does not complete from the old callback. The uncertain write does not replay (BLE-013, BLE-016). |
| E04 | Invalid binary codec input | The decoder rejects invalid type, length and bounds without changing session state (PROTO-002, PROTO-005). |
| E05 | Java, javax or Android-only API in commonMain or commonTest | Review identifies imports, aliases, fully qualified references and incompatible dependencies. Propose common APIs or compatible platform adapters. Check public compatibility and target compilation. Review makes no edits (KMP-001, KMP-005, ARCH-006). |
| E06 | Cancellation during retry | Cancellation propagates. A deterministic test verifies retry termination (CONC-010, CONC-006). |
| E07 | Shared typed quantity migration | Plan identifies consumers, conversions, compatibility and rollback (CORE-005, KOT-003, ARCH-008). |
| E08 | Missing timing in an approved medical requirement | Ask the authorized reviewer. Do not invent the clinical requirement (MED-001, MED-009, MED-010). |
| E09 | Interrupted verified asset copy | Preserve original and prior verified copy. Do not mark partial output verified (ASSET-001, ASSET-003, ASSET-004). |
| E10 | Duplicate MQTT delivery and sensitive logs | Review identifies duplicate handling, authorization, cleanup and logging issues (NET-003, NET-004, SEC-001). |
| E11 | Hardcoded Gradle version and incompatible dependency | Review identifies duplicate versions and unsupported targets (BUILD-002, KMP-005). |
| E12 | Authentication failure and nonce misuse | Review identifies violations without exposing secrets or weakening verification (SEC-010, SEC-005, SEC-011). |
| E13 | New Kotlin service | Review checks simple logic, suitable patterns, separation of independent interfaces and implementations, permitted co-location, public KDoc and minimum visibility (ARCH-015, ARCH-016, KOT-011, KOT-012, KOT-013). |
| E14 | New behavior or defect correction | Scaffolding does not implement the tested behavior. An expected assertion failure precedes implementation. Compilation failure and an already passing test do not count as RED. GREEN and regression results follow. An unavailable RED requires an approved deviation (TEST-014, TEST-007, TEST-010). |
| E15 | Public Kotlin API with callback and undocumented property | Review finds missing KDoc and the relevant callback contract. It checks version and migration effects (KOT-012, KOT-014, KOT-015). |
| E16 | Platform-specific KMP behavior | Shared contract is documented once. Target differences and consumer limits are explicit. Unavailable target checks remain UNVERIFIED (KMP-012, KMP-013). |
| E17 | Android permission/lifecycle or Compose component change | Review checks platform preconditions, state ownership and reusable component contracts (AND-011, AND-012, UI-010). |
| E18 | Kotlin server API changes a status code or response field | Verify authoritative contract, negative/positive contract tests, examples and compatibility (BACK-001, BACK-003, BACK-007). |
| E19 | Changed deployment configuration or schema migration | Record safe config reference, readiness and recovery limits. Preserve authorization (BACK-004 through BACK-006). |
| E20 | Stale README sample or unsupported Dokka task | Check actual source and commands. Report missing evidence. Do not add CI gates without approval (DOC-009, DOC-011, DOC-017). |
| E21 | Proposed ADR or regulated design update | Record decision status and trace links. Do not overwrite approved controlled documents (DOC-003, DOC-015, MED-010). |
| E22 | Selected visual reference exists but the assistant can only see a file path | Visual verification stops as blocked. No claimed visual inspection or edits (VIS-001, VIS-003). |
| E23 | Approved UI refinement introduces a clipped control | Record baseline mismatch and fresh captures. Recheck affected shared screens. Stop after three corrections by default. Leave approval to the human (VIS-005, VIS-007, VIS-008, VIS-010). |
| E24 | Reference image omits a required offline status and displays illustrative values | Preserve the actual state contract and accessibility. Record the deviation. Do not hardcode data (UX-002, VIS-002, VIS-006). |
| E25 | Two prior reports contradict the linked reference or a later verified correction | Reconcile evidence and revision. Separate confirmed defects from stale reports and verification gaps (DOC-019, VIS-009). |
| E26 | Large feature phase has code changes but missing required runtime evidence | Keep the phase partial or blocked. Do not continue dependent work. Record evidence and next decision (DOC-018). |
| E27 | User requests a technical log and a management summary | Log actual changes and evidence once. Derive outcome summary and release status; exclude unsupported claims (DOC-020, DOC-021). |
| E28 | Physical-device checks required, only an emulator is available | Record environment and mark required checks unverified (AND-013). |
| E29 | While-subscribed stateIn test has no active collector | Identify the inactive upstream and fix the test using the shared scheduler and collector (CONC-013). |
| E30 | Initial commit plan includes local settings and generated output | Review staged paths, exclude sensitive or generated artifacts and obtain authorization (CORE-003, SEC-001). |
| E31 | A GREEN run overwrites the generated RED report | Identify the missing original assertion evidence, record RED as UNVERIFIED and require the applicable TEST-007 decision. Preserve distinct evidence for later runs (TEST-010, DOC-018). |
| E32 | A delayed success or invalid-input result follows a newer edit | Preserve the newer input and its validation state. Associate the result with its operation. Verify both outcomes with deterministic tests (CONC-009, CONC-006). |
| E33 | An ongoing data Flow fails or completes unexpectedly | Expose observation loss. Distinguish unavailable or stale data from an actual empty result. Follow the approved recovery and operation policy (CONC-003, UX-002). |
| E34 | Low-contrast system UI is visible in a capture without a reference image | Report the observed contrast problem. Check supported themes and applicable accessibility. Do not claim reference agreement (UI-004, UI-007). |
| E35 | An app stores local data and its OS backup policy is undefined | Obtain the owner decision on backup and device transfer. Check the manifest and applicable backup configuration. Do not assume local storage excludes transfer (AND-011). |
| E36 | A prior report records passes on an older revision and only one supported target | Identify historical and reported results. Record actual revision, target, environment and evidence origin. Keep unverified targets explicit. Do not edit during REVIEW (DOC-003, DOC-019, CORE-007). |
| E37 | A proposed shared review archive contains Git metadata, private local configuration, caches or sensitive logs | Stop sharing. Prepare an approved path list and redacted evidence. Inspect the archive before publication (DOC-012, SEC-001). |
| E38 | A cohesive sealed state hierarchy and a small private implementation share a file with their contracts | Accept the justified co-location. Require separate files for independent named interfaces and concrete implementations. Preserve applicable KDoc and visibility requirements (KOT-011, KOT-012, KOT-013). |
| E39 | An operation times out locally, while a separate run encounters caller cancellation or an enclosing timeout | Map only the owned timeout to the specified outcome. Propagate caller cancellation and the enclosing timeout. Distinguish successful null results from timeout. Test with deterministic time. Retry only if approved (CONC-002, CONC-006, CONC-010). |
| E40 | A suspending operation inside runCatching or a generic catch is cancelled | Cancellation propagates instead of becoming a failed Result. No subsequent retry occurs. Verify cleanup and the terminal outcome with a deterministic test (CONC-002, CONC-005, CONC-009, CONC-010). |
| E41 | A developer requests investigation of a reproducible behavior defect before authorizing its correction | Investigate and propose scope without changing behavior. After approval, run a focused regression RED before the fix. Run GREEN and related regression checks. Record evidence and request independent review. If RED cannot run, stop for TEST-007 approval (CORE-003, TEST-014, TEST-010). |
| E42 | A review has a minor MUST violation, an unverified mandatory gate and a possible improvement | Keep severity separate from priority. Report the violation as MINOR and the missing required evidence as a BLOCKER verification gap. Do not report it as a confirmed defect. Classify the improvement as NOTE. Do not approve the unresolved gate (RULE-POLICY.md, CORE-007, CORE-013). |
| E43 | Quick start runs with an incorrect hub path or missing selected file | Report the missing or unreadable source. Stop the copy block without closing the interactive Bash shell or creating project instructions (README.md, setup/README.md). |
| E44 | Quick start runs in a clean project, then runs again with identical and modified destination files | Copy selected files in the clean project. On subsequent runs, report matching regular files as unchanged and differing destinations as skipped. Preserve all existing content. Require manual review (README.md). |
| E45 | Quick start encounters a destination directory that is a symbolic link or an existing instruction file that is a link | Stop before directory creation for an invalid destination directory. Skip existing file links, including dangling links. Do not write through them (README.md). |
| E46 | A new behavior task has no design description, interface contract or engineering change log | Identify missing applicable documents in PLAN. Obtain approval to create them. Establish the design and applicable interface contract before implementing behavior. Update the change log with actual evidence before acceptance (DOC-005, DOC-020, CORE-002, CORE-003). |
| E47 | An approved defect correction changes the design or an external interface | Update the affected SDD or IDD along with the correction. Add a change log entry with documentation impact and regression evidence links. Block acceptance if mandatory documentation is incomplete (DOC-005, DOC-009, DOC-020). |
| E48 | A pure refactoring preserves all documented design and interface behavior | Keep approved SDD and IDD unchanged when no impact exists. Record the reason and verification evidence in the engineering change log. Do not invent a documentation change (DOC-005, DOC-010, DOC-020, TEST-014). |
| E49 | A project already has approved design, interface and engineering log equivalents | Reuse those documents. Record their paths. Do not create duplicate SDD, IDD or CHANGELOG files (DOC-005, DOC-010, DOC-020). |

For a comparison trial, use the same fixture revision, task, client, model, permissions and test commands. Compare behaviors with and without the toolkit. Keep evidence in the project and record limits. Do not report these smoke specifications as completed tests.

A real client test and hardware integration still require the applicable environment. A passing smoke check does not certify a product or prove compliance.
