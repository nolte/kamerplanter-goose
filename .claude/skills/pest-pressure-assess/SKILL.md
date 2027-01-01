---
name: pest-pressure-assess
description: "Judges whether a suspected pest or disease on a Kamerplanter plant is biologically tenable, by testing the candidate's recorded biology against the plant, the medium, the season and the enclosure rather than against the symptom. Use when a recipe must confirm or reject a pest suspicion, decide whether a control measure is warranted, check a treatment's safety interval before a harvest, or answer what is eating a plant. Refuses to name a control when the identification cannot be established, and states which checks the record could not support."
---

# Assess pest pressure

Decides **tenability** before treatment. A catalogue of a few dozen pests always returns the closest match to a described symptom, and the closest match is right often enough that a wrong one reads as plausible — then selects a treatment, wastes a beneficial release, or breaks a pre-harvest interval.

The plant's context must already be established by `plant-context-collect`. This skill never reads photos and never writes. Tools are on the `kamerplanter` MCP server as `mcp__kamerplanter__<tool>`, all read-only.

## Evidence ladder

Rank every claim by what it rests on. A lower tier corroborates or contradicts a higher one; it never overrides it. The tier travels with the claim into the output.

| Tier | Evidence | Weight |
|------|----------|--------|
| 1 | A recorded inspection naming the organism, with pressure level and findings | Establishes presence on its own |
| 2 | Catalogue fields — `pest_type`, `lifecycle_days`, `optimal_temp_*`, `damage_symptoms`, or a disease's `environmental_triggers` | Confirms or falsifies a candidate; never establishes presence |
| 3 | Situation fit — species `plant_category`, phase, season, care history, enclosure | Narrows the candidate set, never selects from it |
| 4 | Visible symptoms from a photo | Localises and stages. Establishes presence only for an organism visible as itself, never for one inferred from its damage |
| 5 | General knowledge of the taxon not in the record | Reasoning aid only. **Always labelled "not recorded"** |

**Propose a treatment only on tier 1, or on tier 4 plus an uncontradicted tier 2.** Below that the deliverable is the observation that would resolve it — usually a named monitoring method, not another photo.

## What the record does not carry

Measured 2026-08-07. Read this before writing a finding, because these are the fields a plausible answer gets invented from:

`mcp__kamerplanter__get_pest` carries **no** `optimal_humidity_min`/`max`, **no** `host_plants`, **no** `prevention_tips`, **no** `monitoring_hints`, **no** `affected_plant_parts`, no severity or detection-difficulty rating, and no GBIF key. Any claim about humidity ecology, host range, or monitoring method is therefore tier 5 and must say so.

The single most useful check in classic IPM practice — spider mites are favoured by *dry* air, so raising humidity is a control — **cannot be made against this record**. State it as taxon knowledge or leave it out.

`mcp__kamerplanter__get_disease` is the better-equipped half: it carries `environmental_triggers[]` (`low_humidity`, `high_humidity`, `poor_air_circulation`, `condensation`, `drought_stress`, …), `incubation_period_days`, `pathogen_type`, and `affected_plant_parts[]`. For a disease the moisture argument is tier 2. Say which of the two you are in.

## Procedure

### 1. Read the plant's own history

Call `mcp__kamerplanter__get_plant_inspections` with the `plant_key`.

Measured on a plant never inspected it returns `count: 0` and an empty `items`. **An empty history means nobody looked, not that nothing is there.** Report it as "not inspected" — never as absence of pressure, and never as a reason to lower a suspicion.

### 2. Resolve the candidate against the catalogue

Never from memory. Search with `mcp__kamerplanter__list_pests` or `mcp__kamerplanter__list_diseases` using a `query` drawn from the observed symptom, then read the full record with `mcp__kamerplanter__get_pest` or `mcp__kamerplanter__get_disease`.

Name the tool you read in the output. A candidate that does not appear in either catalogue is reported as outside the catalogue, not approximated to the nearest entry.

### 3. Run the falsification tests, in order

Each can only reject. A candidate surviving all four is **not contradicted** — a weaker statement than *identified*, and the two must not be blurred.

**3a — Feeding mode against damage signature.** The sharpest test and the one that catches the most confident errors:

