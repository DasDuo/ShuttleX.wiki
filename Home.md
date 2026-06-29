# ShuttleX

> 💬 **Help shape ShuttleX** — vote on what to build next in the [feature poll](https://github.com/DasDuo/ShuttleX/discussions/1).

A modern SSH launcher for the macOS menu bar — pure **arm64** (Apple Silicon), built with SwiftUI. Inspired by the original [SSHMenu](https://sshmenu.sourceforge.net) and by [Shuttle](https://github.com/fitztrev/shuttle).

ShuttleX lives in the menu bar and opens SSH connections in your terminal of choice with a single click. Hosts come from `~/.ssh/config` or a JSON file, can be grouped, searched, imported from spreadsheets, and managed in-app.

## Documentation

- **[Installation](Installation)** — download, Gatekeeper, building from source
- **[Server sources](Server-sources)** — `~/.ssh/config` vs JSON, custom path, JSON format
- **[Managing servers](Managing-servers)** — the in-app add/edit/delete editor
- **[Table import](Table-import)** — CSV / Excel / Google Sheets → JSON
- **[Terminals & launch modes](Terminals-and-launch-modes)** — terminal choice, window/tab/split
- **[Backups](Backups)** — automatic version history
- **[Troubleshooting](Troubleshooting)** — permissions, Gatekeeper, icon cache
- **[Ideas](Ideas)** — a holding pen for ideas (no commitment)

## At a glance

- Menu-bar dropdown with search, keyboard navigation (↑/↓ + Enter), collapsible groups and favorites
- Source: `~/.ssh/config` (incl. `Include`) or a JSON file at a configurable path
- Add / edit / delete servers in-app, or import them from a spreadsheet
- Choose terminal: Terminal, iTerm2, Ghostty, Warp, Alacritty, kitty, WezTerm
- Open in a new window, tab, or split (where supported)
- Automatic backups of the last 3 JSON versions
- Connection targets are shell-quoted; unsafe imported rows are skipped
