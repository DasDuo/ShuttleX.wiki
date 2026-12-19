# The menu & the global hotkey

ShuttleX lives in the menu bar. You open its dropdown two ways and connect from there.

## Opening it

- **Click the menu-bar icon** — the dropdown opens **anchored under the icon** (the classic SSHMenu/Shuttle feel).
- **Global hotkey** — press your configured shortcut from anywhere to open ShuttleX as a **centered, Spotlight-style window**; press it again to close. It's **off by default** — set it in [Settings → General → "Global hotkey"](Settings#general). Clicking the icon and the hotkey open the *same* panel, just positioned differently.
- **Right-click the menu-bar icon** for a small menu: Open, Settings…, Quit.

## The top bar

Across the top of the dropdown:

- The **ShuttleX** title (with a **BETA** badge on prerelease builds).
- A **source badge** showing the active server source — `~/.ssh/config`, `JSON file`, or `Remote URL`.
- **Edit** (✏︎) — opens the [server editor](Managing-servers) in its own window. Only shown for the JSON and Remote sources; `~/.ssh/config` is read, never edited by ShuttleX.
- **Edit** (pencil) — opens the [server editor](Managing-servers) in its own window. Shown for the JSON and Remote sources only; `~/.ssh/config` is read by ShuttleX, never edited.
- **Reload** (↻) — re-read the current source.
- The **Settings** gear — opens [Settings](Settings) (same as ⌘,).

## Finding and connecting

- The **search field is focused** the moment it opens — just start typing.
- Search matches the **server name, the host/target, and the group name** — and **tags**, if enabled. A query like `web` keeps the whole `Prod · web` group.
- **Keyboard:** **↑ / ↓** move the selection through all servers right away — while browsing, only the group holding the selection is expanded (accordion), the others collapse. The list scrolls to follow. **←/→** jump to the previous/next group — the fast way past a big group; while typing a query they move the text cursor as usual. **Enter** connects the selected server; **Esc** closes and hands focus back to the app you came from. The search clears after you connect.
- Or just click a row. The dropdown closes and the connection opens in your chosen terminal.

## Groups and favorites

- **Groups** are collapsible — collapsed by default, click the header to expand. While searching, matching groups expand automatically.
- **★ Favorites** sit in a section at the very top. Hover a row and click the **star** to pin (or use the toggle in the [editor](Managing-servers#favorites)). The section is expanded by default when small and always collapsible. The JSON source writes `favorite` into the file; the remote source keeps favorites **locally, per person**.

## Per-row actions

- **Right-click a server → "Copy SSH command"** copies the built `ssh …` line to the clipboard — for sharing in chat, pasting into another terminal, or a ticket. Works for every source.
- **Right-click a group header → "Open all N — staggered"** opens every server in the group one after another, spaced by a configurable delay ([Settings → General](Settings#general), default 2 s). The spacing keeps SSH-agent prompts (e.g. [Secretive](https://github.com/maxgoedjen/Secretive) touch approvals) sequential instead of a burst. ShuttleX can't detect when a session is fully established (ssh runs inside your terminal), so a fixed stagger is the honest approximation — with an agent like Secretive, pick a delay that gives you time to approve each prompt. See [SSH agents](SSH-agents).

## The footer

Along the bottom of the dropdown:

- **Terminal** picker — switch the terminal app on the fly (only installed apps are listed).
- **Open in** picker — new window / tab / split, where the terminal supports it (see [Terminals & launch modes](Terminals-and-launch-modes)).
- **Quit** — the power button on the right closes ShuttleX.

(Reload and Settings live in [the top bar](#the-top-bar), not the footer.)
