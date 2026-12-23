---
name: project-context
description: "Resume, handoff, and long-running repo work by keeping durable context across threads or agents: task briefs, logs, and reusable reference notes."
---

# Project Context

## Purpose

Keep durable repo context in ordinary files so later sessions can resume without rebuilding state.

Use this skill for resume, handoff, long-running work, subagent follow-through, reusable reference context, or task logs. Do not bootstrap it for a read-only question or one-shot inspection. If a repo has existing context docs but no project-context layout, choose explicit adoption or use `project-context-migration` before creating a parallel tree.

## Contract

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

- `docs/reference/**` owns reusable current rules and reliable facts. Keep investigation history, progress, timelines, code inventories, and provenance narrative out. Point to authoritative code, API, config, test, or project documents instead of restating them.
- `BRIEF.md` is a rewrite-only resume card: goal, scope, current state, and nearest restartable step. At phase boundaries, replace superseded state; keep history and evidence in logs or working notes.
- `logs/WORKLOG.md` summarizes settled outcomes. In `logs/DECISIONS.md`, record only adopted decisions affecting interpretation, scope, architecture, rollback, or rules. Cite the direction or verified constraint behind each decision. Keep proposals in `working/` and the log empty until a decision exists. Use the bundled log helper.
- A task root contains current-canonical documents and routers. Keep durable human-readable drafts, investigation notes, undecided plans, methods, and compact evidence summaries in `working/`. Remove rejected or replaced material from active context. Archive only what needs retaining.
- Keep disposable experiment and browser-test code, state, and raw output in an isolated workspace outside the repository, then discard them after inspection. Keep reusable tools and retained evidence with their source, test, or runbook owner; task documents point to them.
- Use a purpose-named task backlog only when one nearest step is insufficient. Keep inactive repo-level work in `docs/BACKLOG.md`.

## Task Identity and Shared Ownership

- Continue the same task through corrections and phase changes. Start a separate task only for an independently resumable goal. Keep one active writer.
- Before concurrent repository writes, establish checkout, branch, index, and commit ownership. A clean starting status does not establish exclusive access. Use isolated worktrees/checkouts or serialize shared index and commit operations, and check the staged scope before committing.
- Changes contributing to the same product release candidate share one integration owner and canonical candidate identity. Reconcile their source revisions and evidence there before promotion; task-local progress alone does not establish a separate candidate.
- Give shared interpretations one canonical owner. Use adopted requirements for intent, code and config for implementation, and check results for what was verified. If no owner exists, use the task root for task-specific agreements or `docs/reference/**` for reusable ones.
- Consumers point to that owner and keep only task-specific state, deviations, and next action. Do not mirror the same open work across brief, backlog, working notes, and logs.

## Operation and Validation

Start from the brief, current source, and user corrections. Apply corrections to the decisions they change. Refresh missing, changed, or time-sensitive evidence. Close only the verified goal.

Reuse the matching task. For new sustained work, create the dated core files. Add optional documents only for a distinct owner or reader action.

One writer maintains the brief and logs unless delegated. Use portable paths and no secrets. Hand off the open goal, current constraints and exclusions, source link, last verified result, gap, and next action. Omit superseded history. Return evidence and gaps to the writer.

Make reversible assumptions only within delegated implementation choices. Ask only when scope, authority, or a hard-to-reverse commitment needs a new decision.

Use the bundled log helper and runtime-shape checker; their scripts own exact mechanics. For routine completion or handoff, run the skill-relative `scripts/check_runtime_shape.py --task-root docs/tasks/yyyy/mm-dd/<task-slug>`; the task path is relative to the detected repo or explicit `--repo-root`. Omit `--task-root` for a repository-wide audit or migration check. The checker covers required shape, latest log blocks, portable paths, and secret-like markers, not ownership, semantic quality, full history, or migration correctness.

Update approved shared rules at their owner with the affected implementation and references. Preserve unaffected decisions. Verify links without relying on task history.
