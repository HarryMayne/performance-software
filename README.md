# Performance software

Small tools that take friction out of day-to-day research work, shared as **specifications, not source code**.

Each entry here is a markdown file (or a small folder of them) that describes exactly how a piece of software behaves: what it does, how it looks, the numbers it uses, the edge cases, and the mistakes already made and fixed. You hand the file to a coding agent and it builds your own copy.

## Why specs and not code

- **You can read all of it.** A spec is a few pages of plain English. Running someone else's background daemon means trusting code you have not audited; a spec has nowhere to hide anything, and the code that ends up on your machine is written there, for you.
- **It adapts.** Different folder, different shortcut, different colours: say so when you ask for the build.
- **It records the decisions.** The useful part of these tools is the accumulated detail about what works. That survives better in prose than in a codebase.

## What's here

| | What it is |
|---|---|
| [screenshots/](screenshots/) | A macOS menu bar app that puts every new screenshot on the clipboard and keeps the last five a click or a drag away, plus a companion daemon that pastes the previous clipboard item with Control+Cmd+V. |
| [tracking/daily-check-in.md](tracking/daily-check-in.md) | A macOS end-of-day check-in: three scores from 1 to 10 at 17:45 on weekdays, and a native stats window that shows trends, patterns, and which logged habits (sleep, exercise, screen time) go with your better days. Can be built in stages; the core needs no permissions. |
| [plotting/figure-style.md](plotting/figure-style.md) | A matplotlib figure style for research slides and write-ups: one set of rules, then exact settings for each kind of plot (grouped bars, training curves, stacked areas, scatters and more). |
| [slides/research-slides.md](slides/research-slides.md) | A guide for an agent that turns experiment results into a short deck a researcher can read cold: the order of work, what each kind of slide needs, text budgets, wording, and a checklist. |
| [workflow/overnight-research-loop.md](workflow/overnight-research-loop.md) | The daily loop for one researcher and a few coding agents: design and approval in the evening, an unattended run watched overnight, root-cause analysis, a deck that is final an hour before a fixed morning review, and the hand-over. With the rules for approvals, spend caps, watchers and context resets, and the mistakes behind them. |
| [viewers/](viewers/) | How to build local web apps for reading research data (model responses, judge verdicts, agent trajectories): the stack (SvelteKit), the design rules and what was tried and removed, how an agent should build and test one, a full specification of a trajectory viewer, and the record format experiments write for it. |

## How to use one

1. Read the spec. Change anything you want different.
2. Give it to a coding agent:

   > Build the software described in this file. Follow it exactly unless I have said otherwise. When you are done, go through the acceptance checks and tell me which ones you verified and which need me.

3. Do the acceptance checks that need a person.

For the plotting style, the slides guide and the overnight research loop there is nothing to build. Put the file where your agent reads its instructions (a skill, a project notes file) and tell it to follow them whenever it makes a figure, builds a deck or runs an experiment unattended. The three are separate modules that link to each other where one needs another: take one, or all three.

The viewers folder is both. Give your agent [viewers/README.md](viewers/README.md) as standing instructions whenever it builds or changes a data viewer, and give it [viewers/trajectory-viewer.md](viewers/trajectory-viewer.md) with the build prompt above if you want that app.

## Notes

- The macOS tools were written for a recent macOS with Python 3.12 and PyObjC. They need no network access.
- The macOS and viewer specs contain no source code, only descriptions of behaviour (plus the odd shell command or data example). The plotting guide includes a small style module and a runnable example for each kind of plot.
