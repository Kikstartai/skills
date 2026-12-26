---
name: deliver
description: Take an approved feature brief (goal, requirements with their proof, journeys) to committed, proven work, unattended and without questions — an optional pilot slice that stops for the user's check, then build, then verify once when finished (code review, security review when the change touches security, simplify, tests, journeys by hand at phone width) within 60 minutes, fixing failures narrowly. Use when handed a brief to deliver unattended, "deliver this", "/deliver <brief>", or as the work of a handoff session.
argument-hint: "<the brief, or a path naming one>"
---

# Deliver

**Goal:** turn an approved brief into committed work with evidence for every requirement.

**Why it works this way:** the brief has already settled the design and the user isn't there to answer questions, so ordinary judgment calls, design choices included, are yours; report each under **Decided**. Verification runs once, on finished work, because testing between edits repeats work on code that is still changing, and a failure re-runs only the step that failed, because re-running everything after each fix is where unattended runs lose their hours.

**Done when:** every requirement has its evidence, every journey passes as a spec and by hand, the build is green, the work is committed, and nothing closable in development is left. Only what needs production, a purchase or the user's hand is listed, under **Blocked on me**.

It runs in two phases, after an optional pilot, then the report:

- **Pilot**, only when the brief names a pilot slice: build that slice and stop for the user's check before the rest.
- **Build:** write the code, turn the journeys into specs, one commit per requirement. No time limit.
- **Verify:** review, tests and journeys by hand on the finished work, committing each fix. Stops at 60 minutes.

Every message that ends a turn starts with the phase name (Pilot, Build, Verify or Waiting), so whoever watches the session can tell which phase it is in; a turn that ends while background work runs names the step, as in "Verify: code review running, 14 of 60 min." Post a one-line status at three moments: when the build starts ("Build: started, N requirements."), when it ends ("Build: done, N commits. Verify: started HH:MM, stops by HH:MM.", or "Build: done, N commits. Waiting: <title> is verifying." while another session verifies first), and as the first line of the final report. A pilot posts "Pilot: started." and "Pilot: done, N commits. Waiting for your check." as the first line of its report.

Input: a brief in the conversation or named by `$ARGUMENTS`. Read the repo's CLAUDE.md or AGENTS.md first for how to run its tests and build, and its commit rules; where it names no commands, use the `package.json` scripts.

## Pilot

Only when the brief names a pilot slice. Build only that slice, turn its journey into a spec as the Build section says, and run the slice's tests and that spec. Commit, report and stop: the stop is planned in the brief, so it is not a question. The report is the status line, the slice's commits, what to look at and how to run it, its test results, and **Decided**.

On the answer, carry on:

- **Continue:** build the rest.
- **A change:** apply it. Redo the slice and stop again if told to; otherwise build the rest with the change.

## Build

If the brief has no journeys, write three to six click-by-click scripts with expected results from its requirements, and commit them before writing any code, so the code's author doesn't decide afterwards what "working" means.

Implement the brief. Turn each journey into an e2e spec that follows its script exactly, using only real clicks, typing and key presses: no shortcut the script doesn't name, no state set from code, no step skipped, no expected result changed to make it pass. The specs are committed and stay in the suite.

Commit once per requirement in the brief, when it is built, plus a separate commit for each refactor, so each commit maps to something the brief asked for and can be reverted alone, and verification reviews the run's commits. Nothing is verified between edits; judge your own work as you go. Building has no time limit.

## Verify once, when the work is finished

Before verifying, check whether another session in this repo is verifying, because sessions verifying at once collide on ports, the dev server and test data. List the sessions with `mcp__ccd_session_mgmt__list_sessions`, keep the live, working ones whose worktree or branch belongs to this repository, and read each one's latest status line with `mcp__ccd_session_mgmt__list_events` (small limit). Read only, never message them: a message interrupts their work. If one is verifying ("Verify: started" with no final report after it), post "Build: done, N commits. Waiting: <its title> is verifying." and check again in 5 minutes with `ScheduleWakeup`; otherwise start. If those tools aren't available, verify straight away. The 60-minute limit counts from when verification starts, not while waiting.

Verification runs from the start of the code review to the last journey by hand, and stops at 60 minutes. Read the clock when it starts and record each step's time. At 60 minutes, stop and report what passed, what failed and what didn't run under **Blocked on me**.

Run these once, in this order, because the reviews change code:

1. **Code review**, in a subagent: have it run the `code-review` skill over this run's range and also weigh the size against the brief: code the brief doesn't need, caches or memoising with no measurement behind them, and types, helpers or components used once. It changes no file and returns findings with file and line. It reports a repeated problem once, as the pattern with its sites, and reports no nits.

   **A big change is split**, because one reviewer misses bugs in a big change. Count the range's changed lines, added plus removed, without generated files. Above 1,500:

   - Divide the changed files by area (database, server, screens and so on) into parts of at most 1,500 changed lines, splitting a single larger file by line range. Tests go with the code they cover.
   - Start one reviewer per part, side by side, each as above but over its part only. It reads every changed line of its part, opens other files where it needs them, and returns the files it read with its findings.
   - Start one more reviewer for where the parts meet: what one part calls, stores or assumes about another. It gets the list of parts and the brief, not the findings.
   - Check the lists of files read against the range. A changed file on no list is reviewed before the step passes.
