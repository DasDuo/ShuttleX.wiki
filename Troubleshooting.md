# Troubleshooting

## "ShuttleX isn't allowed to control …"

macOS needs permission for ShuttleX to drive your terminal.

- **Automation:** *System Settings → Privacy & Security → Automation* → enable the terminal under ShuttleX.
- **Accessibility** (only for Terminal.app "new tab"): *System Settings → Privacy & Security → Accessibility* → enable ShuttleX.

## Gatekeeper blocks the app

The app is ad-hoc signed, not notarized. Approve it once:

```sh
xattr -dr com.apple.quarantine /Applications/ShuttleX.app
```

or *System Settings → Privacy & Security → "Open Anyway"*.

## The app icon is stale in Finder/Dock

macOS caches icons aggressively. Refresh with:

```sh
killall Dock Finder
```

(or log out and back in).

## "No servers found" after import

Make sure the spreadsheet has a header row with recognizable column names (User, Server DNS, Server IP, Cluster, Stage) or the columns in that fixed order. Rows whose connection fields contain spaces or shell symbols are skipped on purpose (see [Table import → Safety](Table-import)).

## Launch at login doesn't stick

Run the app from `/Applications` (not from the build folder or the Downloads zip).

## Nothing happens / wrong terminal opens

Check the selected terminal in the dropdown footer or Settings. ShuttleX only lists terminals that are installed; if yours isn't listed, install it or pick another.

## The servers file won't load

ShuttleX names the spot when it can: *"Can't read the servers file — `groups[0].hosts[1]` is missing the field `name`."* The path counts from zero, so `groups[0].hosts[1]` is the **second** server in the **first** group.

A plain *"not valid JSON"* means the structure is broken rather than a single field — a missing bracket, quote or comma. Neither macOS JSON parser reports a line number for that, so the quickest fix is to open the file (Settings → **Show in Finder**) and paste it into any JSON validator, or to restore the [last backup](Backups) and redo the change in **Add / edit servers…**, which always writes valid JSON.

Trailing commas are fine, incidentally — `{"a": 1,}` parses without complaint.

## Reporting a bug: collecting a log

ShuttleX logs what it does with its own windows and menu — why the panel opened or closed, where a click landed, which source was loaded. Nothing about your servers is written to the log.

Run this in Terminal, reproduce the problem, then copy the output into the issue:

```sh
log stream --predicate 'subsystem == "com.marek.ShuttleX"'
```

If the app crashes instead, the report is more useful — the newest file here:

```sh
ls -lt ~/Library/Logs/DiagnosticReports/ | grep -i shuttlex | head -3
```
