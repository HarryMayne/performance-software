# Research slides

How to make a results deck that a researcher can read cold. Written for an agent that prepares decks from experiment results, for a reader who was not there when the experiments ran. It is written for any research that produces runs, numbers and outputs to show: an evaluation, a training run, a search over settings, a data analysis. No rule here depends on the kind of work. Where a rule gives an example, the example is an illustration; use the words of the project you are in. Give it to your agent alongside [the figure style](../plotting/figure-style.md).

**Related files.** This file says what a good deck is. [The figure style](../plotting/figure-style.md) says how every plot in it is drawn. [The overnight research loop](../workflow/overnight-research-loop.md) says when the deck is drafted, refreshed and handed over during an unattended run, and how the review feeds back. Each file works alone; use all three for a deck built overnight.

**The goal is the reader's understanding.** The reader opens the deck in the morning, after a day with many runs, and was not in the sessions that ran them. Every slide must give its point in seconds, and the deck must say what was learnt and what to decide.

**Simple, with the right level of information.** For every element on a slide ask one question: does the reader need this to read the result correctly? If yes, it must be there, even on a simple slide. If no, it goes. There are two ways to fail: a slide padded with setting detail and side findings, and a clean slide whose headline number cannot be interpreted because the one number that conditions it is missing.

## 1. Common failures

Check a draft against this list first. Most of the rules below exist to prevent one of these.

1. **Too much text.** Long bullets, small print, a list of runs written as sentences.
2. **The reader lacks the context to read the slide.** Which system or model? What was optimised or measured? What is the test set? What do the letters mean? What was the baseline value?
3. **Wording that sounds machine-written.** Clipped ("one task never moves"), roundabout, or over-claimed ("levels off").
4. **Analysis too shallow before the slide was framed.** A zero reported without reading the outputs; a failure slide made in two minutes.
5. **The structure does not carry the reader.** An example with no lead-in, no divider between two sets of experiments, a conclusion no slide supports.
6. **Not iterated.** Overlaps, clipped text, white space in figures, a stale status.

What readers praise, so keep doing it: real examples, a small quote beside a figure, a "Previously" box, runs listed in a table with Done / Running, failures split by kind, simple figures, plain language, and slides that place today's work in the longer project.

## 2. Order of work

1. **Brief.** What the deck is for and when it will be read. For a deck built during an unattended run, the timetable is in [the overnight research loop](../workflow/overnight-research-loop.md).
2. **Story before slides.** Write the story in three or four sentences: where the project stood, what today asked, what was found, what follows. Each slide is one step of it.
3. **Root cause before framing.** For each result, and above all each failure or surprise: break it down (by task, by condition, by kind of output), read the raw outputs, and test the obvious explanations against the data. Only then choose the one thing the slide says. Look into a zero before reporting it; a 0% score can hide a model that was doing the task and failing one detail of the grader. A simple slide is the output of a long analysis.
4. **Verify numbers.** Recompute from files where possible. Know which numbers you took from someone else's message, and say which in the hand-over.
5. **Build**, slide by slide.
6. **Look and iterate.** Render every slide at full size and read it. Fix overlaps, clipped text, wrapped table cells and white space. Repeat until clean, then run the checklist.
7. **Hand over** in five lines: the link, what the deck says, what is still running, what needs a decision, which numbers are unchecked.

## 3. The deck

- **About 10 slides, 15 at most**, title and dividers included. When more results arrive, merge or replace; do not add. Backup figures stay out of the deck.
- **Order follows the project's question**, not the order the runs happened in. For example: the baseline, does the method work at all, does it hold on new data, why did it fail.
- **Skeleton:**
  1. Title slide: the work in plain words, and the date it will be read.
  2. Overview: a "Previously" box, then what today asks and why. Say what either result would show.
  3. For each set of experiments: a divider (if there is more than one set), the runs as a table, results at one finding per slide each with its example, failures and why, then that set's takeaways and next steps.
- **Every part gets the same preparation.** It shows when one part was thought through less.
- **A takeaway or next step must follow from a slide in the deck.**
- Once the reader edits a slide, their version stays. A rebuild leaves it alone.

