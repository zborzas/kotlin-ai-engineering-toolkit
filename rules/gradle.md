# BUILD — Gradle and dependency management

## MUST

- **BUILD-001** — Examine settings.gradle(.kts), module build scripts, the wrapper, version catalogs and conventions. Use the Gradle wrapper and actual project and module task names.
- **BUILD-002** — Keep plugin and dependency versions in the existing central catalogs or conventions. Do not add duplicate version sources.
- **BUILD-003** — Follow target-specific configurations and source-set dependencies. Do not force updates, delete caches or change toolchain requirements without approval.
- **BUILD-004** — Record exact verification commands, exit status and test task names. Identify unavailable native targets.
- **BUILD-005** — Store build and publishing credentials in approved secret mechanisms. Do not put credentials in repository configuration.

## SHOULD

- **BUILD-006** — Run targeted incremental tests first. Then run the agreed wider checks. Check the task graph only when necessary.
- **BUILD-007** — Where applicable, use convention plugins for repeated build logic. Use reproducible, versioned artifacts.
- **BUILD-008** — Prefer version catalogs and existing convention plugins. For a KMP library release, verify published artifact metadata and the expected target binaries.
- **BUILD-010** — Record actual documentation tasks and supported outputs. For public libraries, use configured Dokka and documentation lint in CI where approved.

## MAY

- **BUILD-009** — Record a short list of project build commands so assistants do not need to find them again.
