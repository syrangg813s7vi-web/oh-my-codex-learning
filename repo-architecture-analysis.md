# Repository Architecture Analysis

This document explains the code architecture of `oh-my-codex` (OMX) as it exists in this repository. It is meant as a source-grounded reading guide, not a replacement for the README or generated command catalogs.

## Problem And Solution

OMX does not replace Codex CLI. The repository adds a workflow layer around Codex: reusable role prompts, workflow skills, project guidance, state files, notification hooks, MCP tools, and durable team execution when a single Codex session is not enough.

The architecture follows that split:

- Codex remains the execution engine.
- `omx` is the local control shell that launches Codex, installs guidance, dispatches subcommands, and wires runtime helpers.
- Markdown assets (`AGENTS.md`, `prompts/`, `skills/`, `templates/`) define the agent-facing operating contract.
- `.omx/` is the durable local state surface for modes, teams, logs, plans, metrics, and setup preferences.
- MCP servers and hooks expose that state and runtime activity back to Codex and external integrations.
- Rust sidecars handle narrow native paths where process execution, tmux capture, or compact runtime state benefits from a compiled helper.

The most important control boundary is this: prompts and skills tell the model how to behave, while TypeScript and Rust code implement commands, state mutation, process launch, tmux coordination, MCP tools, and hook delivery.

## Main Layers

| Layer | Responsibility | Key files |
| --- | --- | --- |
| Package and binary entry | Defines the npm package, build scripts, and `omx` binary entrypoint. | `package.json`, `src/cli/omx.ts`, `src/index.ts` |
| CLI dispatcher | Parses top-level `omx` commands and routes them to feature modules. | `src/cli/index.ts`, `src/cli/team.ts`, `src/cli/explore.ts`, `src/cli/sparkshell.ts` |
| Setup and config generation | Installs prompts, skills, native agent TOML files, `AGENTS.md`, `.omx/` directories, and Codex `config.toml` blocks. | `src/cli/setup.ts`, `src/config/generator.ts`, `templates/AGENTS.md` |
| Prompt and skill assets | Defines role behavior and workflow contracts consumed by Codex sessions. | `prompts/*.md`, `skills/*/SKILL.md`, `src/agents/definitions.ts`, `src/agents/native-config.ts` |
| Mode and pipeline state | Provides shared mode lifecycle for `ralph`, `team`, `autopilot`, `ultrawork`, and related flows. | `src/modes/base.ts`, `src/mcp/state-paths.ts`, `src/pipeline/orchestrator.ts`, `src/state/*` |
| Team runtime | Coordinates durable multi-worker execution, tasks, worker inboxes, tmux panes, worktrees, mailbox dispatch, monitoring, shutdown, and resume. | `src/cli/team.ts`, `src/team/runtime.ts`, `src/team/state/*`, `src/team/tmux-session.ts`, `src/team/worker-bootstrap.ts`, `src/team/team-ops.ts` |
| MCP servers | Expose state, team jobs, memory, code intelligence, and trace surfaces to Codex as tools. | `src/mcp/state-server.ts`, `src/mcp/team-server.ts`, `src/mcp/memory-server.ts`, `src/mcp/code-intel-server.ts`, `src/mcp/trace-server.ts`, `src/mcp/bootstrap.ts` |
| Hooks and notifications | Processes Codex notify payloads, updates mode/team state, logs turns, nudges tmux panes, dispatches plugin events, and integrates notification gateways. | `src/scripts/notify-hook.ts`, `src/scripts/notify-hook/*`, `src/hooks/extensibility/*`, `src/notifications/*`, `docs/hooks-extension.md`, `docs/openclaw-integration.md` |
| Native sidecars | Provide native helpers for read-only exploration, bounded shell/tmux summarization, runtime compatibility state, and tmux adapter contracts. | `crates/omx-explore/src/main.rs`, `crates/omx-sparkshell/src/main.rs`, `crates/omx-runtime/src/main.rs`, `crates/omx-runtime-core/src/engine.rs`, `crates/omx-mux/src/lib.rs`, `src/runtime/bridge.ts` |
| Verification and release helpers | Tests behavior, validates release assets, checks generated catalogs, and keeps runtime contracts guarded. | `src/verification/*`, `src/**/__tests__/*`, `src/scripts/verify-native-release-assets.ts`, `src/scripts/generate-catalog-docs.ts`, `Cargo.toml`, `tsconfig.json` |

