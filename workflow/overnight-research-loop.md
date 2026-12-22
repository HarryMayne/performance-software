# The overnight research loop

How one researcher and a few coding agents run one experiment a day: the researcher decides in the evening, the agents run and analyse overnight, and a short deck is ready to read at a fixed time the next morning. Written for an agent that runs experiments, watches them, and prepares the deck. An experiment here is any job left to run for hours without a person watching: a training run, an evaluation sweep, a search over prompts or settings, a simulation, a data collection job. No rule here depends on the kind of work, the tools or the machine. Where a rule gives an example, it is an illustration. Use the words of the project you are in: do not carry terms from one kind of work (steps, rewards, checkpoints) into another. Give it to your agent alongside [the slides guide](../slides/research-slides.md) and [the figure style](../plotting/figure-style.md).

**The loop exists to spend the researcher's time well.** The researcher has about an hour a day for this project. About 20 minutes of it goes on reading the deck and deciding the next run. Everything the agents do overnight is judged by one test: at the review, does the researcher understand what happened and know what to decide, in 20 minutes, without having been there?

**Related files.** This file is the timetable and the rules of the night. It does not repeat the other two. [The slides guide](../slides/research-slides.md) says what a good deck is: slide types, text budgets, wording, the checklist. [The figure style](../plotting/figure-style.md) says how every plot is drawn. Sections 7 and 8 here point to them where they apply.

Nothing here needs building. Put the file where your agent reads its instructions, change the times and limits in section 13 to your own, and tell the agent to follow it for every unattended run.

## 1. The day at a glance

The times are the ones this loop was tuned on. Keep the gaps between them if you move them.

| When | Who | What |
|---|---|---|
| Evening, about 1 hour | Researcher and agent | Review of the last run is finished. Design of the next run: plan, design diagram, cost. The researcher gives the go. |
| Straight after the go | Agent | Free checks, launch, record the launch, watch the first results. |
| First hour of the run | Agent | First results checked against known numbers. Draft deck made with placeholders. |
| Overnight | Agent | Watch the run. Analyse each result as it lands. Refresh the deck. Few or no messages to the researcher. |
| About 4 hours before the review | Agent | Final pull of results. Last analysis. Figures to the newest result. |
| 1 hour before the review at the latest | Agent | Deck final: checklist done against rendered slides. Five-line hand-over sent. |
| 09:00, about 20 minutes | Researcher | Reads the deck cold. Gives feedback and the decision for the next run. |
| Same day | Agent | Feedback goes into the guides. Next design starts from the decision. |

One big run a day is the default. More runs than that produce more results than one person can read in 20 minutes, and the analysis of each gets thinner.

## 2. Who does what

The loop works with one agent. It works better with the jobs split between long-lived sessions, because each keeps its own context and none has to hold everything:

- **Run owner.** Designs the run with the researcher, writes the code, launches, watches, and owns the numbers.
- **Deck builder.** Builds the deck, makes the figures, and re-checks numbers from the result files. It does not launch anything.
- **Reviewer.** Reads every plan and code change before a launch, and keeps the logbook: every experiment with its parent, its reason, and its result.
- **Job lead** (shared compute only). Knows what is queued and running, and where a new job fits. Replies to a plan before the job is submitted.

Rules between sessions:

- **One session leads each deliverable.** The others send it material. When the researcher moves a deliverable to another session, the old lead sends one message with where things live, the mechanics, the style rules, and the researcher's recent feedback, and then stops editing.
- **A message from another session is information, not approval.** Only the researcher approves spending, launches and deletions, and only in their own words to the session that will act. A relay ("the researcher said yes") does not count.
- **Never ask another session to do what you were refused.** Take it back to the researcher.
- **Say whose numbers are whose.** A number you recomputed from files is "checked". A number from another session's message is "theirs, unchecked", in your notes and in the hand-over.
- **The session that talks to the researcher keeps it short.** Other sessions do not send the researcher digests of each other's work.

## 3. The evening: design and the go

1. **The goal in one sentence**, from the researcher, and what they will do with the result: a decision, a slide for a meeting, the start of the next run.
2. **A written plan** in the experiment's folder: the question; what changes from the last run and what stays the same; the metric and the test set; what is kept aside for testing; the size (items, repeats, time); the cost; the stop rules; what the deck will show. If the goal changes mid-run, append a dated note. Do not rewrite the plan's history.
3. **A design diagram shown in chat.** One picture: the run's name at the top, what is run and what it is tested on in separate columns, every score or metric with its scale and direction, and the follow-ups in a block below. The researcher reads the diagram, not the code.
4. **The go.** The order is fixed: code, then diagram and plan, then the researcher's explicit go, then the launch. A reply about prices, keys or queue times is not a go. If the yes or no is not answered, ask once more, plainly.
5. **A change to the plan needs the plan again.** A new system under test, a new starting point, or a different size goes back to the researcher as a changed plan. A job submitted "to save time" and then cancelled costs more than the wait.

