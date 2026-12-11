# Sprint 6 Review

**Window:** 2026-11-28 to 2026-12-10
**Sessions reviewed:** 28 across 9 projects (Claude Code 20, Codex 8; 1,169 sessions excluded at your request)
**Active session time:** about 1.3 hours (gaps under 15 minutes)
**Not visible to this review:** All coding and main sprint work ran inside Hermes Desktop, some work ran on the Mac mini engineering team (Hermes bots), and T3 Code wrote the native macOS desktop app in Swift.

## Where the work lives

| Output | Where | Commits in window | Shared with sdmurff |
|---|---|---|---|
| Course repo (plan, specs 004 and 005, decision 010, README, AGENTS.md) | https://github.com/tyleramberry/amberryt_msb341 | 6 commits (Nov 28, Dec 3, Dec 7, Dec 10) | Yes (private, shared with `sdmurff`) |
| Switchboard (core CLI, MCP server, delegation, to-dos, inbox wake, hooks, Web UI, native SwiftUI Mac app) | https://github.com/tyleramberry/switchboard | 55 commits (Nov 28: 18, Nov 30: 1, Dec 5: 6, Dec 7: 23, Dec 9: 6, Dec 10: 1) | Yes (public) |
| Switchboard Home sync repo (memory, skills, secrets manifest) | https://github.com/tyleramberry/agent-home | 52 commits (47 automated `switchboard autopilot: sync Home` commits across Dec 5 to Dec 10; 5 manual commits listed below) | No (private) |
| Herd (Sprint 4 plugin, listed in README) | https://github.com/tyleramberry/herd | 0 commits in window | Yes (public) |
| MySI engine and connector | https://personal-bench.homeroom-app.workers.dev | 0 commits in window | Public |

Manual commits in `tyleramberry/agent-home` (not shared with `sdmurff`):
- 2026-12-03: `Sprint 6: initial sync of shared Home memory, skills, and manifest`
- 2026-12-03: `Sprint 6: add MySI benchmark ranking and distilled inbox rules`
- 2026-12-05: `Update switchboard-mysi skill to current model lineup`
- 2026-12-07: `Drop Buzz from switchboard-delegate skill`
- 2026-12-10: `f`

Switchboard itself runs locally (`switchboard ui` on localhost and the native macOS SwiftUI app in `desktop/`); it has no public hosted URL.

## When you worked

Across git history in `amberryt_msb341`, `switchboard`, and `agent-home`, commits occurred on 8 days out of 14 (Nov 28, Nov 30, Dec 3, Dec 5, Dec 7, Dec 8, Dec 9, Dec 10):

- **Nov 28:** 1 commit in `amberryt_msb341` (Sprint 6 plan); 18 commits in `switchboard` (architecture spec, delegation engine, 1Password backend, audit log, git sync, MySI integration, Hermes inbox plugin, native to-do list, integration merges, QA and overnight reports).
- **Nov 30:** 1 commit in `switchboard` (canonical red-team refresh, 10 of 10 passing).
- **Dec 3:** 1 commit in `amberryt_msb341` (README Sprint 6 status); 2 manual commits in `agent-home` (initial Home sync, MySI ranking and distilled inbox rules).
- **Dec 5:** 6 commits in `switchboard` (delegation fixes for Claude Code and Grok Bot, Hermes plugin CORS fix, MySI model lineup update, automatic memory hooks and autopilot); 3 commits in `agent-home` (1 manual, 2 autopilot).
- **Dec 7:** 3 commits in `amberryt_msb341` (decision 010 dropping Buzz, Spec 005 for daily use cases and native Mac app); 23 commits in `switchboard` (Buzz removal, Hermes plugin folder picker, native SwiftUI Mac app, morning to-do dispatch, MySI blind inbox rating, inbox-to-session wake, Cursor and T3 Code hooks, two-way skill sync, delegation and wake fixes); 13 commits in `agent-home` (1 manual, 12 autopilot).
- **Dec 8:** 44 scanned prompts across Switchboard wake test runs, `agent-home`, and T3 Code; 5 autopilot commits in `agent-home`.
- **Dec 9:** 6 commits in `switchboard` (Wave 1 Web UI polish, desktop inbox/to-do parity, native secrets manifest editor, Cmd+K palette, Wave 1 verification report); 10 autopilot commits in `agent-home`.
- **Dec 10:** 1 commit in `amberryt_msb341` (README, AGENTS.md, and Sprint 6 plan updates); 1 commit in `switchboard` (full SwiftUI desktop UI redesign); 19 commits in `agent-home` (1 manual, 18 autopilot).

