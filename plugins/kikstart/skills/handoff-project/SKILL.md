---
name: handoff-project
description: Hand a major piece of work to an unattended thread in a Claude Project on this machine, then take it back finished. Runs as a project thread: writes a brief a thread can work from alone, confirms it with the user (unless --go), asks the project to start a local thread that runs `deliver-project`, runs a short acceptance check when that thread reports, lands the accepted work on the default branch, then walks the user through the change one area at a time. Use inside a Claude Project when the user says "handoff <thing>", "/handoff-project <thing>", or wants work delivered by a project thread with minimal interaction.
argument-hint: "<the work, e.g. add the inventory ledger tables and module> [--go]"
allowed-tools: Read, Grep, Glob, Edit, Write, Skill, Bash, PowerShell, AskUserQuestion, ScheduleWakeup
---

# Handoff (project)

**Goal:** get a piece of work built and verified by a project thread without the user in the loop, accepted, and landed on the default branch.

**Why it works this way:** the project starts, tracks and resumes threads, so this skill only writes the brief, accepts the result and lands it. The deliver thread knows nothing of this conversation, so the brief must stand alone. A wrong brief wastes a whole unattended run, so the user approves it first.

**Done when:** the work is accepted with evidence for every requirement and landed on the default branch, or what is left is something only the user can supply.

`handoff-project` builds nothing itself. The thread the project starts does all building and verifying through `deliver-project`.

Every message that ends a turn starts with the phase the work is in, so the user can tell at a glance: the deliver thread's phase as `deliver-project` names it (Pilot, Build, Verify or Waiting), or this skill's own (Brief, Accept, Land or Review), as in "Accept: 3 of 4 journeys passed." When relaying the deliver thread's report, keep its status line as the first line, word for word.

If `$ARGUMENTS` is empty and the conversation names no work, ask what to hand off.

## 1. Write the brief

Investigate before drafting: read the files, run the greps, and name the real helpers, tables and routes involved. Decide the ordinary calls yourself.

| Section | Contents |
| --- | --- |
| **Goal** | One paragraph: what exists at the end that doesn't now. |
| **Read first** | The skills and docs the work touches, chosen by scope, not habit. |
| **Current state** | What exists today, with file paths, told as "verify, don't trust", including what to reuse so the thread doesn't build a second one. |
| **Design — decided** | Each decision with the constraint that forced it, the standard practice it follows (or the written reason it departs), and the transport of every read: a server render or a GET route, never a server action. Ends with "implement it; do not redesign". |
| **Definition of done** | Numbered requirements, each paired with the test or in-app check that proves it. |
| **Journeys** | Three to six click-by-click scripts, each with its expected result. Written here, not by the thread that writes the code, so the code's author doesn't decide what "working" means. `deliver-project` turns each into an e2e spec. |
| **Non-goals** | Adjacent work another thread owns. A non-goal names work, never a quality bar. |
| **Allowance** | Model and effort; whether extra usage may be spent (default no); any deadline and what happens when it passes (default: keep going on normal allowance and say so). If work comes back shallow, raise effort before adding instructions. |
| **Pilot slice** | Optional: the one slice built first, and what the user will look at to judge it. |
| **Gate** | Only for dependent work: the artefact its base branch must contain. |

A brief that touches UI also requires: every sentence carrying a count agrees with it in the singular and plural; nothing is clipped or overlapping at the default width and phone width; every new control is reachable and read correctly by keyboard and screen reader.

A design never accepts a regression the user would see or feel: a flicker, a layout shift, lost state, a slower path. A design that has one is still open. Find the design that avoids it before confirming, and never present it as a cost to accept.

Recommend a pilot slice for a feature with more than a few requirements, or for large or mechanical work; recommend none for small work. For a feature, the slice is one journey working end to end through every layer; for large or mechanical work, one site done fully. Pick the slice most likely to go wrong, not the easiest, so its passing means something.

If the repo sets a target scale, Design — decided states the design's cost at that scale for everything that grows with load. Spend the effort on Current state and Design — decided: they are what stop the thread rebuilding what exists or redesigning what is settled.

## 2. Confirm

Show the brief, the thread title, the branch it will start from and whether to pilot, then stop. Ask only where an answer would change the work, each question with your recommendation. Never ask for the thread while a design point is open, and never ask for one whose amended brief the user hasn't seen.

With `--go`, skip this step: take your own recommendation on each point, record it in Design — decided, and ask for the thread in the same turn.

## 3. Ask the project for the thread

End the turn with a message the project acts on, and nothing else after it:

