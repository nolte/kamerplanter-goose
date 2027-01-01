# Crop Rotation Planning

Status: draft
Portfolio-Scope: local

## Context

A rotation keeps one plant family from standing in the same bed season after season, because soil-borne pests and diseases of that family build up there and the family draws on the soil the same way each time. Rotation is a multi-season decision about a bed: it needs to know what stood in each bed before, which family each crop belongs to, and how many seasons a family should stay away. A process that answers it from general knowledge produces a plan that reads as sound gardening and rests on nothing the garden told it: a remembered family for a species, a remembered interval, a remembered history.

The issue that asked for this, nolte/kamerplanter-goose#47, assumed a crop and family graph in the catalog. The measured surface holds much less. `get_species_info` carries `family_key`, `nutrient_demand_level` and `green_manure_suitable`. No tool reads a family, no family carries a name or a rank, and no relationship between families exists. The value sets of `nutrient_demand_level` are not recorded beyond the two examples `heavy_feeder` and `medium_feeder`. The only species-to-species relation, `compatible_companions[]`, is about planting side by side, not one after another. Nothing records a bed, a container or a bed's history. So this spec reuses the one graph edge that exists, species to `family_key`, and takes everything else from the caller or reports it unknown.

This spec specifies two steps. Collecting the rotation history reads each crop's family, demand class and green-manure suitability, and the garden's current and archived plants per location with their inspections. Planning the rotation turns that history, the caller's beds, the bed history, the interval and the constraints into one family group per bed and season, with a verdict for every crop considered and every conflict named. Both are read-only. A rotation plan is a document; recording it is a separate step, done by the recipe `crop-rotation-plan-apply` (section G).

Everything about the tool surface below is quoted from [the Kamerplanter MCP server spec](../../mcp/kamerplanter-mcp-server/en.md) and from [the species baseline process](../species-baseline-verification/en.md), whose measurements were taken against the reference instance on 2026-08-07 and 2026-08-16. **Nothing here was re-measured when this spec was written**: the `kamerplanter` MCP server was unreachable in the session that drafted it (`INVALID_CONFIG`). A tool or field name is quoted from those specs; whether it still exists, and what a response carries beyond what they record, is unestablished until a `tools/list` and a read-only call against a reachable instance say so. Section G is the exception: the write tools it names were measured on 2026-12-22 by their declared schemas, as the server spec records, and have not been called. What an archived plant carries was measured on 2027-01-01, as the server spec records.

