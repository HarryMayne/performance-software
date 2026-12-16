# Clipboard daemon (paste the previous item)

A background process that remembers the **one item that was on the clipboard before the current one**. Pressing **Control+Cmd+V** pastes that previous item, then puts the clipboard back as it was.

It exists because of the screenshots app: when every screenshot lands on the clipboard automatically, it overwrites whatever was copied a moment earlier. With this daemon, the overwritten text (or image, or file) is still one keystroke away. It is useful on its own too, for any "I copied over the thing I meant to paste" moment.

This document is a complete behavioural spec. See the [folder README](README.md) for how it is kept running.

## Platform and dependencies

- macOS, Python 3.12 in a dedicated virtual environment.
- PyObjC: `pyobjc-framework-Cocoa` and `pyobjc-framework-Quartz`.
- **Accessibility permission** for the venv's Python binary (System Settings → Privacy & Security → Accessibility). Without it the global hotkey cannot be installed.
- No menu bar icon, no window, no Dock icon, no network.

## Files

```
<install_dir>/clipboard/
  clipboard_daemon.py           the daemon
  clipboard_startup_check.py    watchdog run on wake (see folder README)
  com.clipboard.daemon.plist    LaunchAgent
  install.sh / uninstall.sh
  clipboard_daemon.log
  .clipboard_daemon.pid         singleton lock file
  clipboard_venv/
```

## Process behaviour

- Set the `NSApplication` activation policy to *accessory* before anything else, so no Dock icon ever flashes up.
- **Singleton:** non-blocking exclusive `flock` on the pid file; if it is held, log and exit. Exit with status 0 so the LaunchAgent does not treat a duplicate as a crash and relaunch it in a loop.
- SIGTERM and SIGINT terminate the application cleanly.
- Runs the standard `NSApplication` run loop. Both the polling timer and the event tap are attached to it.

## State

Two slots, held in memory only:

- `current`: what is on the clipboard now.
- `previous`: what was there before. Empty until the clipboard changes for the first time after launch.

Plus the pasteboard `changeCount` last seen.

History depth is deliberately two. Nothing is written to disk, so clipboard contents never outlive the process.

## Capturing the clipboard

A capture is a full copy of the general pasteboard: for **every pasteboard item**, for **every type** that item declares, the raw data bytes. So an item is stored as `{type identifier → bytes}` and the capture is a list of those.

Capturing every type is the point. Text keeps its rich-text and HTML flavours, images keep their image data, copied files keep their file URLs, and app-private formats survive, so a restored clipboard pastes exactly as the original would have.

Types with no data are skipped; an item with no data at all is skipped; an empty pasteboard captures as "nothing".

Writing a capture back: `clearContents()`, build one `NSPasteboardItem` per stored item, set each type's data, `writeObjects_`. **Immediately afterwards, set the last-seen `changeCount` to the pasteboard's new value**, so the daemon's own write is not mistaken for the user copying something.

## Tracking changes

A repeating timer fires every **0.3 s**:

1. Read `changeCount`. If unchanged, return.
2. Store the new count and capture the pasteboard. If the capture is empty, return.
3. **De-duplicate:** compute a fingerprint of the capture (the sorted `(type, bytes)` pairs of each item, as nested tuples) and compare with the fingerprint of `current`. If equal, return. Copying the same thing twice must not push the real previous item out of its slot.
4. Otherwise `previous ← current`, `current ← new capture`.

At launch, `current` is captured from whatever is on the clipboard and `previous` is empty.

## The hotkey

A `CGEventTap` on the **session** event tap, inserted at the head, default (active, not listen-only) option, for key-down and key-up events.

In the callback:

- If the event type is "tap disabled by timeout" (`0xFFFFFFFE`) or "tap disabled by user input" (`0xFFFFFFFF`), re-enable the tap, log it, and pass the event on. macOS disables a tap whose callback is slow; without this the hotkey silently dies.
- For a key event with key code **9** (V) and **both** Command and Control held:
  - On key-down that is **not an auto-repeat** (keyboard-event field *autorepeat* is 0), run *paste previous*.
  - **Swallow the event** (return nothing) for key-down and key-up alike, so the frontmost app never sees Control+Cmd+V.
- Every other event is passed through untouched. Plain Cmd+V is not intercepted.

If the tap cannot be created, log an error explaining that Accessibility permission is needed, print the same to stderr, and exit non-zero.

## Paste previous

1. If `previous` is empty, do nothing.
2. Remember `current` as the thing to restore.
3. Write `previous` to the clipboard.
4. Post a synthetic **Cmd+V** (key code 9 down then up, Command flag only) at the HID event tap, from a private event source. Because it carries Command without Control, the daemon's own tap lets it through and the frontmost app pastes.
5. After **0.22 s**, write the remembered `current` back to the clipboard.

The delay gives the frontmost app time to read the clipboard before it is restored. If it is too short, a slow app pastes the restored item instead. 0.22 s is the value in use. Both clipboard writes update the last-seen `changeCount`, so neither the swap nor the restore rotates the two slots: after a paste-previous, `current` and `previous` are exactly what they were before it.

## Known trade-off

Control+Cmd+V is Finder's "move item here". With the daemon running, that shortcut is taken everywhere, Finder included. This was accepted; pick another combination if it matters to you.

## Installing and removing

`install.sh`: create the venv and install the two PyObjC packages if missing; copy the plist to `~/Library/LaunchAgents/`; boot out any running copy (wait up to 5 s), bootstrap the new one; print a reminder to grant Accessibility permission to `<install_dir>/clipboard/clipboard_venv/bin/python`.

`uninstall.sh`: boot out the agent, delete the plist from `~/Library/LaunchAgents/`, delete the pid file. Everything the daemon touches is the app folder plus that one plist.

## Logging

`clipboard_daemon.log`, lines formatted `YYYY-MM-DD HH:MM:SS [LEVEL] message`. Logged: initialisation, event tap created, event tap re-enabled, each paste-previous, shutdown signals, and the permission error. **Clipboard contents are never logged.**

## Acceptance checks

1. Copy `A`, copy `B`. Cmd+V pastes `B`. Control+Cmd+V pastes `A`. Cmd+V still pastes `B`.
2. Copy `A`, copy `B`, copy `B` again. Control+Cmd+V still pastes `A`.
3. Copy some text, take a screenshot (with the screenshots app running). Cmd+V pastes the screenshot; Control+Cmd+V pastes the text.
4. Copy formatted text from a web page, copy something else, Control+Cmd+V into a rich-text editor: the formatting is intact.
5. Copy a file in Finder, copy some text, Control+Cmd+V in another Finder window: the file is pasted.
6. Hold Control+Cmd+V down: it pastes once, not repeatedly.
7. Straight after launch, before anything new is copied, Control+Cmd+V does nothing.
8. Leave it running for a day and through sleep and wake: the hotkey still works.
