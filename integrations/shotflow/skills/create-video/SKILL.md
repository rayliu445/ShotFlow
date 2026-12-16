---
name: create-video
description: Use ShotFlow to plan a storyboard, render a video, or inspect a ShotFlow project or job.
---

1. Confirm whether the user wants idea-to-video, script-to-video, or novel-to-video, and summarize the source and requirements. Draft any requested script in chat first. Ask for explicit approval of the workflow and source before calling `shotflow_plan`.
2. After approval, call `shotflow_plan` with the selected workflow and `confirmed: true`. It creates a new project and returns a job ID. Check progress using `shotflow_status`. Share the storyboard paths and session ID when planning finishes.
3. Ask separately for permission to render, since rendering can use paid image and video providers. Only then call `shotflow_render` for that session with `confirmed: true`. Planning approval is not rendering approval.
4. Check the render job with `shotflow_status`. Report the video or scene directory when complete. Paths are relative to the ShotFlow workspace. A busy result means another job is running; do not resubmit to check status.

When the user asks for ShotFlow itself to draft a script, discuss ideas, or review its project, use `shotflow_agent` with the current brief and project session ID, when available. Then retrieve the answer with `shotflow_status`. This uses ShotFlow's configured text model but does not authorize either pipeline.

If MCP is unavailable and ShotFlow's CLI is installed, use the same workspace and approval sequence. The equivalents are
`shotflow cli plan WORKFLOW --file SOURCE --confirm`, `shotflow cli render --session SESSION_ID --confirm`,
`shotflow cli agent --session SESSION_ID --prompt TEXT`, and `shotflow cli status --job JOB_ID`.
CLI and MCP share job IDs: poll an existing job instead of starting a second one through the other interface.
