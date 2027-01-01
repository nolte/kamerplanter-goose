---
title: Daily garden check
audience: [plant-owner, recipe-author]
content_mode: how-to
track: user-docs
last_updated: 2026-11-05
---

# Daily garden check

A garden holds many small questions at once: what is due, what looks wrong, what needs nothing. `daily-garden-check` is the daily look. It reads one Kamerplanter garden, runs the nutrient, pest, watering, fertilisation, growth-stage and weather checks for the plants you name, and puts everything into one list ordered by what deserves attention first. Each item says whether it is an observation or a recommendation, what it rests on, how sure it is, and what would change it. What has no action because the evidence is missing is listed too, with the observation that would supply it.

This run **only reads**. It changes no record, schedules nothing, and has no apply recipe. "Nothing to do" is a legitimate result, and the check does not pad the list to look useful.

!!! note "Not yet run against a live instance"
    The recipe and its skills were written while the Kamerplanter MCP server was unreachable. Tool names come from the [server spec](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/en.md), measured on 2026-08-16. Treat the first real run as the measurement.

## Before you start

- **Start the run from this repository checkout.** The recipe loads the project skills `garden-context`, `plant-context-collect`, `diary-measurements-read`, `nutrient-imbalance-assess`, `pest-pressure-assess`, `watering-decision`, `fertilization-decision`, `growth-stage-assessment`, `weather-impact-analysis`, `decision-policy` and `care-planning` from `.claude/skills/`, and skill discovery is relative to the Goose process's working directory. Started elsewhere, the skills are lost silently and the run still produces a plausible answer.
- Run [`connectivity-check`](connectivity-check.md) first against a new environment.

## Run it

```sh
goose run --recipe daily-garden-check \
  --params tenant=my-garden \
  --params plants="plant-1,plant-2" \
  --params weather="clear tonight, down to -2 °C; mild from Thursday"
```

| Parameter | Required | Effect when omitted |
|-----------|:--------:|---------------------|
| `tenant` | no | the run discovers the garden slug from `list_tenants` |
| `plants` | no | the garden level only: due tasks and planting runs. The per-plant checks are not run |
| `weather` | no | every weather factor is `no source`: the server has none, and this check reads none from Home Assistant |
| `moisture_targets` | no | a moisture reading has nothing to be compared with, and watering ends at `insufficient evidence` |
| `steps_done` | no | no step counts as done, and a needed environmental correction blocks every treatment and release |
| `as_of` | no | no inspection counts as current and no time to harvest is computed, so no treatment and no release is recommended. Usually today's date |

In `moisture_targets`, name the plant key with each target and separate them with semicolons, for example `plant-1: 40 to 60 %; plant-2: 20 to 30 %`.

In `steps_done`, name the plant key with each step, for example `plant-1: shaded and misted`. Write `all plants` for a step that holds for every one. With several plants, a statement without a plant key counts for none, and the report quotes it as not counted.

`plants` is a comma-separated list of plant instance keys. **At most five are checked**, in the order you give them; every further key is reported as not checked. The limit keeps the number of per-plant calls bounded: the check never reads every plant of a garden.

## What it looks at

| Domain | Status |
|--------|--------|
| nutrient | checked for the plants you name |
| pest | checked for the plants you name |
| watering | checked for the plants you name |
| fertilisation | checked for the plants you name |
| growth stage | checked for the plants you name |
| weather | checked for the plants you name, from the `weather` you supply |
| plant health | checked for the plants you name, from what the other checks returned |
| pest management | checked for the plants you name, for a candidate the pest check names |

