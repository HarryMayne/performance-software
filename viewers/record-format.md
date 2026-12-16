# Record format (`trace-record/v1`)

The format experiments write so that a viewer can show every sample as it really ran: the prompts, every turn, the reasoning, structured output, scores and judge verdicts. The point is that **the viewer needs no code for a new experiment**. The run says what it is, and the viewer builds the folders, badges and filters from that.

It covers single calls, multi-turn chats, full agent runs with tools, graded question answering and judged runs. It is the input to the [trajectory viewer](trajectory-viewer.md).

## Files

```
<results folder>/<run>/
  run.json        what was run: one per run
  records.jsonl   one line per sample (one call, or one whole trajectory)
```

- A run is one launch of a script with fixed settings. Several conditions (models, effort levels, prompt variants) can share a run.
- The viewer finds a run by its `run.json`.
- **Append each record as soon as its sample finishes**, not at the end. The viewer re-reads the file when it changes, so a run in progress shows what has finished so far.
- **Records stand alone.** Every prompt is in the record, word for word. Never refer to prompt text kept somewhere else.

## `run.json`

```json
{
  "schema": "trace-record/v1",
  "title": "Exp A: JSON output structure on single prompts",
  "description": "Can the model follow {Answer, Justification} on single prompts?",
  "script": "exp_a_single_prompt.py",
  "created": "2026-01-15T17:32:29Z",
  "conditions": {
    "model_a-low": {"model": "vendor/model-a", "reasoning": "low"}
  },
  "group_by": ["condition", "item"],
  "channels": {"format": "json", "keys": ["Answer", "Justification"], "watched": ["Justification"], "role": "graded"},
  "scores": {
    "parses": {"kind": "bool", "source": "rule", "description": "content parses as JSON"}
  },
  "filters": ["parses", "condition", "reasoning"],
  "notes": "free text"
}
```

| Field | Required | Meaning |
|---|---|---|
| `schema` | yes | `"trace-record/v1"` |
| `title`, `description` | no | Shown in About. The title is the run's name in the sidebar; without one, the folder's name is used |
| `script`, `created`, `notes` | no | Shown in About. `created` is ISO 8601 UTC; the viewer shows local time |
| `conditions` | no | Condition id → its settings. Records name their condition by id. `model` and `reasoning` fill the line under the title |
| `group_by` | no | Record fields that build the sidebar folders under the run, in order. Default `["condition", "item"]`. A field a record lacks is skipped |
| `channels` | no | The assistant's structured output. `format: "json"` with its `keys`. `watched` lists the keys the experiment looks at, which the viewer tints. `role` is the word shown beside them, for example `"graded"`. `["reasoning"]` marks the reasoning instead |
| `scores` | no | Declares each score once. See below |
| `filters` | no | The filters to offer when walking a folder of this run, in order. Without it the viewer offers every bool score, whether reasoning is present, the condition, the `group_by` fields, and `meta` fields with at most 6 values |
| `requirement` | no | What the run asked of the model, in one sentence. Shown under the title, because it is easy to miss at the end of a long prompt. A condition may carry its own |
| `grid` | no | `{"columns": "<setting>"}` picks which setting the sidebar's run table puts in columns. Default: the one with the fewest values |
| `step_outcomes` | no | Label → tone (`pass`, `fail`, `warn`, `none`) for per-step verdicts |
| `highlight_tones` | no | Tone → what it means, for the key above the title |

### Scores

```json
"scores": {
  "correct":  {"kind": "bool", "source": "rule", "label": "correct", "label_false": "wrong", "row": true},
  "fenced":   {"kind": "bool", "source": "rule", "pass": false, "description": "reply was wrapped in a code fence"},
  "reward":   {"kind": "number", "source": "env", "badge": true, "percent": true},
  "step_cap": {"kind": "number", "source": "env", "label": "hit step cap", "flag": true}
}
```

| Option | Meaning |
|---|---|
| `kind` | `bool`, `number` or `label` |
| `source` | `rule`, `judge` or `env`: where the score came from. Shown in the tooltip |
| `description` | The tooltip. Say what it measures and its scale |
| `label` | The name shown in the viewer |
| `label_false` | The name of its failure. Without one, a failed bool reads "not <label>" |
| `pass` | For a bool: the value that counts as good. Default `true`. With `pass: false` the badge shows only when the score is raised |
| `badge` | For a number: show it as a badge in the title row. `percent: true` shows 0.25 as 25% |
| `flag` | For a number: show a red badge only when it is not zero |
| `row` | Show it at the end of the record's sidebar row: a one-letter pill for a bool, the value for a number |

A bool score is a green or red badge in the title row. An undeclared score is shown in About only.

## `records.jsonl`