Boundaries: [the garden decision policy](../garden-decision-policy/en.md) owns the weight a claim carries, the recommendation shape and the garden context; this spec applies them and does not restate them. [The plant planning spec](../plant-planning-and-planting-calendar/en.md) owns the planting runs, and its runs stay `rotation: unknown`, because a run is assigned no bed and a rotation verdict exists only per bed. Bed layout, area, spacing, companion placement and succession are [the bed layout and succession planning spec](../bed-layout-and-succession-planning/en.md) (nolte/kamerplanter-goose#46), which reads this spec's output. The `-apply` half of nolte/kamerplanter-goose#47 is `crop-rotation-plan-apply` (nolte/kamerplanter-goose#68). The audit that decides which artifact owns what is nolte/kamerplanter-goose#39 and nothing here pre-empts it. [The recipe project pattern](../../goose/recipe-project-pattern/en.md) owns recipe mechanics and [the server spec](../../mcp/kamerplanter-mcp-server/en.md) owns transport, authentication and tenancy.

Readers: authors of garden skills and recipes in this repository, the author of bed layout who consumes the rotation plan, and anyone reviewing a rotation before acting on it.

## Goals

- Every verdict names the rule that produced it, the fields it came from, their source and the evidence level it rests on
- A family, a demand class, an interval or a bed history that has no source is reported unknown with the missing input, never recalled
- A conflict is never hidden: a rule the plan breaks, including one broken by the caller's own pin, is listed with the evidence on both sides
- The plan is a function of its input blocks, so two runs over the same blocks give the same plan facts
- Read-only planning and recording are separate, and a plan can be reviewed before anything is recorded
- Bed layout can read the plan without re-deriving anything

## Non-Goals

- Recording a rotation inside a planning step. Recording the placements of an approved plan is the separate recipe `crop-rotation-plan-apply` (section G)
- Bed layout, area and capacity, spacing, companion placement and succession — [bed layout and succession planning](../bed-layout-and-succession-planning/en.md)
- Planting dates: those are [the planting calendar](../plant-planning-and-planting-calendar/en.md)
- Choosing crops: that is [crop selection](../site-analysis-and-crop-selection/en.md)
- A family, a rotation interval, a demand order or a soil effect from general knowledge. A value comes from a recorded field or from the caller, or it is unknown
- Researching a family during a run. The three-source rule of [the species baseline process](../species-baseline-verification/en.md) runs outside a recipe, and garden recipes fetch no URL

## Requirements

### A. Inputs

| Input | Source | Not established |
|-------|--------|-----------------|
| Candidate crops | The caller: entries `species_key` or `species_key:cultivar_key`, separated by commas | — |
| Planned seasons | The caller: consecutive years, separated by commas | — |
| Beds | The caller: entries `name` or `name:area_or_volume`, separated by commas | No source in the measured catalog |
| Bed history | The caller: entries `bed:season:species_key[:cultivar_key]` or `bed:season:none`, separated by commas; and the catalog, section C | Whether a catalog location is a bed |
| Rotation interval | The caller only: `rotation_years`, a whole number | No source; no number is built in |
| Demand order | The caller only: `demand_sequence`, values separated by commas | The value set of `nutrient_demand_level` |
| Constraints | The caller only: entries separated by semicolons, `pin=bed:season:species_key[:cultivar_key]`, `exclude=bed:species_key[:cultivar_key]`, or free text | — |
| The garden's planting runs | `list_planting_runs` | Their shape |

- **MUST** split every list at its separator and each entry at its colons, and **MUST NOT** pass the joined text on as a name; a bed name is the text before the first colon of a `beds` entry
- **MUST** count a season listed twice once and report it once in the header, and **MUST** stop and name the problem when the remaining seasons are not consecutive whole years, and **MUST NOT** fill a gap
- **MUST** mark beds, bed history, the interval, the demand order and the constraints as source `caller`, and **MUST** report each as not supplied when the caller left it empty
- **MUST** treat as the plan's beds the union of the `beds` entries, the beds named in the bed history and the beds named in a pin, and **MUST** report that there is nothing to place when that union is empty
- **MUST** list every entry that cannot be parsed, and every free-text constraint, verbatim as `not evaluated`, and **MUST NOT** interpret free text as a rule
- **SHOULD** list the garden's planting runs as context only, since their shape is not recorded, and **MUST NOT** treat a partial or failed read of them as proof that there are none

### B. Family, demand class and green manure

| Field | Tool | Level | Not established |
|-------|------|-------|-----------------|
| `family_key` | `get_species_info` | 4 | Whether every species carries it; no family read tool, name or rank exists |
| `nutrient_demand_level` | `get_species_info`, `get_cultivar` | 4 | Its value set: only `heavy_feeder` and `medium_feeder` are recorded |
| `green_manure_suitable` | `get_species_info`, `get_cultivar` | 4 | Which species carry it |

- **MUST** read `get_species_info` once per distinct species among the candidates, the pins, the bed history and the plants at mapped locations, and **MUST** read `get_cultivar` only for a cultivar that an entry or a mapped catalog plant names
- **MUST** use a cultivar's value when the cultivar carries the field and the species value otherwise, and **MUST** record which, per field
- **MUST** report an absent field as absent, meaning not populated for that species, and **MUST NOT** read an absent `family_key` as "belongs to no family"
- **MUST NOT** take a family from recall, from a scientific name or from a genus, and **MUST NOT** research one during a run; a crop without a recorded `family_key` has family `unknown`
- **MUST NOT** read `compatible_companions[]` as a rotation relationship
- **MUST** compare `nutrient_demand_level` with the demand order as text, as recorded, and **MUST NOT** build in a heavy, medium, light, green-manure convention
- **MUST** use `green_manure_suitable: true` only to let a crop match the value `green_manure` in the caller's demand order, and **MUST** report every other soil effect, among them nitrogen fixation and the persistence of soil-borne disease, as `not modeled`

### C. Bed history

| Source | What it gives | Not established |
|--------|---------------|-----------------|
| The caller's `bed_history` | Bed, season, crop or `none` | — |
| `list_plants` with `include_archived: true` | Per plant: `species_key`, `location_key`, `planted_on`, `removed_on` (archived or not, and since which day), current and archived plants | Whether an archived plant without a `location_key` ever had one: one of the two measured has none ([the server spec](../../mcp/kamerplanter-mcp-server/en.md)) |
| `get_plant_inspections` | The IPM history of one plant | A populated answer: the fields of an inspection are read in source, not measured ([the server spec](../../mcp/kamerplanter-mcp-server/en.md)) |

- **MUST** take the caller's bed history as the primary source, and **MUST** attach a catalog plant to a bed only when its `location_key` equals the bed name exactly; every other plant, one without a `location_key` included, is listed as `unmapped location history`, context only
- **MUST** read `list_plants` with `include_archived: true`, **MUST** page with `offset` until as many plants as the listing's `matched` were returned, within a stated bound, **MUST** report the read as partial when the bound stops it or the response says `truncated: true` ([the server spec](../../mcp/kamerplanter-mcp-server/en.md)), and **MUST** report a partial or failed read as such and **MUST NOT** treat it as "no history"
- **MUST** take the year of `planted_on` as a catalog plant's season, and **MUST** report a plant without `planted_on` as history with season `unknown`; such a plant counts with certainty only in the last season its `removed_on` gives it (below), and may have stood in any season before that and in none after
- **MUST** count a bed's history as established from the season of its earliest entry with a known season, a caller entry (`none` included) or a mapped plant of a complete catalog read, and take it as complete from that season on, so a season it does not name holds no crop, except where a mapped plant still stood (next requirement); every season before it, and every season of a bed with no such entry, **MUST** be `unknown`, never empty, so a single `bed:2026:none` establishes 2026 onward and nothing before; the plan **MUST** say that this is an assumption and what it rests on
- **MUST** take a mapped plant's end from `removed_on`, as [the server spec](../../mcp/kamerplanter-mcp-server/en.md) defines it: with `null` it counts as standing in every season from its own to the year of the catalog read, with a date in every season from its own to the year of that date, that year included, and in none after it; **MUST NOT** let a plant whose `removed_on` is on or before the day of the catalog read occupy a planned season: the bed is free there, the slot names it as `<plant_key> removed on <date>`, and it stays history for the repeat check of that season (section D) and of later ones; **MUST**, when the record lacks `removed_on`, treat the later seasons up to the year of the catalog read as `unknown` and a planned one among them as occupied; and **MUST** let a caller entry for such a season take precedence, so that `none` for a planned season frees the bed; in a planned season after the year of the catalog read a plant that is not archived **MUST** be named as still recorded and assumed removed, not silently ignored
- **MUST** report family, demand class and green-manure suitability for every crop at a mapped location as for the crops of the caller's bed history
- **MUST** treat a history entry other than `none` in a planned season, except a plant already removed (previous requirements), as occupying that bed and season, and **MUST** count it as history for the later seasons
- **MUST** read `get_plant_inspections` only for plants at a location mapped to a bed, **MUST** report a recorded inspection as a `caution` for that bed at level 3 with the missing input `host range: not recorded`, and **MUST** treat a failed or partial inspection read as missing data that turns the bed's `clear` into `unknown`; neither `get_pest` nor `get_disease` records a host range, so a pressure **MUST NOT** become a conflict
- **MUST NOT** reuse the judgement of a living plant's pest pressure for a future crop

### D. Rules and verdicts

Every crop considered for a bed and season gets exactly one verdict, the first that applies in this order:

| Rule | Verdict | When |
|------|---------|------|
| 1 | `unknown` (family) | The crop's family is `unknown` |
| 2 | `conflict` | With `rotation_years` N: a crop of the same family stands in the same bed in the comparison window |
| 3 | `repeat — interval unknown` | Without `rotation_years`: a crop of the same family stands in the same bed in the comparison window |
| 4 | `unknown` (history) | A crop of unknown family stands in the comparison window, or the bed holds a history entry whose season is `unknown`; an archived plant of unknown season counts here only when the window reaches the year of its `removed_on` or an earlier season |
| 5 | `unknown` (coverage) | The window holds a season that is `unknown` for the bed (section C); without an interval the window has no start, so this always applies |
| 6 | `unknown` (inspections) | An inspection read for a plant at the bed failed or was partial |
| 7 | `caution` | None of the above, and the bed has a recorded inspection |
| 8 | `clear` | None of the above |

The comparison window is the seasons 1 to N−1 seasons earlier with an interval, and every earlier season without one. It holds the bed history and the plan's own placements in earlier planned seasons. A plant the slot names as removed in the judged season itself counts as if it lay in the window, except with an interval of 1, which allows a family every season; a caller entry for that bed and season, `none` included, takes its place in the verdicts of that season only, and the removed plant still counts in that season for the verdicts of later seasons.

What a verdict rests on, and the level each element carries: the crop's `family_key` and an entry's `family_key`, level 4; a caller history entry, N and a pinned placement, `caller`; a mapped catalog plant, level 5; a placement the plan selected, the level of the `family_key` it was selected on; an inspection, level 3. N, when supplied, is an element of every verdict, because it defines the window.

| Rule | Elements |
|------|----------|
| 1 | the `get_species_info` read that lacks `family_key`; N if supplied |
| 2 | the crop's `family_key`; the matching entry; N |
| 3 | the crop's `family_key`; the matching entry |
| 4, 5, 6 | the crop's `family_key`; every entry in the window, including the entry with unknown family or season; N if supplied |
| 7 | the crop's `family_key`; every entry in the window; the entry that establishes the bed's history; N; the inspection |
| 8 | the crop's `family_key`; every entry in the window; the entry that establishes the bed's history, when the window reaches before the first planned season; N |

The level of a verdict is `caller` when any of its elements is `caller`, and otherwise the weakest level among them, the highest number.

- **MUST** give every verdict its rule, the fields on both sides with their sources and levels, and the missing data per [the garden decision policy](../garden-decision-policy/en.md); a verdict resting on a caller-supplied fact **MUST** say so
- **MUST** read N as the smallest distance in seasons at which a family may stand in a bed again, and **MUST NOT** supply a value when the caller gave none
- **MUST NOT** report `conflict` or `clear` for a same-family repeat when no interval was supplied
- **MUST NOT** report `clear` for a crop of unknown family or for a window the history does not cover
- **MUST** treat demand order as a preference, `met`, `unmet`, `unknown` or `not evaluated`, judged against the demand class of the crop in the same bed one season earlier, and **MUST NOT** let it produce a conflict
- **MUST** honour a pin by placing its crop, and **MUST** report a pin that breaks a rule, lands on a bed that is occupied in that season, or contradicts an exclusion or another pin, as a conflict, and **MUST NOT** move it
- **MUST** honour an exclusion by not considering that crop for that bed in any season

### E. The plan and its consumers

The planner decides the seasons in order, each completely before the next, so every verdict in a season is computed after all earlier seasons are decided. Within a season it places that season's pins first, each with its verdict computed at its own slot, and then walks the other beds by name as text. For each of them it considers each family group, the candidate crops that share a `family_key`, with every crop of unknown family as a group of its own, drops the crops excluded from that bed, and skips a group the exclusions leave empty.

- **MUST** select, per bed and season, at most one family group whose verdict is `clear`, `caution` or `unknown`, and **MUST** report the bed and season as `open`, with every group and its verdict, when none qualifies
- **MUST** rank the qualifying groups by verdict (`clear`, then `caution`, then `unknown`), then by how many beds already hold the group in that season (fewer first), then by demand preference (`met`, then `unknown` or `not evaluated`, then `unmet`), then known families before unknown ones, then by group key as text
- **MUST NOT** place runs, area or spacing; a placement names a family group and its crops, and bed layout places them
- **MUST** give every placement a rationale that states the ranking values and names every group not chosen with its verdict
- **MUST** list every candidate crop never placed under `NOT PLACED`, with the reason per bed and season: its verdict, `excluded`, `occupied`, `pinned slot` when a pin of another crop holds the slot, or the group that outranked it
- **MUST** key every crop as `species_key/cultivar_key`, with `none` for no cultivar, which is the prefix of a [plant planning](../plant-planning-and-planting-calendar/en.md) run identifier, so a plan and a planting plan join on it

The plan document has six blocks, in this order and under these names: `ROTATION HEADER` (the garden, given or discovered, the inputs, the interval and demand order or `not supplied`, the not-evaluated entries), `BED HISTORY`, `ROTATION PLAN`, `CONFLICTS` (every placed crop that breaks a rule and every contradiction a pin causes; since selection never places a `conflict` or a `repeat — interval unknown`, only a pin produces an entry, and a crop considered for a slot and not placed there keeps its verdict in that slot and under `NOT PLACED`), `NOT PLACED` and `APPLY CONTRACT`. The level of every verdict follows section D.

| Consumer | Reads |
|----------|-------|
| [Bed layout and succession](../bed-layout-and-succession-planning/en.md) (nolte/kamerplanter-goose#46) | per bed and season: the bed, the season, the selected family group or `open` or `occupied`, the crops as `species_key/cultivar_key` with their verdicts, the conflicts |
| A person reviewing a [plant planning](../plant-planning-and-planting-calendar/en.md) plan | per crop: the beds and seasons it is placed in, joined to the planting runs on the `species_key/cultivar_key` prefix |

- **MUST** return the six blocks in this order with these names, and **MUST NOT** return a field that was not read, listing an unread field as absent with its reason

### F. Determinism

- **MUST** make the plan a function of the supplied input blocks and the policy, so that two runs over the same blocks give the same plan facts: the placements, the verdicts, the conflicts, the not-placed reasons and the evidence levels
- **MUST NOT** let the order of the input or the current date decide a plan fact; retrieval times are reported beside the facts and are not compared
- **MUST** state that byte-identical prose outside the plan facts is not claimed, and that the property is checked on a fixed fixture of input blocks and not on a live garden

### G. Separation and the apply contract

- **MUST** keep rotation planning read-only: the planning skills and recipes call no state-changing tool
- **MUST** include in every plan an `APPLY CONTRACT` block with one line per crop of every selected or pinned group, `PLACEMENT <bed>/<season>/<species_key>/<cultivar_key>` followed by the family, the verdict and whether it is pinned, **MUST** state there that recording is a separate step done by `crop-rotation-plan-apply` and that the plan writes nothing, and **MUST NOT** name a state-changing tool in a plan
- **MUST** leave recording a plan to `recipes/crop-rotation-plan-apply.yaml` (nolte/kamerplanter-goose#68), which takes an approved plan as a saved document after a person has reviewed it, and **MUST NOT** ship a recipe with the `-apply` suffix that does not write what its description says
- **MUST**, in the apply recipe, record only a placement that the plan's `APPLY CONTRACT` lists and the person names by its identifier, **MUST** refuse a document without such a contract and an identifier the contract does not list, **MUST NOT** make, complete or correct a plan or resolve a conflict, and **MUST NOT** pass `rotation_override_reason`: a placement under `CONFLICTS` is recorded only because the person named it, and one the server refuses is reported
- **MUST** record a placement as one `create_planting_run` call with the fields [the server spec](../../mcp/kamerplanter-mcp-server/en.md) measured: a name built from the season, the bed and the crop key, `run_type` `monoculture`, one entry with the species, the cultivar and the caller's quantity and id prefix, the bed's `location_key`, and a reservation window from the first of January to the thirty-first of December of the season, because Kamerplanter derives a bed's rotation from the planting runs at that bed and a rotation plan carries a season and no dates; and **MUST** report a placement that lacks one of these as not applied with the missing input, never filling it
- **MUST** take a bed's location key from the caller and check it with `get_location`, since no tool lists the locations of a site; **MUST** create a bed only when the caller asks for it and supplies a site, a location type and a rectangle, as one `create_location` call with that geometry; and **MUST NOT** create a bed whose derived area differs from the area the plan gives it
- **MUST** read `mcp_permissions` before any write, requiring `mcp.write` and, when a bed is to be created, `mcp.setup`; **MUST** call every write with `dry_run` first, write no planting run when a dry run is rejected, and pass an `idempotency_key` on the write itself, which [the server spec](../../mcp/kamerplanter-mcp-server/en.md) leaves as recommendations and an apply recipe for a plan may not skip
- **MUST** state in the apply recipe's report that the run type and the whole-season window are the recipe's mapping, not facts of the plan, that the derived rotation was not read back, and that nothing was sown or planted

## Acceptance Criteria

- [ ] Every verdict names its rule, its fields with their sources and levels, and the missing data; a verdict resting on a caller fact says so
- [ ] A crop without a recorded `family_key` is `unknown` everywhere, and no family comes from recall or research
- [ ] Without `rotation_years`, a same-family repeat is `repeat — interval unknown`, never `conflict` and never `clear`
- [ ] A bed whose history is not established gives `unknown` wherever the comparison window reaches before the plan, never `clear`
- [ ] A catalog plant is attached to a bed only on exact `location_key` equality, and a partial or failed history read is reported, not read as no history
- [ ] An archived plant counts at its bed in every season up to the year of its `removed_on`, and in none after it; once removed by the day of the catalog read it occupies no planned season, is named in the slot, and is compared with the crops judged for that season unless the interval is 1 or a caller entry for that season replaces it, so a same-family crop never gets `clear` there
- [ ] An archived plant with an unknown planting season makes `unknown` only a verdict whose window reaches the year of its `removed_on` or an earlier season
- [ ] The plant listing counts as complete only when as many plants as `matched` were returned and `truncated` is `false`
- [ ] A recorded inspection gives `caution`, never `conflict`
- [ ] Demand order is a preference and never produces a conflict; no demand convention is built in
- [ ] A pin is always placed, and a pin that breaks a rule is listed under `CONFLICTS`
- [ ] Every placement has a rationale naming the groups not chosen, and every crop never placed is listed with its reasons
- [ ] Every crop is keyed `species_key/cultivar_key`
- [ ] The plan has the six blocks in order, and the apply contract lists one `PLACEMENT` line per crop of a selected or pinned group, names `crop-rotation-plan-apply` and names no tool
- [ ] `crop-rotation-plan-apply` records only placements the apply contract lists and the person named, refuses every other input, and calls each write with a dry run first
- [ ] `crop-rotation-plan-apply` has been run against a live garden, and the rotation Kamerplanter derives for a bed shows the crops it recorded
- [ ] Two runs over the same input blocks give the same plan facts on a fixed fixture, and the plan says what is not claimed
- [ ] The rotation skills and recipes call no state-changing tool
- [ ] Every claim about the tool surface cites a spec in this repository; a claim not re-measured says so
- [ ] The German and the English file have the same headings in the same order, the same number of requirement bullets and the same number of acceptance checkboxes

## Source

- [The Kamerplanter MCP server spec](../../mcp/kamerplanter-mcp-server/en.md) — the tool catalog with no family read tool, `get_plant_inspections` measured empty on a plant never inspected, `get_pest` measured without host-range fields, the write and setup tools, the planning writes measured on 2026-12-22 with the fields of `create_planting_run` and `create_location`, `removed_on` and the fields an archived plant keeps, measured on 2027-01-01, and tenancy
- [The species baseline process](../species-baseline-verification/en.md) — `family_key`, `nutrient_demand_level`, `green_manure_suitable` and `compatible_companions[]` observed present on two species on 2026-08-07, a missing key meaning not populated, and the three-source rule
- [The nutrient imbalance process](../nutrient-imbalance-detection/en.md) — `heavy_feeder` and `medium_feeder` as the recorded examples of `nutrient_demand_level`
- [The garden decision policy](../garden-decision-policy/en.md) — evidence levels, the recommendation output, and the garden context with beds and containers as having no source
- [The plant planning spec](../plant-planning-and-planting-calendar/en.md) — the run identifier whose prefix this plan joins on, and the rotation note it leaves unknown
- `recipes/plant-master-data-check.yaml` — `list_plants` measured with `matched: 9` against `total_in_tenant: 11`, the first evidence that archived plants exist
- [The recipe project pattern](../../goose/recipe-project-pattern/en.md)
- Issue nolte/kamerplanter-goose#47 — the rotation factors and the five criteria are taken from its body; nolte/kamerplanter-goose#68 — the apply half, with the observation that Kamerplanter derives a bed's rotation from the planting runs at that bed; nolte/kamerplanter-goose#46, #59 and #39 — the consumer, the apply half of plant planning, and the audit
- The audit for nolte/kamerplanter-goose#39 (2026-11-06) kept collection and planning as two skills, `rotation-history-collect` and `crop-rotation-planning`, between plant planning and bed layout in the planning chain

## Open Questions

- **Whether every species carries `family_key`, and the value set of `nutrient_demand_level`.** Both were observed on two species, and which of the two carried which field is not recorded. A plan full of `unknown` is the honest result until `get_species_info` on ten or more vegetable species says otherwise.
- **Whether archiving a plant can lose its location.** Of two archived plants measured, one has no `location_key`, and whether it ever had one is not established. A bed's catalog history can therefore miss a crop, so the caller's history stays primary. Archiving a plant that has a location, and reading it afterwards, would settle it.
- **Crops that stand longer than one season.** A mapped catalog plant counts in every season it stood (section C). A caller's entry names one season, so a perennial or a crop spanning two years counts only in the seasons the caller enters, and no `cycle_type` field exists to correct it.
- **Built-in family intervals.** None are built in. Researched intervals would need three independent sources each, at authoring time and not in a run, and would be an amendment to this spec.
- **The shape of `list_planting_runs`.** Planting runs stay context until their shape is recorded.
- **How `crop-rotation-plan-apply` behaves against a live garden.** `create_planting_run` and `create_location` exist since the 2026-12-22 measurement, by their schemas. The recipe has not been run: whether several whole-season reservations may stand in one bed, whether the server refuses a same-family repeat without `rotation_override_reason`, which permission `create_location` checks, and whether the derived rotation then shows the crops are unmeasured, as the server spec lists. No tool reads the rotation matrix over MCP, so the last one needs the app or the REST API.
- **How determinism is measured.** This spec defines the plan facts and requires them to be the same over the same input blocks. It is checked on a fixed fixture written out as text, repeated runs compared; that shows the property for that fixture and not for a live garden, and the number of runs needed to call it stable is not settled here.