## 4. Slide types

**Runs table.** A list of runs is a table, never sentences. Columns such as Run, System or model, What changed, Size, Result in a few words; state as Done / Running. One line above it for what all the runs share.

**Set-up slide.** One per run or group, before its first result: what is the same as the last run, what is new, the objective or metric, what each symbol means. The results slide then needs no set-up note.

**Results slide.**
- Title: the finding, with a bold lead-in ("**Run 3 results:** …").
- One figure, about 9.3 × 4.0 in on a 10 × 5.6 in slide. Or about 7 in wide with a narrow column of notes, or about 6.3 in wide with a small example beside it.
- Name the system under test (the model, the dataset, the method), and give a one-line reminder of the setting when the deck has many runs.
- **The number that conditions the headline is on the slide.** Before a results slide is done, name the one or two numbers without which the headline could be misread, and show them: the share of items that never finish, the share of items the metric is computed on, the baseline value, n when it is small. Everything else about the run stays off.
- **A small real example beside the figure** whenever one exists, with a label saying what the quote shows.
- One or two notes at most. Never a caption that repeats the title.

**Example slide.** The title states the example's point. Show the raw output exactly as produced, with only marked cuts ("[…]"). Choose a typical example and say how common it is; an example picked for the most extreme score picks the grader's errors. Place it right after the result it explains. To open a deck about a new experiment, show one successful and one unsuccessful example before the first result.

**Failure slide.** Split the failures, do not only report pass / fail: passed, tried throughout but failed, tried for part, ignored the request. Say the root cause in the title. Quote one or two real cases with the reason each failed.

**Metric slide.** The equation or definition, with a small box next to each symbol saying what it is ("a: 1 if the answer is correct, else 0"). Give every score's scale and direction.

**Results table.** For a few runs compared on several measures. Very light row fills by group, the key row bold, columns only as wide as their text so no cell wraps.

**Takeaways and next steps.** Numbered, about five items, each a bold first sentence and at most one more. "Next steps" in its own box under them, including the decision the reader is asked to make.

## 5. Text and elements

**Budgets.**
- About 30 words on a slide outside the figure, the title and quoted examples. Count them.
- Bullets: one line each, at most about five.
- Nothing under 12 pt. No small print, no source line, no footnote.
- One message per slide.

**Boxes.**
- **A box must add something the figure does not already show.** Reading values off the plot is not a note. A caveat, a cause, or another measure at that point is. If the reader gets it from the figure in two seconds, no box. The default is no box.
- A grey note for an ordinary remark: 14 pt, a few plain words, next to the thing it describes, never over data.
- One yellow box (`#FFF2CC`) for the message the reader must not miss. At most one per slide, and not on every slide, or it stops drawing the eye.
- Arrows are black and short, from the box to the exact point, and stop just short of the data.
- Set text colour explicitly to black everywhere, so text the reader later types into a box does not fall back to a grey theme colour.

