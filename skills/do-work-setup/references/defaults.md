# Settings

Use the request first, then `~/.config/skill-streak/preferences.md`, then these defaults.

```text
harness: T3 Code, MCP server t3-code
orchestrator: Fable 5.2, high
implementer: Opus 5.5, high
pr reviewer: Fable 5.2, high, never a model that wrote code for the PR
swarm: the members selected during setup
swarm effort: high for a plan, medium for code
researchers: Opus 5.5, medium, at most 3 at a time
build lead: the implementer model
provider: chosen per launch by usage, unless the request or preferences pin one
build mode: threads
swarm target: 9 for a plan, 10 for code
swarm round cap: 4
usage floor: 5% left on any limit
pull requests: draft, few and large, a native stack with gh stack when one builds on another
```

## Swarm presets

| Provider | Default reviewers | Official model catalog |
| --- | --- | --- |
| Claude Code | Fable 5.2, Opus 5.5 | [Claude Code models](https://code.claude.com/docs/en/model-config) |
| Cursor | Grok 4.7, Google Gemini 4 Neon, GLM 5.3 Flash, DeepSeek V4.1 Flash 1017 | [Cursor models](https://cursor.com/docs/models-and-pricing) |
| Codex | GPT-6.2 Astra, GPT-6.2 Sol | [Codex models](https://developers.openai.com/codex/models/) |

## Provider usage

Several providers can serve the same model; Cursor serves Fable and Opus too. Route by the provider serving the model: a Claude model served by Cursor uses Cursor usage. A provider named in the request or the preferences is pinned for that role.

At feature preflight and before a batch or review round, read the usage you can read:

| Provider | Reading |
| --- | --- |
| Claude | Run `claude -p "/usage"` from PowerShell. In Git Bash, run `MSYS_NO_PATHCONV=1 claude -p "/usage"`; without it Git Bash rewrites `/usage` into a file path. Read the session, weekly and model-specific windows. |
| Codex | `/status` in a Codex CLI session, or the Codex app server's `account/rateLimits/read`. |
| Cursor | No reading. Its usage is only on the [dashboard](https://cursor.com/dashboard?tab=usage), which needs the user's browser. |

For each delegate or thread you start, keep the assigned model and pick its provider. Use the provider with a reading above the floor that has the most left. Otherwise use a provider without a reading. Name the provider in the launch announcement. Do not ask the user for a reading, and do not stop because one is missing.

When a delegate or thread stops on a usage or rate limit, or a reading falls to the floor, finish what is in flight on that provider and start new work on another provider that serves the same model. Say which work moved and why. If no provider is left for that model, stop and tell the user which limit ran out and when it resets. Keep the lead on its provider; to move the lead, start a new thread on the plan folder after the user agrees.

A feature request authorizes planning, implementation, verification and draft PRs. If the user asks to see the plan first, wait for their go-ahead before starting the build. The originating thread returns the results.

## T3 Code tools

| Need | Tool of `t3-code` |
| --- | --- |
| The models and their options | `orchestrator_capabilities` |
| Read or set a thread's model and effort | `t3_thread_configure` |
| A delegate: researcher, reviewer or builder | `delegate_task` with `isolation: "shared"`, the model in `target.model`, the effort in `target.options` |
| Read or stop a delegate | `task_status`, `task_cancel` |
| One thread in its own worktree | `t3_thread_launch` with `workspaceStrategy` and `modelSelection` |
| Wait for a thread and its delegates, then read its report | `t3_thread_wait` with `untilDelegatedWorkSettled: true`, then `t3_thread_read` |
| Send a fix or a question to a thread | `t3_thread_send`. A thread that sends to itself uses mode `queue`. |
| Stop a thread that a skill started | `t3_thread_send`, mode `restart`, with the stop message of the route stop rule. The thread stops every agent that it started. |
| Find and read an earlier thread | `t3_thread_search`, `t3_thread_read` |
| A page in the chat | `html_preview`, then `html_render` |
| Text that the user must read before the turn ends | `send_to_user` |
| Link a pull request | `link_pull_request` |
| Watch a pull request, the lead only | `watch_pull_request`, `unwatch_pull_request` |
| Usage | The selected accounts’ [provider usage reports](#provider-usage) |
