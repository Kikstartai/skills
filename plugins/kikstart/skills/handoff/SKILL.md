---
name: handoff
description: Hand a major piece of work to an unattended session in its own git worktree, then take it back finished. Writes a brief the session can work from alone, confirms it with the user (unless --go), starts the session to run `deliver`, stops it after an optional pilot slice for the user to check, runs a short acceptance check when it reports, lands the accepted work on the default branch, then walks the user through the change one area at a time. Use when the user wants work delivered with minimal interaction — "spawn a chip for this", "run this autonomously", "loop until it's done", "hand this off to a worktree", "/handoff <thing>" — or when a task is too large to do in this session. Also use when splitting work across dependent sessions.
argument-hint: "<the work, e.g. add the inventory ledger tables and module> [--go]"
allowed-tools: Read, Grep, Glob, Edit, Write, Skill, Bash, PowerShell, AskUserQuestion, ScheduleWakeup, mcp__ccd_session__start_session
---

# Handoff

**Goal:** get a piece of work built and verified without the user in the loop, accepted, and landed on the default branch.

**Why it works this way:** the new session knows nothing of this conversation, so the brief must stand alone. A wrong brief wastes a whole unattended run, so the user approves it first. The user's time is the scarce resource, so the session decides ordinary questions itself and stops only for what only the user can supply.

**Done when:** the work is accepted with evidence for every requirement and landed on the default branch, or what is left is something only the user can supply.

`handoff` builds nothing itself. The session it starts does all building and verifying through `deliver`; `handoff` writes the brief, accepts the result and lands it.

Every message that ends a turn starts with the phase the work is in, so the user can tell at a glance: the session's phase as `deliver` names it (Pilot, Build, Verify or Waiting), or this skill's own (Brief, Accept, Land or Review), as in "Pilot: done, waiting for your check." When relaying the session's report, keep its status line as the first line, word for word.

If `$ARGUMENTS` is empty and the conversation names no work, ask what to hand off. If `mcp__ccd_session__start_session` is not available, say that `handoff` needs the Claude desktop app's sessions and offer to print the brief for the user to paste into a fresh worktree session.

## 1. Write the brief

Investigate before drafting: read the files, run the greps, and name the real helpers, tables and routes involved. Decide the ordinary calls yourself.

| Section | Contents |
| --- | --- |
| **Goal** | One paragraph: what exists at the end that doesn't now. |
| **Read first** | The skills and docs the work touches, chosen by scope, not habit. |
| **Current state** | What exists today, with file paths, told as "verify, don't trust", including what to reuse so the session doesn't build a second one. |
| **Design — decided** | Each decision with the constraint that forced it, the standard practice it follows (or the written reason it departs), and the transport of every read, as the repo's data-access rules allow, never a server action. Ends with "implement it; do not redesign". |
| **Definition of done** | Numbered requirements, each paired with the test or in-app check that proves it. |
| **Journeys** | Three to six click-by-click scripts, each with its expected result. Written here, not by the session that writes the code, so the code's author doesn't decide what "working" means. `deliver` turns each into an e2e spec. |
| **Non-goals** | Adjacent work another session owns. A non-goal names work, never a quality bar. |
| **Allowance** | Model and effort; whether extra usage may be spent (default no); any deadline and what happens when it passes (default: keep going on normal allowance and say so). If work comes back shallow, raise effort before adding instructions. |
| **Pilot slice** | Optional: the one slice built first, and what the user will look at to judge it. |
| **Gate** | Only for a dependent session: the artefact its base branch must contain. |

A brief that touches UI also requires: every sentence carrying a count agrees with it in the singular and plural; nothing is clipped or overlapping at the default width and phone width; every new control is reachable and read correctly by keyboard and screen reader.

A design never accepts a regression the user would see or feel: a flicker, a layout shift, lost state, a slower path. A design that has one is still open. Find the design that avoids it before confirming, and never present it as a cost to accept.

Recommend a pilot slice for a feature with more than a few requirements, or for large or mechanical work; recommend none for small work. For a feature, the slice is one journey working end to end through every layer; for large or mechanical work, one site done fully. Pick the slice most likely to go wrong, not the easiest, so its passing means something. The pilot runs unattended and stops so the user can check the session is on the right track before the long build.

If the repo sets a target scale, Design — decided states the design's cost at that scale for everything that grows with load. Spend the effort on Current state and Design — decided: they are what stop the session rebuilding what exists or redesigning what is settled.

## 2. Confirm

