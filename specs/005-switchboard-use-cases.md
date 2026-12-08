# Spec 005: Switchboard does the five daily use cases

Status: approved by Tyler 2026-12-07 ("build all these"). Code: `tyleramberry/switchboard`.
Follows Spec 004. Assessment that led here: the five use cases below were checked against
the code on 2026-12-07; none worked end to end.

## The five use cases (acceptance tests)

1. **New harness, no setup.** Open T3 Code (any of its agents: Claude, Codex, Cursor) and start
   working with my skills, memory and projects already there.
2. **Inbox drives the agents.** Prompt three harnesses, walk away, come back, clear every card in
   the Switchboard Inbox, then open the harnesses and see the work finished, without typing a
   reply in any harness.
3. **Limit-out handoff.** Work in Claude until the limit hits, switch to Hermes, and continue
   where Claude stopped, including any skill Claude wrote or edited.
4. **Benchmarking anywhere.** Run my own model benchmark from inside any harness, on real
   models, and rate it blind.
5. **Morning to-do dispatch.** Write a to-do list in the morning, hand it over in one step, and
   Switchboard picks the agent for each item, runs it, and reports back.

## Workstreams

### A. Inbox that wakes agents (use case 2)
- Cards remember who asked: harness, session id, cwd (filled automatically from the hook state
  the harness hooks already keep; `--session` override).
- Deciding a card (UI, CLI, Hermes plugin) resumes that session headlessly with the decision as
  the next user message: Claude `claude -p --resume`, Codex `codex exec resume`, Hermes resume.
  The resumed turn's reply is stored on the card and shown in the UI; failures are shown, never
  silent.
- Agents ask through the Inbox without being told: a Stop hook (Claude Code, Codex) and the
  Hermes plugin turn a final reply that ends by asking Tyler to choose or confirm into a card
  (options parsed from numbered or bulleted choices, else Yes / No / free text). The start-here
  rule in every harness says to use the Inbox for decisions.
- Rejected: keeping agents alive in a polling loop (harness timeouts, cost).

### B. To-do dispatcher (use case 5)
- `switchboard todo import` takes a plain list (stdin or file, one task per line; `@codex` style
  overrides) into Today.
- `switchboard todo dispatch [--dry-run]`: picks a harness per open agent task with plain rules
  (code changes to Codex or Claude Code; research, browsing, files, long tasks to Hermes; respects
  an explicit `@harness`; skips harnesses that are missing), runs it through `delegate send` in
  the background, sets the task in progress, comments the result and completes it, or marks it
  blocked and opens an Inbox card. Also a Dispatch button in the UI Tasks tab.
- Rejected for now: a model picking the harness (cost, non-determinism); can be added later.

### C. Two-way skill sync (use case 3)
- Skills created or edited inside any harness's own skills folder move into Home and are linked
  back out to every harness. Newer copy wins; a real conflict (both changed) opens an Inbox card.
- Runs at session start and in the autopilot job. Harness-bundled skills are never imported.

### D. T3 Code and Cursor (use case 1)
- `switchboard setup cursor`: Switchboard MCP server in `~/.cursor/mcp.json`, Cursor hooks
  (session start context, per-prompt memory, stop/capture), skills.
- Capture reads Cursor agent transcripts. T3 Code's Claude sessions (Agent SDK) count as
  interactive; only `claude -p` / `codex exec` one-shots are treated as scripted.
- Verified live from a T3 Code session.

### E. MySI on real models, rated in the Inbox (use case 4)
- The manifest gets an `OPENROUTER_API_KEY` entry (allowlisted to openrouter.ai); Tyler only
  runs `switchboard secret set OPENROUTER_API_KEY`.
- A run can publish one Inbox card per task with the blind answers as options, so rating is a
  click in the Inbox, not a message to an agent that has seen the outputs. Ratings are collected
  automatically (autopilot and `mysi rank`).

## Constraints (all workstreams)
- No new dependencies. TypeScript, Node built-ins, `node:test`. `npm run typecheck`, `npm test`
  and `npm run redteam` stay green.
- Never return or log a secret value; everything written goes through the existing scrubber.
- Installers back up what they edit and are idempotent.
- Tests never touch the real `~/.claude`, `~/.codex`, `~/.hermes`, `~/.cursor` or `~/agent-home`.

## Out of scope
- Grokbot changes; Buzz (dropped 2026-12-07); the native `desktop/` app another session is
  building.
