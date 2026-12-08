# Spec 005: Switchboard as a native Mac app

**Status:** Shipped (desktop build, ad-hoc signed)
**Date:** 2026-12-07

## Problem

Switchboard's control panel is a localhost web page (`switchboard ui`) behind a per-launch
token URL. To check the Inbox or a to-do I have to find the terminal that printed the URL, or
the browser tab that holds it. Sundae got a native SwiftUI desktop app the same day; Switchboard
should feel the same: an app in the Dock with a menu bar badge for decisions waiting on me.

## What we're making

A native SwiftUI macOS app in the switchboard repo (`desktop/`), built the same way as Sundae's
(`sundae/desktop/`): a SwiftPM package, a tested core library plus a thin SwiftUI target, a
build script that produces a signed `.app`, a generated icon, and a debug snapshot mode.

- Connects to Home by reading `.switchboard/ui-session.json` (the discovery file `switchboard
  ui` already writes), or starts `switchboard ui` itself and stops it on quit.
- Native screens for every Web UI section: Dashboard, Inbox (decide, override, feedback, save
  as rule, snooze, image artifacts), To-dos (quick add, filters, edit, comments, delete),
  Memory (search, read, create, edit, delete), Handoffs (resolve), Skills (read, edit, create),
  Secrets (presence, set or rotate a value, delete), Harnesses (diff, apply, test), Activity.
- Menu bar badge with open Inbox decisions; Home commits from the sidebar; light and dark mode.

## Out of scope

- Any server change or new endpoint. The app uses the existing UI API only.
- Editing a secret's manifest entry natively (opens the Web UI, which runs the doctor live).
- Developer ID signing, notarization and a download link.
- MySI and delegation screens (CLI and MCP only today, not in the Web UI either).

## Definition of done

- [x] `swift test` passes, including a live test that starts the real server on a throwaway
      Home and round-trips a to-do, an Inbox decision, a note and the audit log.
- [x] Every screen renders against a demo Home and against the real `~/agent-home` (debug
      snapshots, light and dark).
- [x] The bundled `.app`, launched with `open`, starts its own server when none is running
      and stops it on quit; with the LaunchAgent's server running, it attaches instead.
- [ ] Used for a week as the main way to clear the Inbox; note which screens I never open.
