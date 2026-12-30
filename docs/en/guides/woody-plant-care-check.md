---
title: Woody plant care check
audience: [plant-owner, maintainer]
content_mode: how-to
track: user-docs
last_updated: 2026-12-31
---

# Woody plant care check

`woody-plant-care-check` answers one care question about a shrub, hedge, climber, or garden tree: when and how hard to cut it, whether it recovers from a hard cut, or whether it needs frost protection. It looks the question up in horticultural sources and says whether they settle it.

An AI compiles the result. No horticultural or arboricultural expert reviews it. It gives no legal advice: whether you may cut at that time is a separate question.

This run **only reads**. A correction it proposes is directed at [nolte/kamerplanter](https://github.com/nolte/kamerplanter) for a human to act on.

## Before you start

- **Start the run from this repository checkout.** The recipe loads the project skill `woody-plant-care-assess` from `.claude/skills/`, and skill discovery is relative to the Goose process's working directory. If the skill is missing, the run is told to stop with `WOODY-CARE: skill not available`.
- **Use a scientific name**, a genus such as `Rhododendron spp.`, or a group such as `deciduous garden trees`. Add the cultivar if you know it; the answer can depend on it.
- **Ask one question per run.** "Rejuvenation from old wood" gets a better answer than "care".
- **You do not need a reachable Kamerplanter server.** With one, the report also shows the stored value beside the judgement.

## Run it

```sh
goose run --recipe woody-plant-care-check \
  --params species="Weigela florida" \
  --params measure="thinning in winter or only after flowering"
```

| Parameter | Required | Effect when omitted |
|-----------|:--------:|---------------------|
| `species` | yes | — |
| `measure` | yes | — |
| `region` | no | the answer is for Central Europe |
| `tenant` | no | only the shared catalog is compared, not species your garden added itself |
| `report_language` | no | the report is written in English |

## Read the outcome

| Result | Means |
|--------|-------|
| `decided` | Three independent sources agree, at least one of them a main source such as a state horticulture institute, a university, or the RHS, and no usable source contradicts them |
| `partly decided` | The question has several parts, for example per cultivar group, and only some are decided |
| `open` | The sources conflict, or there are too few. The report names each position and what is missing |

**`open` is not a "no".** It means that you should not rely on a single instruction you find for this question.

The timing and the months are judged apart. "Right after flowering" can be decided while the months stay open. Each month carries its origin:

| Origin | Means |
|--------|-------|
| `stated` | A source for your region names the month |
| `UK`, `US` | A source for another climate names it. It does not count for your region |
| `derived` | The run calculated it from the timing and the flowering or harvest period. No source names it |

The last line is made for a script:

```text
WOODY-CARE: <result> | <plant> | <measure>
```

`<result>` can also be `not matched`, when the plant name is not found, or `out of scope`, for example for a question on law, toxicity, or watering. Neither contains a judgement.

## When the report names a restriction

A cut between March and September, or one that removes a plant or a large part of it, can be restricted by law. The report points this out and does not check it. Work high up, on large limbs, or on a tree with signs of decay belongs to an arborist.

## Sources

- [`recipes/woody-plant-care-check.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/woody-plant-care-check.yaml) — the parameters and the report format
- [`.claude/skills/woody-plant-care-assess/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/woody-plant-care-assess/SKILL.md) — the source kinds and the rules for a decision
- [`spec/process/woody-plant-care-assessment/en.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/woody-plant-care-assessment/en.md) — the process this recipe implements
