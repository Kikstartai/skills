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
- **Only the requirements bind**: what the users and the application need, and the target scale. Everything else is open: the framework, the runtime, the vendors, the package layout and every rule in CLAUDE.md or AGENTS.md.
- **A written reason is a requirement until refuted.** Where the repo's docs state why something is the way it is (a decisions section, a rule with its reason), read it. Re-examine it from scratch like everything else, but an item that goes against it must name that reason and say why it no longer holds; one that cannot is dropped. A structure with no written reason gets no protection.
- **Size it for the target scale.** If the repo's CLAUDE.md or AGENTS.md names one, use it; otherwise state the scale you assumed. A target that does not hold at that scale is not the recommendation.
- **Check every claim.** Each statement about how things work today is confirmed in the code before it is written. One you cannot confirm is left out.
- **Standard first.** Judge the design and architecture against the established practice for this kind of system: the framework's and vendors' own documented guidance, and how well-known projects of the same kind are built. The target uses the standard approach unless a written requirement rules it out, and every item it recommends is itself standard practice; name the practice and its source (the doc, the project). A clever or unusual fix is not the recommendation.
- **The code must agree with itself.** Two places that decide the same thing can disagree, and a test that catches the disagreement does not remove it. Treat such a duplication as a correctness problem, not tidiness.

## The bar

An item qualifies only if its problem is one of these: users see something wrong or missing; two parts of the code can give different answers; it does not hold at the target scale; it departs from the standard practice for this kind of system with no written reason; or the person maintaining it has to make the same change in more than one place. Tidiness, naming and taste alone do not qualify.

List every item that clears the bar and none that does not; the bar sets the length, not a count. If nothing clears it, the answer is one sentence: "Nothing worth changing: the current design is the greenfield design." That is a normal answer, not a failure.

## Answer

Each item is exactly this, and nothing else:

1. **Problem:** one or two plain sentences: what goes wrong today, and for whom.

   **Fix:** one or two plain sentences: what we do about it, and how big the gain is.

- Plain words a newcomer understands. No code names, file paths or coined terms in either sentence.
- One problem per item; two concerns are two items.
- The problem names the concrete case (a filter, a screen, a call), never a category ("the seams", "the data path").
- The fix says what is built, deleted or moved, not how it is wired, and names the standard practice it follows and where it is documented.
- Largest gain first.

Nothing else: no heading, no preamble, no scale line, no migration plan, no effort estimate, no closing offer to implement it.
