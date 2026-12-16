# Trajectory viewer

A local web app for reading what an LLM agent did, one step at a time: what it reasoned, what it said, the tool call that followed, and what came back. It also shows how each run came out, lets you filter a folder of runs by any recorded score, and works the same whether the results are on your laptop or on a remote machine.

This is a full specification. Read [the general guide](README.md) first for the principles behind it. Experiments write their results in [the record format](record-format.md), so the viewer needs no code for a new experiment.

## Contents

1. [Stack and launch](#1-stack-and-launch)
2. [Architecture](#2-architecture)
3. [Layout](#3-layout)
4. [Visual design](#4-visual-design)
5. [How content is rendered](#5-how-content-is-rendered)
6. [Navigation and interaction](#6-navigation-and-interaction)
7. [The sidebar](#7-the-sidebar)
8. [Loading, empty and error states](#8-loading-empty-and-error-states)
9. [Reading results on another machine](#9-reading-results-on-another-machine)
10. [Features beyond viewing](#10-features-beyond-viewing)
11. [Speed](#11-speed)
12. [Code habits](#12-code-habits)
13. [Tests](#13-tests)
14. [Acceptance checks](#14-acceptance-checks)

## 1. Stack and launch

| | |
|---|---|
| Framework | SvelteKit 2, Svelte 5 with runes, TypeScript 5 (strict), Vite 6 |
| Adapter | `@sveltejs/adapter-node` |
| Rendering | `ssr = false`. The page is client-rendered from a JSON API |
| CSS | Plain CSS. One global file of custom properties, and a scoped `<style>` in each component. No Tailwind, no UI kit |
| Icons | Inline 16 × 16 SVG, stroke 1.5, `currentColor`. No icon library |
| Runtime dependencies | `marked` and `dompurify` (markdown), a Jinja renderer for chat templates (raw view), a parquet reader (datasets). Nothing else |
| Not used | Syntax highlighter, virtual list, store library, chart library, test runner |
| Node | 22 |

`run.sh [folder]`:

1. Puts Node 22 on `PATH` from its install folder. Never assume a version manager is loaded in the shell.
2. Port from `PORT`, default 5199. Host 127.0.0.1 only.
3. If something is listening on the port: stop it by PID, and only if its command line shows it is this viewer. Never `pkill`. If another program has the port, say which and exit. Wait up to 10 s for the port to free.
4. `npm install`, `npm run build`, open the browser when the URL answers, then `exec node build`.

It always serves a production build. The dev server is only for working on the viewer. An optional folder argument shows that one folder of traces on its own.

**Never build into the folder a running viewer is serving.** An environment variable sets the build output folder. To work on the viewer, copy it elsewhere, run the copy on another port against the same data, and build the live one only to ship.

## 2. Architecture

### One server, a JSON API, one page component

- The browser tab's title is the open trace's name.
- Two routes, `/` and `/datasets`, mount the same app component, starting on Traces or on Datasets. Once opened, both pages stay mounted and one is hidden, so switching takes a few milliseconds and each page is exactly as it was left (trace, step, scroll, filters). The hidden page gives up the address bar, the keyboard and the tab title, and stops polling.
- The server reads result files from disk and answers JSON. No database.
- One file of types is imported by server and client.

### API

All `GET` and JSON unless noted. Every call carries `?src=<source>`.

| Endpoint | Returns |
|---|---|
| `/api/traces` | The list: summaries of every trace, folder labels and order, run grids, storage figures, and `held` (folders left out, with counts). Has an ETag; an unchanged poll answers 304 |
| `/api/trace?id=` | One whole normalised trace |
| `/api/folder?path=` | The summaries of one held folder |
| `/api/find?q=` | Resolves an id or a pasted link to a trace the list left out |
| `/api/raw?id=&step=` | The untouched source records behind a step |
| `/api/tokens?id=&step=` | The token-string view up to that step |
| `/api/path?id=` | The real file path |
| `/api/notes`, `/api/names`, `/api/order` | `GET` the whole map; `PUT` one entry and get the whole map back |
| `/api/source` | The sources and each one's connection state (`idle`, `connecting`, `setup`, `listing`, `ready`, `error`) with progress; `POST` connects now |
| `/api/chat` | `POST`; an NDJSON stream. `/api/chat/stop` ends it |
| `/api/datasets`, `/api/dataset?id=` | The dataset list; one dataset |
| `/api/feedback` | `GET`, `POST`, `DELETE` on the feedback backlog file |

A source that cannot be reached answers 502 with `{message, kind, command?}`, where `kind` is `auth`, `network`, `setup` or `other`. An unknown source answers 400 and the page goes to the start screen.

### One schema for every log format

The server has one reader per raw format (an agent CLI's session log, OpenAI-style chat messages, Responses-API items, an eval framework's zipped logs, the [record format](record-format.md), training-run rollout files). Each flattens its input into the same shape, and the page knows only that shape.

```
Trace   = TraceSummary + { items: (Message | Step)[], tools, meta, facts, judges }
Message = { type: "message", role: "system" | "user", text, label? }
Step    = { type: "step", n, parts, calls, raw?, cut? }
Part    = { kind: "reasoning", text, source } | { kind: "text", text, channels? }
Call    = { tool, args, result, isError, simulated?, seen? }
```

- **A step is one assistant action**: what it reasoned and said, in the order produced, then the calls it made. Steps are numbered from 1. A tool result belongs to the step that called it.
- `source` on reasoning is `raw`, `summary`, `think_tool` or `redacted`. It tells the reader how far to trust the text as the model's actual reasoning, and the label says which it is.
- `args` is the parsed object, or the raw string when it is not valid JSON.
- `seen` is the excerpt the model was actually shown when the harness cut a long result.
- `TraceSummary` is the list row: a path-like `id`, a short `ref` for links, name, model, outcome fields, step and call counts, `facets` (the values it can be filtered by) and `tag` (the pills on its row).
- Optional overlays: highlights, per-call scores, per-step outcomes, a one-sentence `requirement` (what the run asked of the model).

### Lists, held folders and caches

- **The list holds summaries only.** A trace's steps are read when it is opened.
- **Huge folders are held back.** A folder with many thousands of rows is not in the list. The list carries its count; opening the folder fetches its rows; a pasted id is resolved by `/api/find`. The page keeps at most about 60,000 fetched rows and drops the oldest folders. A folder with more than 5,000 rows is opened to pick from, not walked.
- **The page polls the list every 20 s** while it is visible, with `If-None-Match`.
- **The list lives in `$state.raw`** and is replaced whole. A deep reactive proxy over 12,000 rows froze the page for about 400 ms on every poll.
- **The page keeps the last 30 opened traces.** 300 ms after an open it fetches the next and the previous trace in the walk, and a new click cancels that fetch.
- **Only the latest click wins.** Each open takes a ticket number; an answer for an older ticket is dropped.
- **Server caches** are keyed on file modification time and size. A disk cache is also keyed on a hash of the reader code, so a changed reader never serves a stale parse.
- **Every API body of 1 kB or more is compressed** (brotli, else gzip).

### Where state lives

| Where | What |
|---|---|
| URL | `?src=<source>&t=<short ref>&step=<n>`. A new trace is `pushState`; a new step is `replaceState`. Back and Forward step through the traces you opened. A pasted link opens at its step. Datasets: `?d=&row=&view=&q=&f=` |
| `localStorage` | Pane widths, the view, display switches, which kinds of block are open, the last trace per source, the theme, the last source, drafts |
| Beside the results | `notes.json`, `names.json` (display names). Nothing on disk is renamed |
| User config folder | The hand-set row order |

A saved Raw view is never restored: it is for checking a record, never where a session starts.

Every trace has a short `ref` that does not include its section's name, so renaming a section keeps links alive.

### Config files

- **`sections.json`**: the sidebar is a view of the results, not a mirror of the folders. Each entry is `{name, group, dir}` with optional `include`, `exclude`, `rename` (path → label, with an optional sort key, or `""` to drop a level) and `sort`. It is re-read on Refresh with no restart. A file that fails to parse keeps the previous sections.
- **`datasets.json`**: `[{name, dir}]` roots for the Datasets page.
- **`clusters.json`**: the remote sources (see [section 9](#9-reading-results-on-another-machine)). A gitignored local copy replaces it.

## 3. Layout

The app is a CSS grid, `height: 100vh`. The page itself never scrolls.

```
┌───────────────┬───────────────────────────────────────┬──────────────┐
│ sidebar       │ sticky head: toolbar, title, rail     │ chat         │
│ 320 px        ├───────────────────────────────────────┤ 400 px       │
│ (240–640)     │ panels, then the step(s)   ↕ scrolls  │ (320–760)    │
│ tree ↕        │                                       │ optional     │
└───────────────┴───────────────────────────────────────┴──────────────┘
```

- Two columns: `min(sidebar width, 38vw)` and `minmax(0, 1fr)`. With the chat open: `min(sidebar, 30vw)`, `minmax(0, 1fr)`, `min(chat width, 40vw)`.
- Resize handles are 6 px strips that tint in the accent colour on hover.

### Sidebar

Background `--color-sidebar`, a 0.5 px right border. Top to bottom:

1. **Head.** Left: a segmented control `Traces | Datasets`, and under it a small source button (0.74 rem, muted, a 6 px status dot that is green or amber, and a chevron) that opens a menu of sources. Right: 28 px icon buttons for Terminal, Home, Storage, Refresh and Theme.
2. **Search field.** 28 px high, radius 7 px, a magnifier, placeholder "Search or paste an ID", a 3 px accent focus ring.
3. **The tree.** The only part of the sidebar that scrolls. The controls never move.
4. **Footer.** One muted line at 0.72 rem with the trace count. When the source is unreachable it becomes an amber button, "Offline · list from 14:02", that retries.

### Main pane

`overflow-y: auto`, padding `0 2rem 2rem`. The reading column fills the window by default. Dragging its right edge sets a reading width (minimum 520 px) for every block at once; a double-click fills the window again.

**Sticky head.** `position: sticky; top: 0`. Background: the page colour at 82% with `backdrop-filter: saturate(180%) blur(20px)`, and a 0.5 px bottom border. Its height is measured into a CSS variable so that scroll targets land below it.

1. **Toolbar**, one row, minimum 40 px, wrapping to two rows when narrow.
   - Left, how you move: previous trace · next trace · position `[n] / N` · shuffle · active filter pills · Filter.
   - Right, what you see: a segmented `Step | Scroll | Raw` · Details menu · Display menu · Share · Chat.
2. **Title block.**
   - The trace's name as an `h2` (1.12 rem, weight 600), then the outcome badges inline. The name wraps; it is never cut.
   - A folded "Details" line with the model, the settings and the counts.
   - The requirement, if the run has one: what the run asked of the model, as one plain sentence.
3. **Step rail** (traces with more than one step). 44 px high, one bar per step.
   - Height: `12 + round(30 · log1p(reasoning chars) / log1p(max))` px, so steps with more reasoning stand taller.
   - Colour: the step's first tool. Opacity 0.55, and 1 when hovered or current. Steps filtered out are at 0.12.
   - The current bar has a 3 px underline in the text colour.
   - Bars are `flex: 1`, between 2 and 22 px wide, 2 px apart. Over 120 steps the gap is 1 px; over 250 it is 0. A trace with more steps than pixels never pushes the page sideways.
   - A dot under a bar marks a new user turn. A red top edge marks a step cut off at the token limit.
   - Under the rail: a key of tool colours (8 px squares). Clicking one filters the steps to that tool.

There are no breadcrumbs. The header carries the title and the scores; the sidebar shows where the trace sits.

Below the head, scrolling: banners, the open panels (About, Tools, Judges, Notes), then the step or steps.

### Narrow windows

- **1100 px and below:** the chat becomes an overlay from the right, `min(100vw − 56px, chat width)`, with a shadow. A saved "open" choice is not applied on load, so it never covers the trace.
- **720 px and below:** the sidebar becomes a drawer, `min(88vw, 360px)`, sliding in over 0.2 s behind a light scrim. A menu button appears in the toolbar. Main padding shrinks to `0 0.75rem 1rem`.

### Start screen

- A full-height page in `--color-surface-alt` with a centred row of equal-width push buttons, one per source. Padding 7 px 18 px, radius 8 px, 0.94 rem, weight 500, a hairline shadow. Nothing else: no cards, no descriptions, no counts.
- A fixed-height status area under the row, so the buttons never move. While connecting: a small spinner and one line ("Connecting…", "Reading results… 1,200 of 31,000"). On failure: the reason, "Try again", and "Open the copy from 14:02" when a cached list exists.
- A bare address reopens the last source. The start screen shows only on a first visit or when asked for.

## 4. Visual design

Quiet, Apple-like system neutrals with one blue accent. Structure is shown by space and weight, never by decoration. The theme follows the system until the user picks one, and it is applied by an inline script before first paint.

### Colours

| Variable | Light | Dark |
|---|---|---|
| `--color-bg` | `#ffffff` | `#1c1c1e` |
| `--color-surface` | `#ffffff` | `#2c2c2e` |
| `--color-surface-alt` | `#f5f5f7` | `#232325` |
| `--color-sidebar` | `#f5f5f7` | `#232325` |
| `--color-surface-hover` | `rgba(0,0,0,0.05)` | `rgba(255,255,255,0.07)` |
| `--color-fill` | `rgba(118,118,128,0.12)` | `rgba(118,118,128,0.24)` |
| `--color-text` | `#1d1d1f` | `#f5f5f7` |
| `--color-text-secondary` | `#3a3a3c` | `#d1d1d6` |
| `--color-text-muted` | `#6e6e73` | `#98989d` |
| `--color-text-light` | `#aeaeb2` | `#6e6e73` |
| `--color-border` | `rgba(0,0,0,0.1)` | `rgba(255,255,255,0.12)` |
| `--color-border-light` | `rgba(0,0,0,0.06)` | `rgba(255,255,255,0.08)` |
| `--color-accent` | `#007aff` | `#0a84ff` |
| `--color-accent-bg` | `rgba(0,122,255,0.1)` | `rgba(10,132,255,0.18)` |
| `--color-ok` | `#248a3d` | `#30d158` |
| `--color-error` | `#d70015` | `#ff453a` |
| `--color-warn-bg` | `#fff4e0` | `rgba(255,159,10,0.14)` |
| `--color-mark` | `#ffe58f` | `rgba(255,214,10,0.28)` |

Amber is `#ff9f0a` wherever it appears (warnings, flags, "artificial").

### Role colours

Four roles and a frame, shared by every view. The fill tints the block; the ink colours its label.

| Role | Used for | Light fill / ink | Dark fill / ink |
|---|---|---|---|
| prompt | system and user messages | `#eef4fd` / `#0062cc` | `#1e2a3a` / `#64a8ff` |
| reasoning | the model's thinking | `#fdf6e9` / `#b25000` | `#33291a` / `#ffb340` |
| output | the assistant's text | `#eef7f0` / `#248a3d` | `#1d2e22` / `#4cd964` |
| tool | calls and results | `#f5f0fb` / `#8944ab` | `#2a2236` / `#c58af9` |
| frame | template text in the raw view | `#f2f2f4` / `#8e8e93` | `#262628` / `#8e8e93` |

- Tinted blocks have no outline: the colour is the edge.
- A tool-call block adds a 3 px left border in that tool's colour.
- An error result is on `--color-surface-alt` with a 1 px red border and a red label.
- Panels (About, Judges) are plain: surface colour, a 1 px border.
- Tool colours, for the eight most-used tools in the trace: `#5e9bf0 #ffa733 #5ccf7a #bf7ee6 #ff6b61 #5fc8e8 #f2c94c #ac8e6b`. The rest are grey.

### Type

- Sans: `-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Inter', 'Helvetica Neue', sans-serif`.
- Mono: `ui-monospace, 'SF Mono', 'JetBrains Mono', Menlo, monospace`.
- Body 0.88 rem, line-height 1.5.

| Element | Size |
|---|---|
| Trace title | 1.12 rem, 600 |
| Step heading | 0.86 rem, 600 |
| Block label | 0.78 rem, 600 |
| Tool name | mono 0.76 rem, 500 |
| Prose in a block | body size, line-height 1.6 |
| Tool arguments and results | mono 0.78 rem, line-height 1.55 |
| JSON reply | mono 0.8 rem, line-height 1.7 |
| Toolbar | 0.8 rem |
| Tree rows | 0.82 rem |
| Badges | 0.74 rem, 600 |
| Tooltips | 0.72 rem, 500 |

### Spacing, radii, lines

- Spacing steps: 0.25, 0.5, 0.75, 1, 1.5, 2 rem.
- Radii: 5 px small, 6 px controls, 7 px fields, 10 px blocks, 12 px popovers, 14 px sheets, and a full pill.
- Lines are 0.5 px on chrome (sidebar edge, sticky head, menu dividers) and 1 px on content.
- Popover shadow: light `0 0 0 0.5px rgba(0,0,0,.08), 0 12px 32px rgba(0,0,0,.14)`; dark `0 0 0 0.5px rgba(255,255,255,.1), 0 12px 32px rgba(0,0,0,.5)`.

### Controls

| Control | Look |
|---|---|
| Toolbar button | 28 px square minimum, radius 6 px, muted. Hover: hover fill and text colour. On: `--color-fill` and accent. A 5 px accent dot at its top right means "has content" |
| Segmented control | Track in `--color-fill`, padding 2 px, radius 8 px. Buttons 24 px high, 0.78 rem. The chosen one is a white thumb with a small shadow |
| Switch | 30 × 18 px pill, 14 px knob, green when on |
| Selected tree row | `--color-fill` |
| Selected menu item or run cell | Solid accent, white text |
| Focus | 2 px accent outline on `:focus-visible` only |
| Popover | **Opaque** surface, radius 12 px, 8 px under its button. A blur behind it cannot work inside the blurred sticky head, and page text showed through |
| Toast | Bottom-centre pill in inverted colours, 0.8 rem. 1.4 s for a success, up to 8 s for a failure |

### Badges and pills

- **Badge:** padding 2 px 10 px, pill, `--color-fill`. Pass: green on a 13% green tint. Fail: red on a 12% red tint. A badge that is only context: transparent with a 1 px outline.
- **Filter pill:** 24 px high, accent tint, accent text, an × to remove it.
- **Row pills:** a 13 px one-letter pill per pass/fail outcome (radius 3 px, 0.68 rem, 600, green or red at a 12% tint), an amber `!` flag, then a muted number. **A pill's slot is kept when the row has no value**, so the letters and numbers line up down the list.
- **Dots:** a 6 px green or red result dot; a 6 px accent square for "has a note"; a 7 px accent dot on a section with new results.

**One colour rule, with a key, everywhere:** grey means nothing to see, amber means some, red means high or failed, and green means the outcome you are hoping for. Pick whose point of view "good" is from and use it in every section and every tooltip.

### Highlights

All text highlights use the CSS Custom Highlight API (`::highlight(name)`), so the text nodes are never wrapped and highlights can cross block boundaries.

- Find: `rgb(255 214 10 / .45)`; the current match `rgb(255 149 0 / .75)`.
- Notes on a shared trace: a warm tint on plain text, `rgb(255 204 0 / .28)`. **Inside a tinted block the highlight takes that block's ink colour** at about 23%, so a note on reasoning looks different from a note on output. The active note is stronger (about 45%).
- Highlights a run supplies, by tone: red `rgb(255 59 48 / .2)`, blue `rgb(10 132 255 / .18)`, amber `rgb(255 159 10 / .32)`, purple `rgb(175 82 222 / .2)`, grey `rgb(142 142 147 / .25)`.

### Tooltips

- `data-tip` on an element draws a CSS tooltip: near-black at 94%, light text, radius 6 px, at most `min(320px, 80vw)` wide, wrapping.
- It waits 0.6 s. It does not show on a pressed button, or on a button whose popover is open.
- A small script measures each tip as the pointer arrives and places it left, right or above so that it fits.
- Inside a list that clips, use the native `title` instead.
- A tooltip that names an action names its key: "Next trace (])".

## 5. How content is rendered

Every part of a step is the same collapsible block: a head with a caret (rotating 90° in 0.12 s), a label, an optional name in mono, an optional tag, and a detail on the right; then a body.

### Open or closed is per kind of block

Toggling one tool result toggles all of them, and the choice is saved. So the page reads the same way from step to step.

| Open by default | Closed by default |
|---|---|
| User message, reasoning, output, tool call, judges | System prompt, tool result, About, Tools, Notes |

A block is forced open while Find has a query, when the run's highlights are inside it, and when a link jumps to a note in it.

### The detail on the right of a head

- Closed: a one-line preview, ellipsised.
- Messages and text: the length, "17.2k chars".
- Tool calls: the first argument, white space collapsed, at most 120 characters.
- Results: "N lines · X chars".

### Text is never cut

There is no "show more". Trace text is shown whole, with `white-space: pre-wrap; overflow-wrap: anywhere`. Collapsing a block is the only length control. The exceptions are side material: a judge's reasoning scrolls inside a box of `min(42vh, 420px)`.

### Show the text as the source has it

| Content | How |
|---|---|
| System prompt | Always plain mono text, never markdown. Label: "System prompt · <prompt name>" |
| User message | Markdown if the markdown switch is on |
| Reasoning | Labelled by where it came from: "Reasoning", "Reasoning (summary field)", "Think tool". A redacted block is one italic line saying so. If the run expected reasoning and a step has none, a dashed placeholder says "Reasoning: none returned" |
| Output | Label "Output". A JSON object of strings is shown exactly as written, in mono, with its keys in the output ink. The field the experiment grades is tinted and tagged ("Justification · graded"). Broken JSON is read the way the grader read it and labelled "Output · invalid JSON, read by key" |
| Tool call | Label "Tool call" and the tool's name. One row per top-level argument: key on the left (mono 0.72 rem, muted), value on the right in a mono `<pre>`. Strings are shown raw; other values as indented JSON. No syntax colouring |
| Tool result | A mono `<pre>`. Labels: "Result", "Result · error", "Result · simulated". A missing one says "No result recorded for this call." |
| A result the harness cut | An amber tag, "Model saw 0 of 31,615 bytes"; the excerpt the model saw by default; a button "Full output (not shown to the model)" that shows the rest under a 3 px amber rule |
| Errors | An errored sample replaces its scores with a red "Errored" badge and the first sentence of the error |
| Tools the model was given | A Tools panel: one row per tool with its colour, name, one-line description and how often it was called ("3×", "never called"). A row opens to the full description and a table of parameters |

Markdown is `marked` with GFM and line breaks, sanitised, with these changes, each made after a misreading:

- Raw HTML is escaped, so tags in a trace show as text.
- No strikethrough: a stray `~` in a path crossed text out.
- No single `*` or `_` italics: maths and snake_case. `**bold**` still works.
- A backslash before a bracket is kept, so LaTeX source reads as written.
- An option turns headings off for runs where a line like `#### 120` is an answer marker. It was once drawn as a heading and a correct answer read as wrong.

Images are not rendered. There is no diff view.

### Raw view

One continuous mono text (0.78 rem, line-height 1.7, ligatures off so that `<|` reads as typed): the exact token string the model saw and wrote.

- Each wrapped line is filled edge to edge in the role colour of the text on it. Special tokens are bold in the role's ink.
- The bar has `Tokens | Records`, a key of role colours, Copy, and a label that **says plainly which it is**: "Exact tokens from the run" when the run kept its token ids and the tokenizer reproduces the recorded text, or "Re-rendered from the published template".
- Records shows each source record behind the step as indented JSON.

### Scores and verdicts

- Outcome badges sit in the title row, right after the name. A judge badge is a button that opens its panel. Each badge says what it measures and its scale in its tooltip.
- A judge panel shows the judge's name, a score pill (green or red against its threshold), "passed (passes at 85)", the judge model, and its reasoning. Under it, folded: what the judge read, and its answer.
- A run that failed or was never judged shows "not judged", never zero.
- Show each fact once. A score in a badge is not repeated in a heading or a card.
- Per-step outcomes: a coloured strip under the rail with a key, and a pill beside each step's heading.
- Per-step scores: a small bar chart under the head, 110 px high, one bar per step with a gridline per scale point and an interval on each bar. Flagged steps are red.
- Several judges on one step: show one at a time, with `‹ 2 of 5 ›` to move between them.

## 6. Navigation and interaction

### Views

| View | What |
|---|---|
| Step | One step at a time. Each change scrolls the pane to the top. Above the step, the system and user messages that directly precede it. If the request was made some steps back, a folded "User request · asked at step k" block |
| Scroll | Every step in a column. The current one has an accent left border. Clicking a step makes it current |
| Raw | The token string, as above |

Switching view keeps the step. The viewer always opens in Step.

### Keys

Ignored while typing in a field, and when Cmd, Ctrl or Alt is held (except Find).

| Key | Action |
|---|---|
| `←` `→` | Previous or next step. Past the last step: the next trace in the folder |
| `⇧←` `⇧→` | Previous or next user turn |
| `[` `]` | Previous or next trace |
| `R` | Random order of traces. Going back retraces the order you saw |
| `⇧R` | Random order of steps |
| `F` | Scroll view |
| `J` | Raw view |
| `M` | Markdown on or off |
| `G` | Guess mode |
| `Space` | Reveal the call (guess mode) |
| `C` | Chat |
| `B` | Feedback |
| `⌘F` | Find in the trace |
| `Esc` | Closes, in this order: find, a selection pill, the active note, the chat overlay, any popover |

The keys are listed in the Display menu. While a modal sheet is open, the page ignores every key.

### Type a number to jump

In "Step 6 of 12" the number is a field drawn as text with a faint underline. Type a step and press Enter. Esc restores it. A number out of range goes to the nearest step and a toast says "No step 99: this trace has 40 steps". The walk position `[n] / N` works the same way.

### Walking a folder, and filters

Clicking a folder opens its first trace and makes the folder the scope: next and previous move through it, and the Filter button filters it.

- The Filter popover has two panes, as in a system popover. Left (170 px): each field with its current value or "Any". Right: that field's values, each with a tick and **a count given the other filters**. Values with a count of zero are at 45% opacity.
- Its footer says "M of N traces" and has "Clear filters".
- **Every recorded score is a filter, in any folder, at any depth.** Fields are chosen automatically: the filters the run declares, else its pass/fail scores, whether reasoning is present, and any field with 2 to 12 values. Filters are recorded facts, not derived categories.
- Picking a filter that excludes the open trace jumps to the first match. Opening a trace yourself is never swapped for another.
- **A filter that matches nothing shows a centred message**, "No traces here match these filters", with "Clear filters". It never leaves a non-matching trace on screen: that reads as a result.
- Leaving the folder clears its filters. A sibling run keeps them.

### Find

`⌘F` opens a floating bar at the top right of the pane (`min(420px, 100% − 24px)` wide, 38 px high, radius 12 px). The browser's own find cannot see collapsed blocks, so this one replaces it.

- It searches the data of every step: messages, reasoning, output, tool names, arguments as text, results.
- It shows "3 of 17 · step 12". Enter and Shift+Enter move between matches.
- It opens every kind of block, goes to the match's step and paints the matches.
- Esc clears the search, not only the box. The match position resets when the trace changes.

### Copy and context menus

- Right-click a row, or the trace's title: Copy file path, Copy ID, Copy link, Rename….
- A copy that needs an answer from the server is started inside the click, with the text as a promise. A browser only lets a page copy in answer to a click.
- If the copy fails, the toast shows the text itself.
- A Copy button reads "Copied" for 1.2 s.

### Menus and sheets

- A popover closes on a click anywhere else, or Esc.
- **Details** is one menu with ticks for About, Notes, Tools, Judges. It replaced four toolbar buttons.
- **Display** holds the switches (markdown, only steps with reasoning, guess mode), the key list and the feedback link.
- A control does what it looks like. A name with a chevron opens a menu and stays on the page; it never navigates away.

## 7. The sidebar

The sidebar is for finding a trace. Everything about the open trace is in the header.

- Rows are 26 px high, indented 14 px per level, 0.82 rem.
- **Names are plain and whole:** what it is, the setting, the run and the step. Never a file stem, a UUID, a job id or a path. A long name wraps; it is never cut. When a row is too narrow, cut only the qualifier, never the word that tells two rows apart.
- **Order follows the experiment's argument**, not the alphabet or the dates: the work being analysed now is first, and within a set the baseline, then training, then the evaluation of the trained model.
- **One row per thing to read.** Several scorings of one trace go inside the trace, not in more rows. Leave out smoke tests, infrastructure checks, failed tries and files that are not traces. Never show an "error" row.
- A folder stands out by semibold text, space above it and its rows indented under it. No coloured icons. Semibold always means a folder; the open trace is marked by its fill.
- All folders start closed on each load.
- A chain of folders with one child each is one row ("a / b"). A folder holding one trace is that trace's row.
- **Run grid.** A folder of runs that differ only in their settings is drawn as a small table: a quiet heading per model with a hairline above it (always shown, even with one model), a row per condition, and pick buttons at the end of the row for the remaining setting. The open one is filled. Clicking another run in the same grid opens the same item and sample there, so two conditions compare in one click. A level that follows from the setting is not repeated on every row.
- **Outcome pills on rows** where the rows are comparable. Not in a list that mixes traces from different settings.
- **Rename:** an inline field. Enter saves, Esc cancels, an empty name restores the original, and a click away saves; a name being typed is never lost. The display name is stored beside the results. Ids and links do not change.
- **Reorder:** drag a row within its folder. A 2 px accent line shows where it will land. The order is saved per source.
- **Search:** every word must be in the path; folders open while searching. Pasting an id or a link opens it at once. Typing does not, so a partial id is left alone; Enter opens the first match.
- The open trace's row is scrolled into view.
- A section with results newer than the last visit has an accent dot.
- **Storage** (the ⓘ button) lists each section with its trace count and size on disk, and "Not in a section yet": result folders changed this week that no section shows.

## 8. Loading, empty and error states

Never leave the reader guessing whether a click did anything.

- **The clicked row is marked at once**, before any answer.
- After 0.2 s the pane shows the coming trace's name, "Loading from <source>…", a spinner, a 3 px moving bar and grey skeleton lines. From 1 s it shows the seconds.
- The spinner is an SVG that turns by its own animation element, not by a CSS rule, so a system "reduce motion" setting does not freeze it. A frozen wheel reads as a hung page.
- After 8 s: "<source> is slow to answer. The viewer is still waiting; you can open another trace meanwhile."
- **Empty and error states are calm, short and centred, with one action.** No red box over an empty pane.
- **A blocker is fixed where it appears.** An expired login on a remote source shows "Your login has expired.", the login command with a Copy button, "Open terminal" and "Try again". The viewer never runs a command by itself.
- A file that cannot be read is skipped. It never breaks the list.
- A trace that cannot be parsed says so in one line: "Could not parse this trace: …".
- Times are in local time, never UTC.

## 9. Reading results on another machine

It is the same tool on every source: the same pages, the same sections file, the same reader code. Only where the files are read differs, and the source is `?src=` in the address. Switching source keeps your place on the page.

- The server always runs on one machine. For a remote source it opens one SSH session, copies a single bundled reader file there if its hash has changed, starts it under Node and talks to it over stdin and stdout. Nothing is installed or built on the remote machine apart from Node.
- **Results stay where they are.** The list comes back once, then only when something changes. A trace is fetched when opened. Notes are saved beside the results there.
- The reader stops when the viewer stops, and by itself after 30 idle minutes. The next click starts it again.
- The last list is kept locally. With no connection the sidebar still shows it, the footer says "Offline · list from 14:02", and traces opened earlier still open.
- A refused login is never retried automatically (each try is a login attempt at the gateway). A dead network is retried after 3 s, 6 s, 12 s, up to 5 minutes.
- Each remote entry in `clusters.json`: `id`, `name`, `host`, the results folder, a folder for the viewer's own files, the path to Node, and optionally the login command to show when SSH is refused.

The other way round also works: run the viewer as a service on the remote machine and read it through an SSH tunnel. Then compression and the loading states matter most.

## 10. Features beyond viewing

### Notes

One free-text note per trace, in a Notes panel. Saved 0.6 s after typing stops, with "saving…", "saved" or "could not save". Saved before another trace opens. A dot marks rows and the Details button when a note exists.

### Feedback on the viewer itself

`B` opens a small sheet at the top right: a text box and a pasted screenshot. `⌘↵` appends it to a markdown backlog file with the trace, the step and the window size. The sheet lists what is waiting. The backlog is worked through by a coding agent on a side copy, so that using the viewer is never interrupted by changing it.

### Ask about this trace

A chat panel on the right, which runs your own agent CLI in headless mode with read-only tools.

- **It sees what you see.** With one trace open it gets that trace: every step numbered as in the viewer, with the scores and judge verdicts. A long trace is given with its long parts clipped and a file path for the rest. With a folder in scope it gets an index of the folder's traces and one file per trace, and reads the ones it needs.
- **Short answers that point at steps.** The prompt asks for one or two sentences with every claim tied to a step as `[step N]`. The page turns those into pill links that jump there. They are the only coloured thing in a reply.
- It starts empty on each launch.
- It looks like a familiar chat app: your messages in light grey rounded bubbles, replies as plain text, tool use as one quiet line ("Searched 3 times, read 2 files"), a rounded composer with the model name under it. Enter sends; Shift+Enter is a new line. A mic button dictates into the box.
- Its suggested questions fit what is open.
- Deep reading of one trajectory is this panel's job. That is why the header stays short and the filters stay about recorded facts.

### Shared traces

A short list of traces a group wants to understand well, the same in every person's viewer.

- A Share button on every trace: a title, "Why this one?", tags. A draft survives closing the box.
- Shared traces are snapshots stored in the project's git repository on their own branch, written without touching anyone's working tree.
- On a shared trace, selecting words shows a two-button pill, `Highlight | Comment`. The selection snaps to whole words. A note is anchored by its step, its quote and the 60 characters before it, and found again by text search.
- The right pane has tabs: Chat, By step, Ask.
- Flat design: people as initials in coloured circles with the full name on hover, times on hover, no counts. Reply, edit your own, remove.
- Clicking Comment puts the cursor in the box. Clicking a note in the side pane jumps to its place in the trace. A reply still being written in one tab keeps going while you look at another.
- You can make folders, rename them and drag traces between them.
- The start screen's button for it looks different from the source buttons.

### Edited copies

"Make an editable copy" of a shared trace creates a snapshot that is marked, in amber, "Artificial · 3 fields edited". Each block shows an Edit bar on hover; `⌘↵` saves, Esc cancels, and a draft is kept. "Show original" and "Restore to the real version" are always there. The chat can propose edits, which appear as cards with Undo. An edited trace can never be mistaken for a real one.

### Guess mode

Hides tool calls, rail colours and counts. Read the reasoning, pick the next tool from a row of chips, press Space to reveal, and see whether you were right. It tests how well the reasoning predicts the action.

### Datasets page

The same frame for `.jsonl`, `.json` and `.parquet` files, one row at a time, with no per-dataset code.

- Fields are profiled automatically: an id-like field titles the row; short fields with few values become chips and filters; long text becomes blocks; chat messages become role blocks; nested records are flattened.
- Three views: Row, Table (only the fields that vary; constants are stated once) and Summary (counts per value).
- Search across all fields, with matches marked in the row.
- Its own keys: `←` `→` or `j` `k`, `r` for random, `/` for search.

### One trace on a phone

A script writes one trace as a single phone-width HTML page: the outcome pills, the judges, then every step with reasoning open and tool calls folded. It asks the running viewer for the trace, so the scores are the viewer's own.

## 11. Speed

Each of these was a measured complaint first.

| Symptom | Cause | Fix |
|---|---|---|
| The page lagged after a few minutes | The whole list (17 MB) was fetched again every 20 s | A version stamp: an unchanged poll is a 304; a changed one is sent compressed (1.4 MB) |
| Freezes when moving between traces | The list had grown to 105 MB and was parsed again whenever a live run wrote a file | Held folders: the list is 7 MB and the longest pause is 0.15 s |
| A 400 ms freeze on every poll | A deep reactive proxy over 12,000 rows | `$state.raw`, replaced whole |
| "Why won't this load?" | A click showed nothing until the answer came | Mark the row at once; show the loading state from 0.2 s; keep 30 traces; pre-load the neighbours |
| A trace took 80 s to open after an idle spell | The reader re-read every run before answering | Open a trace straight from the folder its id names; the walk pauses for requests |
| Old viewers piled up | Stopping the server left its remote readers alive | The server ends its readers when it stops |

Load on request. Keep it light.

## 12. Code habits

- **One large page component owns the state**, the loading, the navigation, the keys and the toolbar. Leaf components only present, and take callbacks. Parts move out of the large file as they are touched; logic goes into small pure modules (the tree builder, the run-grid rules, markdown, tooltip placement).
- **Runes only.** Local `$state`; no stores.
- **Comments record decisions, measurements and the request behind them**: "Under active filters, never show a trace that doesn't match: it reads as a result." A future change then knows what it would undo.
- **Race safety everywhere.** After each `await`, compare the id you started with to the one open now, and stop if they differ.
- **Optimistic updates roll back** on failure, with a toast that says what was not saved.
- **Every swallowed error has a reason** in its catch block ("notes are optional").
- **Storage keys are namespaced** with the app's name.
- **Never lose typed text.** Drafts of notes, comments, shares and edits survive a click away.

## 13. Tests

Plain Node scripts; no test runner.

- **Reader tests** on small made-up runs, one per thing that has gone wrong with a real one (a line cut off mid-write, a missing id, a prompt that lost its start).
- **A parity test**: the viewer's reading of a structured reply against the experiment's own parser. They must agree, or a badge would contradict a score.
- **"Use it as a person would" walks** in a headless browser: hover, click, type, arrow keys, each popover, light and dark, four window widths. Each moment is screenshotted and anything wider than its box is reported. **Read the images before shipping.** Hovering and clicking show what a static screenshot does not.
- **A snapshot walk** of 31 fixed states, saving a screenshot and the page text of each, with a diff script. A refactor should change none; a design change only the states it meant to touch.
- **A live check** run by the deploy script against the running viewer. Each fault the user finds becomes a check here.

## 14. Acceptance checks

1. `bash run.sh` builds, serves on 127.0.0.1:5199 and opens the browser. Running it again stops the first viewer by PID and starts a new one.
2. A new run folder in the [record format](record-format.md) appears in the sidebar within 20 s, with no change to the viewer.
3. A record appended to a running job's file appears without a reload.
4. Clicking a row marks it at once. On a slow source the loading state shows the trace's name and, from 1 s, the seconds.
5. `←` and `→` move through steps and on into the next trace. `[` and `]` move between traces. Back and Forward retrace the traces you opened.
6. A pasted link with `&step=7` opens at step 7.
7. Typing 99 in the step field of a 40-step trace goes to step 40 and says why.
8. Setting two filters that match nothing shows the centred "no match" message and no trace.
9. Each filter value shows a count that takes the other filters into account.
10. `⌘F` finds a word inside a closed tool result, opens it, and shows "1 of N · step k".
11. Closing one tool result closes them all, and they are still closed after a reload.
12. A 238-step trace does not make the page scroll sideways at any width.
13. At 700 px wide the sidebar is a drawer and the chat an overlay; neither covers the menu button.
14. In dark mode, with the system set to dark and nothing saved, the first paint is dark.
15. With "reduce motion" on, the loading spinner still turns.
16. A long trace name wraps in the sidebar and in the title. Nothing shows a path, a UUID or a job id.
17. A typed note, a half-written share and a rename in progress all survive a click away.
18. With the network off, a remote source still shows its last list and says "Offline · list from HH:MM".
19. An expired remote login shows the login command to copy and one "Try again". The viewer runs nothing by itself.
20. Asking the chat "where does it do X" returns one or two sentences with step links that jump to the right steps.
