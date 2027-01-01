---
title: Crop rotation plan
audience: [plant-owner, recipe-author]
content_mode: how-to
track: user-docs
last_updated: 2027-01-01
---

# Crop rotation plan

A rotation keeps one plant family out of a bed for a few seasons after it stood there. `crop-rotation-plan` takes the crops you want to grow, your beds and what stood in them before, and proposes one family per bed and season for the seasons you name. Every crop it considered for a bed gets a verdict with the rule behind it; every conflict is listed, including one your own pin causes; every crop it left out is listed with the reason.

The plan is a **document for review**. It records nothing. Recording the placements you approve is a separate recipe, `crop-rotation-plan-apply`, which **writes**: see [Record an approved plan](#record-an-approved-plan).

This run **only reads**. It changes no record.

!!! note "Not yet run against a live instance"
    The recipe and its two new skills, `rotation-history-collect` and `crop-rotation-planning`, were written while the Kamerplanter MCP server was unreachable. Tool names and species fields come from the [server spec](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/en.md) and the [species baseline spec](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/species-baseline-verification/en.md), measured on 2026-08-07 on two species. Whether every species carries a family is not measured. That an archived plant carries the day it was archived was measured on 2027-01-01. Treat the first real run as the measurement.

## Before you start

- **Start the run from this repository checkout.** The recipe loads the project skills `garden-context`, `rotation-history-collect`, `crop-rotation-planning` and `decision-policy` from `.claude/skills/`, and skill discovery is relative to the Goose process's working directory. Started elsewhere, the skills are lost silently and the run still produces a plausible answer.
- **Know what the catalog cannot tell the run.** The family of a crop comes from the species record's `family_key` and nothing else. The catalog has no beds, no bed history, no rotation interval and no order of nutrient demand. Those come from you, or they stay unknown.

## Run it

```sh
goose run --recipe crop-rotation-plan \
  --params tenant=my-garden \
  --params crops="solanum-lycopersicum,phaseolus-vulgaris,brassica-oleracea" \
  --params seasons="2027,2028,2029" \
  --params beds="bed-1,bed-2,bed-3" \
  --params bed_history="bed-1:2026:solanum-lycopersicum,bed-2:2026:none" \
  --params rotation_years=4
```

The keys above are examples; use the species keys your garden's catalog carries.

| Parameter | Required | Effect when omitted |
|-----------|:--------:|---------------------|
| `crops` | yes | — |
| `seasons` | yes | — |
| `tenant` | no | the run discovers the garden slug from `list_tenants` |
| `beds` | no | only the beds named in `bed_history` or in a pin are planned |
| `bed_history` | no | a bed's history comes from the catalog only, and a bed the catalog does not cover stays unknown |
| `rotation_years` | no | a same-family repeat is reported as `repeat — interval unknown`, never as a conflict; every other crop is at best `unknown`, because without an interval the run would need the bed's whole history |
| `demand_sequence` | no | demand order is not evaluated |
| `constraints` | no | no pin and no exclusion |

`crops` is a comma-separated list; each entry is a species key, or a species key and a cultivar key joined by a colon. `seasons` must be consecutive years; a gap stops the run. `beds` is a comma-separated list of names, each optionally followed by `:area_or_volume`.

## Supply the bed history and the interval

- **Bed history** is `bed:season:crop`, comma-separated, for example `bed-1:2026:solanum-lycopersicum`. Write `bed:season:none` for a season the bed stood empty. A bed's history counts from its earliest entry on: from that season, the run takes what you wrote as complete, so a season you did not name held no crop. Seasons before your earliest entry stay unknown, so `bed-2:2026:none` covers 2026 onward and nothing before. A bed with no history at all stays `unknown` wherever the interval reaches before the planned seasons.
- **The catalog's history** is used too, but only where a plant's location key is exactly the bed name. Every other location is listed as context. The season of a catalog plant is the year it was planted, and it also counts for every year since: a plant that is not archived up to the day of the run, an archived one up to and including the year it was archived. A plant that is not archived also blocks its bed in a planned season up to the year of the run. One archived on or before the day of the run no longer does; the slot names it as removed. It still counts for the repeat check in that season: a crop of the same family is not `clear` there, unless `rotation_years` is 1 or you entered that season in `bed_history`. So archive a plant when you remove it, or enter `<bed>:<season>:none` in `bed_history`, which takes precedence. A failed or incomplete read is reported and never read as "nothing grew here".
- **`rotation_years`** is the smallest distance in seasons at which one family may stand in a bed again. With `4`, a family planted in 2026 is a conflict in 2027, 2028 and 2029, and allowed in 2030. No number is built in, because the catalog holds none.
- **`demand_sequence`** is an order of demand classes compared as text with the catalog's `nutrient_demand_level`, for example `heavy_feeder,medium_feeder,light_feeder,green_manure`. After a crop of one class, the next class in the order is preferred; `green_manure` also matches a crop the catalog marks as suitable for green manure. It only ranks and never makes a conflict.
- **`constraints`** are separated by semicolons. `pin=bed-1:2027:solanum-tuberosum` places that crop there, whatever its verdict, and lists any rule it breaks. `exclude=bed-3:brassica-oleracea` keeps that crop out of that bed. Any other text is listed as not evaluated.

## What the verdicts mean

| Verdict | Means |
|---------|-------|
| `clear` | no crop of the same family stood in the bed within the interval, and the history covers that span |
| `conflict` | a crop of the same family stood in the bed within the interval you gave |
| `repeat — interval unknown` | a crop of the same family stood in the bed earlier, and you gave no interval to judge it |
| `caution` | nothing else applies, and a plant at this bed has a recorded inspection; the catalog records no host range, so a pest cannot be tied to a family |
| `unknown` | the crop has no recorded family, a crop in the window has none, the bed has a history entry whose season is unknown, the bed's history does not reach back far enough, or an inspection read for the bed failed |

Per bed and season the run selects one family, preferring `clear`, then `caution`, then `unknown`, then a family that fewer beds already hold that season, then the demand order. A family with `conflict` or `repeat — interval unknown` is never selected unless you pinned it. A bed and season with nothing selectable is `open`.

## What the plan does not do

- **It records nothing.** `crop-rotation-plan-apply` does that, for the placements you name.
- **It does not lay out a bed.** It names a family and its crops per bed and season. Area, spacing, neighbours and succession are the work of the [bed layout plan](bed-layout-plan.md) and the [succession plan](succession-plan.md), which read this plan.
- **It does not give dates.** Sowing and harvest windows come from the [garden plan](garden-plan.md). Each crop is keyed as `species_key/cultivar_key`, the same prefix as a garden-plan run, so the two can be read side by side.
- **It does not recall.** No family, interval or demand order comes from general knowledge, and companions are not read as a rotation rule.

## Read the outcome

The report shows which skills loaded, then a table of beds and seasons, then the conflicts, the crops not placed, the rotation header and bed history, and the apply contract.

| Closing line | Means |
|--------------|-------|
| `ROTATION: <p> placements, <c> conflicts, <u> unknown — <slug>` | how many (bed, season) slots hold a selected or pinned family, how many conflicts the plan contains, and how many crop verdicts were unknown |
| `APPLY: crop-rotation-plan-apply, after review` | the plan is recorded by a separate recipe, once you have reviewed it |

A plan full of `unknown` is the honest result while the catalog's families are not populated or your bed history is missing. Supplying `bed_history` and `rotation_years` is what turns it into verdicts.

## How far "deterministic" goes

The plan facts are a function of what you supply: the placements, the verdicts with their rules, the conflicts, the reasons for *not placed* and the evidence levels. Two runs over the same inputs should give the same plan facts; the wording around them can differ. The order in which you list crops or beds does not change them. This was checked three times on one invented example written out as text — four beds, three seasons, one crop without a family, a conflicting pin, a same-family repeat and one inspection, once with and once without an interval — not on a live garden. In a first series the placements, verdicts and crops not placed agreed, while the listed conflicts and the verdict levels did not. After the skill was made explicit on both, a second series of three agreed on the conflicts and on every level; two of its runs were identical in every plan fact, and one ranked one bed differently in the variant without an interval, after which the order of the ranking keys was stated more strictly. That last change was not re-measured. The example is not kept in this repository.

## Record an approved plan

`crop-rotation-plan-apply` **writes**: it records each placement you name as one planned planting run at its bed, with a reservation window covering that season. Kamerplanter derives a bed's rotation from the planting runs at that bed, so this is what makes the rotation show the crop. It makes no plan and changes none; it sows and plants nothing.

!!! warning "Never run against a live garden"
    The write tools behind this recipe were measured on 2026-12-22 by their declared schemas only; none was called, not even as a dry run. What a result returns and which inputs the server refuses are recorded as not measured in the [server spec](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/en.md). Read the dry-run step of your first run before you trust the rest.

Save the report `crop-rotation-plan` printed as a text file. Read it, decide which placements you want, and name them exactly as the `APPLY CONTRACT` block lists them:

```sh
goose run --recipe crop-rotation-plan-apply \
  --params plan_file=plans/rotation-2027.txt \
  --params approved_placements="bed-1/2027/allium-porrum/none" \
  --params bed_locations="bed-1=<location_key>" \
  --params quantities="allium-porrum=40" \
  --params id_prefixes="allium-porrum=LEEK" \
  --params run_id=2026-12-22-a
```

| Parameter | Required | Meaning |
|-----------|:--------:|---------|
| `plan_file` | yes | the saved plan; the run reads this one file |
| `approved_placements` | yes | the placements you approve, `bed/season/species_key/cultivar_key`, separated by semicolons; there is no "all" |
| `bed_locations` | no | beds that exist, `bed=location_key` |
| `create_beds` | no | beds to create first, `bed=site_key\|location_type_key\|x,y,width_m,length_m`, separated by semicolons |
| `quantities` | yes | plants per crop; a placement without one is not recorded |
| `id_prefixes` | yes | the id prefix of each crop's run entry; the tool requires it and no plan carries it |
| `run_id` | yes | a discriminator for this run; reuse it to retry without writing twice |
| `tenant` | no | the garden; it has to be the one the plan was made for |

- **A bed has to exist in Kamerplanter as a location.** No tool lists the locations of a site, so you give the key: `bed_locations="bed-1=<location_key>"`. The run checks each one before it writes.
- **A bed that does not exist yet is created only when you ask**, under `create_beds`, with a site, the location type your instance uses for a bed, and a rectangle: `bed-2=<site_key>|<location_type_key>|0,0,1.2,2.5`. That needs a key with `mcp.setup`. A bed named in neither list is not created, and its placements are not recorded.
- **Only what you named and the plan lists is recorded.** An identifier the apply contract does not list stops the run before anything is written.
- **A conflict is yours to decide.** A placement the plan lists under its conflicts is recorded only because you named it, and the report says so. The run passes no override reason; if the server refuses the placement, that is reported and nothing is forced.
- **Every write is tried dry first.** If the server rejects the dry run of a planting run, no planting run is written.
- **The rotation is not read back.** No MCP tool reads the rotation Kamerplanter derives, so check it in the app.

| Closing line | Means |
|--------------|-------|
| `APPLIED: <a> placements recorded, <s> not applied, <b> beds created — <slug>` | every placement that could be recorded was |
| `PARTIAL: <a> of <n> placements recorded — <reason>` | a write failed after others had succeeded |
| `NOT APPLIED: <reason>` | no placement was recorded |

## Sources

- [`recipes/crop-rotation-plan-apply.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/crop-rotation-plan-apply.yaml) — the apply parameters, steps and report format
- [`recipes/crop-rotation-plan.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/crop-rotation-plan.yaml) — the parameters and the report format
- [`.claude/skills/crop-rotation-planning/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/crop-rotation-planning/SKILL.md) — the verdicts, the selection and the apply contract
- [`.claude/skills/rotation-history-collect/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/rotation-history-collect/SKILL.md) — what is read from the catalog
- [`spec/process/crop-rotation-planning/en.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/crop-rotation-planning/en.md) — the process this recipe implements