**Examples.** One box per role, square corners, no outline, a pale fill per role (choose the roles your outputs have and keep them; for a transcript, for example: input pale blue, reasoning pale orange, output pale green, a grader's quote pale lavender), a small bold label on top, 12 pt text, the deciding words highlighted. Keep each box tight around its text. Use the same colour for a role wherever it appears, in examples and in diagrams.

**Figures.** The matplotlib figure goes in as an image at 200 dpi. Never redraw a chart with slide shapes. Everything else is in [the figure style](../plotting/figure-style.md).

**Precision.**
- Every number names its set and source where they could be confused (the paper's or ours, which test set, n).
- No vague quantity words ("almost never", "rarely", "mostly"). Give the count: "1 of 124 items".
- When a method is ruled out, its results leave the headline. The headline is the result under the current constraints.
- If a number you were given does not match the data, write the accurate one and say so.

## 6. Wording

Write it the way the reader would say it aloud to a colleague: a full plain sentence, the project's own terms, a plain verdict, no more claim than the data gives.

- **Titles:** a bold lead-in and the finding. A plain verdict; the numbers stay in the figure. Plain topic titles for the rest ("Setup", "Takeaways and next steps").
- **Notes:** a few informal words. "Works okay." "Overfits a bit." "Quite big variance in this group."
- **Use the project's terms, and only those.** Pick one word for each thing and keep it. Do not carry vocabulary over from another kind of work: a deck about an evaluation does not speak of steps, rewards or training, and a deck about a training run does not borrow an evaluation's terms. If the reader has not used a word for this project, do not use it. No coined names, no internal ids, no file names. Define every letter where it is first used.
- **Not clipped, not roundabout, no metaphor.** Describe the set-up literally: a term is "in the objective" or "not in the objective", not something the objective "pays for".
- When one phrase is corrected, find every other use of it in the deck, figure legends included, and change them all.
- Short sentences, active voice, one idea each.

The rows are illustrations from past decks. The pattern in the last column is what carries over; the nouns come from your own project.

| Draft | Better | Why |
|---|---|---|
| "Run 3: accuracy on the test set goes from 7% to 55%" | "**Run 3 results:** the method works okay" | A plain verdict; the numbers stay in the figure |
| "Accuracy levels off at about 60%" | (cut: too early to say it levels off) | Claim only what the data shows |
| "Most tasks improve; two stay at 0 and one falls back" | "Most tasks improve" | One finding, no tail |
| "It reaches the new tasks" | "This generalises to the new tasks" | The usual research word, not a metaphor |
| "One task never moves" | "Accuracy does not improve on one task" | Said properly, not clipped |
| "Example: the answer still restates the question" | "An example where the answer still restates the question" | A sentence, not a label and a colon |
| "Why answers score 0" | "Source of failure on the test set" | Says exactly what is counted |
| "The score falls when the objective pays for it" | "The score falls when it is included in the objective" | Literal, no figure of speech |
| "Run 4 on other tasks: the lower score carries over" | "Run 4 on other tasks: the result holds" | The plain term, one short claim |
| "Almost never done" | "Done in 1 of 124 items" | A count, not a vague word |
| "Accuracy (%) (answers that finish)" | "Accuracy on answers that finish (%)" | The subset is in the measure's name |
| "Default system"; "Run 4: short prompt" | The system's own name; "Run 4 (short prompt)" | Name the baseline for what it is; description in brackets |
| A figure, a yellow note and a grey note | The figure only | A clear figure needs no note |

## 7. Checklist before handing over

Go through it against the rendered slides, not from memory.

- [ ] 15 slides or fewer, about 10 if the day allows.
- [ ] The overview has "Previously" and says why the experiment was run.
- [ ] More than one set of experiments: a divider and a takeaways slide for each.
- [ ] Every list of runs is a table.
- [ ] Each results slide: the number needed to interpret the headline is there, and nothing the reader does not need.
- [ ] Each results slide: the reader could tell the system under test and the setting without another slide. The title claims only what the figure shows. There is an example where one exists.
- [ ] About 30 words or fewer outside the figure. Nothing under 12 pt.
- [ ] No note repeats its title or reads values off the figure. At most one yellow box per slide.
- [ ] Every title and note read aloud: would the reader say it?
- [ ] Every letter and term is defined where it is first used. The test set is named.
- [ ] Every takeaway and next step follows from a slide in the deck.
- [ ] Every figure includes the newest result. No "TBD", no stale "Running".
- [ ] At full size: no overlap, no clipped text, no wrapped table cell, nothing past the bottom edge. Look at every slide again after any late change.

## 8. Improving this guide

After each review of a deck, change the guide the same day so the next deck comes out better.

1. For each point, find the cause, not only the symptom: which step or which slide rule let it through? Change that.
2. Rewrite the rule in place and remove the rule it replaces. Do not append a list of review points; the guide must stay one coherent document.
3. If the point could have been caught by looking, add a line to the checklist.
4. Add any sentence that was reworded to the before / after table. Record what was praised, so it is repeated.
5. Small points get small changes. Change what was named and keep what was praised.
