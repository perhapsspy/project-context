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
- `logs/WORKLOG.md` records one concise outcome entry per meaningful settled batch, not commands or micro-iterations. `logs/DECISIONS.md` records only decisions that change future interpretation, scope, architecture, rollback, or rule application. Keep `DECISIONS.md` empty until there is a decision to record. Let the bundled log helper own exact block shape.
- A task root contains current-canonical documents and routers. Keep durable human-readable drafts, investigation notes, undecided plans, methods, and compact evidence summaries in `working/`. Remove rejected or replaced material from active context. Archive only what needs retaining.
- Keep disposable experiment and browser-test code, state, and raw output in an isolated workspace outside the repository, then discard them after inspection. Keep reusable tools and retained evidence with their source, test, or runbook owner; task documents point to them.
- Use a purpose-named task backlog only when one nearest step is insufficient. Keep inactive repo-level work in `docs/BACKLOG.md`.

## Task Identity and Shared Ownership

- Reuse a task or session only when the unresolved goal, write scope, and expected output still match. When purpose or completion criteria change, pass the smallest resumable handoff into a new task; keep the active writer unique.
- Before concurrent repository writes, establish checkout, branch, index, and commit ownership. A clean starting status does not establish exclusive access. Use isolated worktrees/checkouts or serialize shared index and commit operations, and check the staged scope before committing.
- Changes contributing to the same product release candidate share one integration owner and canonical candidate identity. Reconcile their source revisions and evidence there before promotion; task-local progress alone does not establish a separate candidate.
- When multiple tasks, owners, or phases depend on an interpretation that changes implementation or acceptance, assign one current canonical owner. Prefer an existing code, API, config, test, or project-document owner. Otherwise use a purpose-named task-root contract for task-specific meaning or `docs/reference/**` for reusable meaning.
- Consumers point to that owner and keep only task-specific state, deviations, and next action. Do not mirror the same open work across brief, backlog, working notes, and logs.

## Operation and Validation

On entry or resumption, start from the brief if present. Check the latest user correction and relevant canonical source before inferring rules from history. Refresh only missing, changed, or time-sensitive evidence. Close only the selected goal when verified; adjacent work stays a candidate unless approved.

Reuse the matching unfinished task or create a dated task with the core files; skip creating a new task only for a small, low-judgment change finished immediately. Add optional surfaces only for a distinct owner or reader action.

One writer owns the brief and logs unless explicitly delegated. Use portable paths and no secrets. Hand off only the open issue (including its scope and next action), a pointer to the current source of truth, and the last verified result (artifact or check and remaining gap). Omit history, including what was discarded or left out. The receiver returns evidence and gaps to the writer. Create a separate task only for independent resumption.

Proceed with reversible stated assumptions when context is missing; ask before changing authority or making a hard-to-reverse commitment.

Use the bundled log helper and runtime-shape checker; their scripts own exact mechanics. For routine completion or handoff, run the skill-relative `scripts/check_runtime_shape.py --task-root docs/tasks/yyyy/mm-dd/<task-slug>`; the task path is relative to the detected repo or explicit `--repo-root`. Omit `--task-root` for a repository-wide audit or migration check. The checker covers required shape, latest log blocks, portable paths, and secret-like markers, not ownership, semantic quality, full history, or migration correctness.

When an approved change or correction affects a shared rule, rewrite or remove it at its owner. Preserve unaffected decisions and ship related implementation and reference edits together. Keep proposals out of the rule. Before handoff, verify the pointers resolve without consulting task history.
