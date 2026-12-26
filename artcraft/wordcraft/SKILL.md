---
name: wordcraft
description: Create and edit documents, text, styles, tables, comments, and print jobs or automate workflows in the WordCraft application using its control protocol, MCP bridge, or headless CLI. Use when the user asks to work in WordCraft.
---

# WordCraft

Operate WordCraft through its structured automation interface. Preserve the user's requested document, styles, and editable content.

## Protocol reference

Read the relevant sections of [references/control-protocol.md](references/control-protocol.md) before constructing calls. This is the downloaded upstream protocol, captured on 2026-12-26.

Source: [WordCraft control protocol](https://raw.githubusercontent.com/storytold/wordcraft/refs/heads/main/docs/control-protocol.md). The documentation is distributed under the [bundled MIT license](references/LICENSE-MIT). Relative links inside the snapshot (e.g. `mcp.md`, `recovery.md`) resolve against `https://github.com/storytold/wordcraft/blob/main/docs/`. Discover command ids and parameter docs through `engine.commands` instead of inventing them.

## Select the session and authenticate

Start the app with a control port: `wordcraft --control 7981` (or `WORDCRAFT_CONTROL_PORT=7981`); it listens on `127.0.0.1` only, and File › Options › Agents › Allow Agent Control off refuses it (the app says so and runs without it). Each connection authenticates once with the window's token: a random hex value the app writes to `<settings>/control-key.local-<port>` (macOS `~/Library/Application Support/WordCraft`, Linux `$XDG_CONFIG_HOME/wordcraft`, Windows `%APPDATA%\WordCraft`; `WORDCRAFT_PROFILE_DIR` isolates the profile), or a token you supply with `--control-token`/`--control-token-file` (`WORDCRAFT_CONTROL_TOKEN`/`WORDCRAFT_CONTROL_TOKEN_FILE`). Send `{"method": "auth", "params": {"token": "…"}}` as the first line of every connection; later requests carry no token. Anything else before authentication answers `authentication required` and closes the connection; an unauthenticated connection is dropped after 10 s, an idle one closes after 30 s, and at most 16 connections are served at once. A channel started with `--control` is not confined to folders — it is for scripts and tests you run yourself. `wordcraft-cli mcp` doesn't use it: while File › Options › Agents › *Let AI agents use this window* is on (off by default; only the person changes these settings — the Launcher › AI agents switch decides only under the suite `AI-MCP` flag), the window serves this same channel for agents on its own, publishes `<settings>/agent-connection.json` (port, pid, token-file path) and keeps the token in `<settings>/agent-control.token`; the CLI reads that file before every tool call, signs in with a challenge handshake (`auth.challenge`, then `auth {proof}`), and attaches the roots it was started with as a per-request `agentRoots {read, write}` check, so `--connect` is deprecated. Everything through the agent link reads and writes files only in the agent folders named by `integrations.readRoot`/`integrations.writeRoot` (`Documents/ArtCraft/Agents/WordCraft` unless File › Options › Agents names others); a request whose `agentRoots` do not match the window's current confinement is refused before running. Discover executables and running sessions first; this skill does not install WordCraft or configure MCP servers.

## Transport

Authenticate first (above), then send one JSON object per line; each gets one reply line, matched by `id`; check `ok`. A failed command leaves the document unchanged. After authentication, a non-JSON line gets a `bad JSON` error and the connection stays open; lines over 1 MiB are refused with an error and close the connection. Any method name that is a command id works directly (`{"method": "format.bold"}`).

## Documents and targeting

Several documents can be open, each with a stable id. `ui.inspect` reports `document`, `documents` (`id`, `title`, `path`, `dirty`, `active`), `dialogs` (the open dialogs, the top one last) and `windows` (`current`, `others`, …). `file.new` and `file.open` open a document in its own window and make it active (`file.open` on an already-open file returns `alreadyOpen: true`); `view.switchWindows {id}` activates one, or `{window: key}` selects a specific window directly (for Side by Side an id from `ui.inspect` → `windows.others`, for Switch Windows an open window's key); `file.closeDocument {id?, force?}` closes one. `engine.execute`, `document.inspect`, and `ui.render` take `doc` to work on a background document without changing the active window; window and input methods act on the active window only. `file.close` never shows a Save prompt: with unsaved changes it errors — save first, pass `{"force": true}` deliberately, or pass `{"save": true}` to write the document before closing it (a document with no file yet is an error, never a prompt).

## Inspect, edit, and verify

Inspect before editing: `document.inspect {text?, doc?}` for blocks, styles, runs, lists, tables, parts, sections, selection, and pages; `engine.commands` for the catalog with enablement. Edit through `engine.execute {command, params}` — `text.insert`, `format.*`, `para.*`, `styles.modify`, table and comment commands. Positions are `{"story": "body" | {"part": n}, "path": [block, row, cell, …], "off": byteOffset}`; `CharProps`/`ParaProps` shapes are documented in upstream `mcp.md`. UI commands such as `ui.dialog`, `ui.backstage`, `ui.theme`, `ui.language`, and `ui.fileBrowser` drive chrome; dialogs and protection still apply to input. Answer an open dialog with the `ui.dialog.set {dialog, field, value}` (or `fields`), `ui.dialog.confirm {dialog, choice?}` and `ui.dialog.cancel {dialog}` control methods, where `dialog` is an `id` from `ui.inspect`'s `dialogs` or `"top"`.

Input methods (`ui.click` with `hold`, `ui.clickText` with 0-based page and page-point coordinates, `ui.move`, `ui.drag`, `ui.release`, `ui.wheel`, `ui.key`, `ui.type`, `ui.ime`, `ui.capsLock`, `ui.drop`, `ui.focus`) go to the active window's focused widget and defer their successful replies (`"result": null`) — inspect the resulting state before dependent edits and never replay an edit just because its effect was not immediate. Points can target the window (`coordinates: "screen"`, the default, where omitted `x`/`y` act at `(0, 0)`), a page's canvas (`coordinates: "document"` with `page`), or an `ui.accessTree` node (`control {name, role?, …}` or the node's `id`/`label`); wheel units are `points` (the default) or `lines`.

Verify with `ui.render {page?, scale?, doc?}` (engine-rendered page PNG, no window needed) or `ui.screenshot` (window state, dialogs, balloons; with several document windows open it captures only the root-viewport window and errors on a secondary one, naming the root window key — select it with `view.switchWindows {"window": root}` and retry). Report saved and exported paths and material warnings.

## Printing and export

Native printing: `ui.printSettings` inspects and configures the printer (`refresh` starts discovery; set `printer`, `copies`, `duplex`, `grayscale`), and `ui.printSubmit` submits the print-ready PDF without a dialog, accepting `range`, `pages`, `parity`, `copies`, `collate`, `paper` (Scale to Paper Size; the document's page size is unchanged), and `pagesPerSheet` (1/2/4/6/9/16-up or `"booklet"` / `"bookletReverse"` sheet layouts). Poll `ui.printSettings` until `busy` is false and check `status`/`detail`. `file.printPdf` exports PDF; invalid ranges submit no job.
