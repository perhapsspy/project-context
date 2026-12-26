---
name: project-context
description: "Resume, handoff, and long-running repo work using durable task briefs, decisions, outcome logs, and reusable reference notes. Skip one-shot read-only work."
---

# Project Context

Keep enough current repo context for another session to resume from the verified state without reconstructing the conversation.

Start from the existing task, brief, current source and latest user corrections. Continue that task through phase changes. Create new task context only for an independently resumable sustained goal; a short fix, a one-shot inspection or an individual tool call does not need a new task or rewritten brief. Use an existing context layout; explicitly adopt or migrate before introducing a parallel one.

## Owners

```text
docs/
  reference/**/*.md
  tasks/yyyy/mm-dd/<task-slug>/
    BRIEF.md
    logs/{DECISIONS,WORKLOG}.md
    [optional] <purpose-named-backlog>.md
    [optional] working/
    [optional] archive/
  [optional] BACKLOG.md
```

- Reference docs own reusable current rules and facts, pointing to the authoritative source. Keep history, progress, raw output and duplicated source facts out.
- BRIEF is the rewrite-only resume card: goal, constraints, current verified state and nearest restartable step. Update when that state changes or at handoff; remove superseded state.
- DECISIONS records adopted decisions on scope, interpretation, architecture, rollback or rules, with their source. Proposals stay in working notes and the log may be empty. WORKLOG records settled outcomes and meaningful evidence, not every action.
- Working notes hold useful unresolved plans, methods or compact evidence summaries; remove superseded material from active context. Archive only when history is needed. Use a task backlog only for multiple distinct next steps and the repo backlog for inactive work.
- Keep disposable experiments, browser state and raw output outside the repo and discard them after inspection. Store reusable tools or retained evidence with their owner and link to them from task context.

## Continuation

One responsible writer owns a task's brief and logs. Before concurrent writes, establish checkout, branch, index and commit ownership; a clean status does not imply exclusive access. Isolate or serialize overlapping writes and check staged scope. Work on one release candidate has one integration owner and identity; reconcile source revisions and evidence there before promotion.

Use adopted requirements for intent, current code and config for implementation, and observed checks for verified results. Give a shared rule one canonical owner. Consumers refer to it and keep only their distinct task state. Apply the user's correction to the affected decision; preserve the rest. Make reversible assumptions only within delegated implementation choices.

Hand off goal, constraints and exclusions, source, last verified result, unresolved gap and next action. Return evidence to the owner; do not mirror open work across files. Use portable paths and no secrets.

Use the bundled log helper for outcome and decision records. At meaningful completion or handoff, run the skill-relative `scripts/check_runtime_shape.py --task-root docs/tasks/yyyy/mm-dd/<task-slug>` (relative to the repo or explicit `--repo-root`); omit the task root for repo-wide audit or migration. The checker validates shape and log/portability markers, not semantic ownership or correctness. Update approved shared rules at their owner with the affected implementation, verify links and close only the verified goal.
