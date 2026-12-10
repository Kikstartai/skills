# Projects migration plan: handoff/deliver from local worktrees to the cloud

Unattended work moves from desktop worktree sessions to Claude Projects cloud threads. The PC stays free, and work continues with the laptop closed.

- **Today:** `handoff` starts a desktop session in a git worktree; `deliver` builds and verifies there.
- **Target:** a project's coordinator starts cloud threads; each thread runs `deliver`.
- **Alternative:** the same coordinator starts threads on the local PC instead; see [Alternative: threads on the local PC](#alternative-threads-on-the-local-pc).

**Cost**

- No separate charge for the cloud VM.
- Tokens count against the same plan usage limits as local sessions.
- The coordinator adds its own usage on top of the threads.
- Parallel threads spend limits proportionally faster.

## Target shape

1. `handoff` writes the brief and sends it to the project as a thread's task.
2. The coordinator starts the thread, or routes the work to an existing thread in that area.
3. The thread runs `deliver` on its own branch, pushes as it goes, and opens a PR.
4. CI runs on the PR; the thread fixes CI failures and review comments.
5. `handoff` accepts the PR against the brief and merges it.

## Where rules live

| Where | What |
|---|---|
| The kikstart plugin (`deliver` itself) | Rules for every project: when to stop, commit and PR rules, the verify standard, merging. The global `~/.claude/CLAUDE.md` rules, as a skill or folded into `deliver`. |
| Repo `CLAUDE.md` and the cloud environment | Repo rules, test and build commands. The environment's setup script replaces `handoff`'s Setup step. |
| Project instructions | The domain only: goal, scope, which repos, what needs a go-ahead in this project. |

Project instructions are per project, so a rule that applies everywhere goes in the plugin, which every cloud thread loads once it is enabled on claude.ai.

## Steps by category

### Skills

- [ ] Update `handoff`: write the brief, send it to the project, accept the PR, merge it. Drop starting the session and restating the session contract.
- [ ] Update `deliver`: hold the standing contract (stops, commits, verify standard, merging); push work in progress; open a PR; drop the wait for another session to finish verifying, and the keep-alive loop; get a browser in the cloud.
- [ ] Move the global `~/.claude/CLAUDE.md` rules into the plugin; they don't reach the cloud otherwise.
- [ ] Enable the kikstart plugin on claude.ai, so cloud threads have the skills.

### Project setup

- [ ] Write project instructions for the domain only: goal, scope, repos, what needs a go-ahead.
- [ ] Set thread model and effort in Project settings; this replaces the brief's Allowance.
- [ ] Add coordinator rules: a concurrency cap; dependent work starts only after its dependency merges; lessons go to repo docs, not project memory.
- [ ] Pilot one small real task before fanning out.

### Repo and environment

- [ ] Host the repo on GitHub, with the Claude GitHub App installed and push access.
- [ ] Configure the cloud environment: a setup script (install, services such as a database), env vars and secrets, a network allowlist.
- [ ] Move `.claude/settings.json` `env`, hooks and permissions into the environment; cloud threads ignore them.
- [ ] Replace `.mcp.json` servers with claude.ai connectors.

### CI and PRs

- [ ] Make CI the independent test gate.
- [ ] Add branch protection: nothing merges without green CI.
- [ ] Let threads open PRs and auto-fix CI failures and review comments.
- [ ] Keep merging the default branch in before verify; expect conflicts between parallel PRs.
- [ ] Run CI on PRs only, or the full suite only when a PR is marked ready, so pushing work in progress doesn't re-run it.
- [ ] Optional: a preview deploy per PR, for checking journeys by hand.

**CI cost**

- GitHub Actions: free on public repos; private repos get the GitHub plan's monthly minutes, then pay per minute. E2e suites use the most minutes.
- Claude usage: each auto-fix round on a CI failure or review comment is another thread turn against plan limits; flaky CI makes it expensive.
- Preview deploys: billed by the hosting provider's plan.

### Operating

- [ ] Answer permission prompts inside the thread, not in the project conversation.
- [ ] Review work from the Overview pane's **Ready for review** and **Waiting on you** groups.

## What goes away

- **Worktrees:** each cloud thread clones into its own sandbox and branch.
- **Waiting for another session to finish verifying:** sandboxes don't share ports, a dev server or test data.
- **The stay-awake and keep-alive loop:** the project resumes threads after pauses and usage-limit resets.
- **Restating the session contract per prompt:** it lives once in the plugin.

## Alternative: threads on the local PC

The coordinator stays in the cloud; every thread works in a folder on the PC. It needs no GitHub, no GitHub Actions and no PRs: work lands by merging main in, as today, and tests run locally. Cloud threads, by contrast, need the repo on GitHub, because that is the only place they clone from and push to.

**Setup**

- [ ] Turn on **Let your phone and claude.ai start sessions here** in the desktop app, or run `claude remote-control`.
- [ ] Give each thread its own worktree: `claude remote-control --spawn worktree`, or the folder's **Worktree** option in the desktop app. Two threads in one folder overwrite each other.
- [ ] Start local threads with **Work in a local folder** (desktop app) or **Work locally** (the **+** menu); list the repo under Project settings → Environment → **Folders Claude can use without asking**.
- [ ] Keep the PC on and awake while threads run.

**What stays**

- Threads keep the local filesystem, tools, MCP servers, repo config and hooks. The locally installed plugin and global `CLAUDE.md` are expected to load; the docs don't say so outright.
- None of the cloud's Repo and environment steps apply.
- `deliver` still waits while another session in the repo is verifying, because threads share ports, the dev server and test data.

**What changes**

- [ ] `handoff` drops starting the session; the coordinator starts threads and orders dependent work. `handoff` keeps writing the brief and accepting the result.
- [ ] Pausing or archiving the project doesn't stop local threads: disconnect them from the laptop icon in the thread header.

**Cost and gain**

- Tokens only, plus the coordinator's overhead.
- Gain over today: one conversation tracking every thread, the Overview pane's review groups, steering from a phone, scheduled tasks. Building and verifying run as they do now.

## Open points to test before relying on it

- [ ] Can a cloud thread drive a browser for journeys by hand? Compare agent-browser installed by the setup script with a preview deploy per PR.
- [ ] For local threads: does a project's local thread arrive as a desktop session with the browser pane and the session tools, or as a CLI session without them? Without them, `deliver` loses journeys by hand in the in-app browser and its check for another session verifying (it then verifies straight away). This decides whether the local alternative works unchanged.
- [ ] Do `loop` and `ScheduleWakeup` behave in cloud threads? Expected unnecessary once the keep-alive loop is dropped.
- [ ] Sandbox size, concurrency caps and idle timeout are not stated in the docs; measure them on the pilot.

## Sources

- [Claude projects](https://code.claude.com/docs/en/claude-projects)
- [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)
- [Remote Control](https://code.claude.com/docs/en/remote-control)
