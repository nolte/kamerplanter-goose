# Garden Decision Policy

Status: draft
Portfolio-Scope: local

## Context

Every garden skill in this repository ends by telling a person what to do with a living plant, and each of them decides what to believe on its own. The nutrient process ranks five tiers of evidence, the pest process ranks five different ones, and the skills that read a photo or a care log carry the rest in prose. That works while each skill answers one question. It stops working when a recommendation has to combine questions — watering against a nutrient reading against a pest suspicion — because the tiers of one process cannot be compared to the tiers of another, and nothing says what wins when they disagree.

This spec states one policy for that: how evidence is ranked, which rules a recommendation may never break, what a recommendation must expose, and what a normalised view of a garden has to say about the fields it could not fill. It specifies the rules; the skills `decision-policy` and `garden-context` apply them, and the recipe `garden-context-check` reports what the second one found.

The policy exists because of three failure shapes that were each observed in a neighbouring spec. A symptom read from a photo is taken as the cause. A due reminder is taken as a need. A missing measurement is replaced by a plausible one. Each is cheap to commit and expensive to notice, because the output still reads as an answer.

Everything about the tool surface below comes from [the Kamerplanter MCP server spec](../../mcp/kamerplanter-mcp-server/en.md), last measured against the reference instance on 2026-08-16. **Nothing in this spec was re-measured against a live instance when it was written**: the `kamerplanter` MCP server was unreachable in the session that drafted it (`INVALID_CONFIG`). Tool names are therefore quoted from that spec; whether a name still exists, and what its response carries, is unestablished until a `tools/list` and a read-only call against a reachable instance say so. `get_location` is the exception: it was measured on 2027-01-01, as the server spec records.

Boundaries: [the nutrient imbalance process](../nutrient-imbalance-detection/en.md) and [the pest pressure process](../pest-pressure-assessment/en.md) own their own evidence ladders and the decisions made with them. This spec does not change either; it relates them to a common ranking and lists where they disagree. The audit that decides which artifact owns what, and whether any of them is renamed, merged or retired, is a separate piece of work tracked as nolte/kamerplanter-goose#39, and nothing here pre-empts it. [The recipe project pattern](../../goose/recipe-project-pattern/en.md) owns recipe mechanics and [the server spec](../../mcp/kamerplanter-mcp-server/en.md) owns transport, authentication and tenancy.

Readers: authors of garden skills and recipes in this repository, and anyone reviewing a recommendation one of them produced before acting on it.

## Goals

- Every recommendation names what it rests on, and the reader can tell a measured value from a catalogue default from general knowledge
- Evidence of a lower rank corroborates or contradicts evidence of a higher rank and never overrides it
- A missing input is reported as missing; the recommendation degrades in a stated way instead of filling the gap
- Confidence and uncertainty are part of the output, not a tone of voice
- A normalised garden context says which fields it holds and which it could not fill, with the reason

## Non-Goals

- Deciding any specific question — direction of a nutrient problem, tenability of a pest, a watering interval. Those are the processes that own them
- Applying a recommendation, confirming a task, or changing a record
- Renaming, merging, splitting or retiring any existing skill, recipe or spec — that is the audit tracked as nolte/kamerplanter-goose#39
- Specifying any tool the server catalog does not name. Where a field has no source in the measured catalog, this spec says so
- Replacing a laboratory analysis, a horticultural reference, or a person's judgement

## Requirements

### A. The evidence hierarchy

Evidence is ranked in eight levels, highest first. The rank travels with each claim into the output.