> Start a local thread titled "<title>" in <main checkout path>, in its own git worktree, with <model> at <effort> effort. Its prompt is "run `deliver-project` over this brief" followed by the brief below, word for word. When it reports, send its report back to this thread.
>
> <the brief>

For work that depends on another piece, ask for the independent thread now and for the dependent one only once the first has landed, so no thread sits idle waiting for a dependency.

The pilot check happens in the deliver thread: the user answers it there.

## 4. Accept

When the project sends the deliver thread's report here, treat its claims as leads. Read the clock first; the acceptance check has a hard stop at 30 minutes.

- Check each claim in the code, including that the branch was cut from the expected base.
- Drive the main journeys once each on a phone-sized screen, following the repo's verify note. One attempt per journey: a failure is recorded, not debugged. Re-run no test suites; `deliver-project` ran them.
- Compare each **Decided** item with the brief: one that changes the brief's goal or scope is an open decision, however sound the work.
- If the app can't be driven at all, stop and report that instead of retrying.
- At 30 minutes, stop and report which journeys passed, which failed and which weren't reached.

Close what you find by its size:

- **A small fix** (an out-of-date test, a missed style rule, a few lines that change no settled behaviour): make it on the run's branch, run only the tests that cover it plus lint and typecheck, and commit.
- **A behaviour change:** end the turn asking the project to send the deliver thread the specific failure plus the test that will prove it. `deliver-project` fixes it as one round. After three rounds on the same failure, it comes to the user with the evidence.
- **An open decision:** bring it to the user as one yes-or-no question, then treat the answer as a behaviour change.

Report how long acceptance took, and never pass a "things I saw" list to the user: each item is fixed, sent back or asked.

## 5. Land

Once the work is accepted, land it on the default branch in the main checkout, locally and never pushed, without asking, unless the change touches authentication, authorization or access rules, secrets, untrusted input or money: there the risk is in the change itself, so give the user the branch and the diff and land on their yes.

1. If the default branch moved since the deliver thread merged it in, merge it into the work's branch and run lint, typecheck, unit tests and the build once. A failure the default branch has on its own isn't this work's to fix: check the default branch again every 5 minutes with `ScheduleWakeup` and carry on once it passes. Any other failure goes back to the deliver thread as one fix round, the same as a behaviour change.
2. Fast-forward the default branch in the main checkout to the work's branch.
3. If git refuses because uncommitted files there would be overwritten, those changes belong to someone else: leave them, check again every 5 minutes with `ScheduleWakeup`, and land once they clear.

A repo whose CLAUDE.md or AGENTS.md describes landing differently is followed instead. Report the landed commit, then start the Review.

## 6. Review

Walk the user through what changed one area at a time, so they can question the design area by area instead of reading one long report.

Pick the areas from the change, usually four to seven, ordered from the contract outward: the interface between layers first (types, function signatures), then each implementation that uses it (server wiring, client wiring, routes), then the supporting parts (stores, tests).

One area per turn; never present several at once. Each area's message, in plain words, no tables, about 6 to 12 lines:

1. A bold title, "Nth area: <name>", and one sentence on what this part is and whose side of the boundary it sits on (library or application).
2. Three to seven bullets, each naming one part with a link to the exact file and line (`[name](path:line)`) and one plain clause on what it does. No code blocks unless asked.
3. The transport of each read in the area (a server render or a GET route) and of each write.
4. One line comparing it with the reference implementation the user named, if any.
5. If a decision still open in the conversation will change this area, one line on how it lands here.

Check every fact against the code before stating it; one you can't check, say so. Never close with "shall I go on?": the user says "next" when ready. When the user questions an area, stay on it until it is settled: answer, recommend, and record any agreed change in a running list. Move on only on "next".

When the areas are done, or the user asks to build, recap the agreed changes as a numbered list and offer to hand them off as one brief.

An example area, from a filter-grid review:

> **Third area: client grids.** The grid components that show the filtered rows in the browser; application side, consuming the library's filter hook.
>
> - [OrdersGrid](apps/web/app/orders/orders-grid.tsx:14) renders the orders table from the hook's rows and columns.
> - [useOrdersFilter](apps/web/app/orders/use-orders-filter.ts:8) binds the library's `useFilteredData` to the orders columns; first rows come from the page's server render.
> - [FilterBar](apps/web/components/filter-bar.tsx:22) keeps the filter in the URL, so each change re-reads through the GET route `/api/orders`.
> - [ProductsGrid](apps/web/app/products/products-grid.tsx:11) does the same for products and shares FilterBar.
>
> Matches Kikstart's useFilteredData, except the filter lives in the URL rather than component state.
> Pending: if paging moves to the server, both grids drop their local slicing.