The build work happened in two large pushes (Nov 28 with 18 `switchboard` commits and Dec 7 with 23 `switchboard` commits), with smaller follow-up pushes on Dec 5 and Dec 9 to Dec 10. Note that `sprint_scan.py` reported 6 active days (85 prompts) across the confirmed Claude Code and Codex directories, but 4 of those days (Oct 13, Oct 27, Oct 28, Nov 5; 39 prompts in `amberryt_msb341`) are prior-sprint transcripts whose files were touched on Dec 3. Actual in-window scanned prompts fell on 2 days: Dec 4 (2 prompts in `agent-home`) and Dec 8 (44 prompts).

## Where you got stuck

1. **Inbox-to-session wake and headless resume across Claude Code and Codex (Dec 7 to Dec 8).** Nearly all scanned in-window prompts (44 prompts on Dec 8 across 7 temporary `sbwake` test directories) and three `switchboard` fix commits (`34651e3`, `9e7904c`, `8bd3b47`) focused on making Stop hooks and headless resume work across harnesses. Prompts repeatedly checked environment variables (`CLAUDE_CODE_SESSION_ID`, `CODEX_THREAD_ID`, `CODEX_SESSION_ID`), permission modes (`default` vs `auto`), symlinked project paths, and closing-question detection when sentences had dotted filenames or trailing text. Ended with live-verified resume commands merged on Dec 7 and passing end-to-end wake tests on Dec 8.
2. **Harness-specific delegation and setup failures (Dec 5 to Dec 7).** Six fix commits in `switchboard` (`f5b0f5b`, `977d9cd`, `c837ed0`, `a0e2900`, `e786fd7`, `2ea2739`) resolved per-harness blockers: Claude Code needed `USER` and `LOGNAME` passed to reach macOS Keychain; Grok Bot had no local MCP config and changed its transcript format in version 1.7; Codex refused to run outside a git repository (`--skip-git-repo-check`) and needed auto-approved MCP tools for T3 Code; Hermes echoed the prompt and footer without `-Q`. Buzz never had a paired CLI, and you decided to drop Buzz from scope on Dec 7 (`b5f5a35`, decision 010). Ended with Hermes, Claude Code, Codex, and Grok Bot live-verified.
3. **Hermes Desktop Inbox plugin origin and folder permissions (Dec 5 to Dec 7).** The Hermes Desktop plugin loaded from a `file://` window (`Origin: null`), which Switchboard's localhost CORS checks rejected, and Hermes only grants folder access through its plugin picker. Ended with two fixes (`3592caf` allowing `Origin: null` on `/api/inbox` only, and `da57f9e` adding a "Connect Switchboard Home" picker button).

## What took the most time

In the scanned Claude Code and Codex sessions, 44 of 46 in-window prompts occurred on Dec 8 testing Switchboard's inbox-to-session wake and resume loop. Because main coding ran in Hermes Desktop, on the Mac mini engineering team, and in T3 Code, overall effort is best reflected by the commit clusters in `switchboard` (55 commits total):

- **Daily workflow upgrades, wake loop, and native SwiftUI Mac app (Dec 7 to Dec 10):** 30 commits covering inbox wake, morning to-do dispatch, Cursor and T3 Code hooks, two-way skill sync, MySI blind inbox rating, the SwiftUI macOS app, Wave 1 UI polish, and the Dec 10 UI redesign.
- **Core Sprint 6 feature build (Nov 28 and Nov 30):** 19 commits covering cross-harness delegation, native to-do list, Hermes inbox plugin, MySI integration, git sync, audit log, 1Password backend, QA verification, and red-team refresh.
- **Cross-harness delegation fixes and automatic memory hooks (Dec 5):** 6 commits.

## Builder tools you used

The counts below come from `sprint_scan.py` across the 28 confirmed Claude Code and Codex session files (including prior-sprint `amberryt_msb341` files touched on Dec 3; Hermes Desktop, Mac mini bot, and T3 Code tool usage outside those files is not visible to this scan).

