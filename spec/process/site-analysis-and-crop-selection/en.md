# Site Analysis and Crop Selection

Status: draft
Portfolio-Scope: local

## Context

Choosing what to grow comes before every care question this repository answers, and it is the choice most likely to be made from a plausible-sounding default. A crop is "suitable" for a site only against facts about the site, and most of the facts a grower reaches for first — how much light the bed gets, how much room there is, whether water is on hand — are the ones the Kamerplanter catalog does not hold. A process that fills those from general knowledge produces a confident list of candidates that rests on nothing the garden told it.

This spec specifies two steps. Site analysis turns what is known about a site into a profile that says, parameter by parameter, what is known, what is unknown, and where each value came from. Crop selection judges candidate species and cultivars against that profile and against the grower's goals, and returns for each candidate a verdict with its reasons and the constraints it failed. Both state unknown as unknown. A parameter nobody supplied is never met and never failed: it leaves the constraint it feeds undetermined.

Everything about the tool surface below is quoted from [the Kamerplanter MCP server spec](../../mcp/kamerplanter-mcp-server/en.md) and from [the species baseline process](../species-baseline-verification/en.md), whose measurements were taken against the reference instance on 2026-08-07. **Nothing here was re-measured when this spec was written**: the `kamerplanter` MCP server was unreachable in the session that drafted it (`INVALID_CONFIG`). A tool name or a field name is quoted from those specs; whether it still exists, and what a response carries beyond what they record, is unestablished until a `tools/list` and a read-only call against a reachable instance say so. The exceptions were measured on 2027-01-01, as the server spec records: `get_location`, `list_hardiness_zones`, and what `query`, `year` and `site_key` do in `get_sowing_calendar`.

Boundaries: [the garden decision policy](../garden-decision-policy/en.md) owns how evidence is ranked, which rules a recommendation may not break and what it must expose; this spec applies them and does not restate them. The same spec's garden context owns the field names for what a garden holds, and `plant-context-collect` owns the context of one plant. Crop-rotation planning is specified in [the crop rotation planning spec](../crop-rotation-planning/en.md) (nolte/kamerplanter-goose#47), and the planting plan that consumes this spec's output is tracked as nolte/kamerplanter-goose#42; neither is specified here. The audit that decides which artifact owns what is tracked as nolte/kamerplanter-goose#39 and nothing here pre-empts it. [The recipe project pattern](../../goose/recipe-project-pattern/en.md) owns recipe mechanics and [the server spec](../../mcp/kamerplanter-mcp-server/en.md) owns transport, authentication and tenancy.

Readers: authors of garden skills and recipes in this repository, the author of the planting plan that consumes the candidate list, and anyone reviewing a crop recommendation before acting on it.

## Goals

- A site profile states, for every parameter, whether it is known or unknown, its value, and its source
- A parameter that is unknown stays unknown: it is never counted as met and never as failed
- Every candidate carries a verdict, the reasons for it, and the hard constraints it failed, each with its source and evidence level
- Hard constraints and preferences are kept apart, so a preference can never reject a crop and a failed hard constraint can never be traded off
- Cultivar data is used when present and species data otherwise, and the record says which
- The result can be consumed by the planting plan without re-deriving anything

## Non-Goals

- Planning when and where to plant, bed layouts, succession or crop rotation — nolte/kamerplanter-goose#42 and [crop rotation planning](../crop-rotation-planning/en.md)
- Judging a single plant's health, nutrition or pests — those are the processes that own them
- Writing any record, creating a site, or assigning a plan
- Supplying site facts the catalog does not hold. Where there is no source, the caller supplies the value or it stays unknown
- Inferring light, area or water from a site's name or type
- Replacing a grower's judgement about their own site

## Requirements

### A. The site profile

The profile has seven parameters. Each is reported `known` or `unknown`; a `known` parameter carries its value, its source (a tool, or `caller`), its retrieval time and its evidence level per [the garden decision policy](../garden-decision-policy/en.md), or none for a generic default.

