# ShotFlow with Codex and Claude Code

Connect ShotFlow to Codex or Claude Code on Linux or macOS with Python 3.12 or newer.

## Install

From the ShotFlow checkout:

```bash
uv tool install ".[mcp]"
```

Run `shotflow init` in your workspace and configure your model providers in `configs/agent.local.yaml`.

## Connect with MCP

Replace `/path/to/workspace` with the workspace you initialized:

```bash
codex mcp add shotflow -- shotflow mcp --workspace /path/to/workspace
claude mcp add --transport stdio shotflow -- shotflow mcp --workspace /path/to/workspace
```

If the client cannot find `shotflow`, use the absolute path returned by `command -v shotflow`.

## Use the CLI instead

The CLI does not require an MCP server or the MCP extra. From an initialized workspace:

```bash
shotflow cli plan idea2video --text "A lighthouse keeper finds a letter." --confirm
shotflow cli status --job JOB_ID
shotflow cli status --session SESSION_ID
shotflow cli render --session SESSION_ID --confirm
shotflow cli agent --session SESSION_ID --prompt "Review the screenplay." --skills
```

Each command writes JSON. Start commands return a job ID; polling never starts a new job.
Planning and paid rendering require separate approval. Use `--file script.txt` or `--file -`
instead of `--text` for long input. For a different workspace, use `shotflow cli --workspace PATH …`.
The delegated `cli agent` can read artifacts and draft text. To plan and edit with the general agent,
use `shotflow agent --session SESSION_ID --skills --once "Refine the planned shot prompts."`.

## Project Bash tool

On Linux, macOS or WSL with Bash installed, start a trusted workspace with
`SHOTFLOW_ENABLE_BASH=1 shotflow web` (or set the same variable when starting the agent or TUI).
The agent can then call `bash` to inspect local media with tools like `ffprobe` or prepare
files in the selected project. No model-provider keys are passed in the subprocess environment.
Commands run as your OS user, not in a sandbox: they can access other files and the network.
The tool is off by default and independent of the legacy `SHOTFLOW_ENABLE_RUN_SHELL` switch.

## Prompt skills

The general agent can refine a shot after ShotFlow plans it: it discovers skill names and descriptions,
loads matching instructions, and edits existing frame or motion prompts. Loading a skill does not
replace the planner or authorize rendering. The Web composer switch is off by default and shared
by all chats in the workspace. CLI agent runs opt in independently with `--skills`.

Use `shotflow cli skills` to list skills or `shotflow cli skills material-light` to read one.
To add a skill for every project in the workspace, create `.shotflow/skills/<name>/SKILL.md`:

```markdown
---
name: soft-daylight
description: Refine keyframe prompts for naturally lit interiors.
---
Use the scene's existing window to specify light direction and one visible shadow edge.
Preserve the planned subjects, camera position, and time of day.
```

Workspace skills override built-ins with the same name. The catalog is rediscovered on each enabled
turn. Skill files provide text guidance; the loader does not install dependencies or execute scripts.

## Or load the plugin

- **Codex:** install ShotFlow from the repository marketplace in the Plugins directory. From the repository root, the CLI equivalent is `codex plugin marketplace add "$PWD"`, then `codex plugin add shotflow@shotflow-local`. Start a new session after installing.
- **Claude Code:** run `claude --plugin-dir /path/to/ShotFlow/integrations/shotflow` from your ShotFlow workspace.

The plugin uses the current directory by default. Set `SHOTFLOW_WORKSPACE_ROOT` before launching the client to use another workspace.

## Use the tools

- `shotflow_plan` generates storyboards in a new project from a confirmed idea, script, or novel excerpt.
- `shotflow_render` renders an existing ShotFlow session. Confirm rendering separately, even if planning was already approved.
- `shotflow_status` returns a job's progress, session ID, result, and available artifact paths. You can also look up artifacts directly by session ID.
- `shotflow_agent` delegates one turn to ShotFlow to discuss ideas, draft a script, or review project documents. Pass the session ID to use an existing project and include any context needed for that turn.

Jobs run in the background and continue if the client disconnects. Use the returned job ID to check the result. Each workspace runs one MCP job at a time.
