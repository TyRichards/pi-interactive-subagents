# pi-interactive-subagents

Ty Richards's fork of async subagents for [pi](https://github.com/badlogic/pi-mono), running in native Herdr or tmux panes. Spawn a sub-agent, keep working in the main session, and get the result steered back when it finishes. Fully non-blocking.

This fork adds native Herdr pane control and retains tmux support. It is maintained for the `pi-mega-brief` package. See [Acknowledgements](#acknowledgements) for the original project and the tmux fork this work builds upon.

## How it works

`subagent()` returns immediately. The sub-agent runs in its own multiplexer pane without stealing keyboard focus. In Herdr, panes are placed in a grid below the parent area; in tmux, each pane begins as a right split from the parent Pi pane. A live widget above the input tracks every running sub-agent, and when one finishes, its result is steered into the main session as a notification that triggers a new turn.

```
╭─ Subagents ──────────────────────────── 2 running ─╮
│ 00:23  scout      active · bash 7m                 │
│ 00:45  scout-2    waiting 2m                       │
╰────────────────────────────────────────────────────╯
```

Spawn several in parallel — they run concurrently and steer results back independently as each finishes.

tmux panes are kept evenly sized by re-applying an `even-horizontal` layout after every spawn and exit (debounced). The layout is the `SUBAGENT_TMUX_LAYOUT` constant in `pi-extension/subagents/tmux.ts`. By default, Herdr uses explicit split ratios in the caller's tab and starts a second row after five columns; set `PI_SUBAGENT_HERDR_GRID_COLUMNS` before starting Pi to change that column count.

### Dedicated Herdr tab

Herdr subagents can be routed away from every parent agent into one shared tab. Create `~/.config/pi-interactive-subagents/config.json`:

```json
{
  "herdr": {
    "workspace": "BC Team",
    "tab": "subagents"
  }
}
```

The workspace and tab may be labels or IDs. If the workspace exists but the tab does not, the extension creates the tab without stealing focus. Every spawn splits the largest pane in that tab, so concurrent parents share a balanced, dedicated subagent area. The tab keeps one shell anchor, while completed child panes close normally. Per-process environment variables `PI_SUBAGENT_HERDR_WORKSPACE` and `PI_SUBAGENT_HERDR_TAB` override the shared config; set both together.

If your shell startup is slow and launch commands get dropped before the prompt is ready, raise the delay:

```bash
export PI_SUBAGENT_SHELL_READY_DELAY_MS=2500   # defaults: Herdr 750, tmux 500
```

## Tools

| Tool | Description |
| --- | --- |
| `subagent` | Spawn a sub-agent in a dedicated Herdr or tmux pane (async) |
| `subagent_message` | Message a sub-agent by name — steers it if running, resumes its session if finished |
| `subagents_list` | List available agent definitions |
| `ask_question` | *(sub-agent sessions only)* Ask the orchestrator a question and wait for the reply |

There is also a `/subagent <agent> <task>` command for spawning directly.

### Spawning

```typescript
subagent({ agent: "scout", task: "Analyze the auth module" });
subagent({ agent: "worker", name: "dark-mode", task: "Implement the dark mode toggle" });
```

| Parameter | Type | Default | Description |
| --------- | ---- | ------- | ----------- |
| `agent` | string | required | Which agent to spawn (must be known and permitted) |
| `task` | string | required | Task prompt |
| `name` | string | agent name | Display name for the pane and widget. Must be unique — duplicates are auto-suffixed (`scout`, `scout-2`, …) |
| `model` | string | parent's active model | Override the model for this spawn; unavailable overrides are rejected before creating a pane |
| `cwd` | string | agent's `cwd` | Working directory (see [Role folders](#role-folders)) |

### Programmatic detached API

Trusted Pi extensions can launch isolated work without creating parent-LLM turns through the process-global API. It is available after this extension loads; `spawnDetached` requires an active persistent Pi session.

```typescript
const subagents = (globalThis as any).__pi_interactive_subagents;
const handle = await subagents.spawnDetached({
  agent: "basecamp-worker",
  name: "basecamp-assignment-123",
  task: "Execute Basecamp assignment 123 from the supplied authorized envelope.",
});

const result = await handle.result;
// handle: { id, name, sessionFile, result }
```

`spawnDetached(params)` accepts the same `agent`, `task`, `name`, `model`, and `cwd` fields as `subagent`. It uses the active parent context, profile discovery, inherited model/authentication preflight, Herdr/tmux routing, sandbox/loadout snapshot, registry, watcher, and cleanup paths. Detached children do **not** send completion, status, or question steer messages into the parent LLM and do not appear as full rows in the normal subagent widget. Restricted detached profiles also omit `ask_question`, because there is no parent-turn question channel.

`cancel(name)` aborts and closes the exact currently running child and returns `true`; it returns `false` when no exact running name exists. `registerToolExtension(name, path)` remains available on the same object. The facade is stable across `/reload` and dispatches only to the current active session, so retained references cannot control a replaced session.

### Messaging

`subagent_message` is addressed **by name only**. Names are unique per session and persist after a sub-agent finishes, so the same name works either way:

```typescript
subagent_message({ name: "scout", message: "Also check the auth middleware" });
```

- **Running** — the message is typed into the live pane (newlines flattened) and picked up at the next turn boundary. The call returns immediately; the eventual completion still arrives as a steer message.
- **Finished** — the session is resumed with the message as the follow-up task, like a fresh spawn: fire-and-forget, always autonomous, result steered back later. The resumed run reclaims its original name.

Every spawn records name → session file in `artifacts/<sessionId>/subagent-registry.json`, so names stay addressable across pi restarts. A nested sub-agent that spawns children gets its own registry keyed by its own session id. Resume is refused with a clear error (listing known names) if the name isn't registered, the session file is gone, or the session predates sandboxed resume.

**Resume replays the original sandbox.** At spawn time the fully-resolved loadout — tool allowlist, backing extensions, model, thinking level, system prompt, spawn whitelist, cwd — is snapshotted to `<session>.loadout.json`. Resume rebuilds the exact same restricted process from that snapshot rather than relaunching unrestricted.

### ask_question

A sub-agent can ask its orchestrator a single freeform question when requirements are ambiguous or a decision materially affects the work. The session **stays open** (parked as `waiting`) instead of exiting; the parent is notified with the sub-agent's name, replies via `subagent_message({ name, message })`, and the reply arrives as the sub-agent's next turn. Parallel questions are supported — each waiting sub-agent has its own name.

If the reply arrives while the sub-agent is still mid-turn, it is absorbed into the current turn — either way the question is marked answered and the session exits normally when the work is done. If the parent never replies, the pane stays open until a human closes it. Only available inside sub-agent sessions.

## Bundled agents

| Agent | Model | Tools | Role |
| ----- | ----- | ----- | ---- |
| **scout** | inherits parent | `read`, `grep`, `find`, `ls` | Fast read-only codebase recon |
| **researcher** | inherits parent | `web_search`, `web_fetch`, `safe_bash` | Web research, synthesized into a sourced brief |
| **worker** | inherits parent | `read`, `write`, `edit`, `bash`, `web_search`, `web_fetch` + spawning | General implementer; may spawn `scout` and `researcher` |
| **basecamp-worker** | inherits parent | `read`, `write`, `edit`, `bash`, `web_search`, `web_fetch` | Executes one Basecamp assignment with `basecamp-agent` and `basecamp`; never delegates |

All four inherit the parent session's exact active provider and model, while keeping role-specific thinking levels (`low`, `medium`, and `high`). This avoids requiring every isolated Pi runtime to authenticate a second provider. They are autonomous (`auto-exit: true`) and carry their identity in the system prompt (`system-prompt: append`). `basecamp-worker` uses only the inherited `BASECAMP_PROFILE`, posts exactly one required final reply on its assigned item, and has no nested-subagent grant.

### Model inheritance and overrides

Model selection follows this order:

1. One-off `model` passed to `subagent(...)`.
2. `model:` in the selected agent definition.
3. The parent session's active `provider/model`.

Before creating a Herdr or tmux pane, the extension checks that the resolved model is available with authenticated credentials in the parent Pi runtime. An unavailable agent default or one-off override returns an error without leaving a dead pane. Saved sessions are checked again before resume.

To change a role's default in the future, edit its definition:

- Package defaults: `agents/scout.md`, `agents/researcher.md`, `agents/worker.md`
- Runtime override: `$PI_CODING_AGENT_DIR/agents/<name>.md`
- Project override: `.pi/agents/<name>.md`

Omit `model:` to inherit the parent. Add a full model reference such as `model: openai-codex/gpt-5.6-sol` to pin that role. Project definitions override runtime definitions, which override package defaults. Use the `model` tool argument only for a one-off spawn.

## Custom agents

Place a `.md` file in `.pi/agents/` (project) or `~/.pi/agent/agents/` (global). Discovery priority: **project > global > package-bundled** — a project-local file overrides a bundled agent with the same name.

```markdown
---
name: my-agent
description: Does something specific
# Omit model to inherit the parent session's active model.
thinking: medium
tools: read, edit, write, safe_bash, web_search
session-mode: lineage-only
auto-exit: true
---

You are a specialized agent that does X...
```

### Frontmatter reference

| Field | Type | Description |
| ----- | ---- | ----------- |
| `name` | string | Agent name (used in `agent: "my-agent"`) |
| `description` | string | Shown in `subagents_list` |
| `model` | string | Optional pinned default model. Omit it to inherit the parent session's active model |
| `thinking` | string | `minimal`, `low`, `medium`, or `high` |
| `tools` | string | Strict tool allowlist. Built-ins: `read`, `write`, `edit`, `bash`, `grep`, `find`, `ls`. Extension-backed: `web_search`, `web_fetch`, `safe_bash`, `video_extract`, `youtube_search`, `google_image_search`. Only the extensions backing the listed tools are loaded into the child |
| `subagent_agents` | string | Comma-separated agent names this agent may spawn. **Presence of this field grants the spawning toolset** (`subagent`, `subagent_message`, `subagents_list`) and restricts spawn targets to the list. Omit it and the agent cannot spawn at all |
| `skills` | string | Comma-separated skill names to auto-load |
| `session-mode` | string | `standalone` (default), `lineage-only`, or `fork` — see below |
| `system-prompt` | string | `append` or `replace`: pass the body as the child's `--append-system-prompt` / `--system-prompt`. Omit and the body is prepended to the task prompt instead |
| `auto-exit` | boolean | Auto-shutdown when the agent finishes (see below) |
| `interactive` | boolean | Whether stall/recovery transitions wake the parent (see below) |
| `cwd` | string | Default working directory |
| `disable-model-invocation` | boolean | Hide from `subagents_list`; still spawnable by explicit name |
| `cli` | string | `claude` runs the agent via the Claude Code CLI instead of pi |

### session-mode

- `standalone` — fresh session, no lineage link to the caller (default)
- `lineage-only` — fresh session with `parentSession` linkage for discovery/fork UX, but no copied turns
- `fork` — child session seeded with the caller's conversation context

### auto-exit

With `auto-exit: true`, the session shuts down when the agent's turn ends — the agent just writes its final message and stops (there is no "done" tool). The last assistant message becomes the summary returned to the parent. Recommended for all autonomous agents.

Notes:

- **Manual input does not strand an auto-exit sub-agent.** If a human types into the pane, the session still closes once that turn completes normally — only an escape/abort leaves it open.
- **Auto-exit is suppressed while work is in flight:** the session parks as `waiting` instead of exiting when an `ask_question` is still unanswered, or when the agent's own child sub-agents are still running (a worker can stop after dispatching children and stays open until the last result returns).

### interactive

Controls whether `stalled`/`recovered` status transitions send a steer message to the parent session. Defaults to the inverse of `auto-exit`: autonomous agents get stall pings; user-driven agents stay quiet (the user is already working in that pane — the widget still updates). Set explicitly to override.

## Tool access control

Access is **whitelist-only**. Every sub-agent process is launched with `--no-extensions` (extension discovery disabled) and `--tools <allowlist>`; only the extensions backing the listed tools are loaded back in explicitly. There is no default toolset and no deny-list — an agent gets exactly what its frontmatter lists. The restriction survives resume via the loadout snapshot.

Spawns must name a known agent at **every** depth. A top-level session may spawn anything discoverable; a sub-agent may only spawn the agents in its `subagent_agents` list (enforced via `PI_SUBAGENT_ALLOWED`). There is no agentless spawn route, so a child can never escalate to a full-toolset profile by omitting its agent.

Extensions can register additional tools for sub-agents at runtime via `registerToolExtension(name, path)` on the `__pi_interactive_subagents` process global.

## Role folders

`cwd` starts a sub-agent in a directory with its own config, so role-specific setups (CLAUDE.md, skills, extensions) apply:

```
project/
└── agents/
    ├── game-designer/   ← CLAUDE.md, .pi/…
    └── sre/             ← CLAUDE.md, .pi/…
```

```typescript
subagent({ agent: "worker", cwd: "agents/sre", task: "Review the deployment pipeline" });
```

Set a per-agent default with `cwd:` in frontmatter.

## Status widget & configuration

The widget tracks each sub-agent from a runtime activity snapshot written by the child: `starting`, `active` (turn/provider/tool work), `waiting` (open for input or another stage), `stalled` (no valid snapshot for too long), or `running` (fallback). Sub-agent sessions also show their own tools widget — toggle it with `Ctrl+Alt+O`. Completion messages expand with `Ctrl+O`.

Status display is configured via `config.json` in the extension directory (copy `config.json.example`; it's gitignored):

```json
{
  "status": { "enabled": true }
}
```

## Requirements

- [pi](https://github.com/badlogic/pi-mono)
- Herdr or [tmux](https://github.com/tmux/tmux)

Start Pi inside a Herdr pane, or use tmux:

```bash
tmux new -A -s pi 'pi'
```

## Acknowledgements

This fork builds on [Amos Blomqvist's tmux fork](https://github.com/amosblomqvist/pi-interactive-subagents) of [HazAT's original pi-interactive-subagents](https://github.com/HazAT/pi-interactive-subagents). HazAT originated the subagent architecture, multi-multiplexer surface layer, and status widget. The supervision features were inspired by [RepoPrompt](https://repoprompt.com/). Their work remains available under the bundled MIT license.

## License

MIT

## herdr-core (Herdr desktop app)

When Pi runs in a herdr-core terminal (`HC_TERMINAL_ID` is set), subagents run in
independent `hc` terminals (`hc run --no-parent --no-notify`), so a child never
ends with, or types notes into, its parent. Terminals are labelled
`herdr.space`/`herdr.tab` so the desktop app shows them in a tab:

```json
{ "hc": { "space": "<space id>", "tab": "<tab id>" } }
```

in `~/.config/pi-interactive-subagents/config.json`, or `PI_SUBAGENT_HC_SPACE` /
`PI_SUBAGENT_HC_TAB`. Without a route, a subagent joins its parent's tab. An
unknown tab id becomes a new tab. Detection order: Herdr TUI, herdr-core, tmux.

### Extensions every restricted subagent needs

Agents with a `tools:` allowlist launch with `--no-extensions`. If the parent's
model comes from an extension (for example the `claude-sdk` provider), list that
extension so children can load the model:

```json
{ "childExtensions": ["/path/to/provider-extension"] }
```

`PI_SUBAGENT_CHILD_EXTENSIONS` (colon-separated) overrides it.