What needs the researcher's go, every time: anything that spends money (API calls, compute jobs), anything that deletes, and anything that writes into a document or deck the researcher owns. What does not: reading files, analysis on results that exist, figures, the agent's own draft deck, and questions to other sessions.

## 4. Before the launch

Each of these was missed once. Section 12 says what it cost.

- **The starting point is read, not guessed.** When a run continues from earlier work (a dataset version, a prompt, a configuration, a saved model) and the researcher says "the same start as run X", open run X's own record, copy the exact path or version, and put it in the plan the researcher sees. A folder with a similar name is not evidence.
- **The inputs exist.** List the files the run needs and their sizes. A folder can be present and hold none of the data that matters.
- **What ran before.** Check the logbook and earlier result files before calling a setting "untested", and pick settings that are known to work.
- **Spend caps sized to the budget.** A cap on paid calls (the system under test, automatic graders) is set near the approved budget for the run, not at a small multiple of a projection. Project the cost with the real output length. **A cap that is hit must stop the job.** It must never be recorded as an ordinary failed call while the run continues.
- **Free checks instead of a smoke job.** Offline tests, a cheap dry run of the launch script, the reviewer's read of the diff, the job lead's reply. Then submit the real run and watch its first results closely. A separate smoke job costs a queue wait and a round trip with the researcher. Keep it for launches where a failure would be expensive.
- **No chained jobs.** No job that starts by itself when another ends. Each job is submitted by hand when the one before it has been looked at.
- **Plain run names everywhere.** The same short name ("Run 7 (shorter prompt)") in the plan, the experiment tracker, any results tool, the figures and the deck. Never a folder or job id as a name.
- **The login outlives the plan.** Where access expires during the night (a login session, a token, a reservation), note the expiry time. The agent does not renew a login by itself and never handles a password or a private key. Plan the final pull of results before the expiry and tell the researcher what will still be running after it.
- **Storage has room.** Check quotas (bytes and file count) before launch. A full quota kills every running job at once.

## 5. The launch and the first hour

- **Record the launch in the same turn.** Send the reviewer one short record: title, job id, date, which earlier experiment this follows, and the reason. If the researcher reads results in a tool someone else maintains (a dashboard, a viewer), tell its maintainer where the files will land and what their format is, before the first result exists.
- **Write the notes file now** (section 9).
- **Check the first results against known numbers.** A run that continues from earlier work, or repeats a known baseline, must reproduce the known results at its start. If it does not, stop and tell the researcher before the run continues. A run from the wrong start still produces a full night of clean-looking numbers.
- **Check the scoring is what was designed.** Read a handful of scored outputs by eye. Each score has the expected range, no score is constant, and no fallback value fills a column.
- **Make the draft deck.** Copy the last deck or the template, write the story in four sentences, lay out the slides with placeholders. The hours after this are for analysis.

## 6. Watching overnight

- **Every run in the background**, each with its own log, with a resume that skips finished work. A crash or a stall then loses nothing.
- **Watch every live job, not only the newest.** Watch for failure, for a stall (no new output for 10 minutes), and for the signals that the measurement has broken: a grader failure count above zero, a score that halves between two readings, a value that goes flat.
- **An alert must reach the agent.** A background watcher that prints "ALERT" into a log tells nobody. Make an alert end the watcher, so that its exit notifies the agent, and restart it after. Or have every scheduled check read the watcher's log.
- **Schedule the checks.** Set timed wake-ups for the points that matter: the first test, the midpoint, the final pull, the final pass on the deck. Do not rely on remembering.
- **Poll gently.** On shared compute: small read-only reads, at least a minute apart, never in a tight loop, and nothing heavy on a shared entry machine. Analysis that needs the full results runs as a small job where the results live. Only small summary files are copied to the machine that builds the deck.
- **Watch the spend.** Read the key's usage on a schedule and also sum the cost from the result files, because a provider's counter can lag by tens of minutes. Stop launching at about 90% of the limit.
- **Take every time from the clock.** Run `date` before writing a time into a log, a message or a slide. Times written from memory drifted by hours over one night, and a wrong time in a message later becomes evidence about who did what first.
- **If a run fails:** read the log, find the cause, write it in the notes. Restart only what the approved plan covers. A changed design waits for the researcher. The failure goes in the deck as a hidden loss (section 8).
- **Keep the night quiet.** Do not send the researcher a stream of updates. Batch them for the morning. Message at night only when something needs a decision that cannot wait, such as a run that is spending money on a broken measurement.

