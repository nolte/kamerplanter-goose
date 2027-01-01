---
title: Garden plan
audience: [plant-owner, recipe-author]
content_mode: how-to
track: user-docs
last_updated: 2027-01-01
---

# Garden plan

A plan says when each chosen crop is sown, when it is transplanted, when it is expected to be harvested, and where it goes. `garden-plan` turns the crops you name into planting-run proposals for one Kamerplanter garden: each run has a stable identifier, a method, windows with the rule behind each, and a confidence. What it cannot plan, it lists with the reason.

The plan is a **document for review**. Two recipes belong together and stay separate:

- **`garden-plan`** only reads. It applies nothing and changes no record.
- **`garden-plan-apply`** **writes**: it records the runs of a plan you approved as planned planting runs. See [Apply an approved plan](#apply-an-approved-plan).

!!! note "Not yet run against a live instance"
    The recipe and its six skills were written while the Kamerplanter MCP server was unreachable. Tool names and species fields come from the [server spec](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/en.md) and the [species baseline spec](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/species-baseline-verification/en.md), measured on 2026-08-07 on two species. Treat the first real run as the measurement.

## Before you start

- **Start the run from this repository checkout.** The recipe loads the project skills `garden-context`, `site-analysis`, `crop-selection`, `planting-calendar`, `plant-planning` and `decision-policy` from `.claude/skills/`, and skill discovery is relative to the Goose process's working directory. Started elsewhere, the skills are lost silently and the run still produces a plausible answer.

## Run it

```sh
goose run --recipe garden-plan \
  --params tenant=my-garden \
  --params crops="allium-porrum" \
  --params beds="bed-1:2m2" \
  --params hardiness_zone=7b
```

| Parameter | Required | Effect when omitted |
|-----------|:--------:|---------------------|
| `crops` | yes | — |
| `tenant` | no | the run discovers the garden slug from `list_tenants` |
| `goals` | no | no goal is judged; none is reported met |
| `harvest_window` | no | the harvest preference is reported unknown; it never drops a crop |
| `light`, `area_or_volume`, `water`, `constraints` | no | the matching site parameter is unknown: the server has no field for them on a site, and the few it has on a single location are not used here |
| `hardiness_zone` | no | the hardiness check is not made and no crop is held back for it; the report says so. No tool says which zone a garden is in |
| `beds` | no | no beds are listed for bed layout |
| `planting_method` | no | every method with a known sowing window is offered, each as its own run |
| `view` | no | `runs`, this page; `months` lays the same plan on twelve months — see the [season plan](season-plan.md) |

`crops` is a comma-separated list; each entry is a species key, or a species key and a cultivar key joined by a colon. `beds` is a comma-separated list of `name:area_or_volume`, for example `bed-1:2m2,tub-1:10l`. `planting_method` is `direct_sow` or `indoor_then_transplant`; any other text is not a preference.

## What becomes a run

- **Only an eligible crop with a known sowing window or indoor sowing date.** Every other crop is listed under *not planned*: rejected (with the failed constraint), undetermined (with the missing input), or window unknown (with the missing input).
- **One run per growing period and method.** A species with a summer and a winter period yields two runs. Without a method preference, a crop that qualifies for both methods appears twice; they are alternatives for you to choose between.
- **The identifier says what the run is**: species, cultivar or `none`, method, and the period's months. It does not depend on the order of the crops you listed.
- **No bed is assigned.** Bed layout does that. The beds you supplied are listed in the plan header.
- **Rotation is always unknown**, because a run is assigned no bed and rotation is judged per bed; the [crop rotation plan](crop-rotation-plan.md) does that and keys its crops the same way as a run identifier begins. Companions are not read as a rotation rule.
- **A succession is named only where the dates show one**: the last harvest month of one period before the first sowing month of another. Both runs say so, `precedes` on the earlier and `follows` on the later.

## How far "deterministic" goes

The plan facts are a function of what you supply: the run identifiers, methods, windows, locations, whether a succession is named, the rotation notes, the reasons for *not planned* and the confidence levels. Two runs over the same inputs give the same plan facts; the wording around them can differ. This was checked once, on one invented example of input blocks written out as text, not on a live garden; that example is not kept in this repository, so the check cannot be repeated from here.

## Read the outcome

The report is a table of the runs, then the crops that were not planned, then the plan header, the rationale and evidence behind each date, and the apply contract: one `RUN` line per run, which is what `garden-plan-apply` reads.

| Closing line | Means |
|--------------|-------|
| `PLAN: <r> runs, <n> not planned — <slug>` | how many runs were proposed and how many crops were left out |
| `APPLY: garden-plan-apply, after review` | the plan is applied by a separate recipe, once you have reviewed it |

A plan with few runs and a long *not planned* list is the honest result when the garden's inputs were not supplied.

## Apply an approved plan

`garden-plan-apply` **writes**: it creates one planned planting run in Kamerplanter for each run you name. It makes no plan and changes none; it sows and plants nothing.

!!! warning "Never run against a live garden"
    The write tools behind this recipe were measured on 2026-12-22 by their declared schemas only; none was called, not even as a dry run. What a result returns and which inputs the server refuses are recorded as not measured in the [server spec](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/en.md). Read the dry-run step of your first run before you trust the rest.

Save the report `garden-plan` printed, in either view, as a text file. Read it, decide which runs you want, and name them exactly as the `APPLY CONTRACT` block lists them:

```sh
goose run --recipe garden-plan-apply \
  --params plan_file=plans/2027-garden-plan.txt \
  --params approved_runs="allium-porrum/none/direct_sow/s3+4-h8+9+10" \
  --params season=2027 \
  --params quantities="allium-porrum=40" \
  --params id_prefixes="allium-porrum=LEEK" \
  --params run_id=2026-12-22-a
```

| Parameter | Required | Meaning |
|-----------|:--------:|---------|
| `plan_file` | yes | the saved plan; the run reads this one file |
| `approved_runs` | yes | the run identifiers you approve, separated by semicolons; there is no "all" |
| `season` | yes | the year, four digits: a plan gives months and no year |
| `quantities` | yes | plants per crop, `species_key=<plants>`; a run without one is not recorded |
| `id_prefixes` | yes | the id prefix of each crop's run entry, `species_key=<prefix>`; the tool requires it and no plan carries it |
| `run_id` | yes | a discriminator for this run; reuse it to retry without writing twice |
| `tenant` | no | the garden; it has to be the one the plan was made for |

- **Only what you named and the plan lists is recorded.** An identifier the apply contract does not list stops the run before anything is written, and so does a file without an apply contract or a plan for another garden.
- **Two alternatives are not both recorded.** If you name the same crop and period under both methods, the run stops and asks you to choose.
- **A run is recorded without a bed**, as the plan leaves it. Its reservation window runs from the first day of its first occupancy month to the last day of its last; a run whose months are unknown is not recorded.
- **Every write is tried dry first.** If the server rejects one dry run, nothing is written at all.
- **A run that is already there is not written again.** The run looks for a planting run of the same name first.
- **The key needs `mcp.write`.** Without it the run stops before any write.

| Closing line | Means |
|--------------|-------|
| `APPLIED: <a> runs recorded, <s> not applied — <slug>` | every run that could be recorded was |
| `PARTIAL: <a> of <n> runs recorded — <reason>` | a write failed after others had succeeded |
| `NOT APPLIED: <reason>` | nothing was written |

## Sources

- [`recipes/garden-plan-apply.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/garden-plan-apply.yaml) — the apply parameters, steps and report format
- [`recipes/garden-plan.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/garden-plan.yaml) — the parameters and the report format
- [`.claude/skills/plant-planning/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/plant-planning/SKILL.md) — the runs, their identifiers and the apply contract
- [`.claude/skills/planting-calendar/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/planting-calendar/SKILL.md) — the windows behind each run
- [`.claude/skills/crop-selection/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/crop-selection/SKILL.md) — which crops may be planned
- [`spec/process/plant-planning-and-planting-calendar/en.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/plant-planning-and-planting-calendar/en.md) — the process this recipe implements
