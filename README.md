# Kotlin AI Engineering Toolkit

**Reusable engineering instructions for AI-assisted Kotlin development.**

Version 1.5.2 (unreleased) · 59 Markdown files · 243 engineering rules · [MIT License](LICENSE.md)

A Markdown-only toolkit that helps developers guide AI assistants through design, implementation, testing, documentation and review. Keep engineering standards consistent across projects without loading every rule into every AI session.

The toolkit is for Kotlin developers who use AI in an IDE, a terminal or a coding agent. It supports:

- Kotlin, Android and Jetpack Compose.
- Kotlin Multiplatform (KMP), including shared libraries and platform adapters.
- Kotlin backend development with Ktor or Spring Boot.
- Bluetooth Low Energy (BLE), device protocols and networking.
- Gradle, coroutines, security and test-driven development (TDD).
- Documentation and optional regulated software workflows.

No plugin, generator, API key or runtime is required by the toolkit. You need an AI tool that can read the instructions and the project files. Use the project toolchain to build and verify the code.

## What is new in 1.5.2

- Require a maintained SDD or approved equivalent, applicable interface contracts and one engineering change log.
- Include documentation preparation, impact and verification in the implementation and review gates.
- Reuse approved documents. Record no impact instead of inventing changes.

See [CHANGELOG.md](CHANGELOG.md) for the changes and verification limits.

## Contents