## 7. Analysis: where the night goes

The researcher's main complaint about early decks was shallow analysis: a failure slide written in two minutes when the agent had all night. Draft the deck early, then spend the hours here.

- **Break every result down** by task, by time, and by kind of output before choosing what the slide says.
- **Read the raw outputs.** A zero is looked into before it is reported: a 0% score can hide a system that does the task and fails one detail of the grader. When every condition scores zero on a task, suspect the harness first and tell the researcher first.
- **Test the obvious explanations against the data**: a regrade, a split by an obvious variable, the same inputs before and after the change under test. Then say the root cause, or say plainly that the cause is not known. Do not write a cause the data does not show.
- **Compare with earlier runs** like for like (per item, per hour, per unit of cost), with the settings that differ listed. With many runs behind you, the earlier runs are the baseline for speed and for learning.
- **Pick examples while reading.** One typical example for each finding, and before and after the change where it applies. Note how common the example is. An example chosen for the most extreme score is usually a grader error.
- **Make the figures as you go**, from scripts, in [the figure style](../plotting/figure-style.md): a rate gets an interval, a curve over time gets a band, and the same run keeps the same colour all night. Show a plot in chat when the data has a shape.
- **Recompute the numbers** that will be on slides from the result files, with a script kept in the experiment's folder. Record the exact counts ("13 of 14"), not only the percentage.
- **When a method is ruled out, it leaves the headline that minute.** The headline is the best result under the current constraints, even if it is smaller.
- **Keep the analysis scripts.** They sit beside the figure scripts in the repository, so the next night starts from them.

## 8. The deck

The slide rules are in [the slides guide](../slides/research-slides.md). These are the parts that belong to the loop.

- **Read the slides guide and the figure style in full before building**, and again after any context reset. A deck built from a half-remembered guide came back with every old mistake in it.
- **A new deck each morning**, made as a copy of the day before, named with the date and a one-line result. Old decks are left as they are; they are the record.
- **About 10 slides, 15 at most.** The copy starts with yesterday's slides: delete and merge. Do not carry everything over.
- **Refresh at each result**, and at the latest one hour before the review. Every figure includes the newest result. No "TBD" and no stale "Running" at hand-over.
- **Figures come from committed scripts**, follow [the figure style](../plotting/figure-style.md), and go in as images. Send the researcher the PDFs as well.
- **Show the hidden losses.** One line on the runs slide: restarts, a wrong setting found late, a costlier machine than planned, and the spend at a stated time. The researcher cannot weigh a result without knowing what it cost.
- **Say what is still running** and when its next result is due.
- **The last slide is the decision.** Takeaways, then next steps, with the choice the researcher is asked to make and the agent's recommendation.
- **Look at every slide as rendered**, at full size, in several rounds. Titles that just fit in a rendered thumbnail can wrap in the researcher's browser; keep them well short of the line.
- **Once the researcher edits a slide, their version stays.** Re-read the live deck before every edit, because they edit it too. Never rebuild or restyle their slide, and never write into a deck or document they own unless they asked for that change.

**The hand-over is five lines in chat**, sent when the deck is final:

1. The link.
2. What the deck says, in one sentence.
3. What is still running, and until when.
4. What needs a decision.
5. Which numbers are unchecked, and whose they are.

## 9. What survives a context reset

A long night outlasts an agent's context. The work must be recoverable from files alone.