## Runtime Spine

The packaged `omx` command is a Node entrypoint. `package.json` maps the binary to `dist/cli/omx.js`, and `src/cli/omx.ts` loads `dist/cli/index.js` after build. The real command dispatcher lives in `src/cli/index.ts`.

`src/cli/index.ts` resolves the command, normalizes launch flags, repairs managed config when needed, and routes to feature modules. Examples:

- `omx setup` calls `setup()` from `src/cli/setup.ts`.
- `omx team` calls `teamCommand()` from `src/cli/team.ts`.
- `omx explore` calls `exploreCommand()` from `src/cli/explore.ts`.
- `omx sparkshell` calls `sparkshellCommand()` from `src/cli/sparkshell.ts`.
- Plain launch and `omx exec` go through Codex launch wrappers that inject session overlays, notify hooks, and model instruction files.

This means the CLI is not a monolithic runtime. It is a router plus a set of focused command modules.

## Setup And Guidance Assets

`omx setup` is the bootstrap path. `src/cli/setup.ts` resolves either user or project scope, creates `.codex/` and `.omx/` directories, installs prompt and skill files, refreshes native agent configs, and writes or updates `AGENTS.md`.

`src/config/generator.ts` merges OMX-owned Codex config into existing `config.toml`. It owns:

- top-level notify and model guidance keys,
- feature flags such as `multi_agent` and `child_agents_md`,
- environment defaults such as explore routing,
- MCP server entries for `omx_state`, `omx_memory`, `omx_code_intel`, `omx_trace`, and `omx_team_run`,
- optional TUI status-line configuration.

The prompt/skill boundary is intentionally file-backed. `prompts/*.md` are role-local behavior surfaces. `skills/*/SKILL.md` are workflow contracts such as `ralph`, `team`, `plan`, `visual-verdict`, and `web-clone`. `src/agents/definitions.ts` stores role metadata, while `src/agents/native-config.ts` turns prompt content and metadata into Codex native agent TOML files.

## State Model

OMX state is local and file-backed by default. The core pattern is:

- `.omx/state/<mode>-state.json` for mode state,
- `.omx/state/sessions/<session-id>/...` for session-scoped state,
- `.omx/state/team/<team>/...` for team config, tasks, workers, events, mailbox, and dispatch records,
- `.omx/logs/` for turn and hook logs,
- `.omx/plans/` for planning artifacts,
- `.omx/metrics.json` and setup metadata for operational surfaces.

`src/mcp/state-paths.ts` centralizes state path resolution, session scope handling, working-directory validation, and optional allowlisting. `src/modes/base.ts` implements shared mode lifecycle functions: start, read, update, cancel, and list active modes. `src/pipeline/orchestrator.ts` builds a staged pipeline on top of that same mode state substrate.

The state layer is deliberately boring: JSON files are the compatibility surface between CLI commands, hooks, MCP tools, and long-running sessions.

## MCP Boundary

MCP servers make local OMX state and operations available to Codex as tools.

`src/mcp/bootstrap.ts` provides stdio server lifecycle wiring with per-server and global auto-start disable flags. `src/mcp/state-server.ts` exposes mode state tools such as read, write, clear, active-list, and status. `src/mcp/team-server.ts` exposes an async team-job surface that can start, status, wait for, and clean up team runs, with job persistence under the user `.omx` area.

The important distinction is that MCP does not define the core behavior by itself. It is an access layer over the same state/runtime modules the CLI uses. Team-specific exports in `src/team/team-ops.ts` keep the CLI and MCP semantics aligned by re-exporting the state operations used by both surfaces.

## Team Runtime

Team mode is the heaviest runtime subsystem. It exists for durable, coordinated multi-worker execution when in-session native subagents are not enough.

The control path starts in `src/cli/team.ts`, which parses commands such as:

- `omx team 3:executor "task"`
- `omx team status <team>`
- `omx team resume <team>`
- `omx team shutdown <team>`
- `omx team api <operation>`

