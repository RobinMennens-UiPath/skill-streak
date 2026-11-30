# Feature

## Resume

Use the named `Plan folder:` or existing `/do-work <slug>`. Reuse this thread's folder when the user asks for no new feature. Start a new feature at frame in a new folder. Read `state.md` and take the first matching rule.

| Recorded | Action |
| --- | --- |
| Explicit user pause still in effect | Keep the work stopped until the user resumes. |
| done | Report the result in the originating user thread as [talking to the user](../references/talking-to-the-user.md) says. |
| handed-off | Rejoin the recorded build and collect its result as below. |
| plan-reviewed | Apply the plan handoff rule below, including on resume. |
| Legacy presented or approved | Apply the [state migration](../references/documents.md) and continue. |
| Any earlier phase | Check the model and finish the next incomplete phase. |

## Frame and research

Create the shared [plan folder](../references/documents.md). Preserve the user's words unchanged in request.md. Read every linked source: Jira tickets, Slack threads, Confluence pages, related repositories.

Settle the key requirements: the design, architecture or behavior the user wants right for sure. Quote the ones the request or ticket states plainly. If none are stated plainly, do not guess. Propose a numbered list and ask the user to confirm or edit it, then wait. Record the confirmed list as USER DECISIONS; reviewers later check the change against it. Record an assumption for each other open point. Treat an ambiguous statement as an idea. Record `framed origin=<thread>` with the originating thread ID from `t3_thread_configure` before switching models.

Read the current model, effort and thread ID with `t3_thread_configure`. If needed, set the orchestrator model and effort with that tool. Say what changed. Queue the standard first message to the returned thread ID with `t3_thread_send`, mode `queue`, `Route: feature` and `Plan folder: <absolute path>`. End the turn. Resume on the new model. If T3 Code refuses the switch, check the available models and retry a recoverable failure. If manual selection is required, give the error and ask for that specific change.

Write research.md with a checked code map, repository checks and real surface, parts to reuse here or elsewhere, decision history from [why](../../why/SKILL.md), and options. For wide scope, divide the areas. Announce the researcher model and effort. Use `delegate_task` in shared isolation with the configured model, effort and concurrency. Send a separate [research brief](../references/research-brief.md) to each. Verify their claims in the code. Record `researched`.

## Design and review

Use [user first](../../user-first/SKILL.md) to show the change from the user's side, [foundational thinking](../../foundational-thinking/SKILL.md) for data and contracts, and [exhaust the design space](../../exhaust-the-design-space/SKILL.md) for two or three concrete options in one table. Choose one. Probe choices that a run can settle. For a refactor apply [redesign from first principles](../../redesign-from-first-principles/SKILL.md). Use [type system](../../type-system/SKILL.md) for typed contracts. Record inferred choices. Ask the user only about a consequential choice that the evidence and the swarm cannot settle, as [talking to the user](../references/talking-to-the-user.md) says.

Write plan.md, plan-details.md, proposal.md and diagrams in the [document formats](../references/documents.md). Apply [unslop](../../unslop/SKILL.md). Record `drafted`. Run [swarm](../../swarm/SKILL.md) in plan mode to the target. Record each round. Render the plan and proposal with `html_preview` then `html_render`. Record the scores and assumptions. When the plan reaches the target, write `plan-reviewed base=<branch>` with the first PR base or trunk. By default, hand off in the same turn. If the request or later steering says “show me the plan first”, “plan only” or asks for approval before building, show the reviewed plan and wait in the originating thread. Record the request in request.md. Start /build-plan only after the user explicitly authorizes building the current plan; record that decision in state.md. Feedback alone requests edits. Review a changed design again and show the revised plan before asking for the go-ahead.

## Hand off

Use `t3_thread_launch` with a worktree from the recorded base and the build lead model. Start [build-plan](../../build-plan/SKILL.md) with the message `/build-plan <absolute plan folder>`. If T3 Code does not interpret the command, send the explicit form to the build thread:

```text
Read <absolute installed path>/build-plan/SKILL.md and follow it.
Plan folder: <absolute plan folder>
```

Keep the returned thread ID. The build thread writes its own handed-off entry. On restart, check the launch record for this folder before creating a thread. Reuse an existing build, including one that started before its ID was saved. If the thread is gone, inspect the pushed branches, PRs and remaining worktrees. Recover the build from the first unfinished step and record the replacement thread. Preserve recoverable edits.

Wait with `t3_thread_wait` and `untilDelegatedWorkSettled: true`, as rule 9 of [do-work](../SKILL.md) says. Read the build report with `t3_thread_read`. Address recoverable problems and send the build the information it needs. For a genuine blocker, ask the user in the originating thread, with the context the question needs, and relay the answer. Report the result there as [talking to the user](../references/talking-to-the-user.md) says, with the draft PR links. Then watch each PR as “Watch the PR” in [open-pr](../../open-pr/SKILL.md) says.
