---
title: Plant toxicity check
audience: [plant-owner, maintainer]
content_mode: how-to
track: user-docs
last_updated: 2026-12-30
---

# Plant toxicity check

!!! danger "If you suspect poisoning"

    Call your poison information centre, or for an animal a vet, now. Do not start this run first.

`plant-toxicity-check` looks up one or more plant species in poison-control and veterinary sources. For each species it says whether the plant is toxic to children, dogs, cats, and grazing animals, how severely, and which source says so.

An AI compiles the result. No toxicologist or vet reviews it. It gives no treatment advice.

This run **only reads**. A correction it proposes is directed at [nolte/kamerplanter](https://github.com/nolte/kamerplanter) for a human to act on.

## Before you start

- **Start the run from this repository checkout.** The recipe loads the project skill `plant-toxicity-assess` from `.claude/skills/`, and skill discovery is relative to the Goose process's working directory. If the skill is missing, the run is told to stop with `TOXICITY: skill not available`.
- **Use scientific names.** One common name can cover plants of different toxicity.
- **You do not need a reachable Kamerplanter server.** With one, the report also shows the stored value beside the judgement.

## Run it

```sh
goose run --recipe plant-toxicity-check \
  --params species="Helleborus niger, Vitis vinifera"
```

| Parameter | Required | Effect when omitted |
|-----------|:--------:|---------------------|
| `species` | yes | — |
| `tenant` | no | only the shared catalog is compared, not species your garden added itself |
| `report_language` | no | the report is written in English |

Write a genus entry with `spp.`, for example `Rhododendron spp.`.

## Read the outcome

| Status | Means |
|--------|-------|
| `toxic` | At least one reliable source reports a hazard for this group. `corroborated` means three independent sources, at least one of them reliable, each report a hazard for this plant and this group; grazing animals need three for horses or three for ruminants, and the report says for which. `precautionary` is everything else. Both are warnings |
| `not toxic` | Three independent sources, at least one of them reliable, name this plant and this group and call it harmless, no reliable or supporting source reports a hazard, a search aimed at hazards left none open, and the run could read every main source for the group in full |
| `unknown` | Everything else. **Treat it as "nobody has shown that it is safe"** |

Expect many `unknown` results. In the measured runs, the CliniTox page with the effects per animal could not be read from inside a run; the report lists such a source. While a main source stays unreadable for a plant, the run cannot call that plant `not toxic` for the groups the source covers. A plant that is missing from a list of toxic plants is not thereby harmless, so the run does not count that as evidence.

The severity is `mild`, `moderate`, `severe`, or `unknown`. `unknown` beside `toxic` means that the source gives no detail, not that the effect is small. Where sources differ, the report takes the most cautious value, so `severe` often describes the worst reported case and not the usual one. `graded` means a source graded it. `derived` means the run placed the reported effects, or a CliniTox grade, in a fixed table, which is its own reading.

Grazing animals get one result with the most cautious value. The line below the table names the animals it is supported for and those without evidence. `not toxic` needs three sources for horses and three for ruminants.

The last lines are made for a script, one per species:

```text
TOXICITY: <name> | children=<status> dogs=<status> cats=<status> grazing=<status>
```

In this line, `not toxic` is written `not-toxic`, and `<name>` is the name as you typed it. If the plant has another accepted name, the line ends in ` | judged-as=<accepted name>`.

A name that matches no accepted plant name ends in `not matched` and gets no judgement. So does an old name that can mean several plants, such as `Prunus dulcis`; the report lists them, and you run the recipe again with one of them. In one case the run judges anyway: exactly one of the plants is in the genus you typed, and nothing suggests that the plant you mean was moved to another genus. `Dracaena marginata` is judged as *Dracaena reflexa* var. *angustifolia*. The report then says that the name is ambiguous, names the other plants, and never calls the plant `not toxic`. If the name service does not answer, the line ends in `name lookup not reachable`; run the recipe again later. Neither is an all-clear.

## Sources

- [`recipes/plant-toxicity-check.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/plant-toxicity-check.yaml) — the parameters and the report format
- [`.claude/skills/plant-toxicity-assess/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/plant-toxicity-assess/SKILL.md) — the sources, the status rules, and the severity table
- [`spec/process/plant-toxicity-assessment/en.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/plant-toxicity-assessment/en.md) — the process this recipe implements