The implementation then calls `src/team/runtime.ts`. `startTeam()` handles the core lifecycle:

1. Resolve leader cwd, team name, launch mode, worker count, agent type, and optional worktree mode.
2. Initialize team state through `initTeamState()` and the team state modules.
3. Create task files through `createStateTask()`.
4. Load role prompts from project or user prompt directories.
5. Generate worker overlays, role-specific instructions, and worker inbox content through `src/team/worker-bootstrap.ts`.
6. Launch workers through tmux panes or prompt-mode processes using `src/team/tmux-session.ts`.
7. Write worker identity, inbox, and task assignment state.
8. Monitor worker status, task progress, mailbox delivery, dispatch records, and shutdown state.

`src/team/orchestrator.ts` defines the high-level phase vocabulary: `team-plan -> team-prd -> team-exec -> team-verify -> team-fix`, plus terminal phases. Much of the current runtime is lower-level than that phase model: task claims, worker heartbeats, mailbox delivery, worktree provisioning, and recovery mechanics live under `src/team/state/*` and `src/team/runtime.ts`.

## Concrete Flow: `omx team 3:executor "fix failing tests"`

This flow shows how the layers interact.

1. Shell runs the packaged `omx` binary from `package.json`.
2. `src/cli/omx.ts` loads the compiled dispatcher at `dist/cli/index.js`.
3. `src/cli/index.ts` resolves the command as `team` and calls `teamCommand(args.slice(1), options)`.
4. `src/cli/team.ts` parses `3:executor`, determines worker count and role, routes short follow-up forms when relevant, and calls `startTeam(...)`.
5. `src/team/runtime.ts` sanitizes the team name, resolves the canonical team state root, checks for conflicting active teams, optionally provisions worker git worktrees, and initializes team state.
6. Team tasks are written as JSON files under `.omx/state/team/<team>/tasks/` through the team state layer.
7. Worker-specific guidance is composed from `AGENTS.md`, role prompts in `prompts/`, generated team overlays, and optional worktree-local instruction files.
8. `src/team/tmux-session.ts` launches worker panes or prompt-mode worker processes, depending on the worker launch mode.
9. Worker inboxes and identities are written under `.omx/state/team/<team>/workers/`, while mailbox and dispatch records are tracked under `.omx/state/team/<team>/mailbox/` and dispatch state.
10. `src/scripts/notify-hook.ts` receives Codex notify payloads after turns. It updates active mode state, logs turn summaries, updates team worker heartbeat/idle signals, drains pending team dispatch, and can nudge panes or external notification gateways.
11. If the Rust runtime bridge is enabled, `src/runtime/bridge.ts` dual-writes dispatch and mailbox mutations through the `omx-runtime` binary. `crates/omx-runtime-core/src/engine.rs` processes authority, dispatch, replay, and mailbox commands, then writes compatibility JSON files.
12. `omx team status`, `omx team await`, `omx team resume`, and `omx team shutdown` read the same state surfaces to report progress, resume work, or terminate the run.

The result is a file-backed distributed runtime: tmux or prompt-mode workers do the work, JSON state records the contract, hooks move events forward, and CLI/MCP surfaces give the leader and model ways to inspect or mutate the run.

## Explore And Sparkshell

`omx explore` and `omx sparkshell` are narrow helper surfaces, not the main agent runtime.

`src/cli/explore.ts` accepts a prompt or prompt file, routes simple read-only shell-native queries to sparkshell when appropriate, and otherwise invokes the native explore harness. `crates/omx-explore/src/main.rs` runs Codex in read-only mode with an allowlisted shell environment and spark/fallback model behavior.

`src/cli/sparkshell.ts` resolves the native `omx-sparkshell` binary from package assets, cache, repository build output, or an environment override. `crates/omx-sparkshell/src/main.rs` executes argv directly or captures a tmux pane tail, then returns raw output or a summary depending on output size.

These tools reduce context pressure and make repository lookup cheaper, but they do not own the broader workflow lifecycle.

## Hooks And Notifications

Codex notify integration is wired by `src/config/generator.ts`, which points the `notify` command at `dist/scripts/notify-hook.js`. The hook receives JSON payloads after turns.

