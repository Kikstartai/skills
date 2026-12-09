---
name: wrapup
description: Autonomous end-of-session review chain — code review, security review, size review, simplify, fast checks, commit
argument-hint: "[optional rev range, e.g. HEAD~4..HEAD]"
---

Run the end-of-session review chain over this session's commits, unattended, strictly in this order. Do not reorder, do not run them in parallel, and do not skip a step because the previous one was clean.

The running app and the slow suites (e2e, database tests, benchmarks, the build) are `deliver`'s job, not this chain's; run alone, wrapup is a code review and tidy only.

Scope: `$ARGUMENTS` if given — a rev range or a base ref — otherwise the commits this session made on the current branch. Derive that range from the session transcript: the first commit you made this session is the tip's ancestor, so the range is `<that commit>^..HEAD`. If no commit was made this session, say so in one line and stop.

**Ignore the uncommitted working diff.** Review `git diff <range>` and `git log <range>`, never `git status` or a bare `git diff`. Uncommitted files may belong to another concurrent session — leave them alone, and exclude any file whose only changes in the range are already superseded by uncommitted edits you did not make.

Read the repo's CLAUDE.md or AGENTS.md first: it names the fast checks and commit conventions this chain uses.

## Loop

Run as a self-paced loop: invoke the `loop` skill with **no interval**, so the chain continues without waiting for me, and keep a 1200-second `ScheduleWakeup` fallback set at each stage so a turn that ends early resumes. Run from `deliver`, the chain joins deliver's loop and starts none of its own. Minimise questions — you have authority to decide which findings to act on, to apply the fixes, and to commit. End the loop when stage 5 has committed and nothing closable is left, or when genuinely blocked on something only I can supply; in that case commit what is finished, state the block in one line, and stop.

## Stages

1. **Code review** — bug-hunting first. Run the `code-review` skill in a subagent (below) against the session's commit range (`git diff <range>`) rather than a pull request, and report findings here instead of posting them anywhere.
2. **Security review** — run the `security-review` skill in a subagent (below) over the same range. It can still change design, so it must land before polish.
3. **Size** — in a subagent (below), weigh the range against what it was for: the brief when run from `deliver`, otherwise the commit messages. Give it the brief and `git diff --stat <range>`. It works out the smallest source change that meets the brief, compares that with the range, and flags in the feature's source: code the brief doesn't need, caches or memoising with no measurement behind them, and types, helpers or components used once. Tests and refactor commits are out of its scope. No other stage asks whether the whole change is the right size, so this one must run even when the earlier stages were clean.
4. **Simplify** — invoke the `simplify` skill last, over the same range. It applies rewrites, so running it earlier would invalidate what the first three reviewed. Drop any of its rewrites that adds net source lines unless it fixes a real defect; a cache or memo needs a measured reason.
5. **Commit** — commit the fixes the earlier stages produced.

Each of stages 1–4 is: review → act on the findings → fast checks → report in a few lines → next stage. Act on every finding that is a real defect or a real simplification, including one that predates the range; drop the rest with a one-line reason rather than asking. When two stages pull opposite ways, fix it so both are satisfied. A trade-off you would flag in your own design is a finding too: build the better design. Escalate to me only a finding whose fix is a design decision I have not already settled — and while waiting, finish everything that does not depend on the answer. Run from `deliver`, decide that one too and report it under deliver's **Decided**: `deliver` takes no design question back.

**Stages 1–3 run in a subagent.** Stage 3 has no skill: give its subagent the stage's text, the brief and `<range>`, tell it to change no file, and have it return findings with file and line. It runs apart because this session wrote the code and will defend its size. Stages 1 and 2 never go through the Skill tool in this session: both skills arrive as a fresh instruction that ends "reply with only the report", which ends this session's turn and stops the chain. Spawn one general-purpose subagent per stage with the Agent tool, in the foreground, telling it to invoke that skill over `<range>`, report findings without posting them anywhere, change no file, and return the report as its final message. Tell it also to list, marked as already there, any bug or security issue it noticed in the files the range touches that the skill's own scope leaves out; those are findings like any other. Its report comes back as a tool result; act on it here. Simplify stays in this session, since it applies rewrites.

Any other stage instruction about the final reply governs that stage's report, not the turn: print the report, then go straight on to the next stage. The chain ends only after stage 5.

## Fast checks

**Mandatory and unbudgeted**, after each stage that changed a file: lint, typecheck for every workspace the change can reach, and the unit tests, as the repo's CLAUDE.md or AGENTS.md names them (falling back to `package.json`).

## Commit

Commit the fixes as new commits on the current branch; never amend or rebase a commit already in the range. Single-line subjects. Atomic `git commit -m "…" -- <explicit file paths>`, listing only files you changed in this chain, so a concurrent session's uncommitted work is never swept in; never `git commit -- <directory>`, and watch untracked files and `git mv` traps. Split into separate commits where the fixes span unrelated concerns. Format only the files you touched; never a repo-wide format. Never `--no-verify`. Never push.

Make every fix on the session's own branch or worktree, never in a checkout another session is using. If a file you need holds someone else's uncommitted work, fix it in your isolated worktree and merge once theirs lands; never defer it as a follow-up. Every finding ends fixed, dropped with a one-line reason, or listed under **Blocked on me**.

## Report

The conclusion, not the search: per stage, what changed and its commit subject, then **Blocked on me** (or "nothing").
