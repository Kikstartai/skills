---
name: wrapup
description: Review a session's committed work once and fix what it finds — code review (bugs and size), security review when the change touches security, simplify, quick checks, commit
argument-hint: "[optional rev range, e.g. HEAD~4..HEAD]"
---

# Wrapup

**Goal:** review the changes this session committed, in one pass, fix what the review finds, and commit the fixes.

**Why it works this way:** reviewing finished work once costs less and sees more than reviewing as code is written. One reviewer covers bugs and size, because stacked reviewers repeat each other. The security review runs only when the change touches security, because on other changes it mostly reports old issues outside the change.

**Done when:** every finding is fixed, dropped with a one-line reason, or listed, and the fixes are committed.

`wrapup` runs no build, no test suites and no app checks: those belong to `deliver`'s verification. It starts no loop of its own; run from `deliver`, it runs inside deliver's loop.

**Scope:** `$ARGUMENTS` if given, a rev range or base ref; otherwise the commits this session made on the current branch, derived from the transcript as `<first commit this session>^..HEAD`. If no commit was made, say so and stop. When `deliver` runs it after a fix, the range is the fix's commits only, never the whole run again. Review `git diff <range>` and `git log <range>`, never the uncommitted tree: uncommitted files may belong to another session.

Read the repo's CLAUDE.md or AGENTS.md first for its quick checks and commit rules.

## Review, in this order

1. **Code review.** In a subagent, because the session that wrote the code defends it. Have it run the `code-review` skill over `<range>` and also weigh the size against what the change was for (the brief when run from `deliver`, otherwise the commit messages): code the brief doesn't need, caches or memoising with no measurement behind them, and types, helpers or components used once. It changes no file and returns findings with file and line.
2. **Security review.** Only when the range touches authentication, authorization or access rules, secrets, untrusted input, or money; otherwise say it was skipped and why. In a subagent running the `security-review` skill over `<range>`, changing no file.
3. **Simplify.** Here, last, because it rewrites code and would invalidate what the reviews read. Drop any rewrite that adds net source lines unless it fixes a real defect.

Run the review skills in subagents, never through the Skill tool here: each arrives ending "reply with only the report", which would end this turn.

Act on every finding that is a real defect or a real simplification. An older bug in the lines the range touched is fixed; any other older bug is listed, not fixed. When two findings pull opposite ways, find the fix that satisfies both. A finding whose fix is a design decision is yours to decide when run from `deliver` (report it under deliver's **Decided**); run alone, ask the user and finish everything else meanwhile.

## Then

Run the quick checks once over the fixes (lint, typecheck for every workspace they reach, unit tests), and commit: new commits on the current branch, single-line subjects, `git commit -m "…" -- <explicit paths>` listing only files this review changed, split by concern. Format only touched files. Never amend, rebase, `--no-verify` or push.

## Report

Per stage, what changed and its commit subject, or why it was skipped; then the older bugs listed; then **Blocked on me**, or "nothing".