2. **Security review**, in a subagent running the `security-review` skill over the range, changing no file, only when the change touches authentication, authorization or access rules, secrets, untrusted input or money. Otherwise record that it was skipped and why.
3. **Simplify**, here, last of the reviews, because it rewrites code. Drop any rewrite that adds net source lines unless it fixes a real defect.
4. **Tests.** Every time: lint, typecheck, unit tests, the build, and the brief's journey specs. When the change reaches their area: each of the repo's other suites (database tests, the full e2e suite and so on), chosen by the paths the change touched. Skip any step the repo's build script already runs. Each runs once; a suite skipped needs a one-line reason tied to the diff.
5. **Journeys by hand** on a phone-sized screen, through the project's verify note (`.claude/skills/verify` or what CLAUDE.md/AGENTS.md names), in the in-app browser (`mcp__Claude_Browser__*`), or agent-browser outside the desktop app. Read every message on screen: text clipped, cut mid-word or overlapping, or a sentence that disagrees with its count, is a failure.

The reviews run in subagents for two reasons: the session that wrote the code defends it, and a review skill run through the Skill tool here ends with "reply with only the report", which would end this turn. Act here on every finding that is a real defect or a real simplification; when two findings pull opposite ways, find the fix that satisfies both.

## When a step fails

- **A code failure:** fix it, then re-run only the failed step; the fix gets a code review of its own diff only, never the whole chain again. Each failing step gets at most three rounds; after the third, it goes under **Blocked on me** with the evidence.
- **An environment failure** (a busy port, out of memory, a rate limit, a service down): fix the environment and retry once. It doesn't count as a round. If it fails again, it goes under **Blocked on me** as an environment problem.
- **A failure the default branch has too** (the same step fails on the default branch alone): not this run's to fix, so never fix it here. Check the default branch again every 5 minutes with `ScheduleWakeup` and re-run the step once it passes. It doesn't count as a round, and the wait doesn't count toward the 60 minutes.
- **A flaky test** (fails, then passes on its one unchanged rerun): record it under Test health. Never retry it again or work around it.

Rework sent after the report is a fix of the same kind: the specific failure, fixed and re-checked narrowly.

## Findings

A real defect in this run's work is fixed. An older bug in the lines this run touched is fixed too. Any other older bug or security issue you notice is fixed as well, in its own commit, verified, and reported under **Old bugs**. A gap that needs a new feature is not a reason to stop or to list it: check its open points in development and put one design under **Blocked on me** for approval, never a choice between options. A choice between designs the brief can't settle is yours: pick the one the repo's rules favour and report it under **Decided**.

## Commit rules

Commit once per requirement during the build, and each verification fix as it is made, using the repo's commit rules: new commits, single-line subjects, explicit file paths, only files this run changed. A refactor goes in its own commit whose subject says so. Never amend, never `--no-verify`, never push. The final commit's body records each verification step's time and any reruns on one line of its own, in this form, so runs can be compared with `git log --grep "^Verify:"`:

`Verify: <total> min — review <n>, tests <n>, journeys by hand <n>; <k> reruns (<steps rerun, or none>); limit <hit|not hit>`

For example: `Verify: 34 min — review 6, tests 18, journeys by hand 10; 1 rerun (tests); limit not hit`. The line is fixed so a later change to this skill can be judged by comparing it across runs.

## Staying alive

Run as a self-paced loop: invoke the `loop` skill with no interval, and keep one 1200-second `ScheduleWakeup` fallback set while the run is unattended. While waiting for another session to finish verifying, the 5-minute check-again wakeup replaces the fallback. On a wakeup, find where the run stands from `git log`, the tree and the transcript, and carry on; never restart a finished step. Don't end the turn after a nested skill's report or while a suite runs in the background. Stop the loop only at the pilot stop, with the final report, or when blocked.

## Report

The status line, then these headings and nothing else:

- **Build** — the number of commits and the build's duration.
- **Verify** — each step's result and time, each fix and the rerun it caused, and the 60-minute limit: within it, or what it cut off.
- **Journeys** — each journey → its spec and the result of driving it by hand.
- **Evidence** — each requirement → the test or check that proves it.
- **Test health** — suites run with their times, suites skipped with their reasons, flaky tests with their files.
- **Unverified** — each requirement that only production or the user can prove, with why, or "nothing".
- **Decided** — each call the brief left open and what you chose, or "nothing".
- **Old bugs** — each fixed, with its commit, or "nothing". There is no follow-ups or not-fixed list.
- **Changed** — one line per commit subject, then the size: lines added and removed for source, tests, docs and refactors.
- **Blocked on me** — or "nothing".

Used alone, not as the work of a handoff session, the run then ends the way `handoff` does: once the report is out and nothing is blocked, walk the user through this run's range as [review.md](../handoff/review.md) says, one area per turn, under the phase name Review. In a handoff session, leave it to `handoff`, which reviews after landing.
