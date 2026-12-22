# Select reusable rules

These are reusable profile suggestions. They contain no actual project architecture, build commands, device parameters or data.

The personal baseline applies to all profiles. Select specialist modules by task and record the selection in the project AGENTS.md. Read only the applicable modules during a task.

| Profile | Typical modules under rules/ |
| --- | --- |
| Kotlin application or library | kotlin, architecture, testing-tdd, gradle, documentation |
| Android / Compose application | kotlin, android, compose, coroutines-flow, architecture, gradle, testing-tdd, documentation |
| KMP library | kotlin, kmp, coroutines-flow, architecture, gradle, testing-tdd, documentation |
| Kotlin backend (Ktor / Spring Boot) | kotlin, backend, networking, coroutines-flow, architecture, security, gradle, testing-tdd, documentation |
| KMP client and Kotlin backend | kotlin, kmp, backend, networking, coroutines-flow, architecture, security, gradle, testing-tdd, documentation |
| Connected Android / KMP | kotlin, kmp, android, compose, coroutines-flow, ble, protocols, networking, architecture, security, gradle, testing-tdd, documentation |
| BLE / KMP library | kotlin, kmp, coroutines-flow, ble, protocols, architecture, security, gradle, testing-tdd, documentation |
| Regulated connected device | kotlin, kmp, android, coroutines-flow, ble, protocols, architecture, security, gradle, testing-tdd, documentation, medical-software |
| Local-first desktop asset tool | kotlin, kmp, compose, coroutines-flow, asset-integrity, architecture, security, gradle, testing-tdd, documentation |

Use each module name with the .md extension. If a profile includes Android but the project has no Android target, omit the Android module. Include networking only for REST, MQTT or other in-scope messaging. Include medical-software only when the applicable project quality process requires it.

Select ui-design.md for UI design and redesign in any applicable UI toolkit. Add visual-verification.md only for reference-driven visual work. Use the corresponding prompts and forms on demand.

Read backend.md only for server work. Read documentation.md for documentation decisions, updates and reviews. Read platform-specific documentation rules only for relevant targets.

The project determines platform targets, protocol details, architectural choices, dependencies and approved risk controls. A profile does not authorize an architecture change.
