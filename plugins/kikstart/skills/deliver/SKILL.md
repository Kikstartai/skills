---
name: deliver
description: Take an approved feature brief (goal, requirements with their proof, journeys) to committed, proven work, unattended and without questions — build, then verify once when finished (code review, security review when the change touches security, simplify, tests, journeys by hand at phone width) within 60 minutes, fixing failures narrowly. Use when handed a brief to deliver unattended, "deliver this", "/deliver <brief>", or as the work of a handoff session.
argument-hint: "<the brief, or a path naming one>"
---

# Deliver

**Goal:** turn an approved brief into committed work with evidence for every requirement.

**Why it works this way:** the brief has already settled the design and the user isn't there to answer questions, so ordinary judgment calls, design choices included, are yours; report each under **Decided**. Verification runs once, on finished work, because testing between edits repeats work on code that is still changing, and a failure re-runs only the step that failed, because re-running everything after each fix is where unattended runs lose their hours.

**Done when:** every requirement has its evidence, every journey passes as a spec and by hand, the build is green and the work is committed. Otherwise, what is left is listed under **Blocked on me** or **Unverified**.

Input: a brief in the conversation or named by `$ARGUMENTS`. Read the repo's CLAUDE.md or AGENTS.md first for how to run its tests and build, and its commit rules; where it names no commands, use the `package.json` scripts.

## Build

If the brief has no journeys, write three to six click-by-click scripts with expected results from its requirements, and commit them before writing any code, so the code's author doesn't decide afterwards what "working" means.

Implement the brief. Turn each journey into an e2e spec that follows its script exactly, using only real clicks, typing and key presses: no shortcut the script doesn't name, no state set from code, no step skipped, no expected result changed to make it pass. The specs are committed and stay in the suite.

Commit as you go, one commit per coherent piece, so verification reviews the run's commits. Nothing is verified between edits; judge your own work as you go. Building has no time limit.

## Verify once, when the work is finished

Verification runs from the start of the code review to the last journey by hand, and stops at 60 minutes. Read the clock when it starts and record each step's time. At 60 minutes, stop and report what passed, what failed and what didn't run under **Blocked on me**.

Run these once, in this order, because the reviews change code:

1. **Code review**, in a subagent: have it run the `code-review` skill over this run's range and also weigh the size against the brief: code the brief doesn't need, caches or memoising with no measurement behind them, and types, helpers or components used once. It changes no file and returns findings with file and line.
2. **Security review**, in a subagent running the `security-review` skill over the range, changing no file, only when the change touches authentication, authorization or access rules, secrets, untrusted input or money. Otherwise record that it was skipped and why.
3. **Simplify**, here, last of the reviews, because it rewrites code. Drop any rewrite that adds net source lines unless it fixes a real defect.
4. **Tests.** Every time: lint, typecheck, unit tests, the build, and the brief's journey specs. When the change reaches their area: each of the repo's other suites (database tests, the full e2e suite and so on), chosen by the paths the change touched. Each runs once; a suite skipped needs a one-line reason tied to the diff.
5. **Journeys by hand** on a phone-sized screen, through the project's verify note (`.claude/skills/verify` or what CLAUDE.md/AGENTS.md names), in the in-app browser (`mcp__Claude_Browser__*`), or agent-browser outside the desktop app. Read every message on screen: text clipped, cut mid-word or overlapping, or a sentence that disagrees with its count, is a failure.

The reviews run in subagents for two reasons: the session that wrote the code defends it, and a review skill run through the Skill tool here ends with "reply with only the report", which would end this turn. Act here on every finding that is a real defect or a real simplification; when two findings pull opposite ways, find the fix that satisfies both.

## When a step fails

- **A code failure:** fix it, then re-run only the failed step; the fix gets a code review of its own diff only, never the whole chain again. Each failing step gets at most three rounds; after the third, it goes under **Blocked on me** with the evidence.
- **An environment failure** (a busy port, out of memory, a rate limit, a service down): fix the environment and retry once. It doesn't count as a round. If it fails again, it goes under **Blocked on me** as an environment problem.
- **A flaky test** (fails, then passes on its one unchanged rerun): record it under Test health. Never retry it again or work around it.

Rework sent after the report is a fix of the same kind: the specific failure, fixed and re-checked narrowly.

## Findings

A real defect in this run's work is fixed. An older bug in the lines this run touched is fixed too. Any other older bug or security issue you notice is listed under **Old bugs** with its file, not fixed. A choice between designs the brief can't settle is yours: pick the one the repo's rules favour and report it under **Decided**.

## Commit rules

Commit during the build and commit each verification fix as it is made, using the repo's commit rules: new commits, single-line subjects, explicit file paths, only files this run changed. A refactor goes in its own commit whose subject says so. Never amend, never `--no-verify`, never push. The final commit's body records each verification step's time and any reruns, so the numbers outlive the session.

## Staying alive

Run as a self-paced loop: invoke the `loop` skill with no interval, and keep one 1200-second `ScheduleWakeup` fallback set while the run is unattended. On a wakeup, find where the run stands from `git log`, the tree and the transcript, and carry on; never restart a finished step. Don't end the turn after a nested skill's report or while a suite runs in the background. Stop the loop only with the final report, or when blocked.

## Report

These headings and nothing else:

- **Journeys** — each journey → its spec and the result of driving it by hand.
- **Evidence** — each requirement → the test or check that proves it.
- **Test health** — suites run with their times, suites skipped with their reasons, flaky tests with their files.
- **Timings** — each verification step's time, reruns and their causes, and the 60-minute limit.
- **Unverified** — each requirement not proven, with what was tried, or "nothing".
- **Decided** — each call the brief left open and what you chose, or "nothing".
- **Old bugs** — each with its file, or "nothing".
- **Changed** — one line per commit subject, then the size: lines added and removed for source, tests, docs and refactors.
- **Blocked on me** — or "nothing".