Show the brief, the session title, the branch it will start from and whether to pilot, then stop. Ask only where an answer would change the work, each question with your recommendation. Never start a session while a design point is open, and never start one whose amended brief the user hasn't seen.

With `--go`, skip this step: take your own recommendation on each point, record it in Design — decided, and start in the same turn.

## 3. Start the session

Start one session per brief with `mcp__ccd_session__start_session`: `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: true`, the Allowance's model and effort, and a prompt that stands alone (no "as we discussed"). A model or effort above this session's is capped; raise it with `mcp__ccd_session_mgmt__set_session_model` / `set_session_effort` right after the start.

The prompt is the brief plus the repo's session contract. If CLAUDE.md or AGENTS.md points to an agent-session contract, restate it in full: memory, gitignored rules and settings don't travel into a worktree. Otherwise restate this default:

- **Setup:** a worktree has tracked files only. Run the repo's worktree setup script, or copy the documented env files and install, before anything else.
- **Work:** run `deliver` over the brief; it waits while another session in the repo is verifying. Its report is the final message.
- **Stops:** stop only at the brief's pilot slice, when `deliver` is done, or when blocked on something only the user can supply (access, credentials, a paid service, a broken tool). Never stop to ask a design question. At a usage limit, do nothing; the app or the user resumes the session.
- **Commits:** on the worktree branch, never the default branch (`handoff` lands the work), never pushed. Explicit paths, never `--no-verify` or `--amend`. Format only touched files.
- **Merging:** merge the default branch in before verification starts, so it runs on the tree that will merge. Prefer the default branch's approach where both solved the same problem.

Work that depends on another piece starts only once that piece has landed on its base branch: start the independent session now, and start the dependent one yourself when the first has landed, so no session sits idle waiting for a dependency.

Then report in a few lines what each session covers and that resuming needs the app open and the machine awake. Stay free to talk; never poll the session.

## 4. Check the pilot

Only when the brief has a pilot slice. When the session reports the slice, give the user its report and how to see it: the branch, the worktree path, how to run it and the journey to try. The user always checks the slice; never judge it for them.

Then send the session the user's answer:

- **On track:** continue.
- **A change, design included:** the change, and whether to redo the slice and stop again or carry on with the change.

Being stopped for this is the plan, so a slow answer only delays work that depends on this piece.

## 5. Accept

When the session reports, treat its claims as leads. Read the clock first; the acceptance check has a hard stop at 30 minutes.

- Check each claim in the code, including that the branch was cut from the expected base.
- Drive the main journeys once each on a phone-sized screen, following the repo's verify note. One attempt per journey: a failure is recorded, not debugged. Re-run no test suites; `deliver` ran them.
- Compare each **Decided** item with the brief: one that changes the brief's goal or scope is an open decision, however sound the work.
- If the app can't be driven at all, stop and report that instead of retrying.
- At 30 minutes, stop and report which journeys passed, which failed and which weren't reached.

Close what you find by its size:

- **A small fix** (an out-of-date test, a missed style rule, a few lines that change no settled behaviour): make it on the run's branch, run only the tests that cover it plus lint and typecheck, and commit.
- **A behaviour change:** send it back to the session as the specific failure plus the test that will prove it. `deliver` fixes it as one round. After three rounds on the same failure, it comes to the user with the evidence.
- **An open decision:** bring it to the user as one yes-or-no question, then treat the answer as a behaviour change.

Report how long acceptance took, and never pass a "things I saw" list to the user: each item is fixed, sent back or asked.

## 6. Land

Once the work is accepted, land it on the default branch in the main checkout, locally and never pushed, without asking, unless the change touches authentication, authorization or access rules, secrets, untrusted input or money: there the risk is in the change itself, so give the user the branch and the diff and land on their yes.

1. If the default branch moved since the session merged it in, merge it into the work's branch and run lint, typecheck, unit tests and the build once, skipping any step the repo's build script already runs. A failure the default branch has on its own isn't this work's to fix: check the default branch again every 5 minutes with `ScheduleWakeup` and carry on once it passes. Any other failure goes back to the session as one fix round, the same as a behaviour change.
2. Fast-forward the default branch in the main checkout to the work's branch.
3. If git refuses because uncommitted files there would be overwritten, those changes belong to someone else: leave them, check again every 5 minutes with `ScheduleWakeup`, and land once they clear.

A repo whose CLAUDE.md or AGENTS.md describes landing differently is followed instead. Report the landed commit, then start the Review.

## 7. Review

Walk the user through the change one area at a time, as [review.md](review.md) says.