| Building block | What it is | What you used this sprint |
|---|---|---|
| Skills you wrote | Custom skills you created outside the course set | not used |
| Course skills | Skills provided by the class template | `sprint-plan` (2) |
| Plugins | Skills or subagents loaded from a plugin | not used |
| Slash commands | Explicit `/command` invocations | not used |
| Hooks | Lifecycle hooks that ran or blocked actions | `SessionStart:startup` (25), `SessionStart:resume` (4); blocked: none |
| Subagents | Named custom subagents and Claude Code's built-in subagents | Named: none.<br>Built-in: none |
| Messages to other sessions | Direct messages sent to subagents or other sessions | not used |
| Plan mode | Plan tool calls and turns spent in plan mode | not used |
| Permission mode | Permission modes active across turns | `bypassPermissions` (40), `auto` (16), `default` (6), `acceptEdits` (2) |
| Permission prompts and denials | Prompts approved/declined and calls blocked by rules or safety checks | allowed by a permission rule (1), denied by a permission rule (1) |
| Where sessions ran | Surfaces where the sessions executed | non-interactive (`claude -p` or Agent SDK) (10), Claude desktop app (8), `t3-code` (1), terminal or IDE interactive (1). Codex sessions do not show these |
| Worktrees | Git worktrees created for parallel work | not used |
| Memory and instructions | Context files loaded and memory/instruction edits | Loaded: `User: CLAUDE.md` (16), `Project: CLAUDE.md` (9), `Project: AGENTS.md` (9), `User: AGENTS.md` (8), `AutoMem: MEMORY.md` (6). None edited |
| Reaching outside the repo | Service CLIs, MCP servers/connectors, and direct API calls | Service CLIs: `gh` (7). MCP servers: `mysi` (12), `ccd_turn` (12), `Claude_Browser` (5), `f1435ec5-1488-45e2-a365-f98c00ad1aeb` (4), `switchboard` (2), `mcp-registry` (2). Direct API calls: none |

Not used in the scanned Claude Code and Codex sessions this sprint: skills you wrote, plugins, slash commands, subagents, messages to other sessions, plan mode, worktrees, direct API calls, and memory edits. Codex sessions do not show these details beyond tool names.

Scan version: 2026-10-16

### Hermes Desktop and Mac mini usage (outside `sprint_scan.py`)

Because the main Sprint 6 work ran in Hermes Desktop and on the Mac mini engineering team (which `sprint_scan.py` does not read), a direct read of `~/.hermes/state.db` across the 14 Switchboard and MSB 341 Hermes sessions in the window (30 user prompts) plus `switchboard` git history shows the following builder tools were used:

| Building block | Verified usage in Hermes Desktop and Mac mini |
|---|---|
| Skills you wrote | Loaded in Hermes: `msb341-sprint-cycle` (6), `hermes-agent` (6), `hermes-genui:report` (3), `mac-mini-overnight-shift` (2), `switchboard-todo` (1), `asana-task` (1), `to-do-list` (1), `composio` (1), `product-ui-mockups` (1), `mini-ops-and-vault-sync` (1), `sundae-planner-repo` (1), `whatgotbuilt` (1). Switchboard skills authored and synced in `agent-home/skills/`: `switchboard-delegate`, `switchboard-todo`, `switchboard-mysi`, `switchboard-inbox`, `switchboard-handoff` |
| Plugins | Built and installed `switchboard-inbox` in `~/.hermes/desktop-plugins/switchboard-inbox`; used `hermes-genui` (`show_blocks` 4, `block_guide` 3) |
| Subagents | `delegate_task` (2) in local Hermes Desktop sessions; 4-bot Hermes engineering team on Mac mini coordinated via Kanban (`kanban_list` 2) across `sprint-6` and `switchboard-ui-polish` boards |
| Messages to other sessions | Cross-harness delegation via Switchboard (`delegate_send/status/result`, live runs `hermes -> codex` and `hermes -> gbot`) and inbox-to-session wake resuming Claude Code, Codex, and Hermes sessions |
| Worktrees | Parallel feature branches and worktrees used by the Mac mini bot team (`sprint6/*`, `ui-polish/*`, `a/inbox-wake` through `e/mysi-inbox`) plus 1 local `git worktree` command |
| Memory and MCP | `switchboard` MCP server (13 calls: `memory_search` 6, `memory_read` 3, `memory_write` 2, `secret_list` 2); `connectors__asana` (4 calls); automatic session capture hooks writing to `agent-home/memory/sessions/` |

