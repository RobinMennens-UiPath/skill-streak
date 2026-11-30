---
name: do-work
description: "Start every thread here. Route a problem, a feature, a failing check, a review or a question to its playbook."
disable-model-invocation: true
license: MIT
compatibility: "Requires T3 Code and its MCP server `t3-code`, Git, and an authenticated GitHub CLI."
---

# Do-work

Start every user thread with `/do-work <request>`. Take the problem from the user. Work out the solution.

## Preflight

Check for the t3-code MCP tools. If absent, stop and say this workflow needs T3 Code. Check the sibling paths linked here and in the playbooks and references. If any are missing, stop and print `bunx --bun skills add RobinMennens-UiPath/skill-streak`.

Read the [settings and tool table](../do-work-setup/references/defaults.md). Apply the request, then `~/.config/skill-streak/preferences.md`, then the defaults. If the file is absent, use the defaults. Run [setup](../do-work-setup/SKILL.md) on request. Resolve the models and efforts needed by the current phase with `orchestrator_capabilities`. If a required model is unavailable, give the available choices and ask which one to use. Apply the [provider usage check](../do-work-setup/references/defaults.md#provider-usage) at feature preflight and before launching agents. Keep the current thread model outside the feature route.

## Choose a route

Follow an explicit `Route:` line. Route `/do-work <slug>` for an existing plan folder to feature. Otherwise honor the route the user asks for, or infer it from the request. If two fit, pick the lighter one and say what would move it up. Start the reply with `Route: <route>. <short reason>`. Announce a later change of route. Read only the selected playbook.

| Route | Request | Result |
| --- | --- | --- |
| [Feature](playbooks/feature.md) | New behavior or a refactor that needs design | Plan, run a swarm review, build, verify and return draft PRs here. |
| [Bug](playbooks/bug.md) | Failure, red check or flaky test | Proved draft fix and code review, or evidence the behavior is correct. |
| [Change](playbooks/change.md) | Small or specified change | Demonstration and proved draft PR. Review on request. |
| [Review](playbooks/review.md) | Another contributor’s PR | Verdict, checked findings and draft comments. |
| [Upkeep](playbooks/upkeep.md) | The user's own PR | Updated branch, checks and feedback. |
| [Question](playbooks/question.md) | Explain something | Answer from code and history. |
| [Audit](playbooks/audit.md) | Find improvements | Ranked findings. Start work only on request. |
| [Writing](playbooks/writing.md) | Message, document or deck | Draft in the user's voice. |
| [Chores](playbooks/chores.md) | Tickets, hours or counts | Report what changed. |

## Rules of every route

1. Follow [unslop](../unslop/SKILL.md) and [talking to the user](references/talking-to-the-user.md) in every message to the user. Draw structures as “Draw the diagram” in [open-pr](../open-pr/SKILL.md) describes.
2. When a turn ends with work still running, say in one line what runs and what you wait for. Send no other progress messages. Use `send_to_user` for text the user must see before the turn ends.
3. Read the repository’s skills and documents first.
4. A feature request authorizes planning, implementation, verification and opening draft PRs. Keep the originating thread responsible for delivery. Infer routine choices from the request, evidence and repository rules. Honor a request to read or approve the plan before building. Otherwise involve the user only as [talking to the user](references/talking-to-the-user.md) says: to confirm key requirements, for an explicit stop, a genuine blocker after recovery attempts, or input only the user can give. Open PRs as drafts. Merge, approve, mark ready or re-request review only on the user's word for that action. Once a route has opened or updated PRs and reported back in the user's thread, that thread watches each PR and handles feedback as “Watch the PR” in [open-pr](../open-pr/SKILL.md) says. That section also sets which threads you may reply to and resolve.
5. On “stop” or “pause”, immediately cancel each delegate with `task_cancel`. Send each started thread the following message with `t3_thread_send`, mode `restart`. Wait for each with `t3_thread_wait`, including delegated work, as rule 9 says, then report the state.

   > Stop. Stop every agent that you started, as rule 5 of do-work says, wait for each stopped thread with t3_thread_wait and end your turn if the wait returns next, start nothing, and report the state.

6. Use native stacks for dependent PRs. Use `gh stack` to create and restack them when installed. For an authorized merge, use its merge operation if available.
7. Stop a bug fix that needs a behavior choice or design and present the options. Move a change that needs design to feature and say so. A started thread stops and reports instead.
8. When a feature, bug or change route picks up a Jira ticket, update the ticket before the work starts. The thread that reports to the user does this for every ticket its route covers. Find the user's Jira account with `atlassianUserInfo`. Assign the ticket to them; if someone else is assigned, ask first. Move it to In Progress when its status comes earlier in the workflow, using `transitionJiraIssue`, and never move it backwards. When the route reports back, and again when a watched PR merges or closes, log the active time spent on that ticket as section 5 of [time report](../time-report/SKILL.md) says. Picking up the ticket approves this estimate, so log it without asking again. Log only time not already in a worklog. Without Jira access, say what you could not update and carry on.
9. Never poll. An ended turn costs no tokens, and T3 wakes you when the work you wait for moves. When `t3_thread_wait` or `delegate_task` times out and returns `next`, end your turn; T3 wakes you when the thread or delegate settles. Watch a PR with `watch_pull_request` and end the turn. Do not loop `t3_thread_wait`, `task_status` or `t3_thread_read`, and do not write a script that polls. A build lead waits for its PR owner threads the same way.

## Start a thread

Use `t3_thread_launch` with `workspaceStrategy` and `modelSelection`. Send this first message with the absolute installed path:

```text
Read <absolute path>/do-work/SKILL.md and follow it.
Route: <route>
<task or brief>
```

A PR owner gets `Route: change` and `Brief: <plan folder>/build/brief-<pr>.md`. A batch bug gets `Route: bug` and a task with the ticket, findings, batch context and base fix branch if any. An audit finding gets `Route: change` and the finding as its task. For the build thread use the handoff in the [feature playbook](playbooks/feature.md).

1. A started thread keeps its assigned route. Prefix every later message to it with its route except the stop message. A message without the prefix or stop instruction is from the user and may change its route. The build thread starts directly on the build skill.
2. When a playbook would move up or wait for the user, stop and give the evidence and options in the last message.
3. Every started thread, including the build, reports to its parent. Wait with `t3_thread_wait` and `untilDelegatedWorkSettled: true`, then use `t3_thread_read` and bring the report to the user.
4. Pass a stop to every agent you started and wait as rule 5 requires.
5. Honor an explicit pause until the user resumes in either thread. Relay the instruction to the affected child with its route line (the build thread uses its build command). For a timeout or recoverable interruption, resume from the record yourself.
