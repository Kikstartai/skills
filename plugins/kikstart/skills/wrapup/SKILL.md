---
name: wrapup
description: Review a session's committed work once and fix what it finds — code review (bugs and size), security review when the change touches security, simplify, then lint, typecheck, unit tests and the build once, and commit
argument-hint: "[optional rev range, e.g. HEAD~4..HEAD]"
---

# Wrapup

**Goal:** review the changes this session committed, in one pass, fix what the review finds, test the result once, and commit the fixes.

**Why it works this way:** reviewing finished work once costs less and sees more than reviewing as code is written. One reviewer covers bugs and size, because stacked reviewers repeat each other. The security review runs only when the change touches security, because on other changes it mostly reports old issues outside the change.

**Done when:** every finding is fixed or dropped with a one-line reason, the tests pass, the fixes are committed, and nothing closable in development is left.

**Scope:** `$ARGUMENTS` if given, a rev range or base ref; otherwise the commits this session made on the current branch, derived from the transcript as `<first commit this session>^..HEAD`. If no commit was made, say so and stop. Review `git diff <range>` and `git log <range>`, never the uncommitted tree: uncommitted files may belong to another session.

Read the repo's CLAUDE.md or AGENTS.md first for its test commands and commit rules; where it names no commands, use the `package.json` scripts.

## Review, in this order

1. **Code review.** In a subagent, because the session that wrote the code defends it. Have it run the `code-review` skill over `<range>` and also weigh the size against what the change was for (the commit messages): code the change doesn't need, caches or memoising with no measurement behind them, and types, helpers or components used once. It changes no file and returns findings with file and line. It reports a repeated problem once, as the pattern with its sites, and reports no nits.
2. **Security review.** Only when the range touches authentication, authorization or access rules, secrets, untrusted input, or money; otherwise say it was skipped and why. In a subagent running the `security-review` skill over `<range>`, changing no file.
3. **Simplify.** Here, last, because it rewrites code and would invalidate what the reviews read. Drop any rewrite that adds net source lines unless it fixes a real defect.

Run the review skills in subagents, never through the Skill tool here: each arrives ending "reply with only the report", which would end this turn.

Act on every finding that is a real defect or a real simplification. An older bug a review finds is fixed too, in its own commit. When two findings pull opposite ways, find the fix that satisfies both. A finding whose fix is a design decision goes to the user as one checked design, never a choice between options; finish everything else meanwhile.

## Then

Run lint, typecheck, unit tests and the build once over the result, skipping any step the repo's build script already runs. Commit: new commits on the current branch, single-line subjects, `git commit -m "…" -- <explicit paths>` listing only files this review changed, split by concern. Format only touched files. Never amend, rebase, `--no-verify` or push.

## Report

Per stage, what changed and its commit subject, or why it was skipped; the test results; the older bugs fixed, with their commits; then **Blocked on me** (only what needs production, a purchase or the user's hand), or "nothing". There is no follow-ups or not-fixed list.