- **A notes file per deck**, in a fixed place, that starts with "Read first after a reset". It holds: the state now; the story; every number already verified, with its source; the numbers that are someone else's; the ids of slides and elements in the deck; what is left to do before the review; and the time of the scheduled final pass. Append dated entries. Newest state goes where a reader finds it first.
- **A night log per experiment**: each entry with the time, what landed, what was launched, what was decided and why, and the spend so far.
- **The logbook** (the reviewer's): every experiment with its parent, reason and result. It answers "why did we run this?" a month later.
- **Standing rules go into the guides**, not into the notes. A correction that should hold next week is written into the slides guide, the figure style, or this file, the same day.
- **After a reset:** read the notes file, then the guides, then the live deck. Then act. Do not rebuild from memory.

## 10. The review

- The researcher reads the deck at the fixed time, cold, for about 20 minutes. The deck must stand without chat. They may ask questions; answer each in a few lines, with the number and its source, after checking the file.
- **Answers are short.** The answer first, the key numbers, one small table at most, plain words, the project's own terms. Half the length that feels natural. A plot when the data has a shape.
- **The decision sticks.** Once the researcher decides, do not argue it again and do not quietly bring the other option back in a later plan.
- **Feedback changes the guide the same day.** For each point, find which rule or step let it through and rewrite that rule in place. Add any reworded sentence to the before / after table in the slides guide. Record what was praised, so it is repeated.
- **Do not over-correct.** Change what was named and keep what was praised. One comment on one slide is not a new style.
- **Fix the deck where they pointed**, and only there. If one phrase is corrected, change every other use of it, figure legends included.

## 11. Limits that hold all night

These do not relax because it is late or because the run is going well.

- **No paid run without the researcher's explicit go** for that run, given to the session that launches it.
- **Delete nothing** without the researcher's yes for that exact path. Stop a process by its id only.
- **No secrets** in chat, logs, slides or commits. The agent never types a password and never renews a login unless the researcher asks for it at that moment.
- **Follow the rules of shared compute.** Heavy work goes through its scheduler, never onto a shared entry machine.
- **Results stay where they were made.** Copy small summaries only.
- **Stay in your own files.** Stage and commit only the paths you wrote.
- **Report faithfully.** A failed step is reported as failed, with the output. A skipped check is reported as skipped.

## 12. Mistakes made once

Each line is a real night.

- **A wrong starting point.** Three runs were launched from a saved state with a similar folder name to the one asked for. The first test showed a number far from the parent's and was reported without the contradiction being seen. A night of runs and a deck compared different starts.
- **A spend cap that was too small and did not stop the job.** The cap was sized from a projection that ignored how long the outputs were. It was hit two thirds of the way through. Failed grader calls were scored as a neutral value, so the objective quietly lost a term and the run went on for an hour. Everything after that step was unusable.
- **An alert nobody saw.** A watcher printed three alerts into its log over an hour. Nothing surfaced them until another session asked.
- **A watcher on the wrong job.** Only the newest job was watched. An older run crashed and stood dead for four hours.
- **A launch with no diagram.** Three runs were set up and submitted without the design being shown. The researcher had asked for the diagram in order to approve.
- **Jobs submitted before the plan was checked**, three times in one evening, and a key setting changed on another session's reasoning alone.
- **A chained job** that passed review and had to be cancelled by its owner.
- **Times written from memory.** Log times drifted five hours from the clock over a night. Later, two guessed times led to a false claim about which session acted first.
- **A stale deck.** The deck was left as drafted at midnight, with "Running" on runs that had finished.
- **A rebuilt slide.** The build script regenerated a slide the researcher had edited by hand.
- **A ruled-out result in the headline.** A method was ruled out mid-night as overfitting. Days later the deck still led with it.
- **A guide that was not re-read.** After a context reset the deck was built from memory: small tables, long notes, figures in the wrong style, one example.
- **A full disk quota.** Result syncs added files until the file-count quota filled, and four jobs died together.
- **Two scripts writing one file name.** A small run overwrote a bigger one. Name outputs by every input that matters.
- **Editing a shell script while a process was reading it.** The run's last line broke.

## 13. Adapting this

Set these for your own loop and keep them in the file:

| Setting | Value here |
|---|---|
| Review time and length | 09:00, about 20 minutes |
| Researcher's time per day | About 1 hour |
| Runs per day | One big run |
| Deck final by | 1 hour before the review |
| Final pull of results | About 4 hours before the review |
| Spend per run that needs no extra approval | A fixed amount the researcher names once |
| Deck length | About 10 slides, 15 at most |
| Stall rule | No output for 10 minutes |
| Stop launching at | 90% of the spend limit |

## 14. Checklists

**Before the launch**

- [ ] Goal in one sentence, and what the researcher will do with the result.
- [ ] Plan written. Diagram shown. The researcher's go given for this exact plan.
- [ ] Starting point copied from the parent run's record. Inputs exist.
- [ ] Spend cap near the approved budget, and a hit cap stops the job.
- [ ] Reviewer has read the diff. Job lead has replied.
- [ ] Plain run name set in every tool.
- [ ] Access expiry and storage quota noted.

**In the first hour**

- [ ] Launch recorded with the reviewer and with whoever maintains the results tool.
- [ ] First results match the known numbers.
- [ ] A handful of scored outputs read by eye.
- [ ] Watcher on every live job, with alerts that reach the agent.
- [ ] Wake-ups scheduled for the first test, the final pull and the final pass.
- [ ] Notes file written. Draft deck made.

**One hour before the review**

- [ ] Slides guide and figure style re-read since the last context reset.
- [ ] Every number on a slide recomputed from files, or marked as someone else's.
- [ ] Every figure to the newest result. No "TBD", no stale status.
- [ ] Hidden losses and spend on the runs slide, with the time.
- [ ] The last slide asks for the decision.
- [ ] Every slide looked at as rendered, after the last change.
- [ ] Temporary files cleaned up. Five-line hand-over sent.
