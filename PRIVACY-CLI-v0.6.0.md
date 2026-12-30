# Privacy notice — KCC CLI v0.6.0

**Product:** Tikasway.KCC (KCC CLI), version 0.6.0  
**Publisher:** Tikasway / Tarek Fawaz  
**Effective:** On publication of this notice. This notice applies to the v0.6.0 release, including its Windows portable executable and bundled KCC scripts. It does not describe the separate KCC Enterprise product, the publisher's website, or third-party AI services.

## 1. Overview

KCC is a locally installed framework for coordinating software development workflows. It runs in a user-selected project workspace and integrates with separately installed or configured AI coding harnesses and tools.

KCC does not require a separate Tikasway account. The application code and bundled framework scripts in this release do not implement automatic product analytics, a publisher-side telemetry service, or automatic transmission of your prompts, source code, session transcripts, or checkpoints to Tikasway. KCC's local telemetry and trace records are workflow observability data on your system, not a publisher analytics feed. This statement concerns KCC itself; it is not a statement that all third-party tools, runtime components, or user-configured workflows are offline.

## 2. Information KCC accesses and why

Depending on the commands, hooks and workflows used, KCC accesses or generates:

- **Workspace information:** project files, paths, source code, specifications, architecture and planning documents, configuration, local Git state and history, changed-file names and hashes, tool availability and diagnostic results. These are used to initialize or adapt the framework, prepare tasks, route agents, validate changes, maintain traceability and coordinate parallel work. Git bootstrap can inspect Git identity, remote configuration and whether authentication mechanisms are available. It does not ask users to supply access tokens as part of bootstrap.
- **Harness and session information:** harness name, session identifiers, transcript file paths, timestamps, context-window usage, token counts, usage-limit and reset information, errors, model selections and estimated or recorded costs. For example, Claude Code continuity features may read recent project-associated JSONL transcripts under `~/.claude/projects/` (including subagent transcripts) or a transcript path supplied by a hook. The session-end token accounting hook can parse transcript usage metadata. These accesses support usage accounting, limit detection, recovery and resuming interrupted work.
- **Workflow content and results:** instructions, prompts, agent output, command output and errors, progress, approvals, decisions, evidence and memory entries. KCC can retain this material in logs, traces and project artifacts to support verification, debugging and continuity. This information may include personal or confidential material supplied by the user or present in the workspace.
- **Local harness configuration:** project-specific generated agents, skills, hooks and tool settings. For Claude Code, parallel-lane operation can also read and update the user's `~/.claude.json` project-trust entries for lane directories where the parent workspace is trusted.

KCC operates with the filesystem access of the running account. Invoked processes can inherit environment variables and project or tool access. Use a dedicated, appropriately scoped workspace; do not put credentials, personal information or confidential material into prompts, logs or project files unnecessarily.

## 3. Where information is stored

Paths below are relative to the project root unless stated otherwise. Storage depends on which features are used.

| Location | Typical information and purpose |
| --- | --- |
| `.KCC/`, `.claude/`, `.codex/`, `.opencode/`, `.agents/`, `ollama/`, project MCP and harness configuration | Framework and generated settings, hooks, adapters, model choices, and project context. |
| `coordination/run/` (including `logs/`, `run.json`, archived runs and limit state), `coordination/backchannel.jsonl`, `coordination/gates/`, `coordination/checkpoints/`, `coordination/NeedsAttention.md` | Execution state, commands and output, session and recovery data, events and human-gate decisions. Checkpoints may contain paths, workflow identifiers, previous event references and file-change metadata. |
| `Traces/Session-*/`, `memory/`, `ideation/`, `specs/`, `architecture/`, project source and test artifacts | Session records, token accounting, evidence, retained project knowledge and work products. |
| `dashboard/`, user-selected report output | Generated HTML dashboard, embedded workflow data and exported reports. |
| `.kcc-lanes/`, lane-local `.kcc-lane/`, local Git worktrees and history | Copies or worktree views of workspace files, baseline hashes, commits and lane logs used for parallel execution and merging. |
| Harness-managed transcript and configuration directories, including `~/.claude/projects/` and `~/.claude.json` | Files owned by the selected harness which KCC may read or update as described above; the harness's own retention and deletion controls apply. |

The generated dashboard can be opened as a local file or served on the loopback address `127.0.0.1`. Its standard live server is local, not a publisher-hosted dashboard. Local MCP communication in the shipped `kcc mcp` server uses standard input/output with the configured host process. The host can use the returned content according to its own behavior.

