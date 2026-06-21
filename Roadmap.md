# Roadmap / Backlog

Ideas and deferred work. Nothing here is committed to a timeline.

## Backlog

- **Remote JSON source (team single source of truth)** — _✅ now in the 1.11.0 beta (see [Server sources](Server-sources#remote-url-team-source))._ Point ShuttleX at an HTTPS URL that serves the same `servers.json` schema, so a team loads its server list from one shared, read-only source ([requested in the poll](https://github.com/DasDuo/ShuttleX/discussions/1)). **Security boundary (by design):** a remote source provides *inventory only* — groups, names, host, port. Commands are **never** loaded from a remote source (`command` and `remoteCommand` are ignored), so a compromised or malicious URL can't inject shell commands — at worst it points you at a different hostname, which still requires your own credentials and SSH host-key trust. The login user and any custom commands stay **local** (a local overlay on top of the fetched inventory) — which is where they belong anyway, since each person uses their own user per server. - **Terminal profiles + connect warning (optional, default off)** — an optional `profile` per entry = the name of a profile you create in your terminal (e.g. "Red" with a red background for `Prod`), launched via that profile. Robust for iTerm2 and Terminal.app; CLI terminals have inconsistent profile support (best-effort). Plus an optional "confirm before connecting" prompt for sensitive hosts (terminal-agnostic). Inspired by SSHMenu's per-connection profiles. Pairs with tags (tag → profile mapping for automatic "Prod = red").
- **Server tags** — an optional `tags: [...]` per entry for a cross-cutting axis orthogonal to `Stage · Cluster` (e.g. dns, adblock, api, vault, playground). Additive / non-breaking. Start light: make tags searchable (like group names are today) and show small badges; only add tag filter chips / "group by tag" if the light version proves insufficient. Keep the dropdown simple.
- **Off-main-thread I/O** — move JSON/XLSX work off the main thread. Deferred: current files are tiny (KB), so it would be premature optimization.
- **XLSX worksheet selection** — let the import pick a sheet in multi-sheet workbooks. Currently the first worksheet is used.
- **Merge top-level (ungrouped) hosts** — finer merge behavior for ungrouped entries. Edge case.
- **Swift 6 language mode** — the package builds in Swift 5 mode (`swiftLanguageModes: [.v5]`) to avoid strict-concurrency churn. Migrating to `.v6` would surface potential data races at compile time, but needs a concurrency audit of the app state and AppKit statics.

## Known limitation

- **Signing & notarization** — would let the app run on other Macs without the Gatekeeper approval step, but requires a paid Apple Developer account ($99/year). Until then, see [Installation](Installation) for the one-time approval.
- **Menu popover dismissal** — SwiftUI exposes no API to close a `MenuBarExtra` window, so ShuttleX matches it by its internal window class name. If a future macOS renames that class, the popover just won't auto-close (cosmetic).

## Done (recent)

- Global hotkey (centered Spotlight panel) on a custom `NSPanel`; menu-bar click keeps the anchored dropdown
- Remote (team) server source — read-only HTTPS inventory; commands ignored for safety; login user + favorites kept locally per person
- Global default SSH user with per-server override
- In-app server editor (add/edit/delete)
- Space-shuttle app icon
- Search across group names
- New window when the terminal isn't running yet
- Command-injection hardening (shell-quoting + import validation)
- Backup history & configurable JSON path
- English UI, tests, CI
- DMG download (drag-to-install), built and attached to releases automatically
- CLI-terminal launch failures now surface in the UI; duplicate group names merged on load
- Optional update check (off by default) + curated release notes from the changelog
- Favorites (pin servers to a collapsible section at the top)