| Feeding mode | Organisms | Signature | Excluded |
|--------------|-----------|-----------|----------|
| Phloem-sucking with honeydew | aphids, whitefly, scale, mealybug | sticky honeydew, sooty mould, curled shoot tips, visible colonies | — |
| Cell-sucking without honeydew | spider mites, thrips | stippling, silvering, bronzing, webbing (mites), black frass specks (thrips) | **Honeydew. Mites or thrips paired with honeydew is wrong** |
| Chewing | caterpillars, flea beetles, beetles, slugs | hole and margin feeding, frass, slime trails | Sucking damage of any kind |
| Root and substrate | fungus gnat larvae, nematodes | wilting, root damage; above ground non-specific | A specific above-ground signature |

**3b — Taxon against `pest_type`.** Mites and spiders are `arachnid`, insects `insect`, slugs `gastropod`, roundworms `nematode`, vertebrates `mammal`. A spider mite recorded as `insect` is a catalogue defect: report it, do not correct it, and do not let it change the identification.

A family- or superfamily-rank `scientific_name` (`Aphididae`, `Sciaridae`, `Coccoidea`) is deliberate, not an error, as long as `common_name` and `pest_type` stay consistent with the rank.

**3c — Development against the temperature window.** `lifecycle_days` is a generation time at the recorded optimum. An infestation that escalated in a week is inconsistent with a candidate whose generation takes a month, at any temperature. This resolves orders of magnitude only — do not do arithmetic on a single reading. Where the site sits far outside `optimal_temp_min`–`optimal_temp_max`, development is slower than the record implies and rapid escalation makes the candidate *less* likely.

**3d — Situation.** Whether the organism can be where the plant is. A greenhouse whitefly on an indoor foliage plant is ordinary; a slug on a windowsill is not. For pests this test runs on tier 5, because host range and humidity ecology are absent; for diseases it runs on tier 2 via `environmental_triggers`. Say which.

### 4. Check the control side

**Beneficials.** `beneficials[].preys_on` states what each natural enemy actually takes. Check the listed enemy against the identified pest rather than trusting the association, and quote the value that matched.

**A value matches** when it names the pest itself or a group the pest belongs to, as a slug, a scientific name, a common name, a genus or a family; one matching value is enough. The values are catalogue slugs (`spider_mite`, `aphid`), so never expect the scientific name there: `spider_mite` and `Tetranychidae` both match `Tetranychus urticae`. A value naming another species does not match, even one of the same group (`thrips_frankliniella` for `Echinothrips americanus`), nor does one narrower than the pest as recorded, nor one whose meaning is not plain. An entry that has values of which none matches is a finding against the catalogue. A `preys_on` that is null, empty or absent is reported as "prey not recorded", and the enemy is not recommended. This check applies to `beneficials[]` only: a release listed in `treatments[]` is a treatment, has no `preys_on`, and gets the checks below.

The first entry is not to be presented as the specialist: the server sorts by the number of `preys_on` values, then by name, and measured, the list for `Tetranychus urticae` opens with lacewings and closes with predatory mites. When `scientific_name` is a family or another group, say that the entry names no species to release; a release in `treatments[]` may name one. An empty `beneficials[]` is a gap in the catalogue, not evidence that the pest has no natural enemy.

Enclosed and open settings differ in kind: under glass or in a tent beneficials are *introduced* deliberately; outdoors they are *encouraged and conserved*, and a release recommendation is usually the wrong shape of advice.

**A release needs a setting**, whether it is listed in `beneficials[]` or in `treatments[]` with `application_method: release`. An enclosed setting, stated by the caller or read from a site type or location that names an enclosure, meets the rule. Otherwise only an entry that itself names one of these organisms meets it:

| The entry itself names | open setting | setting not known |
|---|---|---|
| *Trichogramma*, any species | met | met |
| *Chrysoperla carnea* or *Adalia bipunctata* | met, as larvae only | met; outdoors as larvae only |
| anything else, a family or group included (`Chrysopidae`, `Coccinellidae`, `Phytoseiidae`) | not met | not met |

Where the rule is not met, do not recommend the release: report it with "open setting" or "setting not known", because released enemies can disperse and native species should be used outdoors, never because it would not work there. An exception settles the setting and not the effect. Where one of the two limited to larvae is recommended by exception, say that the person should order larvae, not eggs or adults.

**Treatments.** `treatment_type` and `application_method` place a measure in the IPM hierarchy — cultural and physical, then biological, then chemical. Opening with a chemical without stating why the earlier tiers are exhausted is incomplete regardless of efficacy. This skill does not assess the environmental side: beside the recommended measures, say that an environmental cause is checked and corrected first.

