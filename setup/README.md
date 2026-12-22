# Set up the personal hub

Target environment: Ubuntu or Linux, Claude Code and GitHub Copilot in Android Studio or another JetBrains IDE.

The hub is the source of reusable instructions. Project repositories contain local facts and references. These instructions do not install tools or change your current configuration.

## 1. Create a private Git repository

Extract the release into an empty directory such as ~/ai/kotlin-ai-engineering-toolkit. Initialize Git only if this directory is not already a repository. Select a private remote and an approved license before you publish.

Use the release files as the initial source. Commit the reviewed Markdown files. Tag the approved release version. Do not commit confidential project data or credentials.

Set the local path in the following examples. Change it to match your installation:

```sh
export HUB="$HOME/ai/kotlin-ai-engineering-toolkit"
test -r "$HUB/global/CLAUDE.md" && printf 'Hub available\n'
```

If the check fails, correct HUB before you continue. All commands in this guide are examples for a local shell. They do not run automatically.

## 2. Install the global baseline

### Claude Code

Inspect ~/.claude/CLAUDE.md first. If the file or a symbolic link already exists, preserve it. Review and merge the existing instructions manually.

If no file exists, make a symbolic link to the canonical baseline:

```sh
mkdir -p "$HOME/.claude"
ln -s "$HUB/global/CLAUDE.md" "$HOME/.claude/CLAUDE.md"
```

Do not use a force option. If the command reports an existing file, stop. Use the actual configuration directory if CLAUDE_CONFIG_DIR is set. Keep the hub on a local filesystem.

The global file contains no automatic specialist imports. Use one baseline and the applicable rule modules. Do not load setup or changelog automatically. The link updates when the hub changes. Review Git changes before an update. Run /context all or /memory in a new session. Confirm the global file is present.

### GitHub Copilot in Android Studio

Open Copilot Chat settings and the Customizations editor. Select personal instructions if the installed client supports them. Copy the content of global/CLAUDE.md there. Preserve existing personal preferences.

The copied text does not update when Git changes. Review and refresh the personal instructions after an approved hub update. Turn on or check repository custom instructions in the applicable IDE settings. If the client does not support personal instructions, use the portable baseline method below.