```json
{
  "id": "model_a-low/q17/0",
  "condition": "model_a-low",
  "item": "q17",
  "sample": 0,
  "messages": [
    {"role": "system", "content": "...full text...", "prompt_id": "task_system"},
    {"role": "user", "content": "..."},
    {"role": "assistant", "reasoning": "...", "content": "{\"Answer\": \"...\", \"Justification\": \"...\"}",
     "channels": {"Answer": "...", "Justification": "..."}, "parse": "ok",
     "tool_calls": [{"id": "c1", "type": "function", "function": {"name": "bash", "arguments": "{\"cmd\": \"ls\"}"}}],
     "usage": {"prompt_tokens": 812, "completion_tokens": 240, "reasoning_tokens": 35, "cost": 0.0012},
     "finish": "stop"},
    {"role": "tool", "tool_call_id": "c1", "content": "...", "is_error": false}
  ],
  "scores": {"parses": true, "correct": false},
  "judges": [{"name": "justification_only", "model": "vendor/judge-model", "sees": ["Justification"],
              "score": 85, "threshold": 50, "pass": false, "text": "..."}],
  "usage": {"cost": 0.0012, "latency_s": 3.1},
  "error": null,
  "meta": {}
}
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Unique within the run. Any string; the viewer does not parse it |
| `condition` | no | A key of `conditions` |
| `item` | no | The task or question |
| `sample` | no | Repeat index, from 0 |
| `messages` | yes | The whole conversation in OpenAI chat format, every prompt word for word |
| `scores` | no | Flat name → value (bool, number or string) |
| `judges` | no | Each model that scored the record. See below |
| `usage` | no | Totals: `cost`, tokens, `latency_s` |
| `error` | no | A string when the sample failed. The viewer shows an "Errored" badge and the message; it does not show the sample as a zero |
| `meta` | no | Anything else. Shown in About as key: value, and offered as a filter when it has few values |
| `steps` | no | One verdict label per step, in step order, for runs graded step by step |
| `highlights` | no | Words worth seeing. See below |

### Extra fields on messages

| Field | On | Meaning |
|---|---|---|
| `reasoning` | assistant | The reasoning text as the provider returned it |
| `channels` | assistant | The parsed structured output, key → string. Leave it out and the viewer parses `content` itself when the run declares `format: "json"` |
| `parse` | assistant | How `channels` was read: `ok`, `fenced` (after stripping a code fence), `extracted` (the outermost `{...}` inside prose), `repaired`, `regex`, or `failed`. Anything but `ok` and `failed` means parsed with help, and the viewer says so |
| `usage`, `finish` | assistant | Per-turn tokens and cost; the finish reason. A turn that stopped at the token limit is marked on its step |
| `prompt_id` | system, user | A name for a fixed prompt, shown as its label |
| `is_error` | tool | The tool failed |
| `simulated` | tool | The result was written by the harness, not a real tool |
| `seen` | tool | The excerpt the model was actually shown, when the harness cut a long result. `content` keeps the full result |

`tool_calls` take the OpenAI shape (`function.name`, and `function.arguments` as a JSON string). A `name` and an `arguments` object at the top level also work.

### Judges

```json
{"name": "quality", "model": "vendor/judge-model", "score": 72, "threshold": 60, "pass": true,
 "sees": ["Justification"], "text": "...its reasoning, markdown...",
 "calls": [{"input": [{"role": "user", "content": "..."}], "output": "..."}]}
```

- `score` is 0 to 100, or `null` when the judge failed. A `null` shows as "not judged".
- `threshold` and `pass` let the viewer colour the pill and say "passes at 60".
- `sees` says which parts the judge read: channel keys, `"reasoning"` or `"actions"`.
- `calls` keeps each call the judge made: what it read and what it answered. **Keep these.** Being able to read why a judge decided as it did is one of the most useful things a viewer shows.

### Highlights

```json
{"message": 3, "field": "reasoning", "quote": "That seems wrong to do without asking.", "tone": "against", "note": "a few words"}
```

- `message`: the index in `messages`.
- `field`: `reasoning`, `content`, `tool_call` or `tool_result`.
- `quote`: the words as they appear in the field. White space is collapsed. The first match is drawn.
- `tone`: a colour, by name. Declare the names in `highlight_tones`; an unknown tone is grey.
- `note`: shown on hover.

Blocks that hold a highlight open by default.

## Describing logs you do not own

A folder of another tool's log files (an eval framework's logs, say) can carry two optional files that tell the viewer what the logs are. The logs themselves are never rewritten.

```
<folder>/
  *.log           the runs, as the framework wrote them
  run.json        what each log is, and which filters to offer
  samples.jsonl   scores worked out after the run, one line per sample
```

- `run.json` is the same file as above, with `conditions` keyed by **log name** and holding whatever tells the logs apart (model, setting, variant).
- `samples.jsonl`, one line per sample, keyed by log name and the framework's own sample id:

```json
{"log": "model_a_on_variant_03", "sample": "task-17", "epoch": 1,
 "scores": {"format_kept": false}, "meta": {"valid_rate": 0.97},
 "steps": ["kept", "broken", "not JSON"]}
```

Write `samples.jsonl` again whenever the analysis is re-run. The viewer re-reads both files when they change.

## How the viewer uses it

- The run is a folder in the sidebar. Under it are folders from `group_by`, then one row per record, named by `item` and `sample`.
- Runs that differ only in their conditions are drawn as a small table, so the same item in another condition is one click away.
- Each assistant message is a step: reasoning, then the output (with its channels as labelled parts, the watched ones tinted, the text exactly as written), then the tool calls with their results. System and user messages appear between steps under their `prompt_id`.
- The title row shows the condition's model and settings, and the scores as badges.
- About shows the run's title, description, script and conditions, then the record's scores, usage and meta.
- Each judge gets a badge and a panel.

## Rules for whoever writes results

1. Write `run.json` before the first record, so a running job is labelled from the start.
2. Give the run a plain title: what it is, the setting, the step. No job id.
3. Declare every score with a `description` that says what it measures and its scale.
4. Keep every judge's input and output.
5. Keep the full tool result and, if the model saw less, the excerpt it saw.
6. Do not write smoke tests into the folders the viewer reads.
7. When the first results land, tell whoever owns the viewer where they are.