| Parameter | Source in the measured catalog | Not established |
|-----------|--------------------------------|-----------------|
| Light and exposure | **No source measured for a site.** `get_location` carries `orientation`, `light_type` and `frost_exposed` of one location | Everything; the caller may supply it |
| Available area and container volume | **No source measured for a site.** `get_location` carries the `area_m2` of one location, where 0.0 is no value ([the garden decision policy](../garden-decision-policy/en.md) §D); no volume field is named | Everything; the caller may supply it |
| Soil and substrate | `list_substrates`, with `ph_base`, `ec_base_ms`, `buffer_capacity` and `cec_meq_per_100g` per [the nutrient process](../nutrient-imbalance-detection/en.md); a plant's `substrate_key` from `list_plants` | Which substrate a bed or container holds: only a plant carries the key |
| Climate and local season | `get_sowing_calendar` with a `query` and the garden's `site_key` returns `last_frost_date`, `first_frost_date` and `eisheilige_date`; without the `site_key`, and with it where the site stores no date, `last_frost_date` and `eisheilige_date` hold generic defaults ([the server spec](../../mcp/kamerplanter-mcp-server/en.md)). `list_hardiness_zones` lists zones | Which zone the garden is in: no field says so |
| Water availability | **No source measured for a site.** `get_location` carries the `irrigation_system` of one location | Everything; the caller may supply it |
| Environmental constraints | **No source measured** as a field; supplied by the caller as free text | Everything |
| Existing observations and measurements | The garden context's fields for current measurements and historical observations, collected per plant | Not collected at garden level |

- **MUST** report each of the seven parameters in every profile, in this order, as `known` or `unknown`, and **MUST NOT** omit a parameter that is unknown
- **MUST** accept light and exposure, area or container volume, water availability and environmental constraints from the caller, and **MUST** mark their source `caller` and not as a tool
- **MUST NOT** derive light, area, volume or water availability from a site's name, a location's name, or the type of a site
- **MUST** report the garden's hardiness zone as unknown unless the caller supplies it, since no tool is named that says which zone the garden is in
- **MUST** call `get_sowing_calendar` only with a `query` that narrows it, because the server refuses an unnarrowed call, **MUST** narrow by a species name, reading the name first when only a key is given, since a key as `query` finds nothing and raises no error, **MUST** pass the planned season as `year` when the caller has one, and **MUST** report a refusal or an empty result as the reason a climate value is unknown
- **MUST** pass the garden's `site_key` to `get_sowing_calendar` when one is known, from the caller or from the garden context, and **MUST** name the site; when none is known, or the garden context names several and the caller chose none, **MUST** make the call without one and **MUST NOT** pick one
- **MUST** judge each returned frost date on its own, by what [the server spec](../../mcp/kamerplanter-mcp-server/en.md) records, and the first case that fits decides: (1) read without a `site_key`, or marked by the response as filled (`last_frost_source: default`, `eisheilige_assumed: true`): labelled `generic default, not the garden's`, with no evidence level; (2) the response lacks that marking field, and the `last_frost_date` is 05-01 or the `eisheilige_date` 05-15: labelled `possibly a server default`, with the level of site data, and named as uncertainty; (3) every other date, a 05-01 or 05-15 that the response does not mark as filled included: the garden's, without a label. A `null` is a missing date and gets no label
- **MUST** carry the label with the value wherever it is used and **MUST NOT** call a labelled date the garden's; **MUST** list under missing data what a labelled date lacks: the `site_key` when none was passed, the site's own date when the response marks the date as filled, or that it is not known whether the site stores the date; and **MUST NOT** call any of these dates observed or measured in the garden, since a stored one can be the typical date of its hardiness zone
- **SHOULD** point to the garden context for existing observations and measurements, and **MUST NOT** restate them

### B. The candidate pool

- **MUST** take the pool from the caller when the caller names species or cultivars
- **MAY**, when the caller names none, read one bounded page of `list_species`, which was measured returning 210 species on 2026-08-07 and takes `limit`, `offset` and `tenant`, and **MUST** then report the pool as a sample with its size and say that the rest was not considered
- **MUST NOT** report a pool read this way as the catalog or as the full set of options

### C. Hard constraints and preferences

Constraints are of two classes, and a candidate is judged against each class separately.

