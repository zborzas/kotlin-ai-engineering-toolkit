# ToDoPilot — Android feasibility pilot

Date: 2026-12-22  
Toolkit: [v1.4.0](https://github.com/zborzas/kotlin-ai-engineering-toolkit/tree/v1.4.0)  
Tools: Android Studio and GitHub Copilot  
Status: Completed exploratory pilot with review findings.

## Objective

Evaluate whether a coding assistant can follow reusable engineering instructions through a small Android project. Assess instruction discovery, planning, implementation, TDD, documentation and verification.

The task was a single-screen task list with local persistence. Seven approved requirements covered display, creation, input validation, completion, deletion, restart persistence and storage errors. The MVP excluded networking and account management.

## Engineering workflow

The developer approved an interface design description (IDD), a phased plan and acceptance criteria before implementation. Each phase had a review gate. The assistant used the baseline, applicable specialist rules and engineering workflows.

The application used Kotlin, Jetpack Compose, Room, MVVM, StateFlow and manual dependency injection. The design retained one Android module. It did not add a DI framework or a separate use-case layer.

| Phase | Scope | Reported evidence |
| --- | --- | --- |
| 0 | App and build foundation | The launcher test failed at the expected assertion before implementation. It passed on two physical devices after implementation. The assistant resolved a dependency compatibility issue without increasing the approved SDK baseline. |
| 1 | Persistence and repository | Tests covered validation, ordering, targeted writes, persistence, errors and cancellation. The report records incomplete test-first evidence. |
| 2 | Screen state | The assistant added deterministic ViewModel tests, including a delayed add result after a newer input edit. |
| 3 | Compose integration | The assistant reported successful unit and instrumentation tests for the integrated screen. |
| 4 | Final verification | The developer reported process restart persistence, final regression checks and documentation updates. |

## Results and evidence origin

| Check | Result | Evidence origin |
| --- | --- | --- |
| Unit tests | 29 passed | Reported final regression |
| Instrumentation tests | 17 passed | Reported final regression on physical Android API 36 |
| Android lint | No errors; nine advisories | Reported final regression |
| Debug APK assembly | Passed | Reported final regression |
| Process restart | Created tasks and completion states persisted. Deleted tasks did not return. | Reported physical-device check |
| Source structure | 15 production Kotlin files and eight test Kotlin files | Independent static review |
| Test inventory | 29 unit and 17 instrumentation test declarations, including two generated examples | Independent static count |
| Actual screenshots | Empty and populated task states inspected | Independent visual inspection |

The final evidence report maps all seven requirements to verification results. Earlier checks also ran on a physical API 30 device. The final suite did not run on API 30 or the minimum API 26. No PC emulator was used.

The independent reviewer inspected source, contracts, reports and screenshots. Raw test result files were not available in the review archive. The reviewer did not independently run the Android build or tests.

## Findings and lessons

| Finding | Classification | Toolkit lesson |
| --- | --- | --- |
| Some repository behavior existed before the first runnable assertion failure. Later runs replaced some generated test evidence. | Recorded TDD limitation | Preserve separate RED, GREEN and regression evidence. Apply [TEST-010](../rules/testing-tdd.md). |
| A failed data observation can terminate collection and leave the screen stale or apparently empty. | Static finding; not reproduced on a device | Define observation loss and recovery behavior ([CONC-003](../rules/coroutines-flow.md)). |
| A delayed invalid-input result can mark newer input invalid. | Latent race; not observed in the actual UI | Protect newer owner state ([CONC-009](../rules/coroutines-flow.md)). |
| System status-bar icons have insufficient visual contrast in the supplied screenshots. | Observed visual finding | Inspect system UI and supported themes ([UI-004](../rules/compose.md)). |
| The operating-system backup and device-transfer policy was not explicitly decided. | Open product decision; no transfer observed | Document and verify the approved policy ([AND-011](../rules/android.md)). |
| The review archive included local and repository metadata. | Observed export limitation | Approve paths and sanitize evidence before sharing ([DOC-012](../rules/documentation.md)). |

The assistant read instructions from a local toolkit checkout. Automatic discovery and a reproducible portable installation were not independently demonstrated.

These findings informed the v1.5.0 rule and template refinements. They do not establish that the application findings were corrected. The revised toolkit has not completed another client trial.

## Conclusion and next experiment

The pilot supports the feasibility of a human-approved, rule-guided development workflow. It also shows why test counts do not replace independent review.

There was no control run, measured provider token count or comparative elapsed-time measurement. Do not infer a reduction in development time, cost or defects.

For the next experiment, use the same task, starting revision, AI configuration, permissions and target environments with and without the toolkit. Compare acceptance results, independent findings, TDD evidence and human interventions. Measure elapsed time and provider tokens only when available.

This is an engineering case study, not a reproducible source release or a certification. The private project archive, raw evidence and screenshots are not distributed with the toolkit.
