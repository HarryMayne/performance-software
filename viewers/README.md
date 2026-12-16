# Viewer apps

How to build a small local web app for reading research data: model responses, judge verdicts, agent trajectories, datasets. Written for a coding agent that builds and maintains the app, and for the person who will read data in it every day.

Reading the data is the fastest way to find out what an experiment did. A good viewer makes that a matter of seconds, so it gets used many times a day. It is worth building properly.

| File | What it is |
|---|---|
| This file | The rules: what a viewer is for, the stack, the design preferences, what was tried and removed, and how an agent should build and test one |
| [trajectory-viewer.md](trajectory-viewer.md) | A full specification of the most developed viewer: agent trajectories step by step, with every number |
| [record-format.md](record-format.md) | The file format experiments write, so that a new experiment shows up with no change to the viewer |

The rules here come from about a year of building these apps and correcting them: several hundred pieces of feedback across half a dozen viewers and their sister tools.

## Contents

1. [The rules that matter most](#1-the-rules-that-matter-most)
2. [Stack](#2-stack)
3. [Two patterns](#3-two-patterns)
4. [Design preferences](#4-design-preferences)
5. [Tried and removed](#5-tried-and-removed)
6. [Where early and late preferences differ](#6-where-early-and-late-preferences-differ)
7. [How an agent should build one](#7-how-an-agent-should-build-one)
8. [Svelte notes](#8-svelte-notes)
9. [Before you show it](#9-before-you-show-it)

## 1. The rules that matter most

1. **It must look like professional software.** Quiet system controls, one accent colour, structure shown by space and weight. If it looks generated, redo it.
2. **Answer first, the rest on demand.** The name, how it came out, one line of setting. Everything else is one click or a hover away.
3. **No commentary and no fact shown twice.** Every element earns its place.
4. **One item on screen, arrow keys to move, `R` for random.** Moving keeps your filters, your open blocks and your place.
5. **Show what the model actually saw and wrote.** Text as written, truncation marked, a raw view that is the exact tokens.
6. **Every outcome shows its evidence.** The judge's prompt, reasoning and verdict are on the page, and every recorded score is a filter.
7. **New results appear by themselves.** The viewer reads the folders experiments write. Nobody should have to ask for a run to be added.
8. **Load nothing until asked, then show at once that the click registered.**
9. **Never lose what was typed.**
10. **A new section looks and behaves like the rest of the app.**
11. **Use it like a person before anyone sees it.** Hover, click, type, in light and dark, in a narrow window, on real data. Then hunt the family of each bug you find.

## 2. Stack

| | |
|---|---|
| Framework | SvelteKit 2 with Svelte 5 (runes), TypeScript, Vite |
| Adapter | `adapter-node`: one `node build` process |
| Data | The server routes read the experiment's own files from disk. No database |
| CSS | Plain CSS: custom properties in one global file, and a scoped `<style>` per component. No Tailwind, no component kit |
| Libraries | As few as possible. `marked` and `dompurify` for markdown, `katex` where maths matters. Charts are hand-written SVG or plain `div` bars |
| Annotations | A JSON file beside the data, written through an API route |
| Launch | One command: `bash run.sh` |

The first viewers were Streamlit apps. Every one since has been SvelteKit. What that buys:

- **One process and one language.** The server routes read files and answer JSON; the page is in the same project and shares its types. There is no separate backend to start.
- **Full control of the page.** Keyboard handling, sticky headers, draggable panes, custom highlights and instant navigation are all ordinary code. A dashboard framework fights each of these.
- **Small files an agent can change safely.** A component holds its markup, logic and styles together, and scoped CSS means a change in one place does not move something elsewhere.
- **Explicit reactivity.** With runes, what is state and what is derived is written down.
- **It stays fast.** No virtual DOM, and the freedom to keep a large list out of the reactive system.

### `run.sh`

- Put a known Node (22) on `PATH` from its install folder. Never assume `nvm` or `fnm` is loaded in the shell.
- `cd` to the script's own folder. Run any preprocessing the data needs. A failure there warns and carries on with the last output.
- `npm install`, then build and serve, and open the browser when the page answers.
- Bind to 127.0.0.1.
- If the app's port is taken by an older copy of itself, stop that copy by PID. Never stop another program. Several of these apps must be able to run at once.
- The README says `bash run.sh` and nothing more complicated.

### Layout of a tool

- Tools live under `tools/<name>/` in the project, with a short README.
- A tool's own data (saved examples, notes, feedback) stays inside the tool's folder.
- Each tool sets its browser tab title, so several open tabs can be told apart.

## 3. Two patterns

### A. The record browser

For flat data: one prompt, one response, one or more judge verdicts, thousands of times over. One record on screen at a time.

**Layout.** Three columns, `min-height: 100vh`.

| Column | Width | Holds |
|---|---|---|
| Left sidebar | 300 px, draggable 200–600 | What to look at, and the filters |
| Main | Fills, up to a draggable reading width (default 800 px, 400–2000) | The record |
| Right panel | 300 px | The verdict and the metadata |

Both drag handles are invisible 8 px strips that show a 2 px accent line on hover. Widths, the theme and the active tab are saved in `localStorage`.

**Sidebar, top to bottom.**

1. A segmented control of mode tabs (for example Docs, Evals, Experiments), and a row of small icon buttons: saved examples, **refresh**, theme.
2. A cascade of full-width pickers, each under a small uppercase label, from the widest choice to the narrowest (model, then experiment, then condition, then checkpoint, then eval). Changing a level clears the ones below and picks their defaults. **The default checkpoint is the final one. Lists are newest first.**
3. Filters, each with a count in every option: "yes (37)". Only filters that are acted on: verdict, question, category, truncated or not. A filter with one possible value is hidden.
4. A summary: one 8 px stacked bar of the verdicts with counts, the same bar per category, and "x of n truncated (p%)", in red when above zero.
5. A small histogram of response length. Clicking a bin filters to it.
6. Pinned to the bottom: "N of M".

The sidebar's height must not jump as filters change. If a list is long, scroll the list that is changed least often.

**Moving.** No list of records. A centred bar, `‹ Prev  [n] / total  Next ›`, where `n` is a field: type a number, Enter. `←` and `→` move. `R` turns on random order; in random order, Prev goes back to the record you just saw. The total reflects the filters. Every filter change goes to the first match. Each new record opens at the top of the page.

**The record.** One card, read top to bottom, in the order it happened:

1. System prompt, if there is one.
2. Earlier turns of the conversation, if any.
3. The question. Long context before it is folded, with a count ("context (4 documents)").
4. Reasoning, folded by default in this pattern, in a subdued block.
5. The response, with the verdict pill in its label row.

Each block is tinted by role, with a small uppercase role label. The response is never cut or clamped.

**The verdict lives in the right panel**, as cards: the verdict as a large pill, the judge's explanation, the question id, the category, the model, and the output length with a red "TRUNCATED" flag at 90% or more of the token limit. With several judges: one row per judge with its pill, and "x of n agree". If the judge's reply cannot be parsed, show its raw text.

**Verdict colours.** Yes: `#16a34a` on `#dcfce7`. No: `#dc2626` on `#fee2e2`. Anything else: `#d97706` on `#fef3c7`. Colour only what the model produced. A field that describes the question stays neutral.

**Marking what matters.** Toggle chips in the sidebar turn on named keyword rules; each sentence that matches a rule is tinted in that rule's colour. This makes a property of a response visible at a glance across many records.

**Saved examples.** A faint bookmark button on a response opens a small form with a required note; Enter saves. Saved examples go to one JSON file inside the tool, with everything needed to reproduce them (model, prompt, system prompt, source file). A slideshow browses them, newest first, with `←` `→` and delete. The file is shared through the repository, so a group builds one gallery.

**Large files.** Build a byte-offset index of the lines and read one line at a time; never load a multi-gigabyte file. Search and filters must still cover the whole file, not the part that happens to be loaded.

**Bad data is loud.** A record in an unknown shape gets a red banner that lists its keys and shows the raw JSON. An empty response or a missing field says so plainly. It never renders as a blank.

### B. The trajectory viewer

For nested data: agent runs with many steps, tool calls, several scorers, many runs in many folders. It adds a tree sidebar, a step rail, per-step navigation, folder-level filters, a find bar, remote sources and a chat panel. The full specification is in [trajectory-viewer.md](trajectory-viewer.md).

Both patterns share the same role colours, the same keys (`←` `→`, `R`), the same pills and the same launch script. When a second kind of data arrives, add a page to the existing app with the same frame; do not start a new app. A datasets page was folded into the trajectory viewer this way.

## 4. Design preferences

### Look

- **Professional, quiet, Apple-like.** System font, neutral greys and white, one blue accent, hairlines, segmented controls, plain push buttons, sentence-case labels. Think of the standard a large software company would ship.
- **Light by default**, or follow the system setting. A toggle for dark. Never force dark. Apply the theme before first paint.
- **Colour carries meaning only.** A fixed set of role colours (prompt, reasoning, output, tool) and one neutral. The same block colours in every tool, and in slides that show excerpts. Data that has no role is on white.
- **One colour rule for outcomes, with a key.** Green is the outcome the experimenter hopes for, red its opposite, amber for partial, grey for nothing to see. Decide whose point of view "good" is from and never flip it between sections.
- **Colour the headline number only**, not every statistic.
- **Structure by space and weight, not decoration.** A folder is semibold with room above it and its rows indented. No coloured icons.
- **Uniform, aligned controls.** Buttons in a row are the same size. Text in a column is left-aligned. Blocks are left-aligned with the section name in bold on top.
- **Enough contrast.** If a tint is hard to see, make it stronger.
- **No greyed-out placeholders.** Show the judges that were used, not a grid with the unused ones dimmed. Hide a control that does nothing in the current context.
- **Icon buttons explain themselves on hover**, and name their key.
- **Short labels.** "Details". Plain words, the project's own terms.

### What goes on the page

- **Answer first.** The page head is the name, the outcome and one line of setting. The rest is under Details or on hover.
- **Layers.** A simple top level; detail on click.
- **No commentary.** No small grey asides, no notes explaining what a control does, no banner saying that something is absent when its absence is expected.
- **Each fact once.** A score in a badge is not repeated in a heading and again in a card.
- **Only numbers that are acted on.** Drop counts of things, constant columns, per-reply cost and latency.
- **Meaningful quantities.** "Through step 24", not "6 files".
- **Always show n.**
- **Every badge says what it measures and its scale** in its tooltip. An unexplained "false" or "empty" is a bug.
- **Metadata and summaries go at the side**, not above the content.

### Moving around

- **One item at a time.** Arrows to move, `R` for random, and back returns to the last one seen.
- **Arrow keys are unambiguous.** With both samples and steps, give each its own keys (`←` `→` for steps, `[` `]` for traces).
- **State survives navigation.** Filters, open blocks and the chosen eval stay as they were.
- **Each new item opens at the top of the page.**
- **Widths are draggable, as a general requirement**, and the default fits the screen.
- **Type a number to jump.**
- **A control does what it looks like.** A name with a chevron opens a menu. A tab switch does not go to the home page.
- **There is always a way home.**
- **Everything has an id and a link.** An agent that mentions an example gives the link to it.
- **Standard keys work.** `⌘F` finds text, including inside closed blocks. Enter sends and Shift+Enter is a new line. Esc closes the top layer.
- **Defaults are the likely choice.** Newest first. The final checkpoint. The first category, not all categories mixed together.

### Content

- **Faithful to what the model saw.** If the harness cut a tool result before the model read it, show the cut version and say so. Show the tool definitions the model was given. Show the system prompt and the whole conversation.
- **Raw means the exact tokens**, as plain text coloured by role. It does not mean the raw JSON. The app opens on the formatted view.
- **Never hide truncation.** Do not clip text for display. Mark outputs that hit the token limit, and show the share that did. Reasoning that ran out of tokens is still reasoning, not a response.
- **Text as written.** Render markdown and maths in conversational text where that is how it would be read. Never let rendering change what an answer appears to say. See [section 6](#6-where-early-and-late-preferences-differ).
- **The judge is always visible**: its prompt, its reasoning and its verdict, for each judge, in a block that looks different from the transcript. One at a time when there are several.
- **Not judged is not zero.**
- **Mark what is worth attention.** Sentence highlights by keyword; highlights a run supplies. A highlight takes the colour of the block it is in.
- **Before and after are one click apart.** An edited copy always offers "Restore to the real version".

### Data

- **Results arrive by themselves.** This is the request made most often, and it is the one a viewer must design for from the start. Find data by pattern, not by hand registration. Agree a [record format](record-format.md) with whoever writes results. A file that cannot be read is skipped, never fatal.
- **A refresh button** pulls new data without a restart. In every tool.
- **When the data layout changes, the viewer changes in the same piece of work.**
- **Load nothing at start.** Load on request, and keep memory light.
- **Search and filters cover the whole dataset**, never a loaded sample.
- **Few filters, on recorded facts.** No filter added in case it is useful. Every recorded score is a filter.
- **Curate the tree.** It follows the experiment's argument, in plain complete names, with current work first. No smoke tests, no failed tries, no job ids, no paths. Experiments should be written so that smoke tests never reach the viewer's folders.
- **Compute, don't trust.** If a stored value may come from an old formula, recompute it in the viewer.
- **Slowness is a bug.** Measure it, find the cause, fix it, and write down the numbers.

### Feedback from the app

- **A click shows at once.** Mark the row immediately; show a loading state that names what is coming; show seconds when it is slow. Motion must read as alive.
- **Calm busy states.** A permanent Stop button that is grey when idle and red when running, not one that appears and shifts the layout. A timer for long operations. A "live" indicator shows only when something changed.
- **Empty and error states are short and centred, with one action.**
- **Fix a blocker where it appears.** If a login expired, show the command to copy and a retry button.

### Text input

- **Never lose typed text.** A half-written prompt, note, comment or share form survives a click away, a tab switch and a reload.
- A reply that is still streaming keeps running when the user looks at another tab of the panel.
- Clicking "Comment" puts the cursor in the box. Clicking a comment jumps to the place it is about.
- In a multi-line box, the arrow keys move the cursor. They are not taken for history.
- Enter in a side field moves focus to the main box.

## 5. Tried and removed

| What | Why it went |
|---|---|
| Streamlit | Replaced by SvelteKit |
| Clipping long text for display | Hides the data |
| Filters nobody used (step range, category, parsed answer) | Every control is noise |
| A column that showed the same value on every row | No information |
| Colour on fields that describe the question | Colour is for model output |
| Colouring every statistic | Only the headline number |
| Dark mode as the default | Light is the default |
| A cream-and-brown theme | Read as generated; replaced by system neutrals |
| Cards on the start screen | Two plain buttons, nothing else |
| A bespoke layout for one new tab | It must match the other tabs |
| A rebuild that dropped the previous viewer's layout | "Much worse": start from the previous viewer |
| Greyed-out unused judges; buttons of uneven width | Not clean |
| The full row list in the sidebar (record browser) | Never used |
| Restating the decision inside the judge panel | Already obvious |
| Loading a 100-row sample | Broke search and filters |
| Loading all data at start | Slow |
| Counts in the header; a count on a button | Not acted on |
| Small grey explanatory asides | Use a tooltip or Details |
| A "no reasoning returned" banner on a run with reasoning off | Looked like an error |
| A file browser that mirrored the folders | The tree is a curated view |
| "Raw" as raw JSON | Raw is tokens |
| A token view with outlined boxes, many colours and gaps | Continuous fills on plain text |
| Several runs folded into one trace, with a bar per run | One trace is one trajectory |
| Derived filters ("changed over training") | Filters are recorded facts |
| A badge for the extracted answer | No use: the reader reads the trajectory |
| A divider in the chat saying which step you are on | Chrome |
| A tab switch that went back to the home page | Controls do what they look like |
| One row per judge run; file-stem names; an "error" row | Not interpretable |
| Job ids and paths in names | Of no use to the reader |
| Outcome pills in a list of unrelated traces | The rows do not line up |
| Coloured folder icons | Use space and weight |
| All highlights in yellow | Match the block's colour |
| Showing a full tool result where the model saw an excerpt | Not faithful |
| A scheduled auto-update of the running copy | Deploy deliberately and confirm it |
| Per-box resizing | One width for all blocks |
| Restoring the last chat on launch | Start empty |

## 6. Where early and late preferences differ

| Topic | Earlier | Later, which stands |
|---|---|---|
| Theme | Notes said dark by default | Light by default, or follow the system |
| Markdown | Always render markdown and LaTeX | Render conversational text; show model output so that it cannot be misread; offer the token view. A rendered `#### 120` once made a correct answer look wrong |
| Tooltips | Instant custom tooltips | A 0.6 s delay, and none over an open popover. Instant ones covered the next row |
| File tree | "Like a traditional file system" | A curated tree that behaves like a file browser but is ordered and named by the experiment |
| Reasoning | Folded by default (record browser) | Open by default (trajectory viewer). It depends on what is being read |
| Numbers in the list | Remove them | Keep outcome pills where rows are comparable; remove them where they are not |
| Names | Short | Plain and complete: no codes, not cut off |
| When to change the app | Batch the feedback and wait | Start at once on a side copy; only restarting the live copy waits |
| Logins | The viewer never runs a login | Still true, but the viewer offers a terminal so the user can run it without leaving |

## 7. How an agent should build one

### Before writing code

- **Read the previous viewer and its feedback first.** Start from the last app's layout, colours and launch script. Do not invent a new look.
- **Ask what the data is for.** Design each screen from the purpose of the experiment, not from the fields that happen to be available.
- For a new feature, **offer a few options** and let the reader pick.
- **Build with fake data first**, so the page is ready when the real data lands.

### While building

- **Work on a side copy on another port.** Never rebuild or stop the copy someone is reading. At the end, leave exactly one viewer running.
- **Results before refactoring.** Get the new data showing; tidy afterwards.
- **Reproduce a bug before fixing it, and confirm the fix the same way.**
- **A new section follows the written principles.** Check it against them before anyone sees it.

### Testing

The standard to beat: the reader opens the new build and finds several bugs in the first five seconds. That has happened often, and it is always because the build was tested by script and not by use.

- **Use it as the reader would**, in a real browser, on real data including the newest files: hover, click, type, press keys, open each popover, go back and forward.
- In **light and dark**, at **several widths**, with a long name, a huge trace, an empty folder, a broken file.
- **Take screenshots and read them.** Hovering and clicking show what a still does not.
- **Red-team it.** A few read-only helper agents, each given one area (navigation and filters, content display, layout and speed), find more than one pass does.
- **One bug means a family.** Find the others of its kind.
- **Each fault the reader finds becomes a permanent check**, run on every deploy.
- Keep a snapshot walk of fixed states, so that a refactor can be shown to change nothing.
- Do not open test windows on the reader's own machine.

### Iterating

- **Iterate on the look several times before showing it.** A short, time-boxed round of polish ("ten more minutes to make it look professional") is normal and expected.
- **Give the reader a feedback button in the app**: a text box and a pasted screenshot, saved to a backlog file with the page it was on. Work through the backlog on the side copy.
- **Write every piece of design feedback down** in the tool's notes the same day, as a rule, with the date. Turn clusters of feedback into a short list of principles and keep it beside the code.
- Now and then, audit the whole thing: the app, and how the reader reaches it.

### Keeping it current

- **One agent session owns the viewer.** Other sessions send it requests; they do not edit it.
- **Whoever launches an experiment tells the viewer's owner** where the results are and what format they are in, when the first results land.
- **After a deploy, confirm that the copy the reader opens is the new one.**
- A storage panel that lists result folders not yet shown anywhere catches a missed hand-off.

## 8. Svelte notes

Things that have gone wrong, and the pattern that fixed each.

- **Runes.** `$props()` for inputs, `$state` for local state, `$derived` (or `$derived.by` for a body) for everything computed. No stores.
- **Big lists go in `$state.raw`** and are replaced whole. A deep proxy over thousands of rows freezes the page on each update.
- **One page component owns the state**; leaf components present and call back. Move a part out when you next touch it, not as a project of its own.
- **Keyboard layering.** One global key handler. It checks the innermost open layer first and returns early, so keys never leak to the page under a modal. Ignore keys while focus is in a field.
- **Do not add and remove toolbar buttons.** Keep them in place and change their state; conditional buttons shift the layout.
- **Modals** close on a click outside and on Esc, and stop clicks inside from reaching the overlay.
- **Tooltips:** a `data-tip` attribute and CSS, placed by a small script so they fit. The native `title` cannot be styled or timed; use it only inside lists that clip.
- **Text highlights:** the CSS Custom Highlight API, so the text is never wrapped in extra elements.
- **Races:** after each `await`, check that the item you started with is still the open one.
- **Live reload:** poll with an ETag, or push a "changed" event; replace the data whole.
- **Persistence without a database:** an API route that reads and rewrites one JSON file, with optimistic updates that roll back on failure.
- **Navigation:** put the state in the URL so that Back, Forward and pasted links work.
- **Markdown and maths:** take the maths out before the markdown pass and put it back after, or the markdown parser mangles it. Sanitise the result.
- **Editing `.svelte` files by tool:** tab-indented files can defeat exact-match edits. Use a scripted replace with an assertion that each pattern matched, then check that the `{#if}` and `{#each}` blocks still balance.

## 9. Before you show it

- [ ] `bash run.sh` works from a fresh shell, and a second run replaces the first cleanly.
- [ ] Nothing loads until something is picked. The first click shows at once.
- [ ] `←` `→` and `R` work. Filters and open blocks survive moving.
- [ ] Every filter value has a count. A filter that matches nothing says so and shows no record.
- [ ] The head shows the name, the outcome and one line of setting, and nothing twice.
- [ ] No commentary, no grey asides, no counts nobody acts on.
- [ ] The judge's prompt, reasoning and verdict can be read for every judged item.
- [ ] Truncated outputs are marked. Nothing is clipped for display.
- [ ] Text reads as the model wrote it. The raw view is the tokens.
- [ ] Names are plain and whole. No paths, ids or job numbers. No smoke tests.
- [ ] A new result folder appears without a change to the viewer. Refresh works.
- [ ] Light and dark both look finished. A narrow window works.
- [ ] Buttons are the same size; columns are aligned; nothing overflows its box.
- [ ] Typed text survives a click away.
- [ ] You used it yourself, with the mouse and the keyboard, on real data, and read the screenshots.
