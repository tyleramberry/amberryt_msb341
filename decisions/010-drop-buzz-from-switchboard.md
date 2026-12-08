# Decision 010: Drop Buzz from Switchboard's scope

**Date:** 2026-12-07
**Status:** Active

## Context

Sprint 6's first "Done looks like" item was live-tested harness switching on five harnesses:
Hermes, Claude Code, Codex, Grokbot and Buzz. Tyler has stopped using Buzz. On Dec 5, Buzz was
also the only harness still blocked: its delegation adapter called a `buzz run` command that does
not exist, the rebuilt adapter (post an @mention, read the thread reply) was mock-tested only,
and the CLI had never been paired with the Buzz desktop app.

## Options considered

1. **Keep Buzz and finish it**: pair the CLI, find a Buzz agent and channel, and run a live
   delegation. Effort spent on a tool he no longer opens, and a demo step that shows nothing he uses.
2. **Keep the code, drop Buzz only from the plan**: less churn, but leaves a harness in
   `switchboard setup`, `delegate --to`, the MCP schema and the UI that nobody tests or uses.
3. **Remove Buzz from the plan and the code**: the harness list matches the tools he actually
   switches between, and the demo covers every harness it lists.

## Decision

Option 3. Switchboard supports four harnesses: Hermes, Claude Code, Codex and Grokbot. Buzz's
installer, delegation adapter, CLI/MCP/UI mentions and tests were removed in switchboard commit
`b5f5a35`. The shared send-then-poll chat adapter stays because Grok Bot uses it. Sprint reports,
QA reports and installer evidence that mention Buzz stay as history.

## Consequences

- Sprint 6's harness item is now four harnesses, all live-verified on the Air (Hermes, Claude
  Code and Codex delegations on Dec 3 to 5; Grok Bot on Dec 5 through a patched `gbot`).
- If Tyler returns to Buzz, the removed adapter is in git history (switchboard commit `c837ed0`).