Read the official [custom-instruction support table](https://docs.github.com/en/copilot/reference/custom-instructions-support). Feature support differs by client and mode.

## 3. Prepare a project spoke

From the project root, examine any existing AGENTS.md, CLAUDE.md and .github/copilot-instructions.md. Merge instructions instead of replacing files.

Use templates/AGENTS.md as a starting point for root AGENTS.md. Fill each placeholder with verified project facts. Select applicable specialist modules with PROJECT-PROFILES.md. Record the hub version or Git revision and the actual rule paths.

For Claude Code, root AGENTS.md support depends on the version and configuration. When a project CLAUDE.md exists, add the following import after review if necessary:

```markdown
@AGENTS.md
```

If the project relies on AGENTS.md without CLAUDE.md, verify that the installed Claude Code reads it. Do not load AGENTS.md twice.

For Copilot, merge templates/copilot-instructions.md into .github/copilot-instructions.md. It directs the assistant to read the project context and selected rules. It does not guarantee automatic import of AGENTS.md. Attach AGENTS.md and the necessary files when the client does not open them. Copy essential local instructions into the repository-wide file if the client cannot access references. Keep AGENTS.md as the authoritative project context.

## 4. Select one synchronization method

### A. Personal live link

Recommended for personal, local work on Ubuntu.

With the shell in the project root, check that .ai-global does not exist. Use this command only when the destination is free:

```sh
ln -s "$HUB" .ai-global
```

Record the selected paths in AGENTS.md, for example .ai-global/rules/kmp.md and .ai-global/rules/ble.md. Record .ai-global/RULE-POLICY.md for on-demand review and deviation decisions. Use the style guide and prompts at their corresponding paths. Do not import the complete hub.

Add /.ai-global to the project's local Git exclude file (usually .git/info/exclude). For a shared project, coordinate the ignore policy with the team. Verify that Git does not include the link in a commit.

Local links can fail in IDEs, cloud agents, sandboxes or other computers. Verify that each assistant can open selected files. If a file is unavailable, attach it or use method B.

### B. Reviewed portable snapshot

Recommended for collaboration, cloud agents and reproducible CI work.

Create a project-local .ai directory. Copy the applicable Markdown rules into .ai/rules and the style guide into .ai/STE-STYLE-GUIDE.md. Copy RULE-POLICY.md into .ai/RULE-POLICY.md for on-demand use. Copy the chosen prompt or handoff forms only when needed. For documentation work, select documentation.md and the relevant documentation form. For server work, select backend.md. If personal instructions are unavailable, copy global/CLAUDE.md into .ai/baseline.md.

Use the [Quick start copy block](../README.md#2-copy-the-relevant-markdown-files-into-the-project). Adapt its source and destination list to the actual project profile. It checks sources, preserves existing destinations and reports files that need review. Merge existing instructions manually.

Record the exact hub revision, rule policy path and snapshot paths in AGENTS.md. Commit reviewed snapshots if the team permits. Attach the baseline if no personal baseline is active. For a client with repository-wide instructions only, merge the baseline into its supported entry file after review. Do not attach a second baseline if the same content already loads.

For updates, copy new versions into a staging directory. Compare the content with the current snapshots. Preserve local approved deviations in AGENTS.md. Merge and record the reviewed hub revision.

### C. Optional Git submodule

Use a pinned submodule only when the team wants a shared external dependency. It requires Git metadata, remote access and permission to fetch the private hub. Review the submodule revision before an update. A submodule is not the default; a Markdown snapshot has fewer requirements.

Do not assume a cloud agent can access personal repositories. Do not grant access to confidential material to make discovery work.

## 5. Install reusable prompts

The prompts under prompts/ are canonical. There is one source per procedure. Do not maintain a second edited copy.

### Claude Code

Read the prompt before installation. For a personal command, copy the Markdown file to ~/.claude/commands/. For a project command, use .claude/commands/ in the project. Keep the ai- prefix to reduce name conflicts.

For example, copy prompts/ai-plan.md to ~/.claude/commands/ai-plan.md only if the destination does not exist. Create the parent directory if necessary. If the destination exists or is a symbolic link, compare and merge manually.

Use /ai-plan in a compatible client. Copy other selected prompts in the same way. Claude skills are an alternative for new custom commands. If you use skills, keep one canonical instruction source.

### Copilot

Use .github/prompts/ in the project or the supported personal prompt location in the Customizations editor. Use the .prompt.md extension. For example, copy prompts/ai-implement.md to .github/prompts/ai-implement.prompt.md only if the destination does not exist. Create the parent directory if necessary. If the destination exists or is a symbolic link, compare and merge manually.

Select or invoke the prompt in the installed IDE. Check that the project context and necessary rules are accessible. The prompt does not grant permission to change files.

Use the live hub source to update copies. Review differences before replacement. Do not use a force option or overwrite other customizations.

### Optional visual custom agent

For supported Copilot clients, copy templates/ui-visual-verification.agent.md into the application repository's .github/agents directory only if the destination is free. Copy the canonical visual rules, prompt and report into the .ai paths specified by the adapter. Preserve existing files and links. Review and merge differences manually.

Configure the available model and permissions in the installed client's agent editor. Verify actual image-inspection and approved runtime-capture capabilities. Do not assume access to tools or production systems. Use the read-only visual prompt directly in other agents.

See the [custom-agent configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration) for current support.

## 6. Validate and work

Use VALIDATION.md to verify discovery, read-only mode, scope protection and test evidence. Do not assume that a client reads a file because it exists.

For cross-assistant work, the developer supplies approved requirements. Claude Code prepares a plan. The developer approves the plan. Copilot implements and records evidence. Claude Code or another independent reviewer examines the actual diff. The developer and CI confirm acceptance. Only authorized users approve merge or release.

## 7. References

- [Claude Code instructions and imports](https://code.claude.com/docs/en/memory)
- [Claude Code skills and commands](https://code.claude.com/docs/en/skills)
- [GitHub Copilot customization support](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [GitHub Copilot prompt files](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files)

These references describe supported features. Check your installed product version before installation.
