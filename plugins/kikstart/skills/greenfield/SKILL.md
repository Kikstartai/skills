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

**1. Change X to Y, so Z.** _(users notice / cleanup)_
Then at most two short lines: what it is today, in the names the code uses (the function, the prop, the package), and the existing rule it breaks if any, with why that rule no longer holds.

- The bold line is one sentence and one change. Two concerns are two items, never one.
- Concrete: name the real thing. Never "the data path", "the seams", "the layer".
- Mark each item **users notice** or **cleanup**. A cleanup says what it removes.
- If the application's own code changes, show its call before and after, one line each; otherwise say "no change for the application".
- Close with one line: what the target does at the target scale, or "no change at scale".

Nothing else: no heading, no preamble, no migration plan, no sequencing, no effort estimate, no file-by-file inventory, no closing offer to implement it.

If the current design already is the greenfield design, say that in one sentence and stop.