| Constraint | Class | Fields | What it does not cover |
|------------|-------|--------|------------------------|
| Frost sensitivity against the garden's frost dates | Hard, where both are known | `frost_sensitivity` on the species; frost dates from `get_sowing_calendar` | The value set of `frost_sensitivity` is not recorded beyond `hardy` and `sensitive`, so the constraint is formed only where a value reads unambiguously; otherwise it is undetermined |
| Hardiness zone against the garden's zone | Hard, where both are known | `hardiness_zones[]` on the species; the zone supplied by the caller | The garden's zone has no catalog source |
| Sowing and harvest timing against the grower's harvest window | Preference | `direct_sow_months[]`, `harvest_months[]`, `bloom_months[]`, `sowing_indoor_weeks_before_last_frost`, and the right entry of `growing_periods[]` | The top-level months are the union across periods, so a period must be chosen first |
| Days to maturity against the frost-free span | Preference | the cultivar's `days_to_maturity`; frost dates | What `days_to_maturity` counts from, sowing or transplant, is not recorded |
| Companion fit | Preference | `compatible_companions[]` with its `score` | The field lists compatible companions: its absence for a pair is not an incompatibility |
| The grower's goals | Preference | caller input | — |
| Light, shade, waterlogging and soil pH | **No constraint can be formed** | `shade_tolerance`, `waterlogging_tolerance` and `soil_ph_preference` were measured absent on both species probed on 2026-08-07 | Whether other species carry them is not established; two of 210 were probed |

- **MUST** keep hard constraints and preferences as two separate lists in every candidate record
- **MUST** reject a candidate on a failed hard constraint, **MUST** list that constraint with its source and evidence level, and **MUST NOT** weigh it against a preference
- **MUST NOT** reject a candidate on a preference; a preference ranks and is reported met, unmet or unknown
- **MUST NOT** form a hard constraint from a field that was not observed present, and **MUST** report a constraint whose species or site side is missing as undetermined
- **MUST** compare frost by the garden's frost bound, its `eisheilige_date` or else its `last_frost_date`, and **MUST** repeat in the constraint the label that date carries: a hardy crop meets the constraint; a sensitive one meets it when a growing period has a harvest month that ends after the bound and, where the first frost is known, begins before it, and fails it when none has
- **MUST** compare the hardiness zone only for a crop that has to stand over winter and only when the caller gave a zone, **MUST** report it otherwise as `not checked` with the reason, and **MUST** let it fail only when the garden's zone is colder than every zone listed for the species; when the record does not show whether the crop stands over winter, a colder zone **MUST** be `undetermined` instead; these comparison rules are this repository's own, without a source
- **MUST NOT** treat the absence of a companion entry, or of any list, as evidence of incompatibility or compatibility
- **MUST** select the applicable entry of `growing_periods[]` before comparing timing, and **MUST** say which entry was used

### D. Suitability and the verdict

- **MUST** give each constraint one of `met`, `failed` or `undetermined`; an unknown site parameter or an absent species field makes the constraint `undetermined`, never `met` and never `failed`; the zone alone may also be `not checked` (section C)
- **MUST** give each candidate one verdict: `rejected` when at least one hard constraint failed, `eligible` when at least one hard constraint is met and none is failed or undetermined, a zone that was `not checked` blocking nothing, and `undetermined` otherwise
- **MUST NOT** return `eligible` for a candidate with an undetermined hard constraint
- **MUST** return the reasons for the verdict in words a grower can check, each tied to a field and its value

### E. The candidate record

- **MUST** return, per candidate: the species key, the cultivar key or none, the verdict, the reasons, the failed hard constraints with source and evidence level, the undetermined constraints with what is missing, the constraints not checked with the reason, and each preference as met, unmet or unknown with its source
- **MUST** use the cultivar's value when the cultivar carries the attribute and the species value otherwise, and **MUST** record, per attribute used, which of the two it was
- **MUST** return a confidence derived from the highest evidence level that supports the verdict, an uncertainty statement and a missing-data list, per [the garden decision policy](../garden-decision-policy/en.md)
- **MUST NOT** state a confidence for a verdict that rests on a caller-supplied site fact without saying so

### F. The output for the planting plan

The result has three blocks: the site profile (section A, seven parameters), the pool (its source, `caller` or `sample`, and its size), and the candidate records (section E). The planting plan reads, per candidate, `species_key`, `cultivar_key`, `verdict`, `failed_hard_constraints`, the preferences, the attribute origins and the confidence.

