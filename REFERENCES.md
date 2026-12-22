# Documentation research — 2026-12-22

This source map supports toolkit v1.3.0. Read a source only for a specific question. Do not import this file into every assistant session.

The rules are original local engineering policies based on the sources below. The MUST priorities are toolkit choices, not universal vendor mandates. Use the documentation for the project's installed versions.

| Topic and reference | Applied toolkit decisions |
| --- | --- |
| [Kotlin KDoc](https://kotlinlang.org/docs/kotlin-doc.html) and [library documentation](https://kotlinlang.org/docs/api-guidelines-informative-documentation.html) | KOT-012, KOT-014, KOT-016: API purpose, failures, callbacks, examples and links. |
| [Kotlin compatibility](https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html) | KOT-015: record lifecycle and migration of supported APIs. |
| [Android Kotlin style](https://developer.android.com/kotlin/style-guide) | KOT-012: coverage of public types and supported extension points. The toolkit retains the stricter public member documentation preference. |
| [Android architecture recommendations](https://developer.android.com/topic/architecture/recommendations) | AND-011, AND-012, DOC-016: document boundaries, state ownership and lifecycle. Adapt to the actual app. |
| [Compose component API guidelines](https://github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-component-api-guidelines.md) | UI-010: component purpose, behavior, parameters and examples. |
| [KMP source sets](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html) and [Gradle source-set DSL](https://kotlinlang.org/docs/multiplatform/multiplatform-dsl-reference.html) | KMP-001, KMP-005: keep common production and test code portable. The toolkit explicitly prohibits Java and javax APIs in common source sets. |
| [Kotlin multiplatform library guidelines](https://kotlinlang.org/docs/api-guidelines-build-for-multiplatform.html) and [expect/actual](https://kotlinlang.org/docs/multiplatform/multiplatform-expect-actual.html) | KMP-012: keep the common contract in shared code. Describe target differences. |
| [Kotlin Apple interoperability](https://kotlinlang.org/docs/native-objc-interop.html) | KMP-013: verify documentation for actual consumer exports, including KDoc tag limitations. Do not assume Objective-C and Swift export are equivalent. |
| [Dokka Gradle options](https://kotlinlang.org/docs/dokka-gradle-configuration-options.html) and [module documentation](https://kotlinlang.org/docs/dokka-module-and-package-docs.html) | BUILD-010, DOC-011, DOC-017: generate API references, configure coverage warnings and validate links. Module and package descriptions can use Markdown. |
| [detekt comment rules](https://detekt.dev/docs/rules/comments/) | DOC-017: optional public KDoc lint. Coverage varies by configuration and overrides. |
| [Kotlin backend overview](https://kotlinlang.org/docs/server-overview.html) and [Spring Boot Kotlin support](https://docs.spring.io/spring-boot/reference/features/kotlin.html) | BACK-008: both framework families are supported. No technology is mandatory. |
| [OpenAPI specification](https://spec.openapis.org/oas/) and [Ktor OpenAPI](https://ktor.io/docs/server-openapi.html) | BACK-001 through BACK-003, BACK-008: describe operations and maintain a tested authoritative contract. Ktor can serve a specification or generate one with supported versions. |
| [Ktor server tests](https://ktor.io/docs/server-testing.html) and [Spring REST Docs](https://docs.spring.io/spring-restdocs/index.html) | BACK-007, BACK-008, BACK-011: verify actual server behavior. Test-generated Spring snippets can use Markdown. |
| [Ktor configuration](https://ktor.io/docs/server-configuration-file.html) and [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html) | BACK-004, BACK-006, BACK-010: document configuration, operations and protected health/diagnostic access. |
| [Diátaxis](https://diataxis.fr/) | DOC-013, DOC-014: organize documentation by reader need. Do not impose unnecessary directories. |
| [AWS ADR guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html) and [C4 diagrams](https://c4model.com/diagrams) | DOC-015, DOC-016: record decisions and maintain useful architecture views. |

## Reusable patterns from prior project work

The owner supplied examples of repository instructions, design proposals, phased plans, visual verification procedures and reports, source reviews, change logs and commit planning. The toolkit extracts only generic engineering patterns. No project identifiers, screenshots, configurations, historical test counts, commands or private report contents are distributed.

| Source or reference | Applied decision |
| --- | --- |
| Owner-supplied design and phase examples | UX-001 through UX-007, DOC-018 and optional proposal and phase templates. |
| Owner-supplied visual agent, verification plan and findings | VIS-001 through VIS-011, bounded iterations, actual image evidence and human approval. |
| Owner-supplied source review, logs and commit plan | DOC-019 through DOC-021, review reconciliation and optional project records. |
| [GitHub Copilot custom-agent configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration) and [custom agents in IDEs](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-custom-agents) | Optional Markdown adapter. Verify installed client and configure actual tools. |
| [Android Flow testing](https://developer.android.com/kotlin/flow/test) | CONC-013: shared test scheduler and an active collector for applicable stateIn sharing policies. |

Project sources differ on whether instrumentation must use a physical device. AND-013 keeps this decision in the project test policy. Emulator evidence does not replace required physical-device verification.

## Tool selection

- Dokka: use the installed version's Gradle configuration. Options include reportUndocumented and failOnWarning. Review warnings and legitimate exclusions before enabling a gate.
- detekt: inspect the installed version and the actual rule configuration. KDoc presence does not establish semantic accuracy.
- Ktor: choose a supported OpenAPI workflow. Use the project's testApplication setup to verify responses.
- Spring Boot: use the configured HTTP contract tool. Spring REST Docs generates snippets from tests; it is not itself an OpenAPI generator.
- OpenAPI: the project may use its normal YAML or JSON contract. The toolkit distribution stays Markdown-only. Do not manually duplicate the contract in Markdown.

This research does not verify any real project build, published documentation, client integration or regulatory compliance.
