# ShuttleX

> 💬 **Help shape ShuttleX** — vote on what to build next in the [feature poll](https://github.com/DasDuo/ShuttleX/discussions/1).

A modern SSH launcher for the macOS menu bar — pure **arm64** (Apple Silicon), built with SwiftUI. Inspired by the original [SSHMenu](https://sshmenu.sourceforge.net) and by [Shuttle](https://github.com/fitztrev/shuttle).

ShuttleX lives in the menu bar and opens SSH connections in your terminal of choice with a single click. Hosts come from `~/.ssh/config` or a JSON file, can be grouped, searched, imported from spreadsheets, and managed in-app.

## Documentation

- **[Installation](Installation)** — download, Gatekeeper, building from source
- **[The menu & the global hotkey](Menu-and-hotkey)** — opening, search, keyboard, favorites, copy command
- **[Settings](Settings)** — every setting in one place
- **[Server sources](Server-sources)** — `~/.ssh/config` vs JSON vs remote URL, custom path, JSON format
- **[Managing servers](Managing-servers)** — the in-app add/edit/delete editor
- **[Table import](Table-import)** — CSV / Excel / Google Sheets → JSON
- **[Terminals & launch modes](Terminals-and-launch-modes)** — terminal choice, window/tab/split
- **[SSH agents](SSH-agents)** — Secretive, 1Password, `ssh-agent`, and why "Open all" is staggered
- **[Backups](Backups)** — automatic version history
- **[Troubleshooting](Troubleshooting)** — permissions, Gatekeeper, icon cache
- **[Ideas](Ideas)** — a holding pen for ideas (no commitment)
- **[Concept](https://github.com/DasDuo/ShuttleX/blob/main/docs/CONCEPT.md)** — the design thinking: scope, architecture, security model, why features were accepted or dropped

## At a glance

- Open from the menu-bar icon (anchored dropdown) or a **global hotkey** (centered window) — search, keyboard nav (↑/↓ + Enter), collapsible groups, favorites
- Source: `~/.ssh/config` (incl. `Include`), a JSON file at a configurable path, or a read-only **remote URL** (team "single source of truth")
- Add / edit / **duplicate** / delete servers in-app, or import them from a spreadsheet
- Run a **remote command**, a **raw custom command** (jump hosts, **tunnels**), optional **tags** and a **default SSH user**
- **Right-click → copy the `ssh` command** for sharing or pasting elsewhere
- Choose terminal (Terminal, iTerm2, Ghostty, Warp, Alacritty, kitty, WezTerm); open in a new window, tab, or split (where supported)
- Automatic backups of the last 3 JSON versions; connection targets are shell-quoted, unsafe imported rows skipped
