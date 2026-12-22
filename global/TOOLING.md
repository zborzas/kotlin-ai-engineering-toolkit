# Personal tooling preferences

Scope: Optional defaults. Follow the repository policy if it differs.

## Development

- Use Claude Code for planning and independent review by default.
- Use GitHub Copilot for scoped implementation and TDD by default.
- Examine the existing project tools before you add a tool.
- On Ubuntu or Linux, prefer the existing shell, Git, Gradle wrapper, search tools and target-specific test commands.
- Use installed tools such as rg when available. Do not install tools without a demonstrated need and approval.

## Git

- Inspect status and diff before edits. Preserve unrelated changes.
- Use the project branch and commit conventions.
- If the project has none, propose descriptive branch names such as feature/short-description or fix/short-description.
- If the project has none, propose short commit subjects such as feat: add connection timeout or fix: ignore stale callback.
- For multi-commit work, use the optional commit plan. Keep coherent changes together and inspect the staged diff before authorized commits.
- Do not create commits, branches, pushes, or releases without the required authorization.

These conventions are proposed defaults, not additional requirements. Store exact project commands and repository policies in the project.
