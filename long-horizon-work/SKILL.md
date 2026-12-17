---
name: long-horizon-work
description: Keeping large or multi-session work coherent in Bench. Use for projects with many features or files, when work will not fit in one message, when resuming or continuing earlier work, or after the conversation was summarized. Uses a PLAN.md in the workspace as memory that survives context compaction.
metadata:
  scope: "runtime"
  kinds: "project"
  triggers: "resume, continue where, where were we, keep going, large project, multi-step, multi-page, big project, step by step, milestones"
  priority: "6"
  min-complexity: "2"
---

# Long-Horizon Work

Two hard limits shape big work in Bench:
- **One message gets about 60 model-and-tool rounds.** Then the run stops, whether or not you are done.
- **Old turns are summarized** once the context passes roughly three quarters of its size. Details such as exact decisions, file purposes and commands fade; the **workspace does not**.

So the workspace is your memory. Keep it current and you can stop, be interrupted, or be summarized without losing the thread.

## PLAN.md (the project's memory)
Create `PLAN.md` at the project root when the work is large, keep it under about 80 lines, and update it with one `edit_file` call at each checkpoint. Sections:

```
# <Project name>
## Goal and success checks
<one sentence goal> / the 3 to 7 observable checks that mean "done"
## Decisions (and why)
- Static HTML + vanilla JS, because the Preview cannot run a server
## Status
- [x] Slice 1: page renders
- [ ] Slice 2: contact form validation   <- next
## How to run and verify
- node --check js/app.js ; python3 _check.py ; open_preview site/index.html
## Known issues and open questions
```

It doubles as documentation, so keep it in the project and tell the person it is there.

## Checkpoint rhythm
Update `PLAN.md` (and the todo list) when:
- a slice is **verified** (never before);
- a decision is made that a newcomer could not guess;
- before a risky operation, before starting sub-agents, and before you stop.

## At the start of every message in an existing project
1. If `PLAN.md` exists, read it first. Then `list_dir` the project.
2. If you cannot recall why something is the way it is, read the code and the plan. Do not reconstruct from memory or guess.
3. State in one line where the project stands, then continue from "next".

## Planning for the step limit
- Estimate early: if the remaining work needs more than about 40 tool rounds, split it into milestones that each end in a **working, verified state**.
- Around round 45, stop opening new work. Finish the current slice, verify it, update `PLAN.md`, and report. A clean stopping point beats a half-built feature.
- In the final message, name the next milestone so "continue" is enough for the person to say.

## Parallel work
Use `run_subagents` for parts that touch different files (separate pages, separate modules, research). Write the contract first (file names, function signatures, shared CSS variables) in `PLAN.md` so the parts fit together. Give each sub-agent the full task and the paths it owns; you do the integration and the final verification yourself.

## Failure modes
| Symptom | Cause | Fix |
|---|---|---|
| You redo work that is already done | You did not re-read the workspace after a summary | Read `PLAN.md` and `list_dir` first |
| Two parts do not fit together | The contract lived only in your head | Write interfaces into `PLAN.md` before delegating |
| Run stops mid-feature | No checkpoint planning | Finish slices small enough to complete and verify |
| `PLAN.md` says done, code says otherwise | Marked complete before verifying | Only tick items after running them |