Logs, Markdown, JSON and other generated files are ordinary local files; KCC does not provide a separate encrypted datastore for them. Protect them using your operating system's access controls, disk encryption and backup policies. Do not expose the dashboard, share reports or commit sensitive records without reviewing their contents.

## 4. Network access and third-party services

KCC does not act as a hosted inference provider. When you select and run a harness (for example Claude Code, Codex CLI, OpenCode or a custom harness), that process receives task instructions and may read available code, files, tools and context. If configured for a remote model or service, it may transmit prompts, workspace content, tool results, account information or usage data to that service. The harness/provider's settings, credentials, permissions, privacy terms, retention, processing locations and training controls apply. Local KCC processing or local MCP transport does not prevent the harness from communicating with its services.

Other network activity depends on the operations and tools you invoke. Examples include:

- WinGet or the standalone installer may retrieve release assets and checksums from GitHub and related download infrastructure; those services receive normal connection and download metadata. The CLI's `upgrade` operation applies the payload embedded in the installed executable.
- Explicit model checks can invoke the configured Claude Code client. Builds, dependency audits, vulnerability scanners, container operations and toolchain preflight may contact package, image and security-rule registries (for example npm, Docker and OSV/Semgrep services), and configured agent tools can access other services. Their own data handling and configuration apply.
- Git remotes, CI, trackers, MCP tools, custom commands, hosted model endpoints, sync and backup services may receive information when used by you, your configured harness or your workflow. Git bootstrap itself does not push a repository. Local commits, worktree copies and reports can nevertheless contain project information and may later be shared through those systems.

KCC does not add a publisher telemetry destination to these operations. The services and recipients are determined by the selected tools, their configuration and the actions performed. Review their policies and permissions before running workflows containing sensitive information.

## 5. Retention and deletion controls

KCC v0.6.0 does not impose a universal automatic expiry period for workspace logs, traces, checkpoint history, memory, or Git history. Records remain on your system until overwritten, removed through normal workflow cleanup or deleted by you or your organization. Completed lanes can be removed during normal operation; failed or parked lanes, local branches, commits and archived run files can remain for recovery or review.

You control the files and project retention policy. To remove records, first stop active runs, the dashboard and any continuity watcher, and make any necessary authorized backups. Review the locations above and remove the selected generated logs, checkpoints, traces, reports or memory using your filesystem tools. Removing these records may prevent resume, auditing or knowledge reuse. Review lane worktrees and Git history separately; deleting a file in a working tree does not erase committed copies. In copy-lane mode, local Git baselines may include files otherwise ignored in the main project, so inspect those directories and histories before sharing or retaining them. KCC adds ignore rules to newly initialized projects where applicable, but existing rules and previously tracked files may differ; ignore rules are not a privacy or deletion guarantee.

To limit future access and sharing, choose appropriate workspace and harness permissions, review project hook and MCP configuration, and avoid enabling or invoking features that are not needed. Disable or remove KCC-generated hooks and MCP entries from project harness configuration if you no longer want those integrations to operate. For provider-side or harness-owned records, use the relevant service's and harness's retention/deletion controls. Removing KCC artifacts does not remove copies stored in Git remotes, third-party services, backups or harness history.

Uninstalling the portable executable (including via WinGet) does not remove the framework scripts or records in each project. To remove KCC from a project, review and remove its generated framework/integration files and selected local records separately; preserve project deliverables you want to keep. See the [v0.6.0 CLI guide](https://github.com/TarekFawaz/kcc-agentic-framework/blob/v0.6.0/CLI-Guide.md#11-uninstall).

## 6. Contact and requests

For privacy questions or requests concerning information you have voluntarily provided to the publisher, contact **tarek.fawaz1983@gmail.com**, the publisher's public support contact. If you send a support message, the publisher receives the information you choose to include to handle that request. Do not post personal data, transcripts or credentials in public GitHub issues. KCC's local records and third-party provider records are not held in a central KCC account for the publisher to retrieve or delete; use the controls described above for those records. You may contact the publisher regarding applicable privacy rights for information you have provided directly.

## 7. Release reference

This notice describes the published [v0.6.0 release](https://github.com/TarekFawaz/kcc-agentic-framework/releases/tag/v0.6.0) and its [tagged source](https://github.com/TarekFawaz/kcc-agentic-framework/tree/cf3cbb0cfdc4d7bc89dd84c37cb964213f50d00e). It does not change the license or binary. Material changes to the product's data practices will require an updated, applicable notice.