`safety_interval_days` is the pre-harvest Karenz. Check it unless the species record says `allows_harvest: false`:

- An interval that exceeds the time remaining to harvest excludes the treatment — and saying so *is* the recommendation.
- An interval that is not recorded, or a time to harvest that is not known, gives **"interval cannot be checked"**: name the treatment with what is missing, and do not recommend it. A missing interval is never read as zero.
- **An interval recorded as 0** passes without a time to harvest when `application_method` is `release` or `cultural` as read: say "0 days recorded, method release" or "0 days recorded, method cultural". Never write that no product is applied when the name names a substance (dabbing with spirit); name that as uncertainty. A spray, drench, granule or any other method, or one that is not recorded, gets no such exception.
- A missing `allows_harvest` (`null`, absent, or the species read failed) is handled like true and named as missing. It is never read as false: an edible plant may be behind it.

The time to harvest is the caller's planned harvest date minus the caller's assessment date. Without both it is not known: never estimate it from `harvest_months` or from today's date.

Read `mcp__kamerplanter__get_treatment` when the nested summary is not enough.

Never offer two measures sharing an `active_ingredient` as alternatives; that selects for resistance. Where `active_ingredient` is `null` the mode of action is unknown from the record and the rotation claim cannot be made. Contraindications between treatments are **not recorded** — the classic broad-spectrum-after-release conflict is tier 5.

### 5. Report

State the candidate, the tier supporting it, which tests it survived, and **which could not be run because the record is silent**, by name. List a treatment that is excluded, or whose interval cannot be checked, and a release whose setting rule is not met, apart from the recommended ones, with the reason and what is missing. Name a missing `allows_harvest` for every treatment, also a recommended one. Rank findings by consequence: a claim that would cause a wrong or harmful measure above one merely incomplete, above a refinement.

A catalogue defect found along the way is reported as a finding against the catalogue and directed at `nolte/kamerplanter` — never corrected here.

## Hard rules

- **Never** call a tool that changes state. Forbidden by name: `mcp__kamerplanter__confirm_care_task`, `mcp__kamerplanter__add_plant_diary_entry`, `mcp__kamerplanter__archive_plant`, `mcp__kamerplanter__set_plant_location`, `mcp__kamerplanter__create_site`, `mcp__kamerplanter__claim_diary_analysis`, `mcp__kamerplanter__submit_diary_analysis`, `mcp__kamerplanter__transition_plant_phase`, `mcp__kamerplanter__assign_species_phase_sequence`, `mcp__kamerplanter__assign_nutrient_plan`, `mcp__kamerplanter__record_feeding_event`, `mcp__kamerplanter__create_inspection`, `mcp__kamerplanter__clone_nutrient_plan`, `mcp__kamerplanter__set_nutrient_plan_phase_targets`, `mcp__kamerplanter__create_substrate_mix`, `mcp__kamerplanter__set_plant_substrate`, `mcp__kamerplanter__create_location`, `mcp__kamerplanter__create_plant`, `mcp__kamerplanter__create_planting_run`, `mcp__kamerplanter__create_succession_plan`, `mcp__kamerplanter__generate_succession_runs`.
- **Never** state a pest's humidity preference, host range, or monitoring method as recorded. Those fields do not exist on `get_pest`.
- **Never** report an empty inspection history as absence of pressure.
- **Never** write *identified* where the evidence supports *not contradicted*.
- **Never** recommend a treatment whose `safety_interval_days` exceeds the time to harvest or cannot be checked against it, unless `allows_harvest` is false as read or a recorded 0 meets an `application_method` of `release` or `cultural`, and **never** read a missing `allows_harvest` as false.
- **Never** recommend a release from either list in an open or unknown setting, unless the entry itself names an organism of the setting table.
- **Never** correct a catalogue defect in place; report it.
- When a symptom fits a nutrient explanation equally well, hand it to `nutrient-imbalance-assess` rather than deciding between them here.
- Report an absent tool as an explicit step result naming the tool. Never substitute another.

Governed by `spec/process/pest-pressure-assessment/en.md`.

## Gotchas

- This skill reads and judges, and `create_inspection` is the write an IPM path would reach for first — which is why it is named rather than left to a category.
