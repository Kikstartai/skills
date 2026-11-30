---
name: walkthrough
description: Step-by-step walkthrough of a feature — how it works, one step at a time, linked; --diff also compares the old code with the new
argument-hint: "[feature] [--diff]"
---

Walk me through the feature: $ARGUMENTS

Rules:
- Concise and high-level. No background, no history lecture.
- One step at a time. Present one step, then stop and wait for me to say "next".
- For each step, show the code at a conceptual level: a short description plus at most a few lines of key code, not whole files.
- Link the code as `path:line` so I can find it in the files.
- Explain the code as it is now. Compare it with the old code only when the arguments include `--diff`.

Process:
1. Find the code that implements the feature by reading the current files; `git log` helps locate them. If the feature is ambiguous or matches nothing, ask one question.
2. List the steps in order (3–8 max), one line each, so I can see the route.
3. Present Step 1 only, in this shape:

### Step N: <title>
<what this step does> — `path:line`

Then ask: "Next?"

With `--diff`:
- In step 1 of the process, also find the feature's change set: `git log` / `git diff` over the files that implement it. If there is none, say so and ask one question.
- Each step takes this shape instead:

### Step N: <title>
- **Old:** <conceptual description> — `path:line`
- **New:** <conceptual description> — `path:line`
