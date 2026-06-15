# Roadmap / Backlog

Ideas and deferred work. Nothing here is committed to a timeline.

## Backlog

- **Per-host / per-stage terminal profiles** — an optional terminal profile per entry (or derived from the Stage), e.g. a red background for `Prod` servers as a safety cue. Inspired by SSHMenu's per-connection profiles.
- **Off-main-thread I/O** — move JSON/XLSX work off the main thread. Deferred: current files are tiny (KB), so it would be premature optimization.
- **XLSX worksheet selection** — let the import pick a sheet in multi-sheet workbooks. Currently the first worksheet is used.
- **Merge top-level (ungrouped) hosts** — finer merge behavior for ungrouped entries. Edge case.

## Known limitation

- **Signing & notarization** — would let the app run on other Macs without the Gatekeeper approval step, but requires a paid Apple Developer account ($99/year). Until then, see [Installation](Installation) for the one-time approval.

## Done (recent)

- In-app server editor (add/edit/delete)
- Space-shuttle app icon
- Search across group names
- New window when the terminal isn't running yet
- Command-injection hardening (shell-quoting + import validation)
- Backup history & configurable JSON path
- English UI, tests, CI
- DMG download (drag-to-install), built and attached to releases automatically