## Users this sprint

No outside users this sprint.

## Learning sessions

None logged this sprint.

No `/learn` sessions were logged this sprint; the sprint's work advanced Agentic Workflow.

## Axis

**Agentic Workflow.** Most of the sprint built and debugged cross-harness agent orchestration: delegation between harnesses, SessionStart and Stop hooks for automatic memory capture, headless inbox-to-session wake loops, morning to-do dispatch to agent harnesses, two-way skill sync, and blind MySI evals inside the Inbox.

## Against your plan

**Goal was:** In two weeks, Switchboard will be a complete, all-in-one daily agent toolset for managing agents across both of my Macs, bringing together harness switching (Hermes, Claude Code, Codex, and Grokbot), cross-harness agent-to-agent delegation (with Hermes acting as chief of staff), a native Asana-style personal and agent to-do list, the decision/input inbox (including a Hermes UI plugin) with nightly distillation, a zero-exposure secret vault backed by 1Password, shared skills and shared memory synced via git between Macs, a Web UI audit log with real daily workflows migrated in, and MySI model benchmarking inside Switchboard. It will be the best version of my product this semester.

The work matches most of the goal, with one planned item dropped, one left code-only, and several additions shipped beyond the original plan:

- **Delivered and live-verified:** Harness switching across Hermes, Claude Code, Codex, and Grokbot; cross-harness delegation (`delegate_send/status/result` MCP tools and CLI, live-verified `hermes -> codex` and `hermes -> gbot`); native personal and agent to-do list (`src/todos.ts`, CLI, Web UI Tasks tab, morning dispatch); Decision Inbox, Hermes Desktop plugin, nightly distillation (`npm run distill`), and inbox-to-session wake; Mac-to-Mac git sync via private `tyleramberry/agent-home` with automatic memory hooks and autopilot; Web UI audit log (`audit.jsonl`, `/api/audit`, Activity tab); MySI inside Switchboard (`mysi_suite_list/run/rank` and blind Inbox rating); canonical red-team suite refreshed at 10 of 10 passing.
- **Dropped or unfinished from the original plan:** Buzz was dropped from scope on Dec 7 (decision 010, builder's choice). The 1Password CLI backend (`src/secrets/onepassword.ts`) was implemented and unit-tested (9 of 9 tests), but `op` CLI installation and migration of real daily keys into 1Password did not happen; macOS Keychain remained the live vault backend (`DEMO_API_TOKEN` and `OPENROUTER_API_KEY` in manifest). The 4-minute Loom demo and Canvas wrap-up submission are still pending.
- **Added beyond the original plan (recorded in `sprints/sprint-6-plan.md` on Dec 10):** Native SwiftUI macOS app (`desktop/`, Spec 005, redesigned Dec 10), automatic memory hooks and autopilot sync, Cursor and T3 Code hooks/capture, inbox-to-session wake, morning to-do dispatch, two-way skill sync, and MySI blind rating inside the Inbox.

---

## Your retro

*The builder's own answers, recorded word for word in step 7.*

**Did you hit the goal?** yes I hit the goal. The goal was to have all my agent tools across both Macs, including:
- harness switching
- cross-harness delegation
- native to-do list
- decision inbox
- a Hermes plugin
- distillation
- one-password secret vault
- Mac-to-Mac Git sync
- web UI audit log
- my SI inside Switchboard
All of which exist now. I went above that by rewriting the codebase in Swift for a desktop app and adding:
- automatic memory
- autopilot
- morning to-do dispatch
- to-a skill sync, so the home and the harness skills folders stay aligned

**Hours, your estimate:** 5-8 hours

**If the plan changed, why?** I removed Buzz as a harness for Switchboard because I actually don't really use it anymore so I didn't want to spend time connecting it. I decided to, instead of doing 1Password, just keep it on the macOS keychain to simplify things

**Actual difficulty:** The actual difficulty was probably a 3 or 4 just because getting everything to talk to each other took a bunch of iteration with agent-to-agent and running it all through one app. Also I chose to take on a new task of the Swift UI Mac app, which presented new challenges, especially with UI design, and just making sure it all fit what my vision was for and some things I'd never done before

**What will you change next sprint?** next sprint i want to get it on front of users and turn switchboard into their product, by building exactly what they want ut to be. right now it is only buult for me
