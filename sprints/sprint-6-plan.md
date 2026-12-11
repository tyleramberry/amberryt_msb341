# Sprint 6 Plan

**Goal:** In two weeks, Switchboard will be a complete, all-in-one daily agent toolset for managing agents across both of my Macs, bringing together harness switching (Hermes, Claude Code, Codex, and Grokbot), cross-harness agent-to-agent delegation (with Hermes acting as chief of staff), a native Asana-style personal and agent to-do list, the decision/input inbox (including a Hermes UI plugin) with nightly distillation, a zero-exposure secret vault backed by 1Password, shared skills and shared memory synced via git between Macs, a Web UI audit log with real daily workflows migrated in, and MySI model benchmarking inside Switchboard. It will be the best version of my product this semester.

**Why this:** The semester is coming to a close and I want to double down on Switchboard instead of switching projects again, getting every agent management tool completely working so I can run my real day-to-day workflows through it.

**Done looks like:**
- **Harness switching verified across harnesses:** Switchboard is live-tested and working on Hermes, Claude Code, Codex, and Grokbot (not just unit-tested). Buzz dropped Dec 7, see Changes.
- **Chief of staff cross-harness delegation:** Hermes can delegate tasks with context to other harnesses through Switchboard and get results back.
- **Native Asana-style personal + agent to-do list:** A Switchboard-native to-do list (no two-way Asana sync) where personal tasks stay with me and agent tasks are assigned to specific agents working as teammates to check items off.
- **Decision inbox + Hermes UI plugin + nightly distillation:** The inbox and nightly distillation run on real daily decisions, and a Hermes plugin lets me view and act on the Switchboard Inbox UI directly inside the Hermes UI.
- **1Password secret vault:** Zero-exposure secrets support a 1Password CLI backend with real daily keys migrated in (not just the demo token).
- **Mac-to-Mac git sync:** Shared memory, skills, and Home state sync cleanly between my MacBook Air and Mac mini.
- **Web UI audit log + real daily migration:** The Switchboard Web UI shows an audit/activity log of real daily tool usage, with my actual workflows, notes, and keys running through Home.
- **MySI inside Switchboard:** Personal model benchmarking (MySI) is integrated as a working agent tool inside Switchboard.
- **Repo and demo evidence:** All code required to run Switchboard is committed in the repo, running locally on both Macs, and the demo shows real decision-making in the inbox, different agents collaborating on the to-do list, and Hermes delegating work to other harnesses.

**Predicted difficulty:** 4

## Changes

- **Dec 7: Buzz removed from scope.** I stopped using Buzz, so harness switching now covers Hermes, Claude Code, Codex and Grokbot. Buzz was also the last harness without a live test (its CLI was never paired). Its installer and delegation adapter were removed from Switchboard. Record: [`decisions/010-drop-buzz-from-switchboard.md`](../decisions/010-drop-buzz-from-switchboard.md).
- **Dec 10: Native Mac app and daily workflow upgrades added; 1Password backend kept code-only.** Added the native SwiftUI Mac app (`desktop/`, Spec 005, full UI redesign Dec 10), automatic memory hooks + autopilot, Cursor/T3 Code support, inbox-to-session wake, morning to-do dispatch, two-way skill sync, and MySI blind rating inside the Inbox. Left the 1Password CLI backend at code + unit tests (macOS Keychain stayed the live vault backend without installing `op`).
