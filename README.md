# skills

Generic agent workflow skills and one agent, packaged as a Claude Code plugin marketplace. The skills use the standard `SKILL.md` format, so Codex, Cursor, opencode and the other agents the `skills` CLI supports can install them too.

Every skill is repo-neutral. Where a skill needs project facts (build commands, dev servers, test accounts, doc style), it reads the repo's `CLAUDE.md` or `AGENTS.md` and the docs they point to. `review-arch` also reads an optional `docs/ARCH-REVIEW.md` for the repo's conventions, checks, verification notes and ledger location.

## Plugin

### `kikstart`

| Kind | Name | What it does |
| --- | --- | --- |
| Skill | `handoff` | Hands a piece of work to an unattended worktree session and takes it back finished: writes a brief with the journeys that prove it, confirms it with you (`--go` skips that), starts the session to run `deliver`, stops it after an optional pilot slice for you to check, then runs a short acceptance check (main journeys once at phone width, 30-minute stop) lands the accepted work on the default branch, locally, then walks you through the change one area at a time. |
| Skill | `handoff-project` | The same handoff run as a thread in a Claude Project on this machine: writes and confirms the brief, asks the project to start a local thread running `deliver-project`, then accepts and lands the work and walks you through it one area at a time. The project starts, tracks and resumes the threads. |
| Skill | `deliver-project` | `deliver` for a local project thread: carries the thread rules (setup, stops, commits, merging) itself, takes the pilot answer in its thread, and relies on the project to resume it instead of a keep-alive loop. |
| Skill | `spawn` | Writes a self-contained prompt that continues the current session in a fresh one. |
| Skill | `deliver` | Takes a brief to committed, proven work with no questions: an optional pilot slice that stops for your check, then builds, then verifies once within 60 minutes (code review, security review when it applies, simplify, tests, journeys by hand at phone width), re-running only a failed step for at most three rounds. |
| Skill | `wrapup` | Reviews a session's committed work once when you run it yourself: code review, security review when it applies, simplify, then lint, typecheck, unit tests and the build, and commit. |
| Skill | `property-tests` | Reads a source file and writes the fast-check property tests it deserves, then acts on every counterexample. |
| Skill | `build` | Runs the monorepo build from the root and triages failures without changing code. |
| Skill | `review-arch` | Reviews a folder's architecture against the repo's own rules, then implements the findings in a self-paced loop, one commit each, keeping a ledger. |
| Skill | `review-doc` | Checks one doc against the code it describes and rewrites it shorter and current, in one commit. |
| Skill | `walkthrough` | Walks through how a feature works, one step at a time; `--diff` also compares the old code with the new. |
| Skill | `gist` | Three-part summary: today, what changes, what you'd notice. |
| Skill | `greenfield` | Recommends a design as if nothing were built yet. |
| Skill | `system-design` | Designs a system from a one-line prompt and renders it as one HTML architecture page. |
| Agent | `comment-sicko` | Deletes comments that don't earn their place and flags the code they excuse; never edits code. |

`deliver`, `wrapup` and `spawn` use Claude Code features (`loop`, `code-review`, `security-review`, `simplify`, `verify`). In other agents they still work as written procedures. `handoff` spawns through the Claude desktop app's sessions; without them it stops and offers to print the brief for you to paste.

### Next.js repos

For Next.js repos, also install Vercel's `nextjs@nextjs` plugin. `review-arch` verifies runtime changes with its `nextjs:next-dev-loop` skill when it is installed:

```bash
claude plugin marketplace add vercel/next.js
claude plugin install nextjs@nextjs
```

## Install in Claude Code

Add the marketplace and install at user scope, so every repo gets the plugin:

```bash
claude plugin marketplace add Kikstartai/skills
claude plugin install kikstart@kikstart --scope user
```

Or inside a session:

```text
/plugin marketplace add Kikstartai/skills
/plugin install kikstart@kikstart
```

Plugin skills are namespaced: `/kikstart:handoff`, `/kikstart:wrapup`, `/kikstart:build`.

## Updating

Releasing a change:

1. Bump `version` in `plugins/kikstart/.claude-plugin/plugin.json` and the matching `version` in `.claude-plugin/marketplace.json`. Installs are pinned to the version, so a push without a bump reaches nobody.
2. Run `claude plugin validate . --strict`, commit and push to `main`.

Picking it up, then restart Claude Code:

```bash
claude plugin marketplace update kikstart
claude plugin update kikstart@kikstart
```

Inside a session, `/plugin` opens the same marketplace and update options.

## Install with the skills CLI

For Codex, Cursor, opencode and other agents:

```bash
npx skills add Kikstartai/skills
```

Pick skills with `--skill`, for example `npx skills add Kikstartai/skills --skill gist --skill greenfield`. List them with `npx skills add Kikstartai/skills --list`. The CLI finds the skills through `skills.sh.json`. The `comment-sicko` agent is Claude Code only.

## Layout

```text
.claude-plugin/marketplace.json
plugins/
  kikstart/
    .claude-plugin/plugin.json
    skills/<name>/SKILL.md
    agents/comment-sicko.md
skills.sh.json
```

Check the manifests with `claude plugin validate . --strict`.

## Licence

MIT. See [LICENSE](LICENSE).