| Level | Evidence | Source in the measured catalog | Not established |
|-------|----------|-------------------------------|-----------------|
| 1 | A current measurement: a value with a recognisable unit, recorded for this plant, recent enough for the question | Diary entries carrying `measurements`: `list_diary_entries`, `get_diary_entry` | What "recent enough" means per question (see Open Questions). The `measurements` object has no fixed key set, so the key is normalised or refused, never assumed |
| 2 | A historical measurement of this plant, too old to describe now but still describing the plant | The same diary entries; `get_plant_diagnostics` (`feeding_events`, `ec_ph_trend`) | `get_plant_diagnostics` reaches back only `window_days` (default 14, at most 365); a reading outside the window is absent, not missing |
| 3 | A confirmed observation: something a person or a recorded process established about this plant | `get_plant_inspections` (IPM history), `get_plant_care_log` (`confirmed_at`, `interval_at_time_days`), diary entries of observation type | Whether a diary entry was confirmed by a person is not a field the server spec names |
| 4 | Kamerplanter species and cultivar data, the cultivar before the species | `get_cultivar`, `list_cultivars`, `get_species_info`, `get_species_lifecycle`, `get_species_phase_sequence`, `list_phase_definitions`, `get_plant_phase_status`, `get_plant_nutrient_plan` | `get_plant_phase_status` can answer `phase_state: unresolved`, which reads as a normal result and is not |
| 5 | Site data: what is known about where the plant stands | A plant's `site_key` and `location_key` from `list_plants` / `get_plant`; `list_plants_at_location`; `get_location`; `list_substrates` (with `tenant`, for the garden's own mixes); `list_hardiness_zones` | **No read tool for a site's own attributes is named in the measured catalog.** The keys identify a site; what the site is like is not measured. `get_location` returns a location's own area, orientation, light, irrigation and frost exposure, not the site's, and any of them can be empty (section D) |
| 6 | Weather | **No source measured.** The server catalog names no weather tool; the Home Assistant server publishes entity state through `GetLiveContext`, and whether any weather entity is exposed is unmeasured | Everything |
| 7 | A documented expert source: a cited reference, not the model's recollection | `search_plant_knowledge` is declared; measured on 2026-08-16 it answered `service.unavailable` because the knowledge base is an optional component not deployed on the reference instance. `search_glossary` returns the project's own definitions of terms, which is vocabulary, not evidence | Whether any instance deploys the knowledge base |
| 8 | General knowledge of the model that is not in any record | None, by definition | Always labelled as not from the record |