`src/scripts/notify-hook.ts` is the central operational hook. It:

- deduplicates turn events,
- logs turn summaries to `.omx/logs/`,
- updates active mode iterations and completion state,
- records native subagent activity,
- updates team worker heartbeat and idle state,
- drains queued team dispatch requests,
- handles tmux prompt injection and auto-nudge behavior,
- derives operational hook events for plugins and notification gateways.

The extension layer under `src/hooks/extensibility/*` defines hook event envelopes and plugin dispatch. `docs/hooks-extension.md` documents the plugin contract. Notification gateway logic and OpenClaw integration live under `src/notifications/*`, `src/openclaw/*`, and `docs/openclaw-integration.md`.

## Native Runtime Boundary

The Rust crates are narrow sidecars:

- `crates/omx-explore` wraps read-only Codex repository exploration.
- `crates/omx-sparkshell` executes bounded commands or tmux capture and summarizes large output.
- `crates/omx-runtime` is a binary front-end for runtime commands such as `schema`, `snapshot`, `exec`, and `init`.
- `crates/omx-runtime-core` implements the runtime engine for authority, dispatch, mailbox, replay, snapshots, and compatibility file emission.
- `crates/omx-mux` defines tmux adapter contracts used by native runtime checks.

`src/runtime/bridge.ts` is the TypeScript boundary to `omx-runtime`. It sends typed JSON commands to the binary and reads Rust-authored compatibility files such as `authority.json`, `readiness.json`, `backlog.json`, `dispatch.json`, and `mailbox.json`.

The Rust layer is not a replacement for the TypeScript team runtime. It is a compatibility and robustness layer for selected state transitions.

## Verification Surface

The repo uses TypeScript build/test gates, Rust build/test gates, and targeted runtime scripts.

Important surfaces:

- `npm run build` compiles TypeScript to `dist/`.
- `npm test` builds, runs Node tests under `dist`, and checks generated catalog docs.
- `npm run test:explore` covers the Rust explore harness and related Node tests.
- `npm run coverage:team-critical` applies coverage thresholds to team and state modules.
- `cargo build` and crate-specific tests cover native sidecars.
- `src/verification/*` contains reusable verification helpers used by tests and workflows.

For docs-only changes, the meaningful verification is narrower: confirm the document exists, references real source surfaces, satisfies its OpenSpec requirements, and keeps runtime/package/native/generated files untouched.

## Suggested Learning Path

1. Start with the user model: `README.md`, `package.json`, and this document.
2. Read CLI dispatch: `src/cli/omx.ts` and `src/cli/index.ts`.
3. Read setup/config: `src/cli/setup.ts`, `src/config/generator.ts`, and `templates/AGENTS.md`.
4. Read guidance assets: `prompts/architect.md`, `prompts/executor.md`, `skills/team/SKILL.md`, `skills/ralph/SKILL.md`, `src/agents/definitions.ts`, and `src/agents/native-config.ts`.
5. Read shared state: `src/mcp/state-paths.ts`, `src/modes/base.ts`, and `src/pipeline/orchestrator.ts`.
6. Read team mode: `src/cli/team.ts`, `src/team/runtime.ts`, `src/team/state/*`, `src/team/worker-bootstrap.ts`, and `src/team/tmux-session.ts`.
7. Read MCP tools: `src/mcp/state-server.ts`, `src/mcp/team-server.ts`, and `src/mcp/bootstrap.ts`.
8. Read hooks: `src/scripts/notify-hook.ts`, `src/scripts/notify-hook/*`, and `src/hooks/extensibility/*`.
9. Read native sidecars: `src/runtime/bridge.ts`, `crates/omx-runtime-core/src/engine.rs`, `crates/omx-explore/src/main.rs`, and `crates/omx-sparkshell/src/main.rs`.
10. Read verification: `src/verification/*`, representative `src/**/__tests__/*`, and the npm/Cargo scripts in `package.json` and `Cargo.toml`.

## One-Sentence Summary

OMX is a file-backed orchestration layer around Codex CLI: TypeScript owns setup, command dispatch, state, hooks, MCP, and team coordination; Markdown owns agent guidance; Rust sidecars handle selected native execution and compact runtime-state paths.
