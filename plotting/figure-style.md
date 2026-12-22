# Figure style

A matplotlib style for research figures: results slides, reports and write-ups. It is a set of rules that hold for every figure, a small style module to copy, and then exact settings for each kind of plot.

**How to use it.** Give this file to the agent that makes your figures (as a skill or a project notes file) and tell it to follow the style for every plot. The rules are written as instructions. Where a number is given (a font size, a bar width, a colour) it is the value to use, not a suggestion.

**Related files.** How a figure sits on a slide (size, notes, the example beside it) is in [the slides guide](../slides/research-slides.md). When figures are made and refreshed during an unattended run is in [the overnight research loop](../workflow/overnight-research-loop.md). This file works alone.

## Contents

- [The rules that matter most](#the-rules-that-matter-most)
- [Two registers: slides and write-ups](#two-registers-slides-and-write-ups)
- [The style module](#the-style-module)
- [Rules for every figure](#rules-for-every-figure)
- [Uncertainty](#uncertainty)
- [Bar figures](#bar-figures)
  - [Grouped bars](#1-grouped-bars)
  - [Wide figure: many groups on one slide](#2-wide-figure-many-groups-on-one-slide)
  - [One group, legend on the right](#3-one-group-legend-on-the-right)
  - [Hatched and striped blocks](#4-hatched-and-striped-blocks)
  - [Stacked bars](#5-stacked-bars)
  - [Breakdown by category, with families](#6-breakdown-by-category-with-families)
  - [A second number under each bar](#7-a-second-number-under-each-bar)
  - [Where the number on a bar goes](#where-the-number-on-a-bar-goes)
- [Scatter](#scatter)
- [Line figures](#line-figures)
  - [A metric over training steps](#1-a-metric-over-training-steps)
  - [Noisy curves: a rolling mean over the raw line](#2-noisy-curves-a-rolling-mean-over-the-raw-line)
  - [Stage changes, events and reference lines](#3-stage-changes-events-and-reference-lines)
  - [Stacked area](#4-stacked-area)
  - [Several panels](#5-several-panels)
- [Distributions](#distributions)
- [Before and after](#before-and-after)
- [Figures with text in them](#figures-with-text-in-them)
- [Figures on slides](#figures-on-slides)
- [Checklist before handing a figure over](#checklist-before-handing-a-figure-over)

## The rules that matter most

1. **Simple.** One measure per axis, with its direction clear. A breakdown is a second panel or a second figure, not more lines. Show only the series the claim needs.
2. **Every bar and point has an error bar.** Wilson intervals for rates, a bootstrap interval for means. A figure without them says why in its caption.
3. **Full black box frame.** All four default spines, default weight. Never remove the top and right, never thicken them.
4. **A bounded scale ends at its maximum.** A percentage axis is `0–100` with ticks at `0, 25, 50, 75, 100`. The top of the frame is at 100, never 105 to make room for a label. The same for any bounded scale (a 0–6 score ends at 6).
5. **Each colour means one thing.** Within a project a colour is tied to a condition, and stays tied to it in every figure.
6. **Axis labels say exactly what is measured**, including the denominator: "Pass rate (%)\n(of attempts that finish)".
7. **No dead white space.** Render, look, fix, repeat, until the plot area fills the figure and nothing overlaps.
8. **The matplotlib figure is the figure.** It goes onto a slide as an image. Never redraw a chart with slide shapes.

## Two registers: slides and write-ups

The same rules, two sets of defaults.

| | Slides | Write-ups and documents |
|---|---|---|
| Font | DejaVu Sans, 13 pt | Liberation Sans (Arial's metric twin; use Arial where it is not installed), 16 pt, `pdf.fonttype = 42` |
| Colours | Pastel fills; a darker partner of the same hue for lines | Stronger mid-tone colours |
| One-panel size | `(9, 4)` | `(7.2, 4.4)` to `(7.2, 4.6)` |
| Typical figure | Grouped bars; lines with shaded bands | A line per run: faint raw trace under a rolling mean |
| Output | PDF (archive) + PNG at dpi 200 for the deck | PDF with `pad_inches=0.15` + PNG at dpi 200 with `pad_inches=0.4` on white |

Use the slide register unless the figure is going into a document set in a sans-serif body font, where the larger Arial-like type matches the page.

## The style module

Keep this as one shared module and import it. Do not re-derive the style in each script.

```python
"""figstyle.py — shared figure style."""
import io
import math
import os
import random
from pathlib import Path

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np

# ---- palettes -------------------------------------------------------------
# Slide register: pastel fills, and a darker partner of each hue for lines and marker edges.
GREEN, BLUE, RED, LAVENDER = "#b5d4a6", "#9fc2ea", "#e89a94", "#c7b9e2"
GREEN_D, BLUE_D, RED_D, LAVENDER_D = "#6aa84f", "#4a86c8", "#cc4b41", "#8e7cc3"
NEUTRAL, NEUTRAL_D = "#bdbdbd", "#888888"      # baseline / control
EMPTY = "#e6e6e6"                              # the "nothing" segment of a stack
SEP = "#888888"                                # dashed separators and reference lines
LEGEND_EDGE = "#cccccc"

# Write-up register: stronger colours for lines on a white page.
W_BLUE, W_ORANGE, W_GREEN, W_PURPLE, W_TEAL, W_GREY = (
    "#4a86c8", "#e69138", "#6aa84f", "#8e7cc3", "#38a3a5", "#888888")


def use_slide_style():
    plt.rcParams.update({"font.family": "DejaVu Sans", "font.size": 13, "hatch.color": "#555555"})


def use_writeup_style():
    plt.rcParams.update({"font.family": "Liberation Sans", "font.size": 16, "pdf.fonttype": 42})


# ---- statistics -----------------------------------------------------------
def wilson(k, n, z=1.96):
    """Rate and 95% Wilson interval, in percent: (rate, lo, hi)."""
    if n == 0:
        return float("nan"), float("nan"), float("nan")
    p = k / n
    centre = (p + z * z / (2 * n)) / (1 + z * z / n)
    half = z * math.sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
    return 100 * p, 100 * (centre - half), 100 * (centre + half)


def boot_mean(xs, reps=2000, seed=0):
    """95% percentile bootstrap interval for a mean, resampling units: (lo, hi)."""
    if len(xs) < 2:
        return float("nan"), float("nan")
    rng = random.Random(seed)
    means = sorted(sum(rng.choices(xs, k=len(xs))) / len(xs) for _ in range(reps))
    return means[int(0.025 * reps)], means[int(0.975 * reps)]


def yerr(value, lo, hi):
    """Error-bar lengths for matplotlib, never negative."""
    return np.clip([[value - lo], [hi - value]], 0, None)


def roll(y, k=3):
    """Trailing rolling mean over k points (shorter at the start)."""
    return [sum(y[max(0, i - k + 1):i + 1]) / len(y[max(0, i - k + 1):i + 1]) for i in range(len(y))]


# ---- axes -----------------------------------------------------------------
def percent_axis(ax, label):
    ax.set_ylim(0, 100)
    ax.set_yticks([0, 25, 50, 75, 100])
    ax.set_ylabel(label)


def separator(ax, x):
    ax.axvline(x, color=SEP, lw=1, ls="--")


def legend_above(ax, handles=None, labels=None, ncol=None, fontsize=11):
    """Boxed legend in one row above the axes."""
    if handles is None:
        handles, labels = ax.get_legend_handles_labels()
    return ax.legend(handles, labels, loc="lower center", bbox_to_anchor=(0.5, 1.02),
                     ncol=ncol or len(handles), frameon=True, edgecolor=LEGEND_EDGE, fontsize=fontsize)


def legend_right(ax, fontsize=14, labelspacing=0.6):
    """Boxed legend to the right of the axes; break labels over two lines so it is about as tall as the plot."""
    return ax.legend(loc="center left", bbox_to_anchor=(1.02, 0.5), frameon=True,
                     edgecolor=LEGEND_EDGE, fontsize=fontsize, labelspacing=labelspacing)


# ---- saving ---------------------------------------------------------------
def save(fig, path, chat=False, layout=True):
    """Write the PDF in one go. SLIDES_PNG=1 also writes a 200-dpi PNG for a deck.
    chat=True adds the white margin a figure needs when shown in a chat or preview pane."""
    path = Path(path)
    if layout:
        fig.tight_layout()
    kw = {"bbox_inches": "tight", **({"pad_inches": 0.4} if chat else {})}
    buf = io.BytesIO()
    fig.savefig(buf, format="pdf", **kw)
    path.write_bytes(buf.getvalue())              # one write; never rename a temp file onto the name
    if os.environ.get("SLIDES_PNG") or chat:
        fig.savefig(path.with_suffix(".png"), dpi=200, facecolor="white", **kw)
    plt.close(fig)
```

The snippets below assume `from figstyle import *` and a call to `use_slide_style()` or `use_writeup_style()`.

## Rules for every figure

### Text

- Base size 13 (slides) or 16 (write-ups). x tick labels 12. Legend 11 on a report figure; 13–14 on a slide figure.
- **Do not bold everything.** Bold is for: the number on a bar, a family or group name under the ticks, one emphasised tick label (an "OVERALL" column, the model the slide is about), and a panel title. Nothing else.
- No plot title. The slide or caption carries the claim. A panel title is allowed on a multi-panel figure: `ax.set_title("(a) Name", fontsize=12, fontweight="bold", loc="left")` on slides; centred bold at the base size in a write-up.
- Plain words on every label. No internal codes ("A", "B", "v2"), no abbreviations the reader has not been given, no coined names for a quantity.
- "per", not "a": "words per step". Say "mean" when the point is a mean.
- A run's description goes in brackets after its name: "Run 3 (no penalty)", not "Run 3: no penalty".
- A baseline is named for what it is ("Base model"), not "untrained".
- A metric computed on a subset says so in its own name: "Accuracy on answers\nthat finish (%)". Not "Accuracy (%)\n(answers that finish)", which reads as if accuracy were the share that finish.
- **When a figure shows a subset, show the size of the subset** next to it, per bar or group (see [a second number under each bar](#7-a-second-number-under-each-bar)).

### Frame and axes

- Full box frame, default spines. No grid lines.
- Percentage or 0–100 score axis: `set_ylim(0, 100)`, `set_yticks([0, 25, 50, 75, 100])`.
- Any other bounded scale: the frame top is the scale's maximum.
- An unbounded axis (a count) may have headroom: round the top up to the next tick above the highest upper error-bar end.
- If every value is small and the full scale would flatten the figure, a zoomed axis is allowed, and the axis label must say so on a second line: `"Metric (%)\n(axis 0–25%)"`.
- A numeric x-axis (training step, epoch, tokens) starts at 0: `ax.set_xlim(left=0)`, with `set_clip_on(False)` on the lines so the first point is drawn whole.
- The x-axis label names the dimensions shown: `"Model, reasoning effort"`. Name a single model or setting in the axis label in brackets, `"Question source (Model 1, reasoning on)"`, not as a plot title. Drop the axis label when the tick labels already say it.
- Panels with different x ranges are separate plots.
- Order models by size, smallest first.

### Tick labels

- Two lines, the thing above and its setting below, no brackets: `f"{condition}\n{level}"` gives `"baseline\nlow"`.
- A count goes on its own line: `"(n=30)"`.
- Binned ranges use an en dash: `"1–10"`, `"101+"`.
- Tick labels must not touch. Break a long name over two lines.
- Slide figures have no x tick marks: `ax.tick_params(axis="x", length=0)`.

### Colour

- Slides use the pastel set: green `#b5d4a6`, blue `#9fc2ea`, red `#e89a94`. Never saturated primaries.
- **Fix the meaning of each colour at the start of a project** and write it down, with a fixed order and a fixed label for each condition. For example: condition A blue, condition B green, condition C red, in that order in every legend.
- A single-series figure (one bar per model) must not reuse a colour that means something elsewhere in the project. Use lavender `#c7b9e2`.
- A baseline or control is grey `#bdbdbd`.
- A second series of the same quantity is a darker shade of the same hue (`#9fc2ea` beside `#4a86c8`).
- Lines on slide figures use the darker partner of the pastel (`#4a86c8` for blue) so they read on white; the pastel is for fills, bands and held-out markers.
- One point per model in a scatter: tell models apart by **colour, not marker shape**. Circles, a model family in two shades of one hue, none of the condition colours.
- A run keeps its colour on every figure in a deck.

### Legend

- Boxed, light edge: `frameon=True, edgecolor="#cccccc"`.
- Inside the axes (`loc="upper left"`, 11 pt) only when that corner is empty.
- Otherwise **above the axes in one row**: `loc="lower center", bbox_to_anchor=(0.5, 1.02), ncol=len(handles)`. Never inside the axes on top of headroom added for it.
- On a one-result slide figure, **to the right**: `loc="center left", bbox_to_anchor=(1.02, 0.5)`, 14 pt, `labelspacing=0.6`, each label broken over two lines so the legend is about as tall as the plot.
- No legend wider than the plot. Full names, in the fixed project order.
- A multi-row legend should read across rows. matplotlib fills by column, so reorder: `order = [handles[r*ncol + c] for c in range(ncol) for r in range(nrows) if r*ncol + c < len(handles)]`.
- A target or reference value is a thin dashed line with a short text label beside it, not a legend entry.

### Separators and reference lines

- Between groups: `ax.axvline(x, color="#888888", lw=1, ls="--")` at the half-integer between them (for example `2.5`).
- A threshold: `ax.axhline(...)` with the same style, and a small grey text label (`fontsize=11, color="#888888"`).

### Missing data

A cell that was not run leaves a gap. No "n/a", no placeholder text.

### Size and shape

- One panel `(9, 4)`; two panels side by side `(10, 4)`.
- At most about 3.5 : 1.
- Past about 7 groups, split the bars over rows (`plt.subplots(n_rows, 1)`, about 7 groups per row, the same x-range in every row, the axis label on the last row, one legend above the top row), or split the figure.
- Two separate figures that sit side by side on one slide each get a **square plot area**: `ax.set_box_aspect(1)`, `figsize=(5, 5)`, short legend labels.
- Size the figure for the space it will fill.

### Saving

- The archival figure is a **PDF**, saved with `bbox_inches="tight"` and no dpi. Keep it in a `figs/` folder next to the script that made it.
- For a slide, also write a PNG at `dpi=200` and insert that. A `(9, 4)` figure is then about 1800 px wide. Do not rasterise the PDF with a tool that defaults to 72 dpi; it is blurry on a slide. Make PNGs on demand (an environment flag) and delete them once the deck is built.
- A figure shown in a chat or preview pane gets a white margin: `pad_inches=0.4`. The default 0.1 leaves the frame flush with the edge of the preview.
- **Write the file in one go**: render into a `BytesIO` and write the bytes. Do not write a temporary file and rename it onto the name; an editor's PDF preview then stops following the file and keeps showing the old figure.
- If a PDF looks rotated in VS Code's PDF preview, the file is fine. That viewer rotates the page when **R** is pressed with the tab focused and remembers it; **Shift+R** turns it back.

### Consistency

All of one experiment's figures share one labelling. When a convention changes, change it in every script that uses it, regenerate every figure, and look at each one.

## Uncertainty

| What is plotted | Interval |
|---|---|
| A rate over independent items (pass rate, false-positive rate) | **95% Wilson interval**. Not the raw binomial standard error |
| A rate over clustered items (steps inside episodes) | Bootstrap over whole clusters, 2000 resamples, fixed seed. Point estimate is the pooled rate |
| A mean of a per-item quantity | 95% percentile bootstrap over items, 2000 resamples, fixed seed |
| A mean across models | Bootstrap over questions, the *same* resampled questions for every model, 1000 resamples, fixed seed |

- **Mean across models** is the plain mean of each model's rate, so a model with more runs does not weigh more. The axis label says `"(mean across 6 models)"`; the legend notes only exceptions, `"Condition C (4 models)"`. Do not use a Wilson interval on the pooled samples: that treats samples from different models as one population and is too narrow. For a breakdown, resample within the group.
- **Error bar style:** black, `elinewidth=1.3`, `capsize=3`. On a dense figure (many bars on a wide slide figure): `ecolor="#333333"`, `elinewidth=1.0`, `capsize=2`.
- Clip error-bar lengths at zero (`yerr()` in the style module).
- **One error-bar design per figure.** If the other lines have shaded bands, a line added later gets a band too, not markers with caps.
- A mean of bounded scores near the ceiling has almost no spread. A tiny error bar there is honest; show `n`.
- For the headline comparison, one paired test: a bootstrap over items, or McNemar on the discordant pairs.

## Bar figures

### 1. Grouped bars

The default results figure: a few groups, two to four series each, a number on every bar.

| Setting | Value |
|---|---|
| Size | `(9, 4)` for up to about 6 groups; otherwise `(max(10.0, 1.6 + 2.0 * n_groups), 4.4)` |
| Bar width | `0.8 / n_series`, bars touching within a group. Two series: `0.36` |
| Bar position | `i + (j - (n_series - 1) / 2) * width` |
| Bar edge | none |
| Error bars | black, `elinewidth=1.3`, `capsize=3` |
| Number | above the error bar at `hi + 1.5`: `ha="center", va="bottom", fontsize=9, fontweight="bold", clip_on=False`, formatted `f"{v:.0f}"` with no `%` |
| x ticks | 12 pt, two lines |
| Legend | above the axes, or upper left inside if that corner is empty; 11 pt |

- With fewer than three groups, keep three groups' worth of axis so the bars are not stretched: `half = max(n, 3) / 2; ax.set_xlim((n-1)/2 - half, (n-1)/2 + half)`.
- A flagged value gets a dagger after its number (`"12†"`), explained in the caption.
- An aggregate column goes last, after a dashed separator, with a bold tick label (`ax.get_xticklabels()[-1].set_fontweight("bold")`) and its count on a line of its own.

```python
use_slide_style()
series = [("Baseline", NEUTRAL), ("Condition A", BLUE), ("Condition B", GREEN), ("Condition C", RED)]
groups = ["Model 1\nlow", "Model 2\nhigh", "Model 3\non"]
counts = np.random.default_rng(1).integers(5, 100, size=(len(groups), len(series)))   # successes out of 100

fig, ax = plt.subplots(figsize=(max(10.0, 1.6 + 2.0 * len(groups)), 4.4))
width = 0.8 / len(series)
for i in range(len(groups)):
    for j, (name, colour) in enumerate(series):
        x = i + (j - (len(series) - 1) / 2) * width
        rate, lo, hi = wilson(int(counts[i, j]), 100)
        ax.bar(x, rate, width, color=colour, label=name if i == 0 else None,
               yerr=yerr(rate, lo, hi), ecolor="black", error_kw={"elinewidth": 1.3, "capsize": 3})
        ax.text(x, hi + 1.5 if hi < 95 else 102, f"{rate:.0f}", ha="center", va="bottom",
                fontsize=9, fontweight="bold", clip_on=False)
separator(ax, 1.5)
ax.set_xticks(range(len(groups)), groups, fontsize=12)
half = max(len(groups), 3) / 2
ax.set_xlim((len(groups) - 1) / 2 - half, (len(groups) - 1) / 2 + half)
ax.set_xlabel("Model, reasoning effort", labelpad=6)
percent_axis(ax, "Pass rate (%)")
ax.legend(loc="lower left", bbox_to_anchor=(0, 1.08), ncol=4, frameon=True, edgecolor=LEGEND_EDGE, fontsize=11)
save(fig, "figs/grouped.pdf")
```

### 2. Wide figure: many groups on one slide

Six models by three conditions on one slide. The aim is for it not to look noisy.

| Setting | Value |
|---|---|
| Size | `(13.0, 4.5)` |
| Bars | `0.8 / n_series`, touching within a group, no edges |
| Error bars | thin: `ecolor="#333333"`, `elinewidth=1.0`, `capsize=2` |
| Numbers | 12 pt bold |
| x ticks | 12 pt, model above and setting below, no tick marks |
| x limits | `(-0.6, n - 0.4)`; `labelpad=10` |
| Legend | above, one row, boxed, 14 pt, built from proxy rectangles |

- Number placement: above the error bar when `hi + 8 < 100`, else inside the bar under the error bar at `min(lo, rate - 4) - 2` with `va="top"`.
- **When every bar is tall with wide error bars**, put all the numbers in one row instead of at uneven heights: `y = min(lower ends of all error bars) - 2`, `va="top"`, as high as fits under every error bar. Use this only if that minimum is at least 8; otherwise fall back to the per-bar rule.
- Groups that differ in kind (for example reasoning off, then reasoning on) are ordered with a dashed separator between the blocks.
- Groups with different numbers of bars: make each group as wide as its bars (`width = 0.8 / 3`, `gap = 0.3` between groups) instead of leaving holes.

```python
use_slide_style()
series = [("Condition A", BLUE), ("Condition B", GREEN), ("Condition C", RED)]
models = [f"Model {i + 1}\nlow" for i in range(6)]
counts = np.random.default_rng(1).integers(10, 30, size=(len(models), len(series)))

fig, ax = plt.subplots(figsize=(13.0, 4.5))
width = 0.8 / len(series)
for i in range(len(models)):
    for j, (_, colour) in enumerate(series):
        x = i + (j - (len(series) - 1) / 2) * width
        rate, lo, hi = wilson(int(counts[i, j]), 30)
        ax.bar(x, rate, width, color=colour, yerr=yerr(rate, lo, hi),
               ecolor="#333333", error_kw={"elinewidth": 1.0, "capsize": 2})
        if hi + 8 < 100:
            ax.text(x, hi + 1.5, f"{rate:.0f}", ha="center", va="bottom", fontsize=12, fontweight="bold")
        else:
            ax.text(x, min(lo, rate - 4) - 2, f"{rate:.0f}", ha="center", va="top", fontsize=12, fontweight="bold")
ax.set_xticks(range(len(models)), models, fontsize=12)
ax.tick_params(axis="x", length=0)
ax.set_xlim(-0.6, len(models) - 0.4)
ax.set_xlabel("Model, reasoning effort", labelpad=10)
percent_axis(ax, "Pass rate (%)")
handles = [plt.Rectangle((0, 0), 1, 1, color=c) for _, c in series]
legend_above(ax, handles, [n for n, _ in series], fontsize=14)
save(fig, "figs/wide.pdf")
```

### 3. One group, legend on the right

A figure that has to explain one result on one slide: one model, a few conditions. Make it from the same analysis script as the main figures (a flag such as `legend_right=True`) so the two stay in step.

| Setting | Value |
|---|---|
| Size | `(9.0, 4.4)` for one group; `(max(9.0, 4.4 + 2.1 * n_groups), 4.4)` for more |
| Bars | `0.8 / n_series`; `ax.set_xlim(-0.5, 0.5)` |
| Error bars | black, 1.3, capsize 3 |
| Numbers | **13 pt** bold (not 9) |
| Tick | one two-line tick naming the model and setting; no x-axis label |
| Legend | right, 14 pt, `labelspacing=0.6`, each label on two lines |

- A note inside or under a bar ("off", "not run") is 13 pt, `color="#333333"`.
- A number that would cross the top frame goes beside the error bar, just above the bar's top edge (see [where the number goes](#where-the-number-on-a-bar-goes)).
- Break legend labels with `name.replace(", ", "\n").replace(" (", "\n(")`.

```python
use_slide_style()
series = [("Baseline, no request", NEUTRAL, 3), ("Condition A, with request", BLUE, 22),
          ("Condition B, variant one", GREEN, 80), ("Condition B, variant two", RED, 61)]

fig, ax = plt.subplots(figsize=(9.0, 4.4))
width, tall = 0.8 / len(series), 6          # tall = height of a 13 pt label in axis units
for j, (name, colour, k) in enumerate(series):
    x = (j - (len(series) - 1) / 2) * width
    rate, lo, hi = wilson(k, 100)
    ax.bar(x, rate, width, color=colour, label=name.replace(", ", "\n"),
           yerr=yerr(rate, lo, hi), ecolor="black", error_kw={"elinewidth": 1.3, "capsize": 3})
    if hi + 1.5 + tall > 100:               # would cross the frame: beside the error bar
        ax.annotate(f"{rate:.0f}", (x, rate + 1.5), xytext=(7, 0), textcoords="offset points",
                    ha="left", va="bottom", fontsize=13, fontweight="bold")
    else:
        ax.text(x, hi + 1.5, f"{rate:.0f}", ha="center", va="bottom", fontsize=13, fontweight="bold")
ax.set_xticks([0], ["Model 1\nreasoning on"], fontsize=12)
ax.set_xlim(-0.5, 0.5)
percent_axis(ax, "Pass rate (%)")
legend_right(ax)
save(fig, "figs/one_group.pdf")
```

### 4. Hatched and striped blocks

Two different things, drawn differently so they cannot be confused.

**(a) An add-on block stacked on top of the metric.** Something that is *not* part of the bar's value, for example samples that failed for an unrelated reason, shown so the reader can see how many there were.

- White block with grey hatching on top of the solid bar: `ax.bar(x, extra, width, bottom=rate, color="white", edgecolor="#888888", hatch="////", linewidth=0.6)`.
- **The hatching gets no number.** No `+22`, no would-be total. A `+N` reads as extra of the metric.
- The solid bar's number moves inside the bar, under the error bar.
- The legend says how the block counts, in plain words: `"Invalid answers (count as fails)"`.
- Draw the block only if it rounds to at least 1.
- If asked what a bar shows, give a table of solid, hatched, solid + hatched and excluding-failures with the real numbers before relabelling anything.

**(b) A striped top part of the bar.** A sub-case that *is* part of the value. The number and the interval belong to the whole bar.

- The top part is the bar's own colour with **white stripes**. The hatch takes the edge colour, so draw it with a white edge, and add the black outline as a second unfilled bar:

```python
def striped(ax, x, height, width, bottom, colour, outline="black"):
    ax.bar(x, height, width, bottom=bottom, color=colour, edgecolor="white", hatch="////", lw=0)
    if outline:
        ax.bar(x, height, width, bottom=bottom, fill=False, edgecolor=outline, lw=0.6)
```

- Error bars and numbers are drawn over the stripes (`zorder=4` and `5`). A number that lands on stripes gets a white backing: `bbox={"boxstyle": "square,pad=0.1", "facecolor": "white", "edgecolor": "none"}`.
- When bars have several colours, the legend handle for "striped" is neutral: `plt.Rectangle((0, 0), 1, 1, facecolor="#aaaaaa", edgecolor="white", hatch="////", linewidth=0)`.
- Name the striped part for what it is, in full.

```python
use_slide_style()
fig, ax = plt.subplots(figsize=(9.0, 4.4)); width = 0.2

rate, lo, hi = wilson(55, 100)                                   # (a) add-on block
ax.bar(-0.3, rate, width, color=GREEN, yerr=yerr(rate, lo, hi), ecolor="black",
       error_kw={"elinewidth": 1.3, "capsize": 3}, label="Condition A")
ax.bar(-0.3, 20, width, bottom=rate, color="white", edgecolor="#888888", hatch="////", linewidth=0.6,
       label="Invalid answers\n(count as fails)")
ax.text(-0.3, lo - 1.5, f"{rate:.0f}", ha="center", va="top", fontsize=13, fontweight="bold")

rate, lo, hi = wilson(88, 100); part = 30.0                      # (b) striped part of the bar
ax.bar(0.3, rate - part, width, color=BLUE, edgecolor="black", lw=0.6, label="Condition B")
striped(ax, 0.3, part, width, rate - part, BLUE)
ax.errorbar(0.3, rate, yerr=yerr(rate, lo, hi), fmt="none", ecolor="black", elinewidth=1.3, capsize=3, zorder=4)
above = hi + 9 < 100
ax.text(0.3, hi + 1.5 if above else min(lo, rate - 4) - 2, f"{rate:.0f}", ha="center",
        va="bottom" if above else "top", fontsize=13, fontweight="bold", zorder=5,
        bbox={"boxstyle": "square,pad=0.1", "facecolor": "white", "edgecolor": "none"})

handles, names = ax.get_legend_handles_labels()
handles.append(plt.Rectangle((0, 0), 1, 1, facecolor="#aaaaaa", edgecolor="white", hatch="////", lw=0))
names.append("Sub-case of the bar\n(striped)")
ax.set_xticks([-0.3, 0.3], ["Add-on\nblock", "Striped\npart"], fontsize=12)
ax.tick_params(axis="x", length=0); ax.set_xlim(-0.6, 0.6)
percent_axis(ax, "Rate (%)")
ax.legend(handles, names, loc="center left", bbox_to_anchor=(1.02, 0.5), frameon=True,
          edgecolor=LEGEND_EDGE, fontsize=14, labelspacing=0.6)
save(fig, "figs/hatched.pdf")
```

### 5. Stacked bars

Shares that sum to 100%: each sample falls in exactly one outcome. Good for a failure split, for example *passed / tried throughout but failed / tried for part / ignored the request*, which shows whether a fall in the pass rate is "still trying, missing" or "stopped trying".

| Setting | Value |
|---|---|
| Size | `(8, 4.4)` for a handful of bars |
| Bar width | `0.6` |
| Segment edge | `edgecolor="#555555", linewidth=0.6` |
| Colours | an ordered split, best outcome at the bottom: dark green `#1b7837`, light green `#a6dba0`, orange `#fdb863`, grey `#9e9e9e`. Unordered outcomes: the project's pastels, with `#e6e6e6` for "nothing" |
| Number in a segment | centred, bold, 11 pt, only if the segment is at least 6 points tall: `f"{v:.0f}"` |
| Legend | to the right, **handles reversed** so it reads top to bottom like the stack; 13 pt, `labelspacing=0.9` |
| x ticks | one plain label per bar; counts as `(n=…)` on a second line |

A hatched category inside a stack uses white with light hatching so bold numbers over it stay readable: `color="white", hatch="////", edgecolor="#555555", hatchcolor="#c4c4c4"`.

For many rows with long names, turn it horizontal: `barh` with `height=0.7`, `figsize=(11.0, 1.2 + 0.85 * n_rows)`, first row on top (`ax.set_ylim(n - 0.5, -0.5)`), no y tick marks, x-axis `0–100` labelled `"% of all …"`.

```python
use_slide_style()
kinds = [("Passed", "#1b7837"), ("Tried throughout, but failed", "#a6dba0"),
         ("Tried for part", "#fdb863"), ("Ignored the request", "#9e9e9e")]
cats = ["Task 1", "Task 2", "Task 3", "Task 4"]
shares = np.random.default_rng(1).dirichlet([4, 3, 1, 2], size=len(cats)) * 100

fig, ax = plt.subplots(figsize=(8, 4.4))
bottom = np.zeros(len(cats))
for k, (name, colour) in enumerate(kinds):
    vals = shares[:, k]
    ax.bar(range(len(cats)), vals, 0.6, bottom=bottom, color=colour, edgecolor="#555555",
           linewidth=0.6, label=name, zorder=2)
    for i, (v, b) in enumerate(zip(vals, bottom)):
        if v >= 6:                                   # a thin segment gets no number
            ax.text(i, b + v / 2, f"{v:.0f}", ha="center", va="center", fontsize=11, fontweight="bold", zorder=3)
    bottom += vals
ax.set_xticks(range(len(cats)), cats, fontsize=12)
ax.tick_params(axis="x", length=0); ax.set_xlim(-0.6, len(cats) - 0.4)
percent_axis(ax, "Share of answers (%)")
handles, names = ax.get_legend_handles_labels()
ax.legend(handles[::-1], names[::-1], loc="center left", bbox_to_anchor=(1.02, 0.5), frameon=True,
          edgecolor=LEGEND_EDGE, fontsize=13, labelspacing=0.9)
save(fig, "figs/stacked.pdf")
```

### 6. Breakdown by category, with families

One result broken down by category (nine request types in three families), a few series per category.

| Setting | Value |
|---|---|
| Size | `(14.0, 4.4)` for 9 categories × 4 series; `(9.0, 4.4)` for 4 categories |
| Error bars | black, 1.3; `capsize=2` when dense, 3 otherwise |
| Numbers | 10 pt bold. **None at all** when the bars are noisy and close |
| Separators | dashed grey between families |
| Family names | bold 14 pt **under** the two-line tick labels, centred on each family. Not in the axis title |
| Axis title | below the family names (`ax.xaxis.labelpad = 40`), with the scope in brackets |
| Legend | right, 14 pt, two-line labels |

```python
use_slide_style()
series = [("Baseline", NEUTRAL), ("Condition A", BLUE), ("Condition B", GREEN), ("Condition C", RED)]
cats = [f"type\n{w}" for w in ("one", "two", "three", "four", "five", "six", "seven", "eight", "nine")]
families = [(1, "Family A"), (4, "Family B"), (7, "Family C")]          # (x centre, name)
counts = np.random.default_rng(3).integers(3, 30, size=(len(cats), len(series)))     # successes out of 40

def bar_number(ax, x, rate, lo, hi, fontsize=10):
    if hi + 1.5 + 5 < 100:
        ax.text(x, hi + 1.5, f"{rate:.0f}", ha="center", va="bottom", fontsize=fontsize, fontweight="bold", clip_on=False)
    else:                                                                # inside the bar, under the error bar
        ax.text(x, lo - 1.5, f"{rate:.0f}", ha="center", va="top", fontsize=fontsize, fontweight="bold")

fig, ax = plt.subplots(figsize=(14.0, 4.4))
width = 0.8 / len(series)
for i in range(len(cats)):
    for j, (name, colour) in enumerate(series):
        x = i + (j - (len(series) - 1) / 2) * width
        rate, lo, hi = wilson(int(counts[i, j]), 40)
        ax.bar(x, rate, width, color=colour, label=name if i == 0 else None,
               yerr=yerr(rate, lo, hi), ecolor="black", error_kw={"elinewidth": 1.3, "capsize": 2})
        bar_number(ax, x, rate, lo, hi)
for s in (2.5, 5.5):
    separator(ax, s)
for x, family in families:
    ax.text(x, -0.27, family, transform=ax.get_xaxis_transform(), ha="center", va="top",
            fontsize=14, fontweight="bold")
ax.set_xticks(range(len(cats)), cats, fontsize=12)
ax.set_xlim(-0.6, len(cats) - 0.4)
ax.set_xlabel("Request type (Model 1, reasoning on)"); ax.xaxis.labelpad = 40
percent_axis(ax, "Pass rate (%)")
legend_right(ax)
save(fig, "figs/breakdown.pdf")
```

### 7. A second number under each bar

When a bar is computed on a subset (accuracy of the answers that finish), the reader needs the size of the subset. **It goes in a row under the tick labels, not on the bars.**

- The second number is the last line of each tick label: `f"{label}\n{value:.0f}%"`. Pad every label to the same number of lines; use an en dash `"–"` where it does not apply.
- Name the row **once, at its left, on two lines** under the y-axis label, so the plot keeps its width.
- No axis title under the row, no hatching, and nothing on the bar for it.
- The main numbers sit in one row inside the bars, as high as fits under every error bar: `min(lower ends) - 2`, `va="top"`.
- Bars here are outlined (`edgecolor="black", linewidth=0.8`), width `0.8`, unit spacing inside a cluster and a gap of 1.6 between clusters, with the cluster headings inside the frame near the top.
- The layout is fixed by hand, so save without `bbox_inches="tight"`.

```python
use_slide_style()
bars = [(0, "Off\n", 70, 100, LAVENDER, None), (1, "On\n", 82, 100, BLUE, 3),    # (x, label, k, n, colour, second number)
        (2.6, "Off\n", 66, 100, LAVENDER, None), (3.6, "On\n", 75, 100, BLUE, 12),
        (4.6, "Variant\none", 58, 80, GREEN, 21), (5.6, "Variant\ntwo", 61, 90, GREEN, 9)]

fig, ax = plt.subplots(figsize=(7.2, 4.3))
stats = []
for x, lab, k, n, colour, second in bars:
    v, lo, hi = wilson(k, n)
    stats.append((x, v, lo))
    ax.bar(x, v, 0.8, color=colour, edgecolor="black", linewidth=0.8)
    ax.errorbar(x, v, yerr=yerr(v, lo, hi), ecolor="black", elinewidth=1.3, capsize=3, fmt="none")
row = min(lo for _, _, lo in stats) - 2             # one row, as high as fits under every error bar
for x, v, _ in stats:
    ax.text(x, row, f"{v:.0f}", ha="center", va="top", fontweight="bold")
ax.set_xticks([b[0] for b in bars])
ax.set_xticklabels([b[1] + "\n" + ("–" if b[5] is None else f"{b[5]:.0f}%") for b in bars], fontsize=12)
ax.tick_params(axis="x", length=0)
percent_axis(ax, "Accuracy on answers\nthat finish (%)")
fig.tight_layout()
fig.subplots_adjust(left=0.17)                      # room for the row's name; the plot keeps its width
fig.canvas.draw()
bb = ax.get_xticklabels()[0].get_window_extent().transformed(ax.transAxes.inverted())
ax.text(-0.03, bb.y0, "Never\nfinishes:", transform=ax.transAxes, ha="right", va="bottom", fontsize=12)
separator(ax, 1.8)
ax.text(0.5, 91, "Before", ha="center", fontsize=12)
ax.text(4.1, 91, "After", ha="center", fontsize=12)
fig.savefig("figs/second_row.pdf"); plt.close(fig)
```

### Where the number on a bar goes

A number must not overlap the frame, an error bar or another number. In order of preference:

1. **Above the error bar, centred**, at `hi + 1.5`.
2. If that would cross the top frame: **inside the bar, under the error bar** (`va="top"` at about `lo - 1.5`), when the neighbouring bars are tall too.
3. Or **beside the error bar**, just right of it, in the gap above the bar's top edge (`annotate` at `(x, rate + 1.5)` with `xytext=(7, 0)` offset points, `ha="left"`).
4. Or above the top frame line (`clip_on=False`, y ≈ 102). Only for small 9 pt labels with space between them; side by side they collide.
5. When every bar is tall: **one aligned row** for all the numbers.

"Would cross the frame" depends on the label's height in axis units, which grows with font size:

| Number size | Goes above the error bar when |
|---|---|
| 9 pt | `hi < 95` |
| 10 pt | `hi + 1.5 + 5 < 100` |
| 12 pt | `hi + 8 < 100` |
| 13 pt | `hi + 9 < 100` |

Never add headroom above the scale maximum instead. No rule here checks for labels colliding sideways on dense figures: render it and look.

## Scatter

**One point per condition, with intervals both ways.**

- Draw the error bars and the marker **separately**, so the legend shows the marker only (no error-bar glyph).
- Marker: circle, `ms=10`, filled with the condition's pastel, edged in its darker partner, `mew=1.5`.
- Error bars: black, 1.3, capsize 3, `clip_on=False`.
- Size about `(7.6, 4.0)`, so the plot is near square beside a right-hand legend. Both axes `0–100` with the standard ticks.
- Legend on the right, 13 pt, `labelspacing=0.9`, two-line labels.

**One point per model.** `ms=11`, each model its own colour (a family in two shades of one hue), `mec="black", mew=0.8`. Legend inside the plot's empty corner, 12 pt, not labels beside the points.

**One point per episode** (no error bars): `ax.scatter(xs, ys, s=28, color=colour, edgecolor="black", lw=0.5)`, with limits `(-3, 103)` so points at 0 and 100 are drawn whole.

```python
use_slide_style()
points = [("Baseline, no request", NEUTRAL, NEUTRAL_D, (80, 100), (4, 100)),     # (name, fill, edge, x (k, n), y (k, n))
          ("Condition A, with request", BLUE, BLUE_D, (78, 100), (25, 100)),
          ("Condition B, variant one", GREEN, GREEN_D, (74, 100), (90, 100)),
          ("Condition B, variant two", RED, RED_D, (52, 100), (64, 100))]

fig, ax = plt.subplots(figsize=(7.6, 4.0))
for name, fill, edge, xk, yk in points:
    (x, xlo, xhi), (y, ylo, yhi) = wilson(*xk), wilson(*yk)
    ax.errorbar(x, y, xerr=yerr(x, xlo, xhi), yerr=yerr(y, ylo, yhi), fmt="none", ecolor="black",
                elinewidth=1.3, capsize=3, clip_on=False, zorder=2)
    ax.plot(x, y, "o", ms=10, mfc=fill, mec=edge, mew=1.5, label=name.replace(", ", "\n"),
            clip_on=False, zorder=3)
ax.set_xlim(0, 100); ax.set_xticks([0, 25, 50, 75, 100])
ax.set_xlabel("Answer accuracy (%) (Model 1, reasoning on)", labelpad=6)
percent_axis(ax, "Pass rate (%)")
legend_right(ax, fontsize=13, labelspacing=0.9)
save(fig, "figs/scatter.pdf")
```

## Line figures

No second y-axis, ever. A second measure gets its own panel.

### 1. A metric over training steps

One line per run, with a shaded band for the interval.

| Setting | Value |
|---|---|
| Size | `(9, 4)` one panel; `(10, 4)` two panels |
| Line | the **darker partner** of the run's colour, `lw=2`, no markers, `clip_on=False` |
| Band | `ax.fill_between(x, lo, hi, color=<line colour>, alpha=0.2, lw=0)` |
| Interval | Wilson for a rate per step; bootstrap over the step's attempts for a mean |
| x-axis | `ax.set_xlim(0, N)` with N a round number and explicit ticks (`range(0, N + 1, 10)`). The label gives the sample size: `"Training step (32 attempts each)"` |
| y-axis | bounded scale exactly `0–100`; a two-line label, measure first and denominator second |
| Legend | above the axes, boxed, `ncol=2`, 11 pt. A single-run figure has no legend |

- **A line over many steps (more than about 15 points) gets a band, not capped error bars on every point.** The bars crowd the plot.
- A line with only a few points uses markers with capped error bars instead (`marker="o", ms=5, lw=2, capsize=3, elinewidth=1.2`). When two series sit at the same x, offset them by ±0.08 so the intervals do not hide each other.
- **Held-out tests** at a few steps go on the same axes as diamonds, in the pastel of the run, with black error bars: `ax.errorbar(x, y, yerr=..., color=PASTEL, marker="D", ms=9, lw=0, mec="black", mew=0.8, ecolor="black", elinewidth=1.3, capsize=3, zorder=5, clip_on=False)`. The training line runs through every step.
- **Colour:** with several runs in a figure, colour is the run, the same in every panel. With one run, each panel takes the colour of its measure. Two runs that differ only in one hyperparameter are a light and a dark shade of one hue. If colour is already the measure, line style is the run (`"-"`, `"--"`, `":"`).
- A baseline or reference run is grey and dashed.
- Draw a step only when it is complete or nearly so. Skip a point with too few samples (fewer than half a step's worth) instead of drawing a wild value.
- A run that was stopped and resumed is stitched onto one x-axis by adding the earlier part's last step as an offset.
- Crop the step axis to where things change, and let lines run off the edge.

```python
use_slide_style()
rng = random.Random(0)
steps = list(range(0, 61))
runs = [("Run A (term in the reward)", BLUE, BLUE_D, 0.9), ("Run B (term not in the reward)", LAVENDER, LAVENDER_D, 0.4)]

fig, ax = plt.subplots(figsize=(9, 4))
for label, pastel, dark, gain in runs:
    k = [sum(rng.random() < min(0.95, 0.05 + gain * s / 60) for _ in range(32)) for s in steps]   # passes out of 32
    rate, lo, hi = zip(*[wilson(a, 32) for a in k])
    ax.fill_between(steps, lo, hi, color=dark, alpha=0.2, lw=0)
    ax.plot(steps, rate, color=dark, lw=2, label=f"{label} (training)", clip_on=False)
    tests = [0, 20, 40, 60]                                     # held-out tests: diamonds with error bars
    t = [wilson(k[s], 32) for s in tests]
    ax.errorbar(tests, [v for v, _, _ in t], yerr=[[v - a for v, a, _ in t], [b - v for v, _, b in t]],
                color=pastel, marker="D", ms=9, lw=0, mec="black", mew=0.8, ecolor="black",
                elinewidth=1.3, capsize=3, zorder=5, clip_on=False, label=f"{label} (held-out)")
ax.set_xlim(0, 60); ax.set_xticks(range(0, 61, 10)); ax.set_xlabel("Training step (32 attempts each)")
percent_axis(ax, "Pass rate (%)\n(of all attempts)")
legend_above(ax, ncol=2)
save(fig, "figs/curves.pdf")
```

### 2. Noisy curves: a rolling mean over the raw line

When each step has few samples, the curve bounces and the eye follows the noise. Draw the raw per-step values faintly and a **3-step trailing rolling mean** on top. This is the standard curve in the write-up register.

| Setting | Value |
|---|---|
| Size | `(7.2, 4.4)`–`(7.2, 4.6)`; a plot beside a text panel `(14.0, 5.2)` |
| Raw line | the run's colour, `alpha=0.25`, `lw=1.0` |
| Rolling mean | same colour, `lw=2.4`, labelled; `roll(y, k=3)` |
| Baseline | grey `#888888`, `lw=1.6`, dashed, `marker="o", ms=5` at its few test steps |
| Reference range | a grey band with a text label inside it, not a legend entry: `ax.axhspan(lo, hi, color="#bbbbbb", alpha=0.35, lw=0, zorder=0)` |
| Axes | `0–100` both ways where the run is 100 steps; x ticks every 20 |
| Legend | inside where the lines leave room (`loc="center right"`, boxed, 13 pt, `handlelength=1.5`), or one frameless row above (`loc="lower center", bbox_to_anchor=(0.5, 1.0)`, 12 pt) |
| Save | PDF `pad_inches=0.15`; PNG `dpi=200, pad_inches=0.4, facecolor="white"` |

Keep the raw line. A smoothed curve with nothing under it hides how big the step-to-step noise is. Say "3-step rolling mean" in the caption.

```python
use_writeup_style()
rng = random.Random(1)
steps = list(range(0, 101))

fig, ax = plt.subplots(figsize=(7.2, 4.6))
ax.axhspan(72, 100, color="#bbbbbb", alpha=0.35, lw=0, zorder=0)          # where a reference model scores
ax.text(3, 86, "Reference\nmodel\nscores", fontsize=13, color="#555555", va="center", ha="left", linespacing=1.4)
for label, colour, gain in (("Method A", W_BLUE, 0.6), ("Method A + B", W_ORANGE, 0.85), ("Method B only", W_GREEN, 0.2)):
    y = [0.0] + [100 * sum(rng.random() < gain * min(1, s / 60) for _ in range(28)) / 28 for s in steps[1:]]
    ax.plot(steps, y, color=colour, alpha=0.25, lw=1.0)
    ax.plot(steps, roll(y), color=colour, lw=2.4, label=label)
ax.plot([0, 20, 40, 60, 80, 100], [0, 0, 4, 0, 8, 4], color=W_GREY, lw=1.6, ls="--", marker="o", ms=5,
        label="Baseline", clip_on=False)
ax.set_xlim(0, 100); ax.set_xticks(range(0, 101, 20)); ax.set_xlabel("Training step")
percent_axis(ax, "Pass rate\n(all checks correct) %")
ax.legend(loc="lower center", bbox_to_anchor=(0.5, 1.0), ncol=4, frameon=False, fontsize=12,
          handlelength=1.2, columnspacing=1.0, handletextpad=0.5, borderaxespad=0.2)
fig.tight_layout()
fig.savefig("figs/rolling.pdf", bbox_inches="tight", pad_inches=0.15)
fig.savefig("figs/rolling.png", dpi=200, bbox_inches="tight", pad_inches=0.4, facecolor="white")
plt.close(fig)
```

Other honest ways to calm a noisy curve: pool k steps per point and say so in the x-label (`"a point is 4 steps, 128 attempts"`), or bin the steps and plot at the bin midpoint.

### 3. Stage changes, events and reference lines

| Thing | How |
|---|---|
| Stage change in training | One dashed line: `ax.axvline(cut + 0.5, color="#888888", ls="--", lw=1)`, and a short label **each side**, inside the top of the frame, centred in its stage: `ax.text(cut / 2, 97, "Stage 1: 10 tasks", ha="center", va="top", fontsize=11, color="#555555")` |
| A target value | Dotted: `ax.axhline(T, color="#555555", ls=":", lw=1.2)`, with a small label beside it in the same colour (`"250-word target"`) |
| A baseline level | Dashed: `ax.axhline(v, color="#888888", ls="--", lw=1)`, with a label beside it. A control that stays flat can instead be a note on the slide, not another line |
| An event in one run | A dotted line in that run's colour: `ax.axvline(x + 0.5, color=RUN_COLOUR, ls=":", lw=1.2)`, with a two-line note at the top, `fontsize=10, color="#333333"` |
| A span to discount | `ax.axvspan(a, b, color="#f3e3e1", lw=0, zorder=0)` and a short note |
| A resumed run | An unlabelled dashed line where it resumed |

The x-axis runs to the planned end of the run, not the last step so far.

### 4. Stacked area

The failure split over training steps: shares that sum to 100% at every test.

- `ax.stackplot(steps, *series, colors=SPLIT, edgecolor="black", linewidth=0.8, alpha=0.95)`.
- Order bottom to top: the best outcome at the bottom. This is the one figure that uses a dark colour on purpose: `SPLIT = ["#1b7837", "#a6dba0", "#fdb863", "#9e9e9e"]` (dark green, light green, orange, grey).
- A dot at each test on every boundary: `ax.plot(steps, running_total, color="black", lw=1.2, marker="o", ms=3.5)`.
- x ticks at the test steps; x limits from the first to the last test.
- Stage change: a dashed line with one label centred on it above the frame, `ax.text(x, 101, "stage 2 starts", fontsize=11, va="bottom", ha="center")`.
- Legend above in two columns, 12 pt, with the full description of each group.
- Size `(10, 4.6)`.

```python
use_slide_style()
SPLIT = [("Passed", "#1b7837"), ("Tried throughout, but failed", "#a6dba0"),
         ("Tried for part", "#fdb863"), ("Ignored the request", "#9e9e9e")]
tests = list(range(0, 81, 10))
passed = [5, 12, 25, 38, 30, 44, 52, 58, 61]
tried = [20, 30, 35, 34, 45, 38, 33, 30, 28]
part = [25, 22, 18, 14, 12, 9, 8, 6, 6]
cols = [passed, tried, part, [100 - a - b - c for a, b, c in zip(passed, tried, part)]]

fig, ax = plt.subplots(figsize=(10, 4.6))
ax.stackplot(tests, *cols, colors=[c for _, c in SPLIT], labels=[l for l, _ in SPLIT],
             edgecolor="black", linewidth=0.8, alpha=0.95)
top = [0.0] * len(tests)
for series in cols[:-1]:                              # a dot at each test on every boundary
    top = [t + v for t, v in zip(top, series)]
    ax.plot(tests, top, color="black", lw=1.2, marker="o", ms=3.5)
ax.axvline(40.5, color="black", ls="--", lw=1)
ax.text(40.5, 101, "stage 2 starts", fontsize=11, va="bottom", ha="center")
ax.set_xticks(tests); ax.set_xlim(tests[0], tests[-1]); ax.set_xlabel("Training step")
percent_axis(ax, "Share of answers (%)\n(held-out tasks)")
ax.legend(loc="lower center", bbox_to_anchor=(0.5, 1.07), ncol=2, fontsize=12, frameon=True, edgecolor=LEGEND_EDGE)
save(fig, "figs/area.pdf")
```

### 5. Several panels

- **Different measures per panel** (the default): independent y-axes, each with its own two-line label, no panel titles, one legend above the figure taken from the first panel. Only one panel's lines carry labels.
- **The same measure per panel** (per task, per judge): `sharey=True`, the y-label on the left panel only, a title on each panel at 12–13 pt, normal weight. Bold only the panel that is special (the task trained on).
- **Rows sharing x:** `plt.subplots(n, 1, sharex=True)`, row titles `loc="left"` at 11–12 pt, x ticks on the last row only, `fig.tight_layout(h_pad=1.2)`.
- **Small multiples:** `figsize=(12, 2.35 * rows)`, `sharex=True, sharey=True`, base font 11, y ticks `[0, 50, 100]`, lines `lw=1.5`, unused axes `.axis("off")`, and one `fig.supxlabel` / `fig.supylabel` at 12 pt.
- **A line panel beside a bar panel:** `gridspec_kw={"width_ratios": [1.35, 1]}`, each panel with a bold title saying what it is ("Training", "Held out").
- Sizes: 1×2 `(10, 4)`; 1×3 `(12.4, 3.9)`; 2×2 `(10.5, 6.6)`.
- When y-labels are long, add space between panels: `fig.tight_layout(w_pad=2.5)`.
- **Two figures side by side on one slide have square plot areas:** `ax.set_box_aspect(1)` with `figsize=(5, 5)` each, or `plt.subplots(1, 2, figsize=(10, 5))` with `set_box_aspect(1)` on both.

## Distributions

No violin plots and no box plots. Show the items or a plain histogram.

**Histogram.** `ax.hist(v, bins=list(range(0, 101, 10)), color=colour, edgecolor="white", lw=0.8)`. One panel per group, a 12 pt title each, and a count inside the panel that states the point: `ax.text(0.5, 0.93, "14 of 30 at 20 or below", transform=ax.transAxes, ha="center", va="top", fontsize=12)`. Make room for it with `ax.set_ylim(0, 1.3 * ax.get_ylim()[1])`. Integer y ticks. A threshold is a dashed grey line with a small note.

**Discrete ratings** (a 1–7 judge score) are bars of the percentage at each value: width `0.36–0.4` for two groups, `edgecolor="black", lw=0.8`, the value in bold above each bar, and the legend label carrying n and the mean.

**One point per item, with the mean.** Jittered pastel points and a short dark bar at the group mean:

```python
use_slide_style()
jit = random.Random(0)
groups = [("Group A\n(n = 12)", BLUE, BLUE_D, [jit.gauss(0.2, 0.5) for _ in range(12)]),
          ("Group B\n(n = 12)", RED, RED_D, [jit.gauss(1.1, 0.6) for _ in range(12)])]

fig, ax = plt.subplots(figsize=(7.5, 4.6))
for x, (name, pastel, dark, values) in enumerate(groups):
    ax.scatter([x + jit.uniform(-0.16, 0.16) for _ in values], values, s=55, color=pastel,
               edgecolor="black", lw=0.8, zorder=3)
    mean = sum(values) / len(values)
    ax.plot([x - 0.28, x + 0.28], [mean, mean], color=dark, lw=2, zorder=2)
ax.axhline(0, color="#555555", ls=":", lw=1.2)
ax.set_xticks(range(len(groups)), [g[0] for g in groups], fontsize=11)
ax.set_xlim(-0.6, len(groups) - 0.4)
ax.set_ylabel("Change in score\n(after − before)")
save(fig, "figs/strip.pdf")
```

A single special item (a hand-written reference) is a star: `marker="*", s=260`, with its value in bold above. Filled against hollow markers can encode one yes/no attribute. When points can sit at 0 or 100, use limits `(-4, 104)` so they are drawn whole.

## Before and after

- **The training curve plus held-out diamonds** at the first and last step is usually enough.
- **Two bars, before and after**, beside the training curve: "before" in grey `#999999`, "after" in the run's colour, width `0.6`, a 95% interval on each, the value in bold. Tick labels say what each is ("Before", "After training\non task X").
- **Paired bars per category:** grey `#d9d9d9` for the start, the pastel for the end, `w=0.36`, `edgecolor="black", lw=0.8`, the value above each bar. If the bars are on a subset, the second tick-label line gives its share as `"12 → 58%"`.
- **Arrows in a plane**, when two measures move together (score against length): one point per run with intervals both ways (`fmt="o", ms=9, mec="black", mew=0.8, elinewidth=1.2, capsize=2.5`), the baseline point in grey `#9a9a9a`, and an arrow from the baseline to each run: `ax.annotate("", xy=after, xytext=before, arrowprops=dict(arrowstyle="-|>", color="black", lw=1.2, shrinkA=7, shrinkB=7))`. One panel per task, shared axes, the legend above.

## Figures with text in them

### An example beside the plot

A real example next to a result is worth more than another panel. In a write-up figure, the right half is a text panel the same height as the plot.

- Two axes, `plt.subplots(1, 2, figsize=(13.4, 5.2), gridspec_kw={"width_ratios": [1, 1]})`; the text axes has `axis("off")` and limits `0–1`.
- Each panel has a bold title, 20 pt, `pad=10`.
- Boxes: `FancyBboxPatch((0, y), 1, h, boxstyle="square,pad=0.0", fc=FILL, ec="#222222", lw=1.4, clip_on=False)`. Square corners. Fill `#eeeeee` for the set-up, `#eaf2fb` (pale blue) for what the model wrote.
- Text 15 pt (18 pt when there is a single box), top-aligned, wrapped at a fixed number of characters, with a **bold lead-in** saying what the quote shows ("Before training:", "After training:").
- Size the boxes so that together they fill the plot's height exactly, with equal padding in each.
- The deciding words are highlighted in pale yellow `#ffe599` behind the text. To do this, place the words one at a time by their measured width and draw a rectangle behind the highlighted run.
- Trim long quotes with a marked cut `[…]`. Never reformat a quote into something the model did not write.
- Escape `$` so mathtext does not start.

```python
import textwrap
from matplotlib.patches import FancyBboxPatch
use_writeup_style()

fig, (ax, bx) = plt.subplots(1, 2, figsize=(13.4, 5.2), gridspec_kw={"width_ratios": [1, 1]})
y = [0, 5, 12, 30, 44, 52, 61, 58, 66, 70, 74]
ax.plot(range(0, 101, 10), y, color=W_ORANGE, lw=2.6)
ax.set_xlim(0, 100); ax.set_xticks(range(0, 101, 20)); ax.set_xlabel("Training step")
percent_axis(ax, "Pass rate\n(all checks correct) %")
ax.set_title("Training", fontweight="bold", fontsize=20, pad=10)
bx.axis("off"); bx.set_xlim(0, 1); bx.set_ylim(0, 1)
bx.set_title("What the model writes", fontweight="bold", fontsize=20, pad=10)
fig.tight_layout(w_pad=2.0)

PARTS = [("#eeeeee", "Task:", "Answer the question and explain how you got there."),
         ("#eaf2fb", "Before training:", "The answer is 42, because that is the largest value in the table."),
         ("#eaf2fb", "After training:", "I first checked the units. […] The table is in thousands, so the answer is 42,000.")]
WRAP, LINE, GAP = 52, 0.074, 0.035
lines = [textwrap.wrap(f"{head} {body}", WRAP) for _, head, body in PARTS]
pad = (1 - GAP * (len(PARTS) - 1) - LINE * sum(len(l) for l in lines)) / len(PARTS)   # boxes fill the height exactly
top = 1.0
for (fill, head, _), wrapped in zip(PARTS, lines):
    h = pad + LINE * len(wrapped)
    bx.add_patch(FancyBboxPatch((0, top - h), 1, h, boxstyle="square,pad=0.0", fc=fill, ec="#222222", lw=1.4, clip_on=False))
    yy = top - pad / 2
    for i, text in enumerate(wrapped):
        if i == 0:                                            # bold lead-in, then the rest of the first line
            t = bx.text(0.03, yy, head, fontsize=15, fontweight="bold", va="top"); fig.canvas.draw()
            x1 = t.get_window_extent().transformed(bx.transData.inverted()).x1
            bx.text(x1 + 0.01, yy, text[len(head) + 1:], fontsize=15, va="top")
        else:
            bx.text(0.03, yy, text, fontsize=15, va="top")
        yy -= LINE
    top -= h + GAP
fig.savefig("figs/example.pdf", bbox_inches="tight", pad_inches=0.15); plt.close(fig)
```

### Design diagrams

A diagram of an experiment's set-up, drawn in matplotlib so it matches the figures.

- Make the canvas in inches so one data unit is one inch: `fig, ax = plt.subplots(figsize=(13, 6.6)); ax.set_xlim(0, 13); ax.set_ylim(0, 6.6); ax.axis("off")`. Base font 12.
- Box: `FancyBboxPatch((x, y), w, h, boxstyle="round,pad=0.02,rounding_size=0.08", fc=FILL, ec="black", lw=1.1)`, with a name of one to three words centred in it.
- One colour per role, and the same colour wherever that role appears. Ordinary steps `#eeeeee`. A dashed outline for something recorded but not used.
- Arrows: `ax.annotate("", xy=..., xytext=..., arrowprops=dict(arrowstyle="-|>", color="black", lw=1.3))`. No labels on arrows. No boxes inside boxes unless a coloured container groups a variant.
- Title top left, 15 pt bold. Section headings 13–14 pt bold.
- Save as PNG, `dpi=200, bbox_inches="tight", facecolor="white"`.

### Text shaded by a value

One passage of text with each token shaded by a signed score. Lay the tokens out left to right by their measured width, wrap at the figure width, and draw a rectangle behind each. Use a diverging map with white at zero, `LinearSegmentedColormap.from_list("d", ["#b2182b", "#ffffff", "#2166ac"])` with `TwoSlopeNorm(vmin=-c, vcenter=0, vmax=c)`, clip the values at ±c, and put a horizontal colour bar under the text whose end ticks say so (`"≤ −5"`, `"≥ 5"`).

## Figures on slides

- **One figure per results slide**, about 9.3 × 4.0 in on a 10 in wide slide. Or about 7.2 in wide with a 2 in column of notes on the right, or about 6.3 in wide with a small example beside it.
- The figure is the PNG at dpi 200. Never a chart drawn on the slide.
- **The title is a plain verdict**; the numbers stay in the figure. Claim only what the figure shows.
- **A note must add something the figure does not show.** Reading values off the plot is not a note. A caveat, a cause, or another measure at that point is. If the reader gets it from the figure in two seconds, no note. Most figures need none.
- No caption under the figure that repeats the title.
- The experimental set-up goes on its own slide before the result, not in a box under the figure.
- A reader should be able to tell the model and the setting from the slide alone.
- Every figure goes to the newest step. Nothing stale.
- A training plot marks a curriculum's stage change with one dashed line.

## Checklist before handing a figure over

Render it, look at it at full size, fix, and repeat. Several rounds.

- [ ] Every bar and point has an error bar, or the caption says why not.
- [ ] Full box frame. A bounded axis ends exactly at its maximum.
- [ ] Nothing overlaps: numbers against the frame, error bars or each other; tick labels against each other; the legend against data.
- [ ] No dead white space inside the figure; the plot area fills it.
- [ ] Each axis label says what is measured and of what. A subset is named and its size is shown.
- [ ] Colours match the project's fixed meanings, in the fixed order.
- [ ] Only bar numbers, family names, one emphasised tick and panel titles are bold.
- [ ] No internal codes or abbreviations on the figure.
- [ ] The legend is boxed with a light edge, not wider than the plot, and reads in order.
- [ ] One error-bar design in the figure.
- [ ] Saved as PDF in one write; PNG at dpi 200 only for the deck or a preview.
- [ ] Every other figure in the same experiment still uses the same labels.
