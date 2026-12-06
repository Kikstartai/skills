---
name: greenfield
description: Recommend the design as if the project were greenfield — churn is not a constraint
argument-hint: "<what to redesign, e.g. the storefront module, the settings layer, this file>"
---

Recommend how `$ARGUMENTS` should be designed if this project were greenfield.

If `$ARGUMENTS` is empty, take the subject of the current discussion.

Read what exists first — you are recommending a target, not guessing at one. Then answer as if nothing is built yet.

- **Churn is not a constraint.** Rewrites, renames, deleted modules, moved folders, changed public surfaces, a different data shape — all in scope. Never weigh "how much would this touch", "this is a big refactor", or "we could do it incrementally" into the recommendation.
- **Existing structure carries no authority.** A shape that only exists because it was built that way is not an argument. Sunk cost, familiarity and "the rest of the repo does it" do not survive this question.
- **Only the requirements bind**: what the users and the application need, and the target scale. Everything else is open: the framework, the runtime, the vendors, the package layout and every rule in CLAUDE.md or AGENTS.md. A structure that exists for a stated requirement (a second framework, a second data source, a separate install) is that requirement, not churn: keep it unless the requirement itself is gone.
- **Size it for the target scale.** If the repo's CLAUDE.md or AGENTS.md names one, use it; otherwise state the scale you assumed. Name what in the target grows with load and its cost there, in time and in money; a target that does not hold at that scale is not the recommendation.
- **Check every claim.** Each statement about how things work today is confirmed in the code before it is written. One you cannot confirm is left out.
- **Take a position.** One recommendation per change, not a menu. Where a genuine fork exists, name both in half a line and pick one.

## Answer

One change per item, largest gain first, at most five, each accepted or rejected on its own:

**1. Do X, so Z.** _(users notice / cleanup)_
**Today:** one plain sentence on what goes wrong or is written twice, with one concrete example.
**Before / after:** one line each.

- The bold line says what to build, delete or move, in words a newcomer to the repo understands. One sentence, one change; two concerns are two items.
- Plain words first. A code name goes in brackets after the plain words, never in their place. Never a coined term ("a condition tree", "the seams", "the layer") without saying in the same sentence what it concretely is.
- The example is a real case from the code: a filter, a screen, a call, not a category.
- Before / after shows the application's call when it changes. Otherwise it shows what a user sees or what a maintainer writes, so every item has one.
- Mark each item **users notice** or **cleanup**. A cleanup says what it removes. Name the existing rule it breaks, if any, and why that rule no longer holds.
- Test each item: could someone who has never opened the code say back what will be done? If not, rewrite it.
- Close with one line: what the target does at the target scale, or "no change at scale".

Nothing else: no heading, no preamble, no migration plan, no sequencing, no effort estimate, no file-by-file inventory, no closing offer to implement it.

If the current design already is the greenfield design, say that in one sentence and stop.
