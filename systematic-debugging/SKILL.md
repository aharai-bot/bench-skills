---
name: systematic-debugging
description: Use when investigating a bug, error, crash, failing test or unexpected behavior. Enforces reproduce-first, evidence-driven debugging: triage, one hypothesis at a time, a failed-approach ledger, and a hard stop after repeated failures.
metadata:
  scope: "runtime"
  kinds: "bug"
  priority: "9"
---

# Systematic Debugging

A fix applied to an undiagnosed problem is a guess, and guesses compound: each one changes the system and hides the real cause. Debug like a scientist: observe, hypothesize, test, and only then change code.

## 1. Triage (one minute)
Classify the failure before touching anything.
- **Deterministic** (fails every time): go to step 2.
- **Intermittent**: suspect timing, shared state, ordering, randomness, caching. Make it reproducible first (loop it 20 times, fix the seed, add timestamped logging).
- **Environment-specific** ("worked yesterday", "works on my machine"): diff the environments: versions, working directory, env vars, installed packages, permissions, data. Check `git log` and `git diff` for what changed.
- **Not a bug**: the code does what it says and the expectation is wrong. Say so with evidence and ask what behavior they want.

## 2. Reproduce
Find the smallest script, command or request that shows the failure, run it, and watch it fail. Save it (`repro.py`); it becomes the regression test. **No repro, no fix.** If you cannot reproduce, say so, list what you tried, and ask for the missing input (exact steps, full error text, sample data).

## 3. Read the evidence, all of it
Quote the exact error text. Read the whole traceback bottom to top: the last frame in your code is usually where to look first. Read the failing code path end to end, including callers. Inspect real state (print or log values, `ls`, `cat` the config, run the query) instead of assuming it.

## 4. Narrow
Halve the search space each step: bisect by **input** (shrink the data until the failure disappears), by **code** (stub out half), by **history** (`git bisect`, or check out an earlier version), or by **layer** (is the input to this function already wrong?). Always check one layer up and one layer down from where you think the bug is.

## 5. One hypothesis at a time
Write it as: "I think **X** because **Y**. If true, **Z** will show when I do **W**; if I am wrong I will see **V**." Run exactly W, and change one thing per experiment. Resemblance to a known failure ("looks like the usual CORS issue") is a hypothesis, not a diagnosis, especially before any state-changing action such as a restart, delete or config edit.

## 6. Keep a ledger, never retry blindly
After every failed attempt note one line: *tried, expected, observed, ruled out*. Never repeat a failed command or edit unchanged. Re-running the same thing hoping for a different result is the signal that you are guessing.

## 7. Fix the cause, minimally
Make the smallest change that addresses the root cause, at the level where the cause lives (upstream data or a caller if that is where it is). A downstream patch is acceptable only as a labeled bridge with its debt stated. Do not wrap the failure in try/except or add a retry unless that is the actual cause. Do not refactor while debugging.

## 8. Prove it
Re-run the repro: it must now pass. Keep a regression test that fails without your fix (revert the fix once to see it fail, if cheap). Run the neighboring tests. Remove debug output, scratch files and the ledger.

## Hard limits
- **After 2 failed fixes**, stop fixing and re-diagnose from scratch: re-read the original error, question your framing, shrink the repro. For large problems give the evidence (not your theory) to a fresh sub-agent.
- **After 3 failed hypotheses on the same bug**, stop. Summarize the evidence, what is ruled out, and your best suspicion, then `ask_user`.
- Never write "fixed" without the repro passing.

## Report
**Root cause** (one sentence: "X happens because Y does Z") / **Evidence** (the output that shows it) / **The change** / **Verified by** (what you ran and what it printed) / **Risks or not fixed**.

See also `root-cause-first` for the failed-approach ledger in more detail.
