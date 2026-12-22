# Contributing

The toolkit contains reusable Markdown engineering instructions. Keep actual project requirements, architecture, commands and evidence outside the canonical rules.

## Propose a change

1. Open an issue or propose a focused pull request.
2. Describe the problem, affected rule IDs or workflow and expected improvement.
3. Identify affected project profiles and any compatibility or verification risks.
4. Obtain owner review for changes to rule meaning, priority or release policy.

## Make a change

- Follow [RULE-POLICY.md](RULE-POLICY.md). Preserve existing rule IDs. Do not define one rule in multiple files.
- Apply DRY and KISS. Prefer a clarification of an existing rule to an extra rule.
- Follow the [technical English guide](global/STE-STYLE-GUIDE.md).
- Keep toolkit content Markdown-only. Do not add an executable tool or runtime requirement.
- Keep the baseline compact. Load specialist rules, workflows, examples and templates on demand.
- Use synthetic examples or authorized, sanitized evidence. Do not include private project data.
- Contribute only material you have the right to share under the [MIT license](LICENSE.md).

## Verify and review

Use [VALIDATION.md](VALIDATION.md). Check unique rule IDs, priorities, links, module paths and affected smoke scenarios. Record exact checks and results in the pull request. Mark unrun checks UNVERIFIED.

Do not invent test results, conformance claims or token savings. Preserve existing security and quality constraints. Keep the change small and update [CHANGELOG.md](CHANGELOG.md) when applicable.

The maintainer reviews the pull request before merge and approves releases.
