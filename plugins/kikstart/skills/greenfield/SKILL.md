---
name: greenfield
description: Recommend the architecture as if the project were greenfield — churn is not a constraint
argument-hint: "<what to redesign, e.g. the storefront module, the data layer, the whole repo>"
---

Recommend the architecture `$ARGUMENTS` should have if this project were greenfield.

If `$ARGUMENTS` is empty, take the subject of the current discussion.

Read what exists first — you are recommending a target, not guessing at one. Then answer as if nothing is built yet.

## Architecture only

An item is about one of these, and nothing else:

- **Structure:** what the parts are (packages, modules, services, layers) and what each owns.
- **Boundaries:** which part may depend on which, and where each decision is made. One decision made in two parts is a boundary problem.
- **Data flow:** where data is read and written, by whom, through what (browser, server, database, cache), and who enforces the limits on it.
- **Technology:** the framework, runtime, vendor, protocol or library chosen for a job.

The test is the cause. Two parts that can give different answers because each makes the same decision on its own is architecture: the decision belongs in one place. Work done in the wrong part (the browser doing what the database should) is data flow, so architecture too. One part getting its own decision wrong is a bug.

Out of scope, however real: bugs, wrong results in one feature, stale docs, missing features, naming, tidiness and test gaps. Those belong to a code review (`review-arch`, `code-review`). Leave them out entirely; do not list them under another heading.

## What is reviewed

First name the product: what the repo ships or runs for its users. Review that and only that. Examples, demos, fixtures, scripts and tooling that only exercise the product are out, unless the subject names them; leave their problems out entirely. If the repo's CLAUDE.md or AGENTS.md sets the scope of a review, use it.

## Read every part

Split the product into its parts (each package, service or top-level module), then have each part read in full: every source file, not a sample. A product small enough to read whole in one pass you read yourself. For a larger one, where you can start subagents, give each part its own reader with the same brief (the three lists below, for its part only, each claim with its file and line, and the list of files it read), and run them in parallel. Where you cannot, read the parts one at a time yourself. A part nobody read, or a reader whose file list leaves out source files, is not reviewed: read the missing files before answering.

## Survey before judging

Then merge the parts' lists, and look across them: a decision two parts both make, or work one part does that another should, only shows up there. List, from the code:

- every decision the system makes (what a filter means, what is allowed, what order results come in, what a limit is) and each part that makes it;
- every piece of work (filtering, counting, grouping, totals, writes, checks) and which part does it: browser, server or database;
- every limit and check, and whether a caller can go around it.

Judge every line of these lists. An item missed because it was never looked at is a failed answer.

Then look across the problems for a shared cause. When several share one (the same kind of decision made apart in several parts, the same work done in the wrong part), the item is that cause, and the fix is the one structural change that removes them all; name the cause in the problem sentence, with at most two of its symptoms. Never list a shared cause's symptoms as separate items.

## How to judge

- **Churn is not a constraint.** Rewrites, renames, deleted modules, moved folders, changed public surfaces — all in scope. Never weigh how much a change would touch.
- **Existing structure carries no authority.** A shape that exists only because it was built that way is not an argument.
- **Standard first.** Compare with the established architecture for this kind of system: the framework's and vendors' documented guidance, and how well-known projects of the same kind are built. Every fix is itself that standard, named with its source. An unusual or clever fix is not the recommendation.
- **A written reason holds until refuted.** Where the repo's docs state why the architecture is the way it is, an item against it must name that reason and say why it no longer holds; otherwise drop it.
- **Size it for the target scale** the repo's CLAUDE.md or AGENTS.md names, or state the scale you assumed. An architecture that does not hold there is a problem.
- **Check every claim** in the code before writing it. One you cannot confirm is left out.

An item qualifies only if the current architecture causes real harm: a security or cost exposure, one user action that makes a request per row, group or item (N+1) instead of a fixed few, a result that can differ depending on which part answers, a limit that breaks at the target scale, or a departure from the standard architecture with no written reason. List every item that qualifies and none that does not.

Then score each qualifying item by what goes wrong if it is left alone, and list only items scoring 20 or more:

- **100, architecture:** a responsibility sits in the wrong part, and fixing it moves it to another part.
- **50, issue:** visible harm today: users get wrong or different results, a security or cost exposure, a request count that grows, or a limit that breaks at the target scale.
- **20, latent:** the same rule in two places that still agree, or a fixed amount of wasted work.
- **10, polish.**

Score the harm as it is now, not as it could become. Items under 20 are left out of the answer entirely.

Once an architecture is sound, the usual answer is: "Nothing worth changing: the current architecture is the greenfield architecture." That is a normal answer, not a failure.

## Answer

Each item is exactly this, and nothing else:

1. **Problem (score):** at most 30 words: what the architecture gets wrong today, and who it hurts.

   **Fix:** at most 30 words: what the parts, boundaries or data flow become, and the name of the standard it follows. Nothing about how to get there.

   **Implementation:** at most 40 words: what gets built, what moves where and what gets deleted, in order.

- The word limits are hard limits. Cut detail to meet them; never pack it into longer sentences.
- Plain words a newcomer understands. No code names, file paths or coined terms.
- One problem per item; two concerns are two items.
- Highest score first.

Nothing else: no heading, no preamble, no scale line, no effort estimate, no closing offer to implement it. The migration lives in each item's Implementation and nowhere else.
