---
name: deliver
description: Take a defined feature brief (goal, requirements, the tests that prove them) from implementation to committed, evidenced work with no questions — implement in a loop, wrapup, every test suite, /verify in the running app, build, commit. Use when handed a brief to deliver unattended, "deliver this", "/deliver <brief>", or as the last task of a handoff session.
argument-hint: "<the brief, or a path naming one>"
---

# Deliver

Input: a brief with a **goal**, **requirements** and **the tests that prove them**, in the conversation or named by `$ARGUMENTS` (a path or a heading). Read it, then run start to end without asking anything. Ordinary judgment calls are yours, design choices included; stop only when blocked on something only I can supply (access, credentials, a paid service), and then commit what is finished and say so under **Blocked on me**. A design choice is never Blocked on me: decide it and report it under **Decided**. If the brief asks for a "for you to decide" list or hands you open questions, ignore that part: decide each one, build it, and report the choice under **Decided**.

Read the repo's CLAUDE.md or AGENTS.md first. Its **Checks** table names the suites, their commands, when each is needed and how long it takes; its commit rules decide how you commit.

## Order

0. **Journeys.** Before coding, list three to six short user journeys: step-by-step scripts of real clicks and key presses, each with the expected result. For a grid-editing feature: "click the Title cell in row 1, type Hello, press Tab, type 5, press Tab, type su, press Enter → all three values saved, the cursor on row 2". Use the brief's journeys if it gives them; otherwise write your own from the brief.
1. **Implement** as a self-paced loop: invoke the `loop` skill with no interval. After every change that touches a file, run the fast checks (lint, typecheck, unit tests). They are never skipped or time-boxed. Each journey becomes an automated browser test that uses only real input: clicks, typing and key presses. No double-click or other shortcut the journey doesn't name, and no focusing or setting state from code.
2. **`wrapup`** over the commits this run made.
3. **Tests.** On the first pass, run every suite in the Checks table. Skip one only with a written reason tied to the diff (for example "no file under `db/` or the SQL layer changed"). Run the performance check (such as `db:bench:quick`) whenever SQL, indexes, the query planner or the schema change. Record each suite's duration. On a later pass, run only the tests that cover what changed since the last green run, once each, plus the fast checks; a whole suite runs again only when the change reaches what that suite covers. Never repeat a test to prove it is flaky or stable. A test that fails and then passes on its one unchanged rerun is **flaky**: record it under Test health and do not work around it.
4. **`/verify`** — the built-in Claude Code skill — on each requirement in the running app, following the project's verify note (`.claude/skills/verify` or what CLAUDE.md/AGENTS.md names). Also drive every journey yourself, with real clicks, typing and key presses, exactly as written. Drive each one at the browser suite's width, at a narrow desktop width (about 800 px) and at phone width, and read every message it puts on screen, with one item and with several: text that is clipped, cut mid-word or overlapping, or a sentence that disagrees with its count, is a finding. Budget: about 3 minutes per requirement plus 5 per journey, with a 5-minute cap on any stuck attempt. Read the time from the shell clock at the start of each one; you have no other sense of how long it took. A requirement that runs out of time is marked **Unverified** with the path tried. A journey is never Unverified: one that fails by hand loops back to step 1 until it passes. Verification drives the running app; it never edits tests. Use the in-app browser (`mcp__Claude_Browser__*`) by default; use agent-browser only where it is absent (outside the desktop app). The project's note adds how to start its app and which pages to drive.
5. **`build`** — invoke the `build` skill. If it fails, go back to step 1 with its diagnosis.
6. **Commit** with the repo's commit rules: new commits, single-line subjects, explicit file paths, only files this run changed. Never amend, never `--no-verify`, never push. A refactor (moving or restructuring code without changing behaviour) goes in its own commit whose subject says it is a refactor, never mixed into a feature commit, so the feature's size stays readable.

A failure in step 3 or step 4 also loops back to step 1, carrying the failure as the next change to make. Every loop back runs steps 2 to 6 again: `wrapup` then covers every commit made since the last `wrapup` finished, with all five of its stages, never a partial review, and step 3 runs only the tests the new commits reach. Rework sent after the report (a reviewer's findings, a failed journey) is a new pass of the same kind: start at step 1 and run every step through 6, `wrapup` included, with step 3 scoped the same way. The run ends when every journey passes both as a test and by hand, every requirement has evidence or is marked Unverified, every finding is closed, and the build is green.

## Findings

Everything the run notices is the run's job, not a note for later. A finding is anything from the reviews, the tests, `/verify`, the build or your own reading. That includes a bug that predates the branch in a file the run touches, and a security issue anywhere you saw it, even one a review skill left out as already there.

- Each finding ends **fixed in this run** (loop back to step 1 with it), **dropped** with a one-line reason, or under **Blocked on me**. There is no fourth outcome.
- Nothing found comes back to me as a decision or a "noticed" note. Decide it, build it, and report the choice under Decided.
- A trade-off you would flag in your own design is unfinished work: build the better design. A choice between designs that the brief can't settle is yours too: pick the one the repo's rules favour, build it, and report it under Decided.
- When two reviews pull opposite ways (one asks for X, another flags X's cost), find the fix that satisfies both rather than keeping one and reporting the other.
- A flaky test is the one exception: record it under Test health and do not work around it.

## Staying alive

A turn can end before the run does: a nested skill's "reply with only the report", a long tool result, an interruption. The loop's wakeup is the safety net, so it is never optional.

- At the start of step 1 and again at the start of every later step, call `ScheduleWakeup` with `delaySeconds` 1200 and the same loop input, as the fallback heartbeat. A turn that ends early then resumes on its own.
- On any wakeup, find where the run stands from `git log`, the working tree and the transcript, say the step in one line, and carry on from it. Never restart a finished step.
- `wrapup` runs inside this loop: it does not start a loop of its own.
- Stop the loop (`ScheduleWakeup` with `stop: true`) only in the same turn as the final report, or when blocked on me.

## Report

The final message carries these headings and nothing else. Never add another, such as Found, Notes, Follow-ups or For you to decide: a finding is fixed, dropped under the heading it concerns, or Blocked on me.

- **Journeys** — each journey (saying which you wrote yourself) → its test and the result of driving it by hand.
- **Evidence** — each requirement → the test and/or verify step that proves it.
- **Test health** — the slow suites with their times; flaky tests, each with its file; suites skipped, each with its reason.
- **Browser health** — one line: which browser was used and anything it did wrong, or "no issues".
- **Unverified** — each requirement not proven, with the path tried (or "nothing").
- **Decided** — each call the brief left open, and what you chose, one line each (or "nothing").
- **Changed** — one line per commit subject, then one size line over the whole run: lines added and removed for feature source, tests, docs and refactor commits, such as `+527/−35 source, +928 tests, +45 docs, +121/−85 refactor`.
- **Blocked on me** — or "nothing".
