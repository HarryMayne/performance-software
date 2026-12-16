# Screenshots menu bar app

A macOS menu bar app that does two things:

1. **Auto-clipboard.** Every new screenshot is copied to the clipboard as soon as its file lands on disk, so a normal screenshot shortcut (Cmd+Shift+4 and friends) can be pasted straight away with Cmd+V. The file is still saved.
2. **Recent-screenshots dropdown.** Clicking the menu bar icon opens a small panel under it with the five most recent screenshots. Click one to copy it again; drag one out to drop the file into another app.

It also tidies up: screenshots older than 30 days are moved to the Trash.

This document is a complete behavioural spec. Give it to a coding agent and ask it to build the app; nothing else is needed. See the [folder README](README.md) for how this fits with the clipboard daemon and for how both are kept running.

## Contents

- [Platform and dependencies](#platform-and-dependencies)
- [Files](#files)
- [One-time macOS setup](#one-time-macos-setup)
- [Process behaviour](#process-behaviour)
- [Menu bar icon](#menu-bar-icon)
- [Watching for new screenshots](#watching-for-new-screenshots)
- [The dropdown panel](#the-dropdown-panel)
- [Panel interactions](#panel-interactions)
- [Live refresh](#live-refresh)
- [Retention](#retention)
- [Settings](#settings)
- [The floating preview trade-off](#the-floating-preview-trade-off)
- [Logging](#logging)
- [Design decisions and things that went wrong before](#design-decisions-and-things-that-went-wrong-before)
- [Acceptance checks](#acceptance-checks)

## Platform and dependencies

- macOS, Python 3.12 in a dedicated virtual environment.
- **Pure AppKit through PyObjC** (`pyobjc-framework-Cocoa`). No `rumps`, no other UI toolkit. A standard `NSMenu` cannot hold draggable thumbnails or custom drawing, which is why the dropdown is a custom panel.
- No network access, no extra macOS permissions. (Reading `~/Desktop` may trigger the usual one-off Files and Folders prompt for the Python binary.)

## Files

```
<install_dir>/screenshots/
  screenshots_menubar.py         the app: status item, panel, timers
  screenshots_data.py            folder listing, watcher, clipboard copy, config, retention
  screenshots_startup_check.py   watchdog run on wake (see folder README)
  com.screenshots.menubar.plist  LaunchAgent
  install.sh                     one-command setup
  data/config.json               settings (plus config.json.bak)
  screenshots_menubar.log        log
  .screenshots_menubar.pid       singleton lock file
  screenshots_venv/              virtual environment
```

Screenshots themselves live in `~/Desktop/screenshots/`.

## One-time macOS setup

The installer does this:

1. Create `~/Desktop/screenshots/` if missing.
2. Point macOS at it: `defaults write com.apple.screencapture location ~/Desktop/screenshots`, then `killall SystemUIServer`.
3. Leave the floating thumbnail preview **on** (do not touch `show-thumbnail`; see [the trade-off](#the-floating-preview-trade-off)).
4. Create the venv and install `pyobjc-framework-Cocoa`.
5. Create `data/`.
6. Copy the LaunchAgent plist into `~/Library/LaunchAgents/` and (re)start it: if the label is already loaded, `launchctl bootout gui/<uid>/<label>` and wait up to 5 s for it to go, then `launchctl bootstrap gui/<uid> <plist>`.

The installer is idempotent: running it again restarts the app.

To undo: `launchctl bootout gui/<uid>/com.screenshots.menubar`, delete the plist, `defaults delete com.apple.screencapture location`.

## Process behaviour

- **No Dock icon:** `NSApplication` activation policy is *accessory*.
- **Singleton:** on start, open the pid file for writing and take a non-blocking exclusive `flock`. If the lock is held, log a warning and **exit with status 0**. (Status 0 matters: the LaunchAgent restarts only on non-zero exits, so a duplicate launch must not look like a crash.) Write the PID into the file. Release the lock and delete the file on exit.
- **Wait for the window server:** before creating any UI, poll once a second for up to 30 s until `NSWorkspace.sharedWorkspace()` is available. At login the agent can start before the GUI session is ready.
- **Signals:** SIGTERM and SIGINT release the lock and exit 0.
- On launch, in this order: load config, apply the thumbnail preference, initialise the watcher, create the status item, start the poll timer, run a retention sweep, start the hourly retention timer.

## Menu bar icon

A coloured (non-template) 22 × 22 pt image, drawn in code:

- Background: rounded square filling the whole image, corner radius 5, sky blue RGB `(0.30, 0.70, 0.90)`.
- Foreground: four white viewfinder corner brackets. Line width 1.6, round caps. Each bracket is an L with arms 4.5 pt long, its corner 5.5 pt in from each edge.

A second image is the **"copied" icon**: the same blue rounded square with a white tick, line width 2.0, round caps and joins, through the points `(6, 11.5) → (9.5, 7.5) → (16, 15)` (origin bottom-left).

The status item has variable length and an autosave name (`"screenshots"`) so macOS remembers its position. Clicking it toggles the panel.

## Watching for new screenshots

A watcher polls `~/Desktop/screenshots/` on a repeating timer on the main run loop, every `poll_seconds` (default 1.0).

- **What counts as a screenshot:** a regular file directly inside the folder with extension `.png .jpg .jpeg .tiff .bmp .gif .webp` (case-insensitive). Subfolders are ignored.
- **Initialise:** at launch, record every existing screenshot path in a "known" set. Existing files are *not* copied to the clipboard.
- **Each poll:** list the folder. For each file not in the known set:
  - Check that it has finished writing: read its size; if 0, skip it this round; wait 100 ms; read the size again; if it changed, skip it this round. Skipped files are picked up by a later poll.
  - Otherwise add it to the known set, log `New screenshot detected: <name>`, and count it as new.
- **Prune:** remove from the known set any path no longer in the folder. This stops the set growing without bound, and means a file moved out and back in is detected again.
- **Auto-copy:** if the poll found new files, copy the **single newest** (by modification time) to the clipboard. One poll never writes the clipboard more than once.
- Any filesystem error during a poll is swallowed; the next poll tries again.

**Copying an image to the clipboard** (used by auto-copy, click-to-copy and the context menu): load the file as an `NSImage`, `clearContents()` on the general pasteboard, `writeObjects_([image])`. This puts *image data* on the clipboard, so it pastes as an image into chat boxes, documents and image editors. It does not put a file reference there; dragging from the panel is the way to hand over the file itself.

The menu bar icon does not change on auto-copy. Only a manual copy from the panel flashes the tick.

## The dropdown panel

The panel is a **dropdown anchored under the menu bar icon**, not a centred pop-up and not a separate window. It is rebuilt from scratch every time it opens, so it always shows the current folder contents.

### Window

- `NSPanel`, borderless, **non-activating** style mask, so opening it does not take focus away from the app being used (this is what lets a drag go into a full-screen app).
- Floating window level; collection behaviour "can join all spaces" + "full-screen auxiliary" so it shows over full-screen apps and on every Space.
- Not movable, does not hide on deactivate, has a shadow, clear background, not opaque.
- Content view is layer-backed with corner radius 12 and masks to bounds.
- Background: an `NSVisualEffectView` filling the panel, material *popover*, blending *behind window*, state *active*, same corner radius.
- On top of that, **one custom view that draws everything itself** (header, thumbnails, text, separator, footer). No subviews.

### Position

- Horizontally centred under the status item button: `x = button_window.midX − panel_w / 2`.
- 4 pt below it: `y = button_window.minY − panel_h − 4`.
- Clamp horizontally so the panel stays on the main screen with an 8 pt margin.
- If the button's window cannot be found, fall back to the top-right of the visible screen area, 20 pt in from the right.

### Layout

All values in points. Top to bottom:

| Element | Size |
|---|---|
| Outer padding | 10 on every side |
| Header (only when today's count > 0) | 20 high |
| Cards, one per screenshot, up to 5 | 56 high each, 4 gap between |
| Separator | 9 high zone with a 1 pt line through its middle |
| Footer action "Open Folder" | 28 high |

- **Header text:** `"<N> TODAY"`, where N is the number of screenshots in the folder whose modification date is today. If N is 0 the header row is omitted entirely and the panel is 20 pt shorter. System font 10 pt, semibold-ish weight (0.3), colour primary text at 50% alpha, left-aligned (1 pt in), vertically centred in its row.
- **Card:** thumbnail on the left, date and time on the right.
  - Thumbnail box: 76 wide × 50 high, inset 3 from the card's left, top and bottom. The image is scaled to fit inside the box with its aspect ratio kept, centred in the box, clipped to a rounded rectangle of radius 4, with a 0.5 pt border in black at 15% alpha.
  - Text starts 10 pt to the right of the thumbnail box. Two lines, 2 pt apart, vertically centred as a block in the card: the **day** (system 11 pt regular, primary text colour) and under it the **time** (system 11 pt regular, primary text at 55% alpha).
  - Day is `Today`, `Yesterday`, or `14 Dec` style (`%d %b`), decided by comparing **calendar dates**, not by elapsed hours. Time is 24-hour `%H:%M`. Both come from the file's modification time. If the file cannot be read, day is `Unknown` and there is no time line.
  - Newest first.
- **Empty state:** when there are no screenshots, the card area is 40 pt high and shows `No screenshots yet`, system 13 pt weight 0.3, primary text at 45% alpha, centred in the space between the header and the footer.
- **Separator:** 1 pt line, grey `(0.56, 0.56, 0.58)` at 22% alpha, inset 2 pt from the content edges.
- **Footer action:** the title centred in its row, system 12 pt medium (weight 0.23), primary text colour. The footer is a list of `(title, callback)` pairs so more actions can be added; rows stack upward from the bottom with a 1 pt gap.

Colours: primary text `(0.11, 0.11, 0.12)`; accent (hover) `(0.30, 0.70, 0.90)`.

### Width

The panel is as narrow as its content allows:

```
panel_w = 10 + 3 + 76 + 10 + widest_text + 3 + 10
```

where `widest_text` is the widest day or time string among the cards, measured in the 11 pt font. Then take the maximum of that, the header text width + 22, the widest action title + 36, and 140. The margins come out symmetric.

### Height

```
panel_h = 10 + header_h + cards_h + footer_h + 10
header_h = 20 if there is a header else 0
cards_h  = n × 56 + (n − 1) × 4   (40 when n = 0)
footer_h = 9 + 28
```

## Panel interactions

The custom view tracks the mouse itself (a tracking area with mouse-moved and entered/exited events, active always) and hit-tests against the stored card and action rectangles.

| Input | Result |
|---|---|
| Hover a card | Rounded highlight behind the row: white at 15% alpha, radius 6 |
| Hover the footer action | Rounded highlight in the accent colour at 16% alpha, and the title turns the accent colour |
| **Click a card** (mouse down and up on the same card, no drag) | Copy that image to the clipboard, flash the tick icon in the menu bar for 0.8 s, close the panel |
| **Drag a card** (mouse moves more than 3 pt from the mouse-down point) | Start a file drag, operation *copy*. The pasteboard item carries the screenshot's **file URL**. The drag image is an 80 × 60 thumbnail at 80% opacity, centred on the cursor. When the drag session ends, wherever it ends, close the panel |
| **Right-click a card** | Context menu: **Copy** (same as click), **Reveal in Finder** (`open -R <file>`, then close), **Move to Trash** (trash the file, then rebuild the panel in place; it stays open) |
| Click "Open Folder" | Open `~/Desktop/screenshots/` in Finder (creating it if missing), close the panel |
| **Esc** | Close the panel |
| Click anywhere outside the panel | Close the panel |
| Click the menu bar icon again | Close the panel |

Implementation notes:

- The panel is made key and the custom view is made first responder when shown, so Esc reaches it. The view must return true from `acceptsFirstResponder`.
- Click-outside uses a **global** event monitor for left and right mouse-down, installed when the panel opens and removed when it closes.
- The context menu items target the view; each carries the card index as its represented object.
- "Move to Trash" uses `NSFileManager.trashItemAtURL` so the file is recoverable. Nothing in this app ever hard-deletes a file.

## Live refresh

While the panel is open, every poll tick computes a signature of what the panel should show: the list of `(path, modification time in whole seconds)` for the five newest screenshots. If it differs from the signature the panel was built with, the panel is rebuilt in place (and made key again). A new screenshot, a deletion or a retention sweep therefore shows up within about a second without reopening the panel.

## Retention

- Screenshots whose modification time is more than `retention_days` × 24 h old are moved to the **Trash**. `0` means keep forever.
- Only supported image files directly inside the screenshots folder are touched.
- The sweep runs once at launch and is then checked hourly, but does real work **at most once per calendar day**: it remembers the date of the last sweep and returns early if that is today.
- Logs each file moved and a summary count. If the panel is open and something was trashed, the panel refreshes.

## Settings

`data/config.json`, read once at launch (restart the app to apply a change):

| Key | Default | Meaning |
|---|---|---|
| `retention_days` | `30` | Days before a screenshot is moved to the Trash. `0` = never |
| `disable_thumbnail` | `false` | Turn off the macOS floating preview for instant capture (see below) |
| `poll_seconds` | `1.0` | Seconds between folder polls |

- Loading merges the stored values over the defaults, ignores unknown keys, and never raises: if the file is missing or corrupt it tries `config.json.bak`, then falls back to defaults.
- Saving writes only the known keys, atomically: copy the current file to `.bak`, write a temp file in the same folder, `os.replace` it into place.

There is no settings UI. The file is edited by hand.

## The floating preview trade-off

After a screenshot, macOS shows a floating thumbnail in the bottom corner for about 5 seconds and **only writes the file to disk when that thumbnail goes away** (it times out, is swiped away, or is clicked). The app cannot see the file before then. There are two mutually exclusive choices:

- **Keep the preview (default).** The lag is accepted. Auto-clipboard fires, and an open panel updates, within about a second of the file landing.
- **Instant capture (`disable_thumbnail: true`).** The preview is switched off so files are written immediately, at the cost of losing the preview and its markup tools.

At launch the app applies the setting: read `defaults read com.apple.screencapture show-thumbnail` (unset means on), and only if it differs from what the config wants, `defaults write com.apple.screencapture show-thumbnail -bool <true|false>`. The capture service reads this preference for each shot, so no `SystemUIServer` restart is needed.

Do not disable the preview by default.

## Logging

One log file, `screenshots_menubar.log`, lines formatted `YYYY-MM-DD HH:MM:SS [LEVEL] message`. The LaunchAgent also sends stdout and stderr there. Logged: start with PID, window server ready, watcher initialised with N existing files, each new screenshot detected, each clipboard copy with its path, each file moved to the Trash, retention summaries, thumbnail preference changes, shutdown signals, and exceptions from action callbacks and the retention sweep.

## Design decisions and things that went wrong before

- **Dropdown, not a pop-up.** An earlier version opened a separate centred panel with a two-column thumbnail grid. The anchored dropdown replaced it; don't build the grid.
- **Draw everything in one view.** Building cards out of subviews led to thumbnails spilling over rounded corners. One `drawRect` with an explicit clip path per thumbnail does not.
- **Grey text disappears on the popover material.** Plain secondary grey is nearly invisible on the translucent background. Header and empty-state text use the *primary* colour at reduced alpha (0.5 and 0.45) instead.
- **Keep the macOS preview on by default.** It is tempting to switch it off to remove the lag; the preview is worth more than the second or two saved.
- **Trash, never delete.** Both the context menu and retention move files to the Trash.
- **Non-activating panel.** If the panel activates the app, dragging into a full-screen app breaks and the app being used loses focus.
- **Exit 0 on a duplicate launch**, or the LaunchAgent treats it as a crash and relaunches in a loop.

## Acceptance checks

1. Take a screenshot. Within about a second of the floating preview disappearing, Cmd+V pastes the image. The log has `New screenshot detected` and `Copied to clipboard` lines.
2. Restart the app with screenshots already in the folder: the clipboard is not touched.
3. Click the icon: the panel appears directly under it with up to five thumbnails, newest first, with `Today` / `Yesterday` / `14 Dec` and a 24-hour time, and `N TODAY` at the top when N > 0.
4. With an empty folder the panel says `No screenshots yet`, has no header, and still has "Open Folder".
5. Click a thumbnail: the panel closes, the icon shows a tick for under a second, and Cmd+V pastes that image.
6. Drag a thumbnail into a chat box or a Finder window: the file arrives and the panel closes.
7. Right-click a thumbnail, "Move to Trash": the file is in the Trash and the panel updates without closing.
8. With the panel open, take another screenshot: it appears at the top of the panel without reopening.
9. Esc, a click elsewhere, and a second click on the icon each close the panel. Opening the panel does not take focus from the frontmost app.
10. Start a second copy of the app by hand: it exits at once and the first keeps running.
11. Set `retention_days` to 1, restart: screenshots older than a day are in the Trash, and the sweep is logged once, not every hour.
12. `kill -9` the app: it is back within about 30 seconds.