- **MUST** assign every claim in a recommendation to exactly one level and carry the level with the claim into the output, except an unconfirmed model reading of an image and a generic default of the server, both below
- **MUST NOT** give an unconfirmed model reading of an image a level: it is reported as a reading, which may corroborate or contradict a ranked claim and **MUST NOT** decide alone; when it meets level 8 knowledge, both are reported without ranking them. A reading confirmed by a person or by a recorded inspection is level 3. Placing an unconfirmed reading at level 3 would rank it above species data, which both existing ladders deny it (decided by the audit for nolte/kamerplanter-goose#39)
- **MUST NOT** give a level to a value the server fills in as a generic default, since it is no evidence about this garden: it is reported with its label, a claim that also rests on ranked items takes the level of those items, and the label is named as uncertainty
- **MUST NOT** let evidence of a lower level override evidence of a higher level; lower evidence corroborates or contradicts, and a contradiction is reported as such, not resolved silently in favour of the lower
- **MUST** label level 8 evidence as not from the record wherever it appears
- **MUST** prefer, within level 4, cultivar data over species data for the same attribute
- **MUST** give a claim that rests on several items the level of the weakest of them, and a derivation — a value computed from several items, such as the nutrient process's reconstructed supply — the level of its weakest input; inside the process that owns the derivation, that process's own tier stays authoritative (section E)
- **MUST NOT** treat a level for which the measured catalog names no source as available; the field is reported absent with the reason "no source measured"

### B. Core rules

- **MUST NOT** diagnose from a single symptom. A diagnosis cites at least one further piece of evidence that is not that symptom, or is labelled a suspicion
- **MUST NOT** recommend watering solely because a reminder is due. A due task is a request from the schedule; the recommendation additionally names the evidence about the plant's current state that supports it, or says there is none
- **MUST** prefer a measured value over general knowledge about the same quantity, and say so when it declines a measurement because it is stale
- **MUST** prefer cultivar-specific data over species defaults when both are present for the same attribute, and name which one it used
- **MUST**, where an environmental cause is among the candidates, name it and propose its correction before a treatment of the plant, and say why when it does not
- **MUST NOT** invent a measurement. A value that is not in the record is reported missing, together with the observation that would supply it

### C. The recommendation output

- **MUST** return, with every recommendation, an evidence list in which each entry carries its level, its source (tool or document), and when it was retrieved
- **MUST** return a confidence for the recommendation, and **MUST** derive it from the highest level that supports it rather than from the fluency of the text
- **MUST** return an uncertainty statement naming what would change the recommendation
- **MUST** return a missing-data list, naming each input the recommendation would have used and did not have
- **MUST**, where the process that owns the question proposes no action below a stated evidence tier, follow that process; this spec sets no threshold of its own
- **MUST NOT** express a recommendation as an instruction to a device or a write; a recommendation is a proposal to a person

### D. The garden context

A garden context is a normalised view of one garden. It is a value passed between steps, not a store.

| Field | Source in the measured catalog | Not established |
|-------|-------------------------------|-----------------|
| Site and location | `site_key`, `location_key` from `list_plants` / `get_plant`; `list_plants_at_location`; `get_location` for the attributes of one location | Attributes of the site itself: no read tool named |
| Beds and containers | No source measured | Whether a location is a bed or a container is not a field the server spec names |
| Crops and cultivars | `list_plants` (`species_key`), `get_species_info`, `list_cultivars`, `get_cultivar` | — |
| Planting runs | `list_planting_runs` | Takes `status`, `offset` and `limit` (default 25, 1–100); the shape of a returned run is not measured |
| Growth stage | `current_phase_key` from `list_plants`. Per plant, not at garden level: `get_plant_phase_status`, `get_plant_phase_history` | An `unresolved` phase state is an absent stage, not a normal one |
| Current measurements | None at garden level: `not collected`. Per plant: diary entries (`list_diary_entries`, `get_diary_entry`) | The key set of `measurements` |
| Historical observations | None at garden level: `not collected`. Per plant: `get_plant_inspections`, `list_diary_entries`, `get_plant_care_log` | — |
| Weather | No source measured | Everything |
| Soil and substrate | `substrate_key` from `list_plants`; `list_substrates` | — |
| Watering and fertilisation state | `get_due_care_tasks`, `list_tasks`. Per plant: `get_plant_care_log`, `get_plant_nutrient_plan` | Dose amounts: the care log records a confirmation, not a quantity |
| User goals and constraints | No source measured; may be supplied by the caller | Whether any instance stores goals |

- **MUST** report every field of the context as `present` or `absent`, and **MUST** give each `present` field its source tool and retrieval time
- **MUST** give each `absent` field the reason: "no source measured", `not collected` for a field whose source is read per plant, the typed refusal the server answered, or the empty result, and **MUST NOT** fill it with a default
- **MUST** treat an `area_m2` of 0.0 and a `frost_exposed` of `null` from `get_location` as the empty result they are ([the server spec](../../mcp/kamerplanter-mcp-server/en.md)): the attribute is `absent`, and **MUST NOT** be reported as an area of zero or as a place not exposed to frost; the same holds for any other empty attribute of a location; a `light_type` of `natural` and an `irrigation_system` of `manual` are not empty, but **MUST** be reported as possibly a server default, not as entered by a person
- **MUST** leave per-plant evidence to the per-plant collection: the garden context owns the garden-level fields, `plant-context-collect` the context of one plant, and `diary-measurements-read` the diary's measurements; the garden context **MUST NOT** re-collect them (decided by the audit for nolte/kamerplanter-goose#39)
- **MUST** resolve the garden explicitly before collecting anything, through `list_tenants` or a `tenant` input, per [the server spec](../../mcp/kamerplanter-mcp-server/en.md), and **MUST NOT** assume a key covers exactly one garden
- **MUST NOT** call any state-changing tool while collecting a context; the collection is read-only
- **SHOULD** report the list of absent fields as its own block, separate from the data, so a downstream step cannot read past it
- **MAY** accept a field from the caller — user goals, for example — and **MUST** then mark its source as the caller, not as a tool

### E. Relationship to the existing ladders

The ladders in [the nutrient process](../nutrient-imbalance-detection/en.md) and [the pest process](../pest-pressure-assessment/en.md) rank evidence for one question each. They remain authoritative for that question.

| Existing tier | Nutrient process | Pest process | Hierarchy level |
|---------------|------------------|--------------|-----------------|
| Measured value from a diary entry | Tier 1 | — | 1, or 2 when no longer current |
| Newest recorded inspection naming the organism, when it speaks for today | — | Tier 1 | 3 |
| Plan target against reconstructed supply | Tier 2 | — | The level of its weakest input (section A): at most 4, the plan target's level |
| Catalogue fields | — | Tier 2 | 4 |
| Care-log pattern | Tier 3 | — | 3 |
| Situation fit: category, phase, season, care history, enclosure | — | Tier 3 | 4 and 5, with care history at 3; an inspection or photo that no longer speaks for today at most 4 |
| Visible symptoms read from an image | Tier 4 | Tier 4 | No level: a reading (section A); level 3 once confirmed |
| Species demand level and phase expectation | Tier 5 | — | 4 |
| General knowledge of the taxon, labelled as not from the record | — | Tier 5 | 8 |

[The species baseline process](../species-baseline-verification/en.md) ranks sources for one question — whether the record itself is right — rather than evidence about a plant, and it decides with a confidence level, of which only *established* licenses a proposed correction. Read across:

| In the species baseline process | Hierarchy level |
|---------------------------------|-----------------|
| The recorded value under check (`get_species_info`, `get_cultivar`) | 4 |
| A cited source of rank 1 to 5 (institutes and extension services down to forums) | 7 |
| Wikipedia, AI-generated text, unattributed posts — never sufficient alone there | 8 |
| Confidence level (*established*, *probable*, *uncertain*, *unverifiable*) | No level: an agreement count over level 7 sources, and that process's action threshold |

- **MUST** keep a process's own ladder authoritative for the decisions that process owns, and **MUST NOT** re-rank its tiers using this hierarchy
- **MUST** use this hierarchy to compare evidence across processes, where two ladders would otherwise be compared by tier number
- **MUST** record, where this spec and a process ladder disagree, the disagreement as an Open Question and **MUST NOT** resolve it by editing the other spec
- **MUST NOT** move a process ladder into a shared skill: each ladder stays with the skill of the process that owns it, and this hierarchy only maps across them (decided by the audit for nolte/kamerplanter-goose#39)

## Acceptance Criteria

- [ ] A skill applying this policy returns, for every recommendation, an evidence list with level, source and retrieval time, a confidence, an uncertainty statement and a missing-data list
- [ ] No recommendation in a checked run rests on a single symptom, on a due reminder alone, or on a measurement that is not in the record
- [ ] A run follows the threshold of the process that owns its question, and this spec's output adds none
- [ ] A garden context lists every field of section D as present or absent; each absent field names its reason; no absent field holds a default
- [ ] Beds and containers, weather and user goals are reported absent with "no source measured" unless a tool named in the server spec supplies them, or the caller does
- [ ] The collection step calls no state-changing tool and resolves the tenant before reading anything
- [ ] No existing process ladder is changed by the work that implements this spec, and every disagreement between this hierarchy and a process ladder is listed under Open Questions
- [ ] Every claim about the tool surface cites the server spec; a claim not re-measured says so
- [ ] The German and the English file have the same headings in the same order, the same number of requirement bullets and the same number of acceptance checkboxes

## Source

- [the Kamerplanter MCP server spec](../../mcp/kamerplanter-mcp-server/en.md) — tool catalog, caveats and tenancy, measured against the reference instance on 2026-08-16
- [the nutrient imbalance process](../nutrient-imbalance-detection/en.md) — §"The evidence ladder"
- [the pest pressure process](../pest-pressure-assessment/en.md) — §"The evidence ladder"
- [the species baseline process](../species-baseline-verification/en.md) — §"The source hierarchy and the three-source rule", §"Confidence, and what each level licenses"
- [the recipe project pattern](../../goose/recipe-project-pattern/en.md)
- Issue nolte/kamerplanter-goose#40 — the eight levels and six rules are taken from its body; nolte/kamerplanter-goose#39 — the audit (2026-11-06) that decided where a photo reading sits and which artifact owns which context

## Open Questions

- **Whether three agreeing level 7 sources may correct level 4 data.** The species baseline process proposes a correction to the record when three independent cited sources agree (*established*); this hierarchy lets no lower level override a higher one. Inside that process its rule stays authoritative (section E), and it proposes a correction rather than applying one. Open: whether a recommendation in another process may rely on an *established* finding before the record is corrected, or must keep the recorded level 4 value until it is.
- **Whether the ranking is global or per question.** The existing ladders order evidence for one question and let a species prior be the lowest tier; this hierarchy places species data above site data and weather. For a question where weather decides — a frost, a heat spike — a global order may be the wrong one. Open because no process in this repository has yet needed both orders at once.
- **Whether a common action threshold is needed.** The nutrient process proposes no dosage change when its best evidence is its tier 3 or lower, and the pest process proposes a treatment only when the identification rests on its tier 1, or on its tier 4 plus an uncontradicted tier 2; these are thresholds on two different ladders, and this spec sets none. Open because a threshold stated on the hierarchy would have to be reconciled with both, and the mapping in section E is by reading, not by running a case through both.
- **What "recent enough" means for level 1.** The nutrient process says "when recent enough" without a threshold; no process states one per quantity. Open because the threshold depends on how fast the quantity moves (a soil moisture reading and an EC reading do not age alike) and no measured source of that exists in the record.
- **Whether a live instance offers sources this spec marks "no source measured".** Nobody has run a `tools/list` against a reachable instance for bed, container, weather or goal tools; the server was unreachable when this spec was written. The fields stay absent until a measurement says otherwise, and finding a tool moves the field, not the contract.
- **Whether the knowledge base is deployable.** `search_plant_knowledge` is declared and was measured unavailable; level 7 has no working source on the measured instance. Open because it is an optional component and nothing in the record says whether the operator intends to deploy it.
