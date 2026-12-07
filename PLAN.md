# OpenBoard: GitHub import, sync and web app plan

As of December 7, 2026.

## Summary

The plan ships in four phases: make the Rust core sync-ready, add GitHub issue import, add opt-in sync through a small self-hostable Rust server, then add a web app served by that server. Sync stays off by default, and the web app only exists for people who turn it on, so the local-first, no-account promise holds for everyone else.

Everything below is built on what is already in the fork ([Fabian-Kleine/openboard](https://github.com/Fabian-Kleine/openboard), at commit 4be33ed):

- **One Rust core for every client.** `core/` (crate `openboard-core`) owns models, rules, SQLite, search, export and import, and the agent command. The Mac app calls it through UniFFI and the Linux GTK app links it directly. New logic belongs here too, so Mac, Linux, CLI, MCP, server and web all share it.
- **SQLite with a migration list.** `db.rs` has 8 migrations in `MIGRATIONS`. New fields need a migration with a default value, and the export `VERSION` in `transfer.rs` must be bumped when the file shape changes.
- **Several writers already.** The app and the `openboard` CLI or MCP server write to the same file, and the app polls `PRAGMA data_version` once a second to reload. Sync has to capture CLI writes too, not just app writes.
- **Things that are not sync-friendly yet.** Projects, lanes, labels, modules and tasks are hard-deleted. Order is an integer `sort_order` that gets renumbered on moves. Task numbers come from a per-project `next_number` counter. History rows (`task_change`) are keyed by a local autoincrement `seq`, not a UUID.
- **Existing web pieces.** `site/` is a static landing page with no build step, deployed by `pages.yml`. `linux/src/icons.rs` already maps every SF Symbol name stored in `project.icon` to a Phosphor icon (MIT), and the web app can reuse that mapping.

```mermaid
flowchart LR
    P0["Phase 0: sync-ready core<br/>oplog, HLC, tombstones, rank<br/><i>Gate: two stores converge</i>"]
    P1["Phase 1: GitHub import<br/>import, re-import, CLI, MCP<br/><i>Gate: no duplicates</i>"]
    P2["Phase 2: sync<br/>server, sign-in, Sync pane<br/><i>Gate: 3 devices, no loss</i>"]
    P3["Phase 3: web app<br/>web/ app served at /app<br/><i>Gate: parity tests pass</i>"]
    P0 --> P2 --> P3
    P1 -- "the web app reuses the import" --> P3
```

Phase 1 needs only its own migration, so it can ship before or alongside Phase 0. Phases 2 and 3 each wait for the gate before them.

## Key architecture decisions

These are the default choices. Each one is marked with what it gives up so it can be changed before work starts.

```mermaid
flowchart LR
    subgraph Device["Each of your devices"]
        Mac["Mac app<br/>SwiftUI"]
        Linux["Linux app<br/>GTK 4"]
        Agents["Agents<br/>CLI and MCP"]
        Core["openboard-core<br/>local SQLite, the source of truth<br/>triggers write every change to the oplog"]
        Mac --> Core
        Linux --> Core
        Agents --> Core
    end
    Web["Web app in the browser<br/>React + TanStack, served at /app"]
    subgraph Server["Sync server (server/ crate)"]
        API["axum API + live WebSocket<br/>openboard-core, one SQLite file per account"]
    end
    GitHub["GitHub<br/>OAuth sign-in, issues API"]
    Core <-- "push / pull ops" --> API
    Web <-- "REST + WebSocket" --> API
    Device -- "sign-in and import" --> GitHub
    Server -- "web sign-in, import" --> GitHub
```

Apps and agents write to local SQLite as today. Triggers fill the oplog, which the sync server merges and relays, and the web app works only through that server.

| Decision | Choice | Why | Gives up |
| --- | --- | --- | --- |
| Where sync data lives | Local SQLite stays the source of truth on each device. The server is one more replica | Keeps the app fast and offline, matches the product's local-first pitch | Server-side features that need a global view |
| Change capture | SQLite triggers write each insert, update and delete into an `oplog` table | Catches writes from the app, the CLI and MCP agents alike, with no changes to every store method | Triggers must be kept in step with schema migrations |
| Conflict rule | Last writer wins per field, ordered by a hybrid logical clock (HLC) | Two devices editing different fields of the same task both keep their edit. Lost text is still visible in History | No character-level merge of notes (a CRDT is a later option) |
| Server | New crate `server/`: Rust, `axum`, one SQLite file per account, using `openboard-core` for validation | Same rules everywhere, one small binary to self-host | A second Rust service to run and secure |
| Sign-in | GitHub OAuth (device flow in the desktop apps, web flow on the site) | GitHub import needs a GitHub token anyway, so one sign-in covers both | Sync users need a GitHub account (a plain token login can be added for self-hosters) |
| Live updates | WebSocket from server to clients, plus pull on reconnect | Matches today's "agents' changes show within a second" behaviour across devices | A long-lived connection per client |
| Web app | React SPA in `web/` built with Vite and the TanStack libraries, styled with shadcn/ui under a custom skin that matches the SwiftUI app, embedded in the server binary | Web only works with sync on, so a thin client against the server is enough. One binary serves app and API | No offline web in v1 |
| HTTP in the Mac app | `URLSession` in Swift for GitHub and sync calls, Rust does the mapping and merging | Keeps the 3.6 MB app from growing by a Rust TLS stack | Linux and CLI need their own HTTP client (`ureq` with rustls behind a cargo feature) |

## Phase 0: sync-ready core groundwork

Phase 0 changes only `core/` and is invisible to users. It fixes the four things that would make sync lose or duplicate data, and every change ships with a migration and a `cargo test`.

1. **Device id and clock.** Add a `meta` table holding a random `device_id` and the last HLC value. Add `core/src/hlc.rs` (wall time in ms + counter + device id, comparable as one string).
2. **Per-field versions.** Add a `field_version(table, row_id, field, hlc)` table, so the merge can compare one field at a time without widening every table.
3. **Change log via triggers.** Migration 9 creates `oplog(seq, hlc, table, row_id, field, value_json, deleted)` and `AFTER INSERT/UPDATE/DELETE` triggers on `project`, `lane`, `label`, `module`, `cycle`, `task`, `task_label`, `pin` and `task_change`. Update triggers emit one row per changed column (`OLD.x IS NOT NEW.x`). The HLC comes from a registered SQL function `ob_hlc()`, so the CLI and the app stamp writes the same way.
4. **Tombstones.** Deletes become oplog rows with `deleted = 1`. The local row is still removed, but the delete travels to other devices, and a later stale update to a deleted row is ignored.
5. **Stable history ids.** Add a UUID `id` to `task_change`. `record_text` folds text edits into the previous change, so the folded row is synced as an update to that id, not a new row.
6. **Order that survives concurrent moves.** Add `rank TEXT` (fractional index, like `a0`, `a0V`) to tasks, lanes, labels, modules, projects and pins. `move_task` writes one rank between its neighbours instead of renumbering the lane. `sort_order` stays as a derived column so the Swift and GTK code keep working.
7. **Task numbers.** Keep `next_number` locally. When two devices create `WEB-12` offline, the server keeps the earlier one and gives the other the next free number, recording a `number` change in History ("Renumbered from WEB-12 after sync"). This bends the "ids never change" rule only for items created offline on two devices at once.
8. **Apply remote changes.** `ProjectStore::apply_remote(ops)` applies a batch in one transaction with triggers muted (a `sync_applying` flag in `meta`), skips any field whose local HLC is newer, and repairs invariants afterwards (a task's status follows its lane, a task whose lane was deleted moves to Backlog).
9. **Export.** Bump the export `VERSION` and include `rank` and history ids. Older files still import.

Done when: a test opens two stores, makes conflicting edits on both, exchanges their oplogs in both orders, and ends with identical exports.

## Phase 1: GitHub issue import

Phase 1 imports a repository's issues into a new or existing project, and running it again updates what changed instead of making duplicates. It works without sync, so it can ship before Phase 2. Import is one-way in v1.

**Mapping from GitHub to OpenBoard**

| GitHub | OpenBoard |
| --- | --- |
| Repository | Project (new, with key suggested from the repo name, or an existing one) |
| Issue title | Title |
| Issue body | Notes (both are Markdown, so no conversion) plus a link back to the issue |
| Labels | Labels, created with GitHub's colours when missing |
| `bug` / `enhancement` labels, or the issue type | Type Bug / Feature |
| Milestone | Module |
| Open | Backlog, or a lane chosen in the import sheet |
| Closed | The Done lane, with `completed_at` set to `closed_at` |
| `created_at` | `created_at`, and a `created` History entry "Imported from owner/repo#123" |
| Pull requests | Skipped (the issues API returns them; filter on the `pull_request` key) |
| Assignees, comments | Skipped in v1. Comments can be appended to notes later |

**Work items**

- [ ] `core/src/github.rs`: pure mapping from the issues JSON to an import plan, so it is fully testable with recorded fixtures.
- [ ] Migration: `task_source(task_id, provider, repo, number, url, remote_updated_at)` so re-import matches tasks by issue, and keeps local edits to fields GitHub did not change.
- [ ] Fetching: pages of 100, ETag and `since` for refreshes, respecting rate-limit headers. `URLSession` on the Mac, `ureq` behind a `github` cargo feature on Linux and the CLI.
- [ ] Sign-in: GitHub OAuth device flow (no client secret in the app), with a personal access token as a fallback. Token stored in Keychain on Mac and Secret Service on Linux.
- [ ] Mac UI: File > Import from GitHub... with a shortcut (for example ⇧⌘G), a sheet with repo search, target project, open/closed/all, label filter, and a preview count. Add it to ⌘K's commands and the `tools/snap.sh` checks.
- [ ] Project setting "Linked repository" with a Refresh from GitHub action.
- [ ] Linux: the same dialog in `dialogs.rs`.
- [ ] CLI and MCP: `openboard import-github owner/repo --project WEB [--state all]`, and an `import_github` MCP tool. Update the built-in guide at the top of `AGENTS.md`.
- [ ] Re-measure app size and update `site/shared/facts.js` and the README table.

## Phase 2: sync server and clients

Phase 2 adds a server that stores each account's oplog and relays it, and a Sync pane in Settings that turns it on. With sync off, nothing in the app talks to the network.

**Protocol** (all JSON over HTTPS, versioned under `/v1`):

- `POST /v1/push` with ops since the client's last pushed `seq`. The server merges them into the account's store with `apply_remote`, assigns each a server `seq`, and returns renumbered tasks if any.
- `GET /v1/pull?after=<server seq>` returns ops from other devices, paged.
- `GET /v1/live` is a WebSocket that sends "new ops up to seq N", so clients pull right away.
- `POST /v1/snapshot` for first sync: the device uploads its whole store if the account is empty, otherwise it asks to merge into, or replace with, the server's data (the same choice as Import merged/replacing today).

**Server (`server/` crate)**

- [ ] `axum` + `tokio`, one SQLite file per account opened through `openboard-core`, plus a small `accounts.sqlite` (GitHub user id, devices, refresh tokens).
- [ ] GitHub OAuth for sign-in, issuing its own short-lived access tokens and per-device refresh tokens. Revoke a device from Settings.
- [ ] REST endpoints the web app needs beyond sync (Phase 3) live here too, calling the same `ProjectStore` methods the apps use.
- [ ] Config by environment (`OPENBOARD_DATA_DIR`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `PUBLIC_URL`), a Dockerfile, and a one-page self-hosting guide (Fly.io, a VPS with Caddy).
- [ ] Optional allow-list of GitHub usernames, so a personal server is not open to anyone.
- [ ] Nightly JSON export per account, like the app's daily backup.

**Clients**

- [ ] `core/src/sync.rs`: the client state machine (pending ops, cursors, backoff), transport-agnostic so Swift and Rust can each do the HTTP part.
- [ ] Mac: Settings > Sync with server URL (default: your hosted instance), Sign in with GitHub, status line ("Synced 4 s ago", "Offline, 12 changes waiting"), Sync Now, and Sign Out with a choice to keep or clear local data. `URLSessionWebSocketTask` for live updates, and the existing 1 s `data_version` poll triggers a push.
- [ ] Linux: the same pane in `dialogs.rs`, with `ureq` and `tungstenite` on a background thread.
- [ ] CLI: `openboard sync status|now`. An agent's write is pushed by the running app, or by the CLI itself when the app is closed.
- [ ] Pins and per-project themes sync. App-wide settings (accent, density, icon) stay per device in v1.

## Phase 3: web app with feature parity

Phase 3 builds a browser version of the Mac app in `web/`, served by the sync server at `/app`. Opening it without being signed in shows a sign-in page, and an account with no synced data shows "Turn on sync in the Mac or Linux app first", so web never works without sync. The `site/` landing page stays as it is and gains an "Open in browser" link.

**How it talks to the server**: plain REST calls (`GET /v1/projects`, `PATCH /v1/tasks/WEB-12`, and so on) that run the same `ProjectStore` methods as the apps, so every rule and History entry is identical. The page keeps projects, lanes, labels, modules and tasks in TanStack DB collections, so edits show at once and roll back if the server refuses them. The WebSocket from Phase 2 tells the collections what changed, so edits from the Mac, Linux or an agent show within a second.

**Feature parity checklist** (from the README and `AGENTS.md`)

| Mac feature | Web version | Notes |
| --- | --- | --- |
| Kanban and List, Backlog first | Board with dnd-kit, List with TanStack Table | Drag reuses the Mac's "lane makes room, overlay glides" behaviour from `BoardDrag.swift` |
| Work item fields, ids, inline rename | Same | |
| Task panel with Details and History | Same | Title and notes save after 2 s, on Return or on blur (TanStack Pacer) |
| New and edit work item sheet (820 wide) | shadcn Dialog styled as a macOS sheet, fields in TanStack Form | |
| Markdown notes, live preview, code highlighting | CodeMirror 6 with live-preview decorations | Hides marks off the caret line, like `Markdown.swift` |
| Projects as spaces, swipe between them | Sidebar pager, trackpad swipe via wheel events, Alt+1 to 9 | |
| Project themes: 3 colours, sidebar mode, intensity, grain | CSS gradients and the grain SVGs from `site/shared/` | `site/theme.js` already recolours a window |
| Project icons (SF Symbols, emoji) | Phosphor icons via the table in `linux/src/icons.rs` | SF Symbols are licensed for Apple platforms only |
| Home, Overview, Modules, Labels, pins | Same pages, built from TanStack DB live queries | Home's "overdue across every project" is one live query |
| ⌘K search and commands | shadcn Command, search run by the core on the server | |
| Archive and restore | Same | |
| Export and import JSON | Same, as file download and upload | |
| GitHub import | Same sheet, run by the server | |
| Settings: appearance, accent, density, card fields | Same, saved in the browser | |
| Every action has a shortcut | TanStack Hotkeys with `Mod` (Cmd on Mac, Ctrl elsewhere) | Browser-reserved keys (Ctrl N, Ctrl W) need alternates |
| Liquid Glass | `glass` variants in the shadcn skin | See the skin section below |
| Dock and app icons | Favicon follows the chosen icon | |

**Frontend stack**

The app is React 19 + TypeScript on Vite, with a TanStack package wherever one covers the job. Several of them are still beta, alpha or a release candidate, so each sits behind a small wrapper in `web/src/lib/` that can be swapped if its API changes.

| Job | Package | Status, Dec 2026 |
| --- | --- | --- |
| Routing, typed URL state for filters (`/p/WEB/board?label=Bug`) | TanStack Router, file-based routes | Stable |
| Fetching, caching, mutations | TanStack Query | Stable |
| Client collections, live queries, optimistic edits | TanStack DB with `@tanstack/query-db-collection` | 1.0 RC since 29 Oct 2026. Fallback: Query alone |
| List view: sorting, columns, card fields | TanStack Table | Stable |
| Long lanes and lists drawn lazily | TanStack Virtual | Stable |
| Work item sheet, project settings, import sheet | TanStack Form | Stable |
| Keyboard shortcuts | TanStack Hotkeys | Beta. One command registry feeds shortcuts, menus and ⌘K, like `PaletteCommands.swift` |
| Debounced title and notes saves | TanStack Pacer | Beta |
| UI state: open overlay, hidden sidebar, current space | TanStack Store | Alpha. React context is the fallback |
| Dev tools | TanStack Devtools | Dev builds only |

No TanStack package covers these, so they use other libraries: dnd-kit for board drag, CodeMirror 6 for the Markdown editor, and Phosphor for icons. TanStack Start is not needed, because the Rust server serves the built files and there is no Node server.

**Native look: a shadcn skin modelled on the SwiftUI app**

The UI uses shadcn/ui components on Base UI primitives (the shadcn default since July 2026), with a custom style that changes the components' code instead of overriding classes. The goal is that a Mac user sees the same app in Safari.

- **A custom shadcn style.** Start from `npx shadcn create`, then keep the result as an `openboard` style in a local registry (`web/registry/`). Every added component comes out already skinned.
- **Design tokens taken from the Swift code.** Light and dark CSS variables for macOS semantic colours (label, secondary label, separator, window and control backgrounds), the card and page-frame radii in `Theme.swift`, and the card densities in `Settings.swift`. The accent comes from the app's accent setting.
- **macOS type.** `-apple-system` (SF Pro) on Apple devices, Inter elsewhere (the Linux app already ships it). The scale follows SwiftUI on macOS: body and headline 13 px, callout 12, subheadline 11, caption 10, title3 15, title2 17, title 22.
- **Glass variants.** `Button` gets `glass`, `glass-prominent` (accent tint) and `glass-circle` variants that mirror `GlassCapsuleButtonStyle`, built with `backdrop-filter`. The same treatment goes on `DropdownMenu` (`glassMenu`), `Tabs` (`GlassTabs`), the date picker (`GlassDatePicker`), the ⌘K panel and the Home and Overview cards. A Solid cards option matches the Mac setting.
- **Component mapping.** Sidebar = the space sidebar on the project theme. Dialog = a sheet that drops from the top edge. Popover = the theme editor and icon picker. ContextMenu = right-click on cards, projects and pins. Command = ⌘K. Sonner = the app's `errorMessage`.
- **Native feel.** Default cursor on controls (no hand pointer), no text selection on chrome, focus rings only for keyboard use, overlay scrollbars, the 0.17 s drop curve and the pager spring from the Mac code, and `prefers-reduced-motion` respected.
- **Same UI rules as `AGENTS.md`.** No segmented pickers or link-style buttons, one thing open over the window at a time, and every action has a menu item and a shortcut.

**Build and tests**

- [ ] Rust models export TypeScript types (`ts-rs` or `specta`), so the API and the collections cannot drift.
- [ ] Build output embedded in the server with `rust-embed`. CI builds `web/` before the server.
- [ ] Playwright tests for the board, panel, search and shortcuts.
- [ ] Light and dark screenshots from the seeded `samples/sample-data.json`, compared side by side with `tools/snap.sh` shots of the Mac app.
- [ ] Below 1100 px the layout behaves like the Linux app's compact mode (the sidebar gives way to an open task panel).

## Risks, open questions and testing

The biggest risk is the sync merge in Phase 0. If it is wrong, data is lost on every device at once, so it gets the most tests and ships behind a "Sync (beta)" label.

**Risks**

| Risk | Mitigation |
| --- | --- |
| Merge bug loses or duplicates data | Two-store convergence tests in random order (`proptest`), automatic JSON backup before first sync, and the daily backup kept |
| Triggers fall out of step with a new migration | A test that fails if any column of a synced table has no trigger coverage |
| Clock skew between devices | HLC never goes backwards and takes the max of local and remote time |
| App size and idle CPU grow | No TLS stack in the Mac binary, WebSocket idle when the window is hidden, re-measure as `AGENTS.md` requires |
| Hosting and data responsibility | Self-hostable first. Running a public instance means a privacy policy and backups |
| Upstream drift | Keep sync, server and web in new files and crates, so merges from `igorsyrbu/openboard` stay small |

**Open questions**

- [ ] Will you run one hosted server for yourself, or offer a public one? This decides whether accounts need more than a GitHub allow-list.
- [ ] Should the server be able to read your data? The plan assumes yes, because the web app reads through it. End-to-end encryption would mean running the core in the browser (WASM) instead.
- [ ] Is offline renumbering of `WEB-12` acceptable, or should offline task creation wait for a number from the server?
- [ ] Should GitHub import later become two-way (closing a task closes the issue)?
- [ ] Does the web app need to work offline at some point? That would move it to a WASM core with SQLite in the browser.

**Testing per phase**

- Phase 0: `cargo test` convergence suite, migration test from a v8 store, export round-trip with `samples/sample-data.json`.
- Phase 1: recorded GitHub fixtures (issues, PRs mixed in, labels, milestones, pagination), re-import idempotence, `tools/snap.sh` for the sheet.
- Phase 2: server integration tests with three simulated devices, kill-and-resume mid-push, CLI write while the app is closed.
- Phase 3: Playwright parity tests, light and dark screenshots, and a live test editing on Mac and web at once.