- **MUST** return the three blocks in this order and with these names, so that a consumer does not re-derive them
- **MUST NOT** return a field the skill did not read, and **MUST** list an unread field as absent with its reason

## Acceptance Criteria

- [ ] A site profile lists all seven parameters; each is known or unknown, with value, source and retrieval time when known
- [ ] Light and exposure, area or volume, water availability and environmental constraints are known only when the caller supplied them, and are marked `caller`
- [ ] The garden's hardiness zone is unknown unless the caller supplied it
- [ ] Frost dates are read with the garden's `site_key` when one is known, and each date is the garden's, `generic default, not the garden's` or `possibly a server default` by the cases of section A; a label stands in the profile and in every constraint that rests on the date, and the missing data names what the labelled date lacks
- [ ] A candidate is not held back because no hardiness zone was given, and the report names the check as not made
- [ ] No candidate is rejected on a preference, and no candidate with an undetermined hard constraint is eligible
- [ ] Every rejected candidate lists the failed hard constraint with its source and evidence level
- [ ] Each candidate record names, per attribute used, whether the cultivar or the species supplied it
- [ ] A pool read from `list_species` is reported as a sample with its size
- [ ] No hard constraint is formed from light, shade, waterlogging or soil pH
- [ ] The three output blocks appear in order with the stated names
- [ ] Every claim about the tool surface cites a spec in this repository; a claim not re-measured says so
- [ ] The German and the English file have the same headings in the same order, the same number of requirement bullets and the same number of acceptance checkboxes

## Source

- [The Kamerplanter MCP server spec](../../mcp/kamerplanter-mcp-server/en.md) — the tool catalog, the refusal of an unnarrowed `get_sowing_calendar`, its `site_key`, `year` and `query`, the fields of `get_location` and `list_hardiness_zones`, and tenancy
- [The species baseline process](../species-baseline-verification/en.md) — the species fields observed present and absent, `list_species` (210 species), and `get_sowing_calendar` with `query` returning frost dates, all measured against the reference instance on 2026-08-07
- [The nutrient imbalance process](../nutrient-imbalance-detection/en.md) — the substrate fields
- [The garden decision policy](../garden-decision-policy/en.md) — evidence levels, the recommendation output and the garden context
- [The recipe project pattern](../../goose/recipe-project-pattern/en.md)
- Issue nolte/kamerplanter-goose#41 — the scope lists and the five criteria are taken from its body; nolte/kamerplanter-goose#42, #47 and #39 — the consumer, the rotation work and the audit
- The audit for nolte/kamerplanter-goose#39 (2026-11-06) kept site analysis and the garden context as two artifacts: `garden-context` collects, `site-analysis` interprets and requires its block

## Open Questions

- **What each `frost_sensitivity` value means.** The field is recorded as present; its value set is not. A hard constraint built on it cannot be stated more precisely than the reader can interpret the value. Open because nobody has listed the values, and settling it needs a read of several species on a reachable instance.
- **Which zone the garden is in.** `list_hardiness_zones` lists zones and no recorded field says which one belongs to the garden. Until a tool or a field says so, the zone comes from the caller.
- **Whether other species carry light, shade, waterlogging or soil pH fields.** Two species were probed on 2026-08-07 and none carried them. Open because 208 of 210 were not read; if some carry them, constraints become formable for those species and the table in section C changes.
- **What `days_to_maturity` counts from.** Sowing and transplant give different spans against the frost dates. Open because no spec records the start point.
- **Whether the profile should take a location's own values.** `get_location` can fill light, area and irrigation for one location, but the profile describes a site, and three of four measured locations held no area and three of four no frost exposure. Until it is decided, those parameters come from the caller.
- **Whether `list_species` should be read to its end for the pool.** It can be paged with `limit` and `offset` but not filtered by name. A name the caller gives is looked up through all pages; the pool without names stays one bounded page and a sample, because judging candidates is what costs, not listing them.
- **How rotation constraints will be fed into crop selection.** [Crop rotation planning](../crop-rotation-planning/en.md) judges families per bed and season after selection and feeds nothing back into a verdict here, so rotation is unknown in crop selection and `compatible_companions` is read only as a preference. Whether a rotation verdict should ever narrow the candidate list is open.
