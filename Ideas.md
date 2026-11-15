# Ideas

A holding pen for ideas and deferred thoughts — **not** a roadmap and **not** a commitment. Nothing here is promised or scheduled, and most of it may never ship. Things only move out of "Ideas" when a real, felt need shows up (ideally from actually using ShuttleX).

## Ideas

- **Suggest favoriting a frequently-used host** — instead of a passive "recent" list (deliberately not built), proactively nudge: "you've connected to *X* N times in the last Y — add it to favorites?". More in the spirit of the app than a recents list (it reinforces the curated **★ Favorites** rather than adding a parallel history). Cost to weigh: needs a **local per-host connection log** (counts + timestamps) — new persistent state and a small privacy surface (a record of your access patterns) — plus careful, non-nagging suggestion UI and threshold tuning, all to save a single star-click on a host you already see. Build only if the friction is actually felt in daily use, not on spec.
- **Spotlight integration via App Intents** — surface entries as App Shortcuts so ⌘Space → "sx pve01" → Enter launches a connection from Spotlight (suggested by @deepcoder). Technically feasible (App Intents appear in Spotlight on modern macOS), but real work: an intents layer over the host list, kept in sync with all three sources. Note: the **global hotkey** already provides the same keyboard-only flow (hotkey → type → Enter) without Spotlight — so this is polish, not a gap.
- **Copy the connection string from the editor** — today "Copy SSH command" is only on the menu rows, not on the rows in the server editor (suggested by @deepcoder, #3). Understood and consistent in principle, but no felt need in daily use — the menu is where you copy from anyway. Build it if a second person runs into it.
- **A quicker route from the menu to the editor** — a direct way into "Add / edit servers…" from the dropdown instead of going through Settings (suggested by @deepcoder, #3). Worth noting *why* this is deferred rather than judged on merit: it's a **discovery** problem, not a convenience one — anyone who already knows where the editor lives can't feel the benefit, so the maintainer is the wrong measuring instrument here. One report is thin evidence; a second one would settle it.
- **Separate tag search from free-text search** — e.g. `tag:prod` to match only tags, instead of tags and names matching the same query (suggested by @deepcoder, #3). A real annoyance when you lean on tags; parked because tags see little use here. Revisit when they do.
- **Confirm before connecting (optional, default off)** — an optional "are you sure?" prompt before opening sensitive hosts (e.g. anything tagged `prod`). Terminal-agnostic.
- **Public-key clipboard helper** — store your public key once (paste it, or point at a `.pub` file in Settings); a **"Copy public key"** action then drops it on the clipboard, ready to paste into `~/.ssh/authorized_keys` on a target box. **Explicitly *not* SSH key management** — no `ssh-copy-id`, no agent integration, nothing pushed anywhere. It's purely a time-saver for the manual copy-paste step you'd do by hand anyway, and it works regardless of where your keys actually live (disk, 1Password, Secretive). No security concern — a public key is public. Design note: the key is **the same for every server**, so it belongs as a **single global action** (Settings / the menu-bar right-click menu), *not* a per-server item. Pairs with the existing "Copy SSH command". Thoughts welcome — open an issue/discussion if you'd use this or see it differently.
- **Off-main-thread I/O** — move JSON/XLSX work off the main thread. Deferred: current files are tiny (KB), so it would be premature optimization.
- **XLSX worksheet selection** — let the import pick a sheet in multi-sheet workbooks. Currently the first worksheet is used.
- **Merge top-level (ungrouped) hosts** — finer merge behavior for ungrouped entries. Edge case.
- **Swift 6 language mode** — the package builds in Swift 5 mode (`swiftLanguageModes: [.v5]`) to avoid strict-concurrency churn. Migrating to `.v6` would surface potential data races at compile time, but needs a concurrency audit of the app state and AppKit statics.

## Review findings (known, deliberately deferred)

From a full code review (1.14.2). None of these hurt in practice today; they're logged so we can react quickly if a matching issue ever comes in.

- **A favorited host highlights twice in keyboard nav** — the ★ Favorites row and the group row share one `SSHHost.id`, so selection lights both and `scrollTo` is ambiguous. Fix: render-scoped ids (`group + host.id`).
- **Import preview builds 3× per render** — `previewFile` is computed; `groupCount`/`totalServers`/`previewGroups` each rebuild it on every body evaluation. Cache in `@State`, invalidate on `target` change. Only matters for very large sheets.
- **AppleScript runs on the main thread** — Terminal.app's new-tab wait loop can beachball up to ~2 s. Move to a background queue (pattern exists via `onAsyncError`).
- **Remote fetch has no size cap** — `URLSession.data` loads the whole response into RAM; a misconfigured URL could deliver hundreds of MB. A ~5 MB limit with a clear error would do.
- **Remote user/favorite overrides are keyed by host:port only** — switching to a different remote URL inherits overrides for identical host:port entries. Usually the right call ("same machine"); could mis-hit across disjoint RFC1918 networks. Keying by URL would fix it at the cost of losing overrides on any URL change.
- **Duplicating a copy yields `-copy-copy`** — cosmetic; a counter (`-copy 2`) would be nicer.

## Known limitation

- **Signing & notarization** — would let the app run on other Macs without the Gatekeeper approval step, but requires a paid Apple Developer account ($99/year). Until then, see [Installation](Installation) for the one-time approval.

## Considered but dropped

- **URL entries / other protocols (`https://`, `vnc://`, `rdp://`)** — an entry type that opens a URL instead of launching ssh, so one box could have both an ssh entry and e.g. its Proxmox web UI. It was **built, shipped in the 1.16.0 betas, and then left out of the stable product on purpose.** **ShuttleX is an SSH launcher, not a general-purpose app launcher for macOS** — that is the whole product. Opening web UIs, screen sharing and RDP widens it into something else, and the pull doesn't stop there: within a day the beta had already produced follow-up asks for `rdp://`/`vnc://` URL-syntax helpers, and credential handling is the step after that. One clear purpose is worth more than covering adjacent ones. Use the right tool for those targets (a browser bookmark, Screen Sharing, an RDP client) — ShuttleX connects you over SSH.
  **If you want it anyway:** the [`v1.16.0-beta.1`](https://github.com/DasDuo/ShuttleX/releases/tag/v1.16.0-beta.1) / [`beta.2`](https://github.com/DasDuo/ShuttleX/releases/tag/v1.16.0-beta.2) prereleases stay published and contain the feature — frozen, with no fixes and no further betas. The code also stays in history as a single commit (`97d122a`), so `git cherry-pick 97d122a` onto a fork of `main` puts URL entries on top of the current release. It's MIT-licensed.
- **Custom icons per entry (favicons)** — defining an image URL per server to show in the menu. **Dropped.** It would make ShuttleX fetch images from remote servers whenever the menu is populated: network traffic from a menu-bar app, a cache to manage, and a privacy leak (every menu open announces itself to those hosts) — all for decoration. **Tags** and **★ Favorites** already solve "spot the right host fast", without touching the network.
- **Password manager integration (Apple Passwords / 1Password)** — substituting SSH passwords from a password manager. **Dropped on principle.** ShuttleX never handles credentials: it builds an `ssh` command and hands it to your terminal — authentication is between `ssh`, your keys and your agent (Secretive, 1Password's SSH agent, …), which is exactly where it belongs. Injecting passwords into terminal sessions is something this app will not do.
- **Recents list** — a "recently connected" section at the top of the menu. **Dropped on purpose.** It optimizes the wrong axis for high-stakes work: *recency* instead of *intent*. In an incident (e.g. a prod outage), muscle-memory clicks the top item — and if that's a stale Dev host you just used, you connect to the wrong environment. ShuttleX is a **curated, intent-first launcher**, not a session history; the safe pattern is making the *right* host obvious (groups, **★ Favorites**, `prod` tags/badges), not surfacing whatever you touched last. The convenient half of the idea is kept as the "suggest favoriting a frequently-used host" idea above — opt-in, no always-on top-of-list hazard.
- **Terminal profiles per server** — launching a connection with a named terminal profile (e.g. a red "Prod" window). **Dropped on purpose.** ShuttleX supports seven terminals (Terminal.app, iTerm2, Ghostty, Warp, Alacritty, kitty, WezTerm), and only the two AppleScript-driven ones (Terminal.app, iTerm2) have a named-profile concept at all — the CLI terminals don't. Even on those two it isn't reliable: the **profile has to already exist** (we can only reference, not create it), it can't be enumerated dependably (iTerm2 with a custom prefs folder hides its profiles from the standard domain), and applying it via AppleScript behaves inconsistently. That's a lot of per-terminal special-casing for a result that silently does nothing in the common case — not worth it. If you want per-environment colors today, set a colored profile as the default in your terminal, or use the [tags](Server-sources) feature to spot `prod` at a glance.

## Done (recent)

- Optional server tags (off by default) — comma-separated tags per server, badges in the menu, searchable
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