The watering and fertilisation checks add no calls of their own: they work on what the other checks already collected, and they return their findings in the care plan's own shape. **Expect watering to end at "insufficient evidence"** for a plant with no current moisture reading or no moisture target from you, which is the ordinary result. A reading recorded on the `as_of` date counts as current (see the [watering decision](watering-decision.md) and the [fertilization decision](fertilization-decision.md)). The growth-stage check adds two phase reads per plant and **usually ends at "insufficient evidence"** too, because the check passes it no observation of your own (see the [growth stage check](growth-stage-check.md)). The weather check adds no call: it takes the weather only from you, never from Home Assistant, and keeps every weather effect apart from the plant's symptoms (see the [weather impact check](weather-impact-check.md)). The daily check has no `placement` parameter, so it does not know whether a plant stands outdoors: **every weather exposure here stays conditional and is listed as an observation, never as a recommendation.** Run the weather impact check with `placement` when you want one. For the same reason most releases of beneficials are not recommended here unless the plant's recorded site names an enclosure; see [where a release is recommendable](pest-ipm-plan.md#safety-interval-and-harvest-date). The plant health check adds no call either: it puts what the other checks returned side by side as a differential, and its item is **always an observation**, never a diagnosis and never a second copy of another domain's recommendation (see the [plant health assessment](plant-health-assessment.md)). The pest management check reads only the catalogue records of a candidate the pest check names, and once it has run for a plant, **every pest or disease measure for that plant comes from it**: the pest check's own result appears only as an observation, so nothing is counted twice. The daily check passes it no harvest date and no setting. The time to harvest then comes only from the cultivar's days to maturity, and only with `as_of`; without either, **a treatment on a plant that may be harvested is reported as not recommendable**, because its safety interval cannot be checked. Only a release or a cultural measure recorded with 0 days needs no harvest date. Run the [pest IPM plan](pest-ipm-plan.md) with `harvest_date` and `as_of` when you want one. A domain that is not available is named in the report and never replaced by another. When one of those skills exists, it plugs in here without a change to the care plan's rules.

## What the list means

- **An observation** is what a tool or a document said, with its source and time. **A recommendation** is a proposal to you, with evidence, confidence, uncertainty and missing data. A **mutation** is only ever named: the check says which state-changing tool a later apply step would call, and calls nothing.
- **Order.** Items are ordered by urgency (`now`, `soon`, `routine`, `watch`), then by confidence, then by plant and domain. Urgency comes only from what a domain itself said about the consequence of doing nothing. A due care task is `routine` at most.
- **A due task is not a reason to act.** It is a request from the schedule, not a measurement of the plant, and the check never recommends watering or feeding because a reminder is due.
- **A suspicion is an observation.** When the nutrient or pest check leaves a direction or a candidate undetermined, that is what you get, not a recommendation.
- **No evidence, no action.** A state the record says nothing about appears under *no action, evidence insufficient*, with the observation that would settle it.

## Read the outcome

The report is the care plan in five blocks: the header, the items, the named mutations, the entries with no action, and the status of every domain. Then, per plant, one line saying how many diary entries were listed, opened and found without measurements; that line is what tells you the diary was read at all.

| Closing line | Means |
|--------------|-------|
| `APPLY: none — this check reports and applies nothing` | nothing here can be applied |
| `CARE: <a> actions, <n> no action — <slug>` (always the last line) | how many recommendations were made and how many entries have no action |

A report with no actions and a long list of entries without action is the honest result when the garden's inputs are thin.

## How far "deterministic" goes

The care plan facts are a function of the blocks the skills were given: the item identifiers, kinds, urgencies, the order, the confidence levels, the named mutations and the entries with no action. Two runs over the same blocks give the same facts; the wording around them can differ. This is specified, not yet checked on a fixed fixture.

## Sources

- [`recipes/daily-garden-check.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/daily-garden-check.yaml) — the parameters and the report format
- [`.claude/skills/care-planning/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/care-planning/SKILL.md) — the items, the urgency rules and the order
- [`.claude/skills/diary-measurements-read/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/diary-measurements-read/SKILL.md) — the diary read behind the nutrient check
- [`spec/process/care-planning-and-daily-check/en.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/care-planning-and-daily-check/en.md) — the process this recipe implements