- [Quick start](#quick-start)
- [Set up AI tools](#set-up-ai-tools)
- [Daily development workflow](#daily-development-workflow)
- [Work from an IDD or API contract](#work-from-an-idd-or-api-contract)
- [Visual verification and phased delivery](#visual-verification-and-phased-delivery)
- [Toolkit structure and engineering rules](#toolkit-structure-and-engineering-rules)
- [Context management and updates](#context-management-and-updates)
- [Case studies and contributions](#case-studies-and-contributions)
- [Limitations, license and references](#limitations-license-and-references)

## Quick start

### 1. Get the toolkit

Clone this repository with the GitHub **Code** menu, or download and extract the Markdown files. Keep the toolkit outside the application source tree as your central source.

Use a reviewed release or Git revision. Select only the rules that apply to the project.

| Project | Starting profile |
| --- | --- |
| Android | Kotlin, Android, Compose (if used), concurrency, architecture, Gradle, TDD, documentation |
| KMP library | Kotlin, KMP, concurrency, architecture, Gradle, TDD, documentation |
| Kotlin backend | Kotlin, backend, networking, concurrency, architecture, security, Gradle, TDD, documentation |
| Connected device | Add BLE, protocol and security rules as applicable |

See [PROJECT-PROFILES.md](PROJECT-PROFILES.md) for the complete module selections.

### 2. Copy the relevant Markdown files into the project

A pinned project-local snapshot is the recommended setup. It works in a shared repository without access to a personal home directory.

The following example uses a KMP library profile. In a Bash terminal, set HUB to the location of your extracted or cloned toolkit. Change to the root of your application repository.

```bash
export HUB="$HOME/ai/kotlin-ai-engineering-toolkit"

(
  files=(
    "global/CLAUDE.md .ai/baseline.md"
    "global/STE-STYLE-GUIDE.md .ai/STE-STYLE-GUIDE.md"
    "RULE-POLICY.md .ai/RULE-POLICY.md"
    "rules/kotlin.md .ai/rules/kotlin.md"
    "rules/kmp.md .ai/rules/kmp.md"
    "rules/coroutines-flow.md .ai/rules/coroutines-flow.md"
    "rules/architecture.md .ai/rules/architecture.md"
    "rules/gradle.md .ai/rules/gradle.md"
    "rules/testing-tdd.md .ai/rules/testing-tdd.md"
    "rules/documentation.md .ai/rules/documentation.md"
    "prompts/ai-plan.md .ai/prompts/ai-plan.md"
    "prompts/ai-implement.md .ai/prompts/ai-implement.md"
    "prompts/ai-review.md .ai/prompts/ai-review.md"
    "prompts/ai-document.md .ai/prompts/ai-document.md"
    "templates/planning-handoff.md .ai/templates/planning-handoff.md"
    "templates/verification-report.md .ai/templates/verification-report.md"
    "templates/interface-contract.md .ai/templates/interface-contract.md"
    "templates/architecture.md .ai/templates/architecture.md"
    "templates/engineering-change-log.md .ai/templates/engineering-change-log.md"
    "templates/AGENTS.md AGENTS.md"
    "templates/copilot-instructions.md .github/copilot-instructions.md"
  )

  for file in "${files[@]}"; do
    read -r src dst <<< "$file"
    if [[ ! -f "$HUB/$src" || ! -r "$HUB/$src" ]]; then
      printf 'Missing or unreadable source: %s\n' "$HUB/$src" >&2
      exit 1
    fi
  done

  for dir in .ai .ai/rules .ai/prompts .ai/templates .github; do
    if [[ -L "$dir" || ( -e "$dir" && ! -d "$dir" ) ]]; then
      printf 'Invalid destination directory: %s\n' "$dir" >&2
      exit 1
    fi
  done
  mkdir -p .ai/rules .ai/prompts .ai/templates .github || exit 1

  for file in "${files[@]}"; do
    read -r src dst <<< "$file"
    if [[ -e "$dst" || -L "$dst" ]]; then
      if [[ -f "$dst" && ! -L "$dst" ]] && cmp -s -- "$HUB/$src" "$dst"; then
        printf 'Unchanged: %s\n' "$dst"
      else
        printf 'Skipped (review required): %s\n' "$dst"
      fi
    elif cp -nT -- "$HUB/$src" "$dst" && [[ ! -L "$dst" ]] && cmp -s -- "$HUB/$src" "$dst"; then
      printf 'Copied: %s\n' "$dst"
    else
      printf 'Copy failed or destination changed: %s\n' "$dst" >&2
      exit 1
    fi
  done
)
```

Run the complete block in Bash on Linux with GNU coreutils. It checks every source before it creates directories. It preserves existing files and links. A missing source or invalid destination directory stops the block. With default interactive Bash error handling, the shell stays open. If a copy fails, earlier copies remain.

- **Copied:** A new file matches its source.
- **Unchanged:** The existing regular file matches its source.
- **Skipped (review required):** The destination exists but differs, is a link or is not a regular file. Inspect it before you continue. Merge changes manually.

Do not overwrite a project policy. Do not run the block while another process changes the same paths.

For Android, add the actual Android and Compose modules to the file list. For a server, select backend, networking and security as applicable. Use [PROJECT-PROFILES.md](PROJECT-PROFILES.md) to adapt the list.

Example project structure:

```text
my-kotlin-project/
├── AGENTS.md
├── CLAUDE.md                      # Optional Claude adapter
├── .github/
│   └── copilot-instructions.md    # Optional Copilot adapter
├── .ai/
│   ├── baseline.md
│   ├── STE-STYLE-GUIDE.md
│   ├── RULE-POLICY.md             # Read on demand
│   ├── rules/                     # Selected rules
│   ├── prompts/                   # Selected workflows
│   └── templates/                 # Selected forms
├── docs/                          # Project documents, if needed
└── build.gradle.kts
```

### 3. Configure AGENTS.md

Open AGENTS.md in your project. If the copy block skipped it, compare it with the [AGENTS.md template](templates/AGENTS.md) and merge instructions manually. Fill the selected instructions with actual facts:

- Project purpose, approved requirements and module boundaries.
- Supported Kotlin, platform and dependency versions.
- Actual build, test, lint and documentation commands.
- Toolkit revision, baseline and rule policy paths, and selected rule paths.
- API contracts, compatibility requirements and approved exceptions.
- SDD or approved equivalent, applicable IDD, engineering change log and verification evidence paths.

Do not put personal credentials or project secrets in this file. Keep project-specific facts in the project, not in the reusable toolkit.

## Set up AI tools

The following options share the same project context. Use only the adapters you need. Custom instructions guide assistants but do not guarantee that a rule is followed.

| Tool | Entry point | Typical use |
| --- | --- | --- |
| GitHub Copilot in Android Studio / IntelliJ IDEA | .github/copilot-instructions.md | Implementation, unit tests and small changes |
| Claude Code in a terminal or supported IDE integration | CLAUDE.md or AGENTS.md | Planning, investigation and independent review |
| Codex CLI / IDE integration | AGENTS.md | Planning, implementation, test execution and review |
| JetBrains AI Assistant chat | Project rules in .aiassistant/rules/ | Chat, explanations and task-specific assistance |
| Other AI tools | Supported instruction file or attached Markdown | Read-only analysis or approved implementation |

### GitHub Copilot in Android Studio or IntelliJ IDEA

1. Install or enable the GitHub Copilot plugin and sign in as required.
2. Open the application repository in the IDE.
3. Use the copied [Copilot instruction template](templates/copilot-instructions.md) in .github/copilot-instructions.md.
4. Complete AGENTS.md. Check the baseline and rule paths.
5. Open Copilot Chat. Check the workspace instructions in the Copilot Customizations settings.
6. Start a chat with the discovery check below. Check the response references for the repository instruction file.

The Copilot entry point tells the assistant to read the applicable project files. Do not assume a Markdown path or link loads its contents automatically. If a file is not available, attach it in chat. If necessary, copy essential instructions into the supported entry point.

To invoke a reusable prompt, attach the relevant file under .ai/prompts/. In a supported Copilot version, you can also follow the [prompt installation instructions](setup/README.md#copilot) to create a .prompt.md copy.

Select or invoke the prompt in Copilot Chat. Check the installed client's support. Keep the canonical prompt and its optional copy synchronized.

### Claude Code

Open the project root in a terminal. For a project-local snapshot, create or merge a root CLAUDE.md with:

```markdown
@.ai/baseline.md
@AGENTS.md

Read the applicable specialist rules listed in AGENTS.md.
Use the requested prompt under .ai/prompts/.
```

If the same personal baseline already loads, omit its import. If your Claude Code version and configuration load AGENTS.md directly, use that entry point instead. Make sure the baseline still loads. Use /memory or /context all in a new session to confirm what loads.

For planning, select a supported read-only plan mode when available. The instruction to plan without edits does not replace tool permission controls.

### Codex

Use the completed root AGENTS.md. It identifies the local baseline, rule paths, actual commands and relevant prompts. Start Codex in the application repository.

Ask Codex to open the recorded baseline and applicable rules. Verify the instructions in a new session. You can also use a personal AGENTS.md in your Codex home directory for shared instructions. Do not load a second baseline when the same rules already apply.

### JetBrains AI Assistant and other agents

For JetBrains AI Assistant chat, create a project rule in the IDE's AI Assistant rule settings. Use a short instruction to read AGENTS.md and the selected local baseline. Attach or select specific rules only when needed.

JetBrains coding agents can use different instruction files from chat mode. Check the selected agent's documentation. Use its supported project entry point and keep AGENTS.md as the shared project context.

For another tool, attach the project instructions, one baseline, the relevant rules and one task prompt. Do not upload the complete toolkit by default.

### Verify instruction discovery

Use this read-only first prompt in each AI tool:

```text
Read AGENTS.md and the recorded baseline.
Identify the project profile and toolkit revision.
List the relevant rule files and their actual paths.
Explain ARCH-015 and TEST-014 from the loaded baseline.
Identify the actual targeted test command.
Report files you cannot access. Do not change files.
```

Check the answer against the files. An accurate response is a discovery check, not proof of future compliance. If the tool cannot open the files, attach them or correct the configuration.

## Daily development workflow

Use ASK → PLAN → IMPLEMENT → REVIEW. The developer controls scope and approves the plan.

```mermaid
flowchart TD
    A[Ask and clarify requirements] --> B[Plan and define acceptance tests]
    B --> C{Developer approves plan?}
    C -->|No| B
    C -->|Yes| D[RED: Run failing behavior test]
    D --> E[GREEN: Implement minimum behavior]
    E --> F[REFACTOR and run checks]
    F --> G[Update affected documentation]
    G --> H[Review diff and evidence]
    H --> I{Developer accepts?}
    I -->|No| B
    I -->|Yes| J[Ready for authorized merge]
```

Read only the relevant prompt for each task:

| Activity | Prompt | Expected output |
| --- | --- | --- |
| Plan | [ai-plan.md](prompts/ai-plan.md) | Scope, affected interfaces, acceptance criteria and test plan |
| Implement | [ai-implement.md](prompts/ai-implement.md) | Minimal code, test and documentation changes |
| Review | [ai-review.md](prompts/ai-review.md) | Findings with rule references and evidence |
| Investigate / fix | [ai-debug.md](prompts/ai-debug.md) | Cause investigation, approved correction, regression checks and independent review |
| Document | [ai-document.md](prompts/ai-document.md) | Verified draft or approved documentation changes |
| Refactor | [ai-refactor.md](prompts/ai-refactor.md) | Simpler design with behavior-preserving tests |
| Phased delivery | [ai-phased-implement.md](prompts/ai-phased-implement.md) | Evidence per phase and exit gate |
| Visual review/refinement | [ai-visual-verify.md](prompts/ai-visual-verify.md) | Reference comparison and human approval |
| Project audit | [ai-project-review.md](prompts/ai-project-review.md) | Prioritized and reconciled source findings |

A practical two-tool workflow:

**Plan in Claude Code or Codex**

```text
Use .ai/prompts/ai-plan.md.
Plan the requested change against AGENTS.md.
Use applicable rule files. Define observable acceptance criteria.
Do not modify files. Ask about material uncertainties.
```

Record the result with the [planning handoff template](templates/planning-handoff.md). Review and approve the plan before implementation.

**Implement in Copilot**

```text
Use .ai/prompts/ai-implement.md and the approved plan.
Apply TEST-014. Run the focused RED test before implementation.
Implement only the approved scope. Run GREEN and regression checks.
Update the affected documentation. Report actual results.
```

For documentation-only changes, use applicable checks instead of inventing a failing behavior test. If RED cannot run for a behavior change, follow TEST-007.

**Review independently**

```text
Use .ai/prompts/ai-review.md.
Review the actual diff against the approved plan and tests.
Check API contracts, documentation, simplicity and compatibility.
Report findings and unverified checks. Do not edit files.
```

Use the [verification report](templates/verification-report.md) to record evidence. A developer or authorized reviewer makes the merge decision.

## Work from an IDD or API contract

An Interface Design Description (IDD) records the agreement between components. Use this workflow for library APIs, device protocols and backend service interfaces.

1. Put the approved requirements and interface references in the application repository.
2. Use [interface-contract.md](templates/interface-contract.md) if no approved project IDD form exists.
3. Describe the producer, consumers, inputs, results, errors and state transitions. Include timing, ownership and compatibility where applicable.
4. Ask the planner to find affected consumers and identify acceptance tests. Resolve contract ambiguities before coding.
5. Implement and test the approved behavior. Keep the IDD, KDoc and relevant external contracts consistent.
6. Link the verification report to the requirements and revised interfaces.

Example planning request:

```text
Use .ai/prompts/ai-plan.md.
Read AGENTS.md and the approved interface contract.
Plan the Kotlin implementation and contract tests.
Identify affected consumers, error cases and compatibility.
Do not assume undocumented behavior. Do not edit files.
```

Use the real IDD path or attach the document. For HTTP services, keep the authoritative OpenAPI or other approved schema in its normal project format. Do not copy a second schema into Markdown. For KMP, document common behavior once and add target differences.

## Visual verification and phased delivery

For UI tasks, select [ui-design.md](rules/ui-design.md) and [visual-verification.md](rules/visual-verification.md) when required. Use the current project's UI toolkit, not an assumed framework.

A large feature can use a [UX proposal](templates/ux-design-proposal.md) and a [phased implementation plan](templates/phased-implementation-plan.md). Run [ai-phased-implement.md](prompts/ai-phased-implement.md) after approval. Finish each phase against explicit exit criteria. Use the [project review](templates/project-review.md) with [ai-project-review.md](prompts/ai-project-review.md) for baseline audits and review consolidation.

For a visual check, provide only the implemented target screen and an authorized reference image. Use [ai-visual-verify.md](prompts/ai-visual-verify.md) and the [visual report](templates/visual-verification-report.md). Request review only or explicitly approve scoped corrections. The human reviewer owns final approval.

In a project with a portable snapshot, copy ui-design.md and visual-verification.md into .ai/rules/, ai-visual-verify.md into .ai/prompts/ and visual-verification-report.md into .ai/templates/. Follow the [snapshot copy procedure](#2-copy-the-relevant-markdown-files-into-the-project). Preserve and review existing destinations.

Optionally, copy templates/ui-visual-verification.agent.md into .github/agents/ if that destination is free. Use the Copilot custom-agent template only in a supported client. Verify the selected model can inspect actual images and use approved runtime capture tools. Configure capabilities in the installed tool. No specific tool name or MCP server is required by the toolkit.

Example invocation:

```text
Target screen: [actual screen or route]
Reference image: [authorized attachment or project path]
Mode: REVIEW
Use .ai/prompts/ai-visual-verify.md.
```

For a correction run, approve the scope and iteration limit. The default is three corrections maximum. Compare fresh captures and preserve behavior, accessibility and reference images. Do not claim verified appearance when only code or screenshot metadata was inspected.

Keep project records in the project. Maintain one [engineering change log](templates/engineering-change-log.md) (DOC-020). Use a derived [management summary](templates/management-change-log.md) and a [commit plan](templates/commit-plan.md) when useful. Do not commit screenshots or confidential fixtures against repository policy.

## Toolkit structure and engineering rules

### Repository layout

| Path | Purpose |
| --- | --- |
| [global/CLAUDE.md](global/CLAUDE.md) | Universal baseline |
| [global/STE-STYLE-GUIDE.md](global/STE-STYLE-GUIDE.md) | Controlled technical English |
| [global/TOOLING.md](global/TOOLING.md) | Optional Git and tooling preferences |
| [rules/](rules/) | 18 specialist modules |
| [prompts/](prompts/) | 9 reusable task workflows |
| [templates/](templates/) | Project instructions and engineering document forms |
| [setup/README.md](setup/README.md) | Detailed installation, links, prompts and updates |
| [PROJECT-PROFILES.md](PROJECT-PROFILES.md) | Select rules by project type |
| [RULE-POLICY.md](RULE-POLICY.md) | Rule priorities, review severity, approval and deviations |
| [VALIDATION.md](VALIDATION.md) | Discovery checks and smoke scenarios |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [REFERENCES.md](REFERENCES.md) | Documentation research and source-to-rule map |
| [case-studies/](case-studies/) | Exploratory evaluations; read on demand |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution and review procedure |
| [LICENSE.md](LICENSE.md) | MIT license |

### Core principles

| Principle | Toolkit policy |
| --- | --- |
| DRY | Keep one authoritative definition for each shared fact or contract (ARCH-014). |
| KISS | Use the simplest design that meets the requirements (ARCH-015). |
| Design patterns | Use established patterns for demonstrated needs (ARCH-016). |
| File structure | Separate independent named interfaces and implementations. Permit justified co-location (KOT-011). |
| Documentation | Document public Kotlin APIs, interfaces and data models with KDoc (KOT-012). |
| Visibility | Use internal for module-only access. Use narrower visibility when possible (KOT-013). |
| TDD | Use RED, GREEN and REFACTOR for new behavior, changes and fixes (TEST-014). |
| Cancellation | Propagate external cancellation. Map only an owned timeout at its boundary (CONC-002, CONC-010). |
| Evidence | Record actual commands, results and verification limits (CORE-007). |

The canonical definitions are in the baseline and specialist rules. The table is an overview, not a replacement for those rules.

### Documentation as part of delivery

Maintain an SDD or approved design equivalent and applicable interface contracts (DOC-005). Establish required documents before behavior or design implementation. Update affected documents with the code. Obtain approval for missing documents in PLAN. Record each implementation, defect correction and refactoring task in one engineering change log (DOC-020).

For a design-neutral change, record the reason and evidence for no SDD or IDD impact. Link to existing approved documents and verification reports. Complete the required documentation before acceptance.

| Document | Optional template |
| --- | --- |
| Project README | [project-readme.md](templates/project-readme.md) |
| Software design description (SDD) | [architecture.md](templates/architecture.md) |
| Architecture decision record (ADR) | [adr.md](templates/adr.md) |
| Interface design description (IDD) | [interface-contract.md](templates/interface-contract.md) |
| Engineering change log | [engineering-change-log.md](templates/engineering-change-log.md) |
| Operations and troubleshooting | [operations.md](templates/operations.md) |
| KDoc | [kdoc.md](templates/kdoc.md) |

## Context management and updates

### Hub and spoke

| Central toolkit (hub) | Application repository (spoke) |
| --- | --- |
| Reusable engineering standards | Approved requirements and scope |
| General technology rules | Actual architecture, targets and build commands |
| Prompt and template sources | Selected pinned instructions |
| Version history | Plans, decisions, interfaces and verification evidence |

Load one baseline and AGENTS.md. A project profile lists candidate modules, not mandatory imports. Read only specialist rules applicable to the current task. Load the requested workflow, its invoked workflow dependencies and required templates on demand. Read RULE-POLICY.md when the workflow requires review severity or deviation decisions. Do not import this README, setup, references, case studies or all modules into every session. Do not omit acceptance evidence to save tokens.

For personal work, you can install a single home-directory baseline or use a local symbolic link. For team projects, prefer portable snapshots with a reviewed revision. See [setup/README.md](setup/README.md) for details.

To update a snapshot:

1. Compare the new toolkit revision with the installed files.
2. Review changed rules and approved local exceptions.
3. Merge the selected changes. Record the reviewed revision in AGENTS.md.
4. Run the applicable discovery and smoke checks in [VALIDATION.md](VALIDATION.md).

## Case studies and contributions

[ToDoPilot](case-studies/android-todo-pilot.md) is the first feasibility pilot. It used version 1.4.0 with GitHub Copilot in Android Studio. The project reports 29 passing unit tests and 17 passing instrumentation tests. Independent static and visual review found limitations.

The pilot does not establish productivity or token savings. The final Android regression results were reported, not independently rerun. The post-pilot revisions implement lessons from the pilot. No new live assistant trial is recorded.

See [CONTRIBUTING.md](CONTRIBUTING.md) to propose changes. Do not load case studies or contribution instructions into normal assistant tasks.

## Limitations, license and references

AI instructions guide behavior. They do not replace permissions, tests, continuous integration, code review or formal approval. Actual client and project verification depends on the installed tools. The toolkit follows ASD-STE100 writing principles. Full dictionary and publication conformance has not been verified. The optional medical software rules do not establish regulatory compliance.

**License:** [MIT](LICENSE.md).

### AI tool documentation

- [GitHub Copilot repository instructions](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/configure-custom-instructions/add-repository-instructions-in-your-ide) and [support matrix](https://docs.github.com/en/copilot/reference/custom-instructions-support).
- [GitHub Copilot prompt files](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files) and [custom-agent configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration).
- [Claude Code memory and project instructions](https://code.claude.com/docs/en/memory).
- [Codex AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md).
- [JetBrains AI Assistant project rules](https://www.jetbrains.com/help/ai-assistant/configure-project-rules.html) and [agent instructions](https://www.jetbrains.com/help/ai-assistant/configure-agent-behavior.html).

### Engineering documentation

- [Kotlin KDoc](https://kotlinlang.org/docs/kotlin-doc.html) and [library API documentation](https://kotlinlang.org/docs/api-guidelines-informative-documentation.html).
- [Android architecture recommendations](https://developer.android.com/topic/architecture/recommendations) and [Android Kotlin style guide](https://developer.android.com/kotlin/style-guide).
- [Kotlin Multiplatform library guidelines](https://kotlinlang.org/docs/api-guidelines-build-for-multiplatform.html).
- [Dokka Gradle configuration](https://kotlinlang.org/docs/dokka-gradle-configuration-options.html).
- [Ktor OpenAPI](https://ktor.io/docs/server-openapi.html) and [Spring REST Docs](https://docs.spring.io/spring-restdocs/index.html).
- [Diátaxis](https://diataxis.fr/) and [ASD-STE100](https://www.asd-ste100.org/).

See [REFERENCES.md](REFERENCES.md) for the complete documentation research and rule mapping. Check the documentation for your installed tool versions.
