# Screenshots

Two small macOS background programs that together make screenshots frictionless:

| Spec | What it is | What you get |
|---|---|---|
| [menu-bar-app.md](menu-bar-app.md) | Menu bar app | Every screenshot is on the clipboard the moment it is saved. A dropdown under the icon shows the last five: click to copy, drag to drop the file. Old screenshots are moved to the Trash after 30 days. |
| [clipboard-daemon.md](clipboard-daemon.md) | Invisible daemon | Control+Cmd+V pastes whatever was on the clipboard *before* the current item, so a screenshot landing on the clipboard never costs you what you had copied. |

The workflow they add up to: take a screenshot with the normal macOS shortcut, press Cmd+V in the chat box or document you are working in. No hunting for the file on the Desktop, no dragging from Finder. If you need an older one, it is two clicks away in the menu bar. If the screenshot overwrote something you still needed, Control+Cmd+V has it.

The two are independent processes and either works without the other. Build the menu bar app first.

## Building them

Give a coding agent one spec at a time, for example:

> Build the app described in `menu-bar-app.md`. Follow the spec exactly, including the layout numbers. Put it in `~/tools/screenshots/`. When it is running, go through the acceptance checks at the end and tell me which you could verify.

Each spec ends with acceptance checks. Several need a person at the keyboard (taking a screenshot, dragging a thumbnail), so expect to do those yourself.

## Keeping them running

Both programs are meant to run permanently: across logins, sleep and wake, and crashes, with no manual restarts. Both use the same three layers.

### 1. LaunchAgent

A per-user LaunchAgent in `~/Library/LaunchAgents/` with:

| Key | Value | Why |
|---|---|---|
| `Label` | `com.screenshots.menubar` / `com.clipboard.daemon` | |
| `ProgramArguments` | the venv's `python`, then the script path | Absolute paths |
| `RunAtLoad` | `true` | Start at login |
| `KeepAlive` | `{ SuccessfulExit: false }` | Restart after a crash, but not after a clean exit |
| `ThrottleInterval` | `30` | At most one restart every 30 s |
| `ProcessType` | `Interactive` | Not throttled as background work, so polling timers stay on time |
| `StandardOutPath`, `StandardErrorPath` | the program's log file | |
| `WorkingDirectory` | the program's folder | |

### 2. Singleton lock

Each program takes a non-blocking exclusive `flock` on a pid file at start and exits cleanly if another copy holds it. Combined with `SuccessfulExit: false`, a stray second launch exits with status 0 and is not relaunched.

### 3. Wake watchdog

`launchd` restarts a process that dies, but after a long sleep a menu bar process is sometimes simply not there. A small watchdog script per program runs on every wake:

1. If the program's plist is not in `~/Library/LaunchAgents/`, log "not installed" and stop.
2. `pgrep -f <script name>`. If it finds a process, log "already running" and stop.
3. Otherwise delete the stale pid file and run `launchctl kickstart -k gui/<uid>/<label>`.

The watchdogs are triggered by [SleepWatcher](https://formulae.brew.sh/formula/sleepwatcher) (`brew install sleepwatcher`), run as its own LaunchAgent with `-w ~/.wakeup`. `~/.wakeup` is a shell script with one line per program, calling that program's watchdog with that program's venv Python and appending output to that program's log.

Look up the user's home directory and uid from the password database (for example Python's `pwd` module) and do not rely on `$HOME` or `$USER`: the wake hook may run with a minimal environment.
