# Daily check-in

A macOS app that asks one question at the end of each working day, "how was today?", and over time shows what your good days have in common.

1. **The check-in.** At 17:45 on weekdays a small native window asks for three scores from 1 to 10: Productive, Focused and Energised, plus an optional note. It takes about five seconds: three digits and Return.
2. **The stats window.** Five sections: Overview, Trends, Patterns, Insights and Apps. The first three describe the scores. Insights relates them to whatever else you log (sleep, exercise, when you stopped using the laptop). Apps compares screen time on your best and worst days.

Everything stays on the machine, in plain JSON files. No network access and no account.

This document is a complete behavioural spec. Give it to a coding agent and ask it to build the app. It is written so that it can be built in stages: **the check-in, the store and the first three sections need no other data and no special permissions.** Insights and Apps are optional layers on top.

## Contents

- [Choose what to build](#choose-what-to-build)
- [Platform and dependencies](#platform-and-dependencies)
- [Files](#files)
- [The store](#the-store)
- [The daemon](#the-daemon)
- [When not to interrupt](#when-not-to-interrupt)
- [The menu](#the-menu)
- [The check-in window](#the-check-in-window)
- [The stats window](#the-stats-window)
- [Overview](#overview)
- [Trends](#trends)
- [Patterns](#patterns)
- [Data sources for Insights](#data-sources-for-insights)
- [Insights: the method](#insights-the-method)
- [Insights: the display](#insights-the-display)
- [Screen time data](#screen-time-data)
- [Apps](#apps)
- [Statistics library](#statistics-library)
- [Installing and staying alive](#installing-and-staying-alive)
- [Tests](#tests)
- [Design decisions and things that went wrong before](#design-decisions-and-things-that-went-wrong-before)
- [Acceptance checks](#acceptance-checks)

## Choose what to build

| Stage | Gives you | Needs |
|---|---|---|
| 1. Core | Check-in, daemon, menu, Overview, Trends, Patterns | Nothing extra |
| 2. Insights | Which logged habits go with better days | At least one other daily log, and about 12 scored days |
| 3. Apps | Screen time by category, best days against worst days | Full Disk Access for the app's Python |

**On a work-managed laptop**, check three things first. Full Disk Access may be locked by the administrator: if so, build stages 1 and 2 only. LaunchAgents and Homebrew may be restricted. And the notes and app-usage logs are personal data sitting on an employer's machine: keep the data folder out of synced or backed-up work folders, or leave out stage 3. Every optional source must fail quietly, so a build without permissions still works.

Things worth changing to taste, all constants at the top of a file: the prompt time (17:45), the cutoff (23:00), the re-prompt gap (30 minutes), the working days (Monday to Friday), and the three dimensions.

## Platform and dependencies

- macOS 14 or later, Python 3.12 in a dedicated virtual environment.
- `pyobjc-framework-Cocoa` for all UI. `pyobjc-framework-Quartz` for reading window titles in the meeting check; without it those checks silently do nothing.
- `rumps` only if you want the menu bar item to use it. Plain AppKit is fine.
- **No numpy, scipy or pandas, and no database.** The statistics are small enough to write in plain Python.
- Native windows only. Never open a Terminal window or a web page for anything the user sees.

## Files

```
<install_dir>/checkin/
  checkin_daemon.py         background process: decides when to ask
  checkin_window.py         the check-in window (run as a subprocess)
  checkin_stats_window.py   the stats window (run as a subprocess)
  checkin_widgets.py        colours, text and shape helpers, layout stack, cards, controls
  checkin_charts.py         every custom-drawn chart and list
  checkin_data.py           the store, period selection, descriptive statistics
  checkin_features.py       data sources, lags, sleep debt, alignment      (stage 2)
  checkin_statistics.py     the statistics library                         (stage 2)
  checkin_insights.py       headline, recipe, signals, model               (stage 2)
  checkin_phone.py          iPhone usage snapshot                          (stage 3)
  checkin_apps.py           per-app usage snapshot and comparison          (stage 3)
  checkin_startup_check.py  watchdog run on wake
  run_tests.py
  install.sh
  com.checkin.daemon.plist
  data/
    checkin_log.json        the scores
    ui_settings.json        chart options
    phone_log.json          (stage 3)
    app_log.json            (stage 3)
```

Keep the layers separate: the data and insights modules return plain values and never import AppKit; the views only draw. The window is a separate process from the daemon, so a UI crash cannot take the daemon down.

## The store

`data/checkin_log.json` is `{"entries": [...]}`, sorted by date, at most one entry per date.

A scored day:

```json
{"date": "2026-03-10", "productive": 8, "focus": 7, "energy": 6,
 "responded_at": "2026-03-10T17:46:02", "notes": "optional, key absent if empty"}
```

A day off:

```json
{"date": "2026-03-11", "day_off": true, "responded_at": "2026-03-11T17:45:20", "notes": "optional"}
```

- A day off **counts as answered** (no more prompts that day) and is **excluded from every statistic**.
- Saving an entry for a date replaces any entry already there, including a day off.
- **Writes are atomic with a backup:** copy the current file to `.bak`, write a temp file in the same folder, `os.replace` it into place. Remove the temp file on failure.
- **Loads never crash:** try the main file; if it is missing or corrupt, try `.bak` and, if that works, restore it as the main file; otherwise return an empty log.
- Use the same two functions for every JSON file in the app.

## The daemon

One headless process, running permanently, that loops every 60 seconds.

It launches the check-in window when **all** of these hold:

1. Today has no entry (neither scored nor day off).
2. No check-in window that it launched is still open.
3. It is Monday to Friday.
4. The time is from 17:45 up to, but not including, 23:00.
5. At least 30 minutes have passed since it last launched the window.
6. Nothing says [not to interrupt](#when-not-to-interrupt).

If only the last condition fails, it does nothing and **does not update the last-prompt time**, so the question appears within a minute of the meeting or film ending. Dismissing the window without answering means it comes back 30 minutes later, until 23:00. After that the day is simply left blank. There is no catch-up for missed days: a score given days later is not worth having.

Each loop also:

- Notices when a launched window has exited and forgets it.
- **Closes a stale window.** If the open window was launched on an earlier date, terminate it (wait 3 s, then kill). This runs before the weekday and time checks, so a Friday window is cleared on Saturday.
- Refreshes the screen-time snapshots once when the calendar day changes, and once at startup (stage 3). Errors are logged and ignored.

Process behaviour: singleton through a non-blocking exclusive `flock` on a pid file (a second copy exits with status 0); SIGTERM and SIGINT end the loop cleanly; log to a file with timestamps.

## When not to interrupt

The automatic check-in is held back while the user is in a call, watching something, or presenting. Anything the user opens from the menu always opens.

Put this in its own module with a single `should_suppress()` function. Every detector returns false on any error, and an error in the whole check means "do not suppress".

**In a call** if any of:

| Signal | How |
|---|---|
| Camera in use | `ioreg -r -c AppleH13CamIn -l` contains `"FrontCameraActive" = Yes` (Apple silicon) |
| Zoom | a process named exactly `CptHost` exists; it only runs during a meeting |
| Microsoft Teams | a Teams window title contains `meeting`, `call with`, ` \| call` or `screen sharing` |
| Google Meet | a browser window title contains `google meet` or starts with `meet - ` |
| FaceTime | FaceTime has a titled window |
| Slack | a Slack window title contains `huddle` |

For Teams, **skip titles whose first segment (before the first ` | `) is a browsing section**: Activity, Chat, Teams, Calendar, Calls, Files, Apps and so on. The main window's title includes the name of the open chat, and a chat called "Team Meeting" is not a call.

**Watching** if any of:

- `pmset -g assertions` shows a `PreventUserIdleDisplaySleep` assertion with a media name (`video wake lock`, `blink media playback`, `video playing`, `media playback`) or owned by a video or presentation app (TV, VLC, IINA, QuickTime, Keynote, PowerPoint). Players hold this while playing and release it on pause.
- CoreAudio's process list (macOS 14.4+) says the process producing sound is a browser or a video app. Music and podcast apps do not count.

**Presenting:** a flag file the user can set by hand from the menu, optionally with an expiry time.

Two notes. A LaunchAgent usually has no Screen Recording permission, so **window titles come back empty in the daemon** even when the same code works in a terminal; the camera, process, wake-lock and audio signals are the ones that can be relied on. And do not use microphone activity: dictation tools trigger it all day.

## The menu

Give the app a small menu, either its own menu bar item or a submenu of a hub you already have. For its own item: a 22 × 22 pt rounded square, corner radius 5, purple `(0.55, 0.30, 0.78)`, non-template, with today's productive score in white, or a dash if there is none.

| Item | Shows or does | Enabled when |
|---|---|---|
| `Today: …` | `Today: 8/10  (F:7 E:6)`, `Today: Not checked in`, `Today: Day off` or `Today: Weekend` | never (label) |
| `This week: …` | `This week: 7.3 avg (3 days)`, or `This week: —` | never (label) |
| Check in now | opens the check-in | weekday, no entry today |
| Update today | opens the check-in with today's answers filled in | weekday, today is scored |
| Mark today as day off | writes the day-off entry without opening a window | no entry today |
| View stats | opens the stats window | always |

Refresh it every 60 seconds. Do not open a second copy of a window that is already open.

## The check-in window

A plain titled window with an empty title, closable, not resizable, 420 × 448 pt, centred. Window level *modal panel* (8), collection behaviour "can join all Spaces" + "full-screen auxiliary", so it appears over a full-screen app. Activation policy *accessory*: no Dock icon. It activates itself when it opens.

### Layout, top to bottom, 24 pt padding

| Element | Detail |
|---|---|
| `Today` | 24 pt, medium |
| Date | `Tuesday, 10 March`, 13 pt, secondary colour |
| Three dimension blocks, 10 pt apart | see below |
| `Notes` label | 11 pt, medium, tertiary |
| Notes field | single line, 28 high, placeholder `Optional` |
| `Save` button | full width, 40 high, radius 8 |
| `Mark today as day off` | centred text link, 12 pt, tertiary, secondary on hover |

Each dimension block is a header row (name on the left, 13 pt medium; a two-or-three-word hint on the right, 12 pt secondary) and a row of ten buttons numbered 1 to 10, each 30 × 30 with a 5 pt gap, radius 7.

| Key | Name | Hint | Colour |
|---|---|---|---|
| `productive` | Productive | What got done | purple `(0.55, 0.30, 0.78)` |
| `focus` | Focused | Attention | blue `(0.30, 0.50, 0.85)` |
| `energy` | Energised | Capacity | green `(0.15, 0.68, 0.38)` |

An unselected button has a quiet system fill, a hairline border and the number in primary text; hover darkens the fill; the selected one is filled with the dimension's colour with a white semibold number. Only one per row. `Save` is grey and inert until all three rows have a score, then purple.

### Input

| Key | Result |
|---|---|
| `1`–`9`, `0` | Score the **first dimension that has no score yet**; `0` means 10. Ignored while the notes field is being edited |
| Return | Save, if all three are scored |
| Escape, or the close button | Close without saving; the daemon asks again later |
| Cmd+D | Mark the day off |

So a day is `8 7 6 Return`. Start with nothing focused, so the digits do not land in the notes field.

A note typed before clicking the day-off link is saved with the day off.

### The date guard

The window belongs to **the day it was opened**. That date is shown at the top and is the date that is recorded. If it is left open past midnight, or the laptop sleeps with it open, the scores must not be filed under the next day:

- A repeating timer, every 2.5 s, compares today with the launch date. If they differ, or the presenting flag has been set, close without saving.
- Saving and marking a day off check the date again first, and discard if it has changed.

`NSApp.stop_()` called from a timer does not take effect until the next event arrives, so post a dummy application-defined event straight after it, or the window's process hangs around.

### Command line

No arguments: exit 2 if today is already answered or it is a weekend. `--update`: open with today's entry filled in. `--weekend`: allow a weekend check-in. Exit 0 when something was recorded, 1 when dismissed.

## The stats window

A standard macOS window, built from native controls wherever one exists.

- Titled, closable, minimisable and resizable; 700 × 780, minimum content size 600 × 480; frame autosaved. Closing it ends the process.
- **Unified toolbar holding one native segmented control**, centred: Overview, Trends, Patterns, Insights, Apps. Not customisable, icon-only display mode so no label appears under it.
- Each section is its own vertical scroll view. Its content is a top-down stack of full-width rows that knows how to re-stack itself when a row changes height, so nothing is ever clipped and there are no fixed-height pages.
- A section is refreshed the first time it is shown. Data is loaded once, when the window opens.
- Command line: `--tab`, `--range 30|90|365|0`, `--dim aggregate|productive|focus|energy`.

### Look

- **Semantic system colours everywhere** (`labelColor`, `secondaryLabelColor`, `tertiaryLabelColor`, `controlBackgroundColor`, `separatorColor`, `windowBackgroundColor`), so dark mode works. The only fixed colours are the three dimension colours above, good `(0.15, 0.68, 0.38)`, bad `(0.80, 0.27, 0.27)`, and a muted purple `(0.60, 0.52, 0.78)` for "no judgement".
- Regular weight for nearly all text. Medium for headers and emphasis, semibold only for the one big number on a card. Monospaced digits for all numbers.
- Section header: uppercase, 11 pt medium, tertiary; optional explanatory line under it, 11 pt secondary, wrapped.
- Cards: control background, 1 pt separator border, radius 10, 14 pt padding.
- Stat card: 78 high, in a row of equal widths; title 11 pt uppercase tertiary, value 22 pt semibold, caption 11 pt secondary.
- Spacing: 20 pt window margin, 12 between rows, 22 before a section header, 6 between a header and its card.
- Chart tooltips: a small card (radius 7, hairline border) 8 pt above the point, kept inside the chart, flipping below when there is no room.
- Changes between −0.05 and +0.05 are shown in neutral grey, not green or red.

"The score" on Overview, Trends and Patterns means **productive**, unless stated. A missing value is always an em dash, never a zero.

## Overview

**Control row:** Week / Month segmented control; a small `Chart` pull-down; the period name on the right (`9 – 15 March 2026`, `30 Mar – 5 Apr 2026`, or `March 2026`); back and forward chevrons. Forward is disabled on the current period. Switching between Week and Month returns to the current one. Weeks start on Monday.

**Chart pull-down**, ticked items, remembered in `ui_settings.json`:

- `Scale: full 0 to 10` (default) or `Scale: fit to the data`
- `Line: period average` (default) or `Line: 7-day moving average`

**Summary card**, 138 high plus padding, in two halves with a vertical hairline between:

- Left (about 42% of the width, 236 to 300 pt): `Week average` or `Month average`; the average at 34 pt semibold; beside it `+0.4 vs previous week`, `No previous week` or `No check-ins yet`; then `3 of 5 weekdays`; then a row of small pills, one per weekday in the period.
  - Pill states: scored (purple, with the productive score inside when there is room), today and unanswered (purple outline with the day's initial), missed (grey fill), future (faint outline).
- Right: `Best` with the best day (`Wed 9`); then one row per dimension with its name, a 0 to 10 bar in its colour, the average, and the change against the previous period.

**Daily bars**, 250 high: one bar per calendar day in the period.

- Bars up to 28 pt wide in a week and 14 in a month, rounded, purple.
- A past weekday with no entry gets a short grey stub on the baseline. Weekends and future days get nothing.
- Labels: day initials in a week; in a month the 1st and every fifth day. Today's label is stronger, weekend labels fainter.
- **Fit to the data** sets the axis to one below the floor of the lowest value and one above the ceiling of the highest, within 0 to 10, and at least 3 units tall.
- The line is either a dashed purple line at the period average, labelled `avg 7.2`, or a smooth curve of the mean of the last seven *scored* days up to each date (which reaches back before the period, so the first bar has a proper average).
- Tooltip: the date, all three scores, and up to three wrapped lines of the note. Otherwise `No check-in`, `Weekend` or `Not yet`.

**Recent notes:** the three most recent entries that have one, whatever period is selected. Date, three coloured dots with scores, and the note cut to one line. Empty state: `Notes you add at check-in appear here.`

## Trends

Range control: 30 days, 90 days (default), 1 year, All.

- **Line chart**, 300 high: rolling means over the last seven *check-ins* (not calendar days) for all three dimensions. Productive is 2.2 pt wide and the others 1.6. Axis 1 to 10, month names along the bottom, legend at the top right laid out from measured text widths. Hovering shows a vertical guide, a dot on each line and the three values. With under two points: `Not enough check-ins for a trend yet.`
- **Three cards:**
  - Average, `productive, over 48 check-ins`.
  - Change: this range's average minus that of the same-length period before it. **If there is no earlier data, show a dash and `No earlier period to compare`**, never `+0.0`. For All, this card becomes `Since` with the date of the first check-in.
  - Best day: the highest score, with its date.

## Patterns

Same range control, defaulting to All.

- **By weekday**, 210 high: average per weekday, value above each bar, dashed line at the overall average. Bars at or above the average are purple, the rest grey. Saturday and Sunday appear only if they have data. Tooltip: `7.1 average over 14 days`.
- **Three cards:** Best day and Hardest day (weekdays with at least two entries, falling back to any), and Spread (`2 to 9`, `standard deviation 1.8`).
- **Score distribution**, 190 high: how many days got each score from 1 to 10, purple getting stronger with the score, count above each bar. Worth having: two clusters are invisible in an average.
- **By month:** a horizontal bar per month, newest first, with the average and number of days, and a dashed line at the overall average.

## Data sources for Insights

Insights reads other daily logs. Each source is one JSON file with `{"entries": [{"date": "YYYY-MM-DD", <metric>: <value>}, …]}`, and each is optional. Point it at whatever you already have: a wearable's export, a habit tracker, a script. If a log is in another format, write a small converter and do not teach the app a second format.

Two registries drive everything, so that adding a source means one line in each and nothing else:

- **Sources:** key, file, metric name, optional transform, and whether zero means missing. (Zero hours of sleep means the watch was not worn.)
- **Features:** key, label, lag in days, direction, unit, and the words for when it happened.

The set this was designed around:

| Feature | Unit | Lag | Direction | When |
|---|---|---|---|---|
| Sleep | hours | 0 | more is better | last night |
| Sleep debt (derived) | hours | 0 | less is better | prior nights |
| Bedtime | clock | 0 | earlier is better | last night |
| Exercise | minutes | 0 | more is better | same day |
| A daily habit (yes or no) | percent | 0 | more is better | same day |
| Laptop off | clock | 1 | earlier is better | last night |
| Morning start | clock | 1 | **no judgement** | this morning |
| Phone down | clock | 1 | earlier is better | last night |
| Phone use | minutes | 0 | less is better | same day |

**Get the lags right by asking which date each log files a night under.** The lag is how many days before the scored day to look. Sleep trackers date a night by the morning you wake, so last night's sleep is under today: lag 0. A log of when you stopped using the laptop usually files 00:40 under the evening before, so last night is under yesterday: lag 1. In the laptop log used here an entry dated D covers D 17:00 to D+1 17:00, which is why this morning's start is also lag 1. One mistake here pairs every score with the wrong night and nothing looks broken.

**Lags are fixed by reasoning, never chosen by trying several and keeping the strongest.** That would manufacture findings.

Late-evening clock times are stored as decimal hours with anything before noon counted as after midnight, so 00:45 becomes 24.75 and sorts after 23:30. Morning start is a plain clock time.

**Sleep debt** is a fading sum of recent shortfalls, after McCauley et al. (2013):

```
debt[t] = 0.75 × debt[t−1] + max(0, 8 − sleep[t−1])
```

It uses only nights *before* last night, because last night is already its own feature. Across a gap in the data, decay by a further 0.75 per missing day. Extend it one day past the last sleep entry so today has a value. Change 8 if you know your own need.

Load every source once per refresh into one object that answers "what was feature F for the day scored on date D", and pass it to all four analyses.

## Insights: the method

The target is one dimension, or by default the mean of all three. There are four layers, from most readable to most technical. **All of it is observational.** The wording says things "go with" a better day, never that they cause one.

### 1. Signals (one factor at a time)

For each feature with at least 8 paired days: Pearson *r*, two-tailed p-value, 95% Fisher interval. Sort by |*r*|. Stars at p < 0.05, 0.01 and 0.001.

### 2. Headline

One sentence about the strongest factor with p < 0.10, or the strongest overall if none qualifies. Never a "no judgement" factor.

`More sleep (last night) goes with a better day.` or `Earlier bedtime (last night) goes with higher focus.`

Confidence word: **strong** (p < 0.01 and n ≥ 30), **moderate** (p < 0.05), **tentative** (p < 0.10), otherwise **not yet clear**.

### 3. Best-day recipe

Needs 12 scored days. Only factors you can act on the same day, so not sleep debt and not morning start.

For each factor with at least 10 paired days:

1. Take the top third of days by score (at least 4). The **target** is the factor's median on those days (at least 3 with data).
2. **Typical** is the median over all days.
3. Split all days into those that met the target and those that missed it. Each side needs at least 3 days.
4. The **day boost** is the mean score of met days minus missed days, tested with Welch's t-test.
5. Skip a factor where one value makes up 85% or more of days: there is nothing to compare.

Show at most four, largest boost first, and only where the target is better than typical and the boost is at least 0.15. Colour the boost green only when p < 0.05.

The target comes from the same days it is then tested on, so the boost is flattering. Treat it as a suggestion to try, not a measured effect.

### 4. All factors together

Ordinary least squares on the mean of all three scores (whichever dimension is selected), with HC1 robust standard errors.

- Leave out any feature with values on fewer than 75% of scored days **before** dropping incomplete days, so one sparse source does not shrink the sample for all.
- Drop constant columns.
- From 15 complete days, add a time trend (days since the first, scaled 0 to 1), so a slow drift in scores is not credited to a habit that drifted too.
- Need at least 10 complete days and at least five more than the number of columns.
- Report standardised coefficients (coefficient × sd of the factor ÷ sd of the score) so different units can be compared.
- Confidence from the joint F-test: `explains real signal` (p < 0.05), `weak overall signal` (p < 0.15), otherwise `not yet distinguishable from noise`.

## Insights: the display

**Control row:** All, Productive, Focused, Energised; on the right, `64 weekdays tracked`. The switch changes the headline, recipe and signals.

| Card | Contents |
|---|---|
| Headline | The sentence at 15 pt medium, up to two lines; a confidence pill; `r = +0.41  ·  58 weekdays` |
| Best-day recipe | One row per factor: name; `AIM FOR` as a green pill (`7.8h`, `23:15`, `30 min`); `TYPICAL`; `HOW OFTEN` as a bar with a percentage; `DAY BOOST` (`+0.9`) |
| Signals for your day | One row per factor: `GOOD DAYS HAD` in words (`More sleep`, `Earlier bedtime`, `Less phone use`) with when it happened; a bar for the strength of the link; *r* with stars |
| All factors together | R², adjusted R² and n; the confidence words; up to five rows on a shared axis from `worse` to `better` with a centre line, each with a 95% whisker and its standardised coefficient |
| Timing and coverage | A sentence saying which factors refer to the night before, then days with data per source: `Sleep 58/64  ·  Exercise 61/64  ·  Phone use none` |

Signal colours: green when p < 0.10, grey otherwise, muted purple for "no judgement". In the model, bars are flipped so that right is always better: going to bed later with worse scores points left.

Empty states say what is missing and how much is needed: `Keep checking in. 6 weekdays so far; the first patterns appear around 12.`, `Needs about 8 weekdays (6 so far).`

## Screen time data

Stage 3. Both sources below are undocumented parts of macOS, need Full Disk Access for the venv's Python, and can change with any release. **Isolate them in their own modules, and treat unreadable as empty.**

**They only keep about three to four weeks**, so the app copies daily totals into its own logs once a day and keeps them for ever. Days still held by macOS are overwritten with fresh numbers, which also completes a day that was first copied half way through. Start collecting early: history cannot be recovered later.

**Laptop, per app.** `~/Library/Application Support/Knowledge/knowledgeC.db`, SQLite, opened read-only. Table `ZOBJECT`, rows where `ZSTREAMNAME = '/app/usage'`; the bundle id is `ZVALUESTRING`; duration is `ZENDDATE − ZSTARTDATE`. Times are seconds since 2001-01-01 UTC (add 978307200 for Unix time). Group by local date.

**iPhone, per app.** Available when the phone shares Screen Time across devices on the same Apple Account. Binary files in `~/Library/Biome/streams/restricted/App.InFocus/remote/<device id>/`, including its `tombstone` subfolder. The device id is yours: list the folder to find it and put it in the config. There is no published format; scan for a record of byte `0x21`, an 8-byte little-endian double (seconds since 2001), byte `0x32`, a length byte, then that many characters of bundle id. Accept it only if the time falls in a plausible range and the text looks like a bundle id. Remove duplicates and sort.

These are moments when an app came to the front, not durations. A gap of up to 5 minutes between events counts as use of the earlier app; a longer gap means the phone was put down and the next event starts a new pickup.

Per day, `phone_log.json` holds:

- `screen_min`: total minutes of use on that calendar day.
- `pickups`: number of sessions.
- `first_use`: first use between 05:00 and 17:00, decimal hours.
- `phone_off`: last use between 17:00 and 05:00 the next morning, filed under the evening's date, with +24 after midnight.

`app_log.json` holds per-day minutes per app, keys `L:<bundle id>` for laptop and `P:<bundle id>` for phone, leaving out anything under a minute.

**Names and categories.** An ordered list maps part of a bundle id to a friendly name and a category; the first match wins, so put narrow patterns above broad ones. Unknown apps get the most descriptive part of the bundle id, capitalised, in category Other. Categories: Deep work, Email, Comms, Browser, Social/News, Media, Utility, Other. What counts as deep work is personal, so go through your own top 30 apps when setting it up.

## Apps

**Week chart**, 260 high: a Screen Time style stacked bar per day, laptop and phone together, split by category, total hours above each bar, legend on top, chevrons to change week.

**Three cards:** Daily average (over days with data), Deep work (share of screen time), Most used (category this week).

**Good days vs hard days.** Rank the days that have both usage and scores by the mean of the three scores. Compare the top third with the bottom third (at least 3 days each, at least 6 in total).

- Total hours on best and worst days, and a sentence giving the difference if it is 0.3 h or more.
- For each category, its **share of the day's screen time** on best and worst days as paired bars, and the difference in percentage points. Up to seven categories with at least a 2% share.

**Apps that stand out.** Two columns of up to five: `More on good days` and `More on bad days`, by difference in share. An app must appear on at least two days in each group, have a 2% share in one of them, and differ by half a point.

Compare shares, not minutes. Bad days often have more screen time overall, so by minutes nearly every app looks like a bad-day app.

This section is a mirror, not advice: scrolling on a bad day is as likely to be a symptom as a cause. Keep it out of the regression.

## Statistics library

Plain functions on plain lists. Nothing here reads a file.

- Matrix multiply, transpose, and inverse by Gauss-Jordan with partial pivoting, returning nothing if singular.
- Regularised incomplete beta by continued fraction (Lentz), using the symmetry `I_x(a,b) = 1 − I_{1−x}(b,a)` when x is large. The Student t and F distributions both come from it.
- Pearson *r* with p-value and Fisher interval; nothing if either series is constant or there are fewer than 4 pairs.
- Welch's t-test with Welch-Satterthwaite degrees of freedom.
- OLS with HC1 errors: `n/(n−k) · (X'X)⁻¹ X' diag(e²) X (X'X)⁻¹`. Returns coefficients, robust errors, t, p, standardised coefficients, R², adjusted R² and the joint F-test; nothing when singular or n ≤ k.

## Installing and staying alive

`install.sh`, safe to run twice: create the venv, install the dependencies, create `data/`, copy the plist into `~/Library/LaunchAgents/`, boot out any running copy, bootstrap the new one.

LaunchAgent: `RunAtLoad` true; `KeepAlive` `{ SuccessfulExit: false }`; `ThrottleInterval` 30; `ProcessType` Interactive; stdout and stderr to the log; absolute paths to the venv's Python and the script.

**Wake watchdog.** The same pattern as in [the screenshots folder](../screenshots/README.md#keeping-them-running). One warning: a wake hook may run **as root**, where `~` is root's home and the GUI domain is wrong. So check for the running process first and stop if it is there, then find the logged-in user from the owner of `/dev/console` and use that uid in `launchctl kickstart -k gui/<uid>/<label>`.

**To pause it** for a while without uninstalling, do both of these. Booting it out alone only lasts until the next login:

```bash
launchctl disable gui/$(id -u)/com.checkin.daemon
launchctl bootout gui/$(id -u)/com.checkin.daemon
```

To resume, `launchctl enable` the same label, then `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.checkin.daemon.plist`. Scores are kept, but screen-time history is not collected while it is paused.

## Tests

One script, no framework, no UI, always against a temporary data folder.

- t and F distributions against published table values; incomplete beta symmetry.
- Pearson and Welch on small known examples; OLS against a closed-form fit; singular and too-small inputs return nothing.
- Clock parsing across midnight; value formatting.
- Sleep debt builds up and decays, including across a gap.
- **Lag alignment:** a lag-1 feature for the 11th comes from the entry dated the 10th.
- Sparse and constant features are dropped from the model.
- Store round trip, overwrite of the same date, recovery from a corrupted file.
- A day off counts as answered and is absent from statistics.
- Progress counts weekdays, not calendar days; the summary marks scored, missed, today and future correctly.
- A missing earlier period is reported as missing.
- **Planted effect:** on synthetic data where sleep drives the score, sleep ranks first, the recipe asks for more sleep, and the model recovers the slope.
- Saving after the date has changed records nothing; saving on the same day records the launch date.

For the windows, add an environment variable that renders the window to a PNG and quits, and another that forces light or dark. Look at every section in both. Off-screen rendering skips the window server's clipping, so finish with a real screenshot.

## Design decisions and things that went wrong before

- **Three scores, not one.** What got done, how well you concentrated and how much energy you had are different questions, and three keystrokes is still quick.
- **Weekdays only.** An early version counted "5 of 7 days tracked", which made a complete week look incomplete. Count against weekdays.
- **Scores filed under the wrong day.** A window left open overnight was answered in the morning and saved as the new day. Hence the launch date, the timer, the check on saving, and the daemon's own clean-up.
- **A false "in a meeting" is silent.** A Teams chat with "meeting" in its name once held back every prompt for days. Log each deferral with its reason, so that the absence of a question can be explained.
- **No arbitrary goal line.** An early version drew a dashed line at 7. A line at your own average means something.
- **No `+0.0` when there is nothing to compare.**
- **Native controls.** Hand-drawn pill buttons, bold text everywhere and fixed light-mode colours made it look like a web page. Segmented controls, regular weight and semantic colours fixed most of it.
- **Semantic colours already carry transparency.** Setting an alpha on `separatorColor` replaces its own and gives a heavy line. Resolve it to RGB first, then multiply the alphas.
- **Fixed-height pages clip.** Use the self-stacking rows from the start.
- **PyObjC:** method names on `NSView` subclasses need one underscore per argument, or the class fails to load. Keep a Python reference to every control target and delegate, or it is released and the control goes dead. Wrap drawing and event handlers in try/except and log: an exception there can take down the process.
- **A too-strict coverage rule hid the best predictors.** At 85% the model silently dropped sleep. Use 75%, and always show the coverage line.
- **The boost needs a test.** A raw difference between two groups of days always looks like advice.
- **A test-data option once overwrote the real log.** Do not build one into the app. Synthetic data belongs in the tests.

## Acceptance checks

1. On a weekday, set the prompt time to a minute from now and restart the daemon: the window appears, over a full-screen app too, with no Dock icon.
2. Press `8 7 6 Return`: the window closes, the entry is in the log with today's date, and it does not ask again.
3. Dismiss it with Escape: nothing is saved, and it returns after 30 minutes and not before.
4. Start a video call or play a video, then reach the prompt time: nothing appears. Stop it: the window appears within about a minute.
5. Mark a day off: no more prompts today, and the day is missing from every average and count.
6. Update today: the window opens with the scores and note filled in, and saving replaces the entry.
7. Force the launch date to yesterday (an environment variable for testing): the window closes itself within a few seconds and saves nothing.
8. Corrupt `checkin_log.json` by hand: the next read recovers from the backup.
9. Open the stats window with an empty log: every section opens and says what it is waiting for.
10. With data: resize the window narrow and tall in each section. Nothing overlaps or is cut off, in light and in dark mode.
11. Overview: step back through weeks and months; forward is disabled on the current one; the chart options survive closing the window.
12. With a sleep log connected, pick one scored day and check by hand that Insights pairs it with the right night. **Do this for every source, one by one.**
13. Remove Full Disk Access: the app still runs, and only the Apps section and phone rows are empty.
14. `kill -9` the daemon: it is back within about 30 seconds. Start a second copy by hand: it exits at once.
15. Pause it with the two commands above, then log out and in: it stays off.
