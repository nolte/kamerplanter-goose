# Pest Pressure Assessment

Status: draft
Portfolio-Scope: local

## Context

Naming a pest is not diagnosing one. A catalogue of a few dozen pests will always return the closest match to a described symptom, and the closest match is right often enough that a wrong one reads as plausible. The cost of the wrong name is not academic: it selects a treatment. Recommending a predatory mite against thrips that turn out to be aphids wastes a release; recommending a broad-spectrum insecticide alongside a beneficial neutralises the beneficial; recommending anything at all within the safety interval of a crop about to be harvested is a food-safety error, not a gardening one.

**What separates a real identification from a plausible one is rarely the symptom. It is whether the organism's biology fits the plant, the medium, the season, and the enclosure it is supposed to be living in.** That check is mechanical where the record supports it — a mite recorded as `pest_type: insect` is wrong regardless of how well its symptoms match — and impossible where the record is silent.

This spec exists because the record is silent in specific, knowable places. Measured, `get_pest` carries a temperature optimum and a generation time but **no humidity range, no host-plant list, no prevention or monitoring guidance, and no severity rating**. The most valuable single check in the source procedure this process inherits — that spider mites are favoured by *dry* air, so raising humidity is a control and not an aggravation — cannot be made against the record at all. `get_disease` does carry `environmental_triggers`, so the same reasoning holds for diseases and not for pests. A process that does not know where its data stops will fill those gaps from the model's own knowledge and present the result in the same voice as a recorded fact.

It is the counterpart to [plant health image analysis](../plant-health-image-analysis/en.md), not a part of it, and it composes with it the same way [nutrient imbalance detection](../nutrient-imbalance-detection/en.md) does. There, a pest reading is one possible finding among deficiency, disease, and drought, and the image is the primary evidence. Here, the pest question is the whole subject, the inspection history and the catalogue are the primary evidence, and the image corroborates or contradicts.

Everything marked *measured* was read from the reference instance on 2026-08-07, unless it names another date.

Readers: authors of pest-related recipes in this repository, and anyone reviewing a control measure one proposes before acting on it.

## Goals

- An identification is accepted only when the organism's recorded biology fits the plant and its situation, never on symptom resemblance alone
- Every claim names whether it came from the record or from general knowledge of the taxon, because the two are not equally checkable
- A control measure is proposed only when the identification carries enough evidence to select one, and the refusal names what would resolve it
- The distinction between sucking, rasping, and chewing damage is applied as a falsification test, since it contradicts more wrong identifications than any other single check
- The safety interval of any named treatment is stated against the plant's harvest situation
- Where the record cannot answer — humidity ecology, host range, monitoring method — the process says so instead of answering anyway

## Non-Goals

- Applying a treatment, confirming a care task, or recording an inspection; this process reads and judges
- Replacing a laboratory determination or a microscope; it reasons over the record Kamerplanter holds plus what is visible
- Authoring the pest, disease, or treatment catalog — that is the backend's, and correcting it belongs in `nolte/kamerplanter`
- Diagnosing nutrient disorders or drought, except to exclude them as competing explanations — that is [nutrient imbalance detection](../nutrient-imbalance-detection/en.md)
- Reading images; a suspicion arrives from [plant health image analysis](../plant-health-image-analysis/en.md) or from a diary entry
- Recipe mechanics and MCP transport, auth, and tenancy — specified in [the recipe project pattern](../../goose/recipe-project-pattern/en.md) and [the server spec](../../mcp/kamerplanter-mcp-server/en.md)

## Measured baseline

### The plant's own history

`get_plant_inspections` returns a plant's IPM inspection history — pressure level, findings, symptoms. Measured on a plant never inspected it answers `count: 0` with an empty `items` array and a plain-text summary saying so. **An empty history is the ordinary case**, not an error and not evidence of absence; it means only that nobody looked, or that nobody recorded looking.

### The catalogue, and where it stops

Measured on 2026-08-07, `list_pests` reported 34 pests and `list_diseases` 34 diseases; on 2026-12-31 it was 41 pests. `get_pest` on `Tetranychus urticae` returned exactly these fields on the first date; on the second it also carried `name` and `common_names_i18n`, the latter in `beneficials[]` as well:

| Present | Value measured |
|---------|----------------|
| `pest_key`, `scientific_name`, `common_name`, `common_name_de` | `8974`, `Tetranychus urticae`, `Spider Mites`, `Spinnmilben` |
| `pest_type` | `arachnid` |
| `damage_symptoms`, `detection_symptom_hint` | free German prose naming stippling, webbing, bronzing |
| `lifecycle_days` | `21` |
| `optimal_temp_min`, `optimal_temp_max` | `25.0`, `30.0` |
| `description` | `null` |
| `treatments[]` | `treatment_key`, `name`, `treatment_type`, `active_ingredient`, `application_method`, `safety_interval_days`, `dosage_per_liter`, `protective_equipment[]` |
| `beneficials[]` | `common_name`, `scientific_name`, `preys_on[]`, `description` |

**Absent, and load-bearing for the checks this process inherits:** `optimal_humidity_min`/`max`, `host_plants`, `prevention_tips`, `monitoring_hints`, `affected_plant_parts`, any severity or detection-difficulty rating, any GBIF taxon key. Their absence is not a gap to be filled silently; it is the boundary of what an assessment can assert as recorded.

`get_disease` is the better-equipped half. Measured, it carries `pathogen_type`, `incubation_period_days`, `affected_plant_parts[]`, and **`environmental_triggers[]`** with values including `low_humidity`, `high_humidity`, `warm_temperature`, `cool_temperature`, `poor_air_circulation`, `condensation`, `drought_stress`. `Erysiphe spp.` is triggered by `low_humidity` and `Botrytis cinerea` by `high_humidity` — the same moisture axis that is missing on the pest side.

### The situation

The plant's context is established by the collect step, not here: `get_plant`, `get_species_info`, `list_phase_definitions`, `get_plant_care_log`. Three of its fields decide pest plausibility and are named here because this process consumes them: `plant_category` (measured `tropical_foliage` on a houseplant) bounds which organisms are possible at all; `growth_habit` and `root_type` decide whether damage is above or below ground; `allows_harvest` decides whether a safety interval applies.

Enclosure is not a recorded field. It is inferred from the site type and the species' `frost_sensitivity` and `hardiness_zones`, and that inference is itself a claim that has to be stated.

## The evidence ladder

Rank every claim by what it rests on. A lower tier corroborates or contradicts a higher one; it never overrides it. The tier travels with the claim into the output.

| Tier | Evidence | Weight |
|------|----------|--------|
| 1 | The newest recorded inspection, when it names the organism as present and speaks for today (see below) | Establishes presence on its own |
| 2 | Catalogue fields — `pest_type`, `lifecycle_days`, `optimal_temp_*`, `damage_symptoms`, or a disease's `environmental_triggers` | Confirms or falsifies a candidate; cannot establish presence |
| 3 | Situation fit — species `plant_category`, phase, season, care history, enclosure, and an inspection or photo that does not speak for today | Narrows the candidate set, never selects from it |
| 4 | Visible symptoms from a photo | Localises and stages; establishes presence only for an organism visible as itself, never for one inferred from damage |
| 5 | General knowledge of the taxon not in the record — host range, humidity ecology, monitoring method, natural enemies beyond `beneficials[]` | Reasoning aid only. **Always labelled as not from the record** |

**When an inspection or a photo speaks for today.** A pest population changes within one generation, so an old finding is history. The newest inspection replaces every older one: when it does not name the organism as present, nothing older establishes presence, neither an inspection that did nor a photo dated before it. An inspection or a photo speaks for today when its own date, or the date of the diary entry that holds the photo, lies no further before the caller's assessment date than the candidate's `lifecycle_days`, or for a disease its `incubation_period_days`, and not after that date. When its date, the assessment date or that field is missing, it does not speak for today, and the report says which is missing. The limit is a rule of this repository, chosen because the record carries the value; no source was consulted for it.

**A treatment is proposed only when the identification rests on tier 1, or on a tier-4 photo that shows the organism itself, never only its damage, plus an uncontradicted tier 2, and when no falsification test contradicts the candidate.** This is the treatment threshold. Below it, the deliverable is the observation that would resolve it — which is usually a named monitoring method, not another photo.

## The status of a candidate

Every candidate tested carries exactly one status, its catalogue key, and its tier. Other processes read these values, so they are defined here and nowhere else:

| Status | When |
|--------|------|
| `rejected` | a test ruled the candidate out, and no tier-1 inspection names it |
| `identified` | the treatment threshold is met |
| `not contradicted` | at least one test could run, none contradicts the candidate, and the threshold is not met |
| `undetermined` | every other case: no test could run and the threshold is not met, the candidate is not in the catalogue, or a tier-1 inspection names it and a test contradicts it |

So `identified` and a met threshold are the same statement, and a run without an assessment date never reaches either.

## The falsification tests

Applied in order. Each one can only reject a candidate, never confirm it. A candidate surviving all four is *not contradicted*, which is a weaker statement than *identified*, and the output must not blur them.

### 1. Feeding mode against damage signature

The sharpest test, and the one that catches the most confident errors:

| Feeding mode | Organisms | Signature | Excluded |
|--------------|-----------|-----------|----------|
| Phloem-sucking with honeydew | aphids, whitefly, scale, mealybug | sticky honeydew, sooty mould, curled shoot tips, visible colonies | — |
| Cell-sucking without honeydew | spider mites, thrips | stippling, silvering, bronzing, webbing (mites), black frass specks (thrips) | **Honeydew. A record pairing mites or thrips with honeydew is wrong** |
| Chewing | caterpillars, flea beetles, beetles, slugs | hole and margin feeding, frass, slime trails | Sucking damage of any kind |
| Root and substrate | fungus gnat larvae, nematodes | wilting, root damage; above ground non-specific | A specific above-ground signature |

### 2. Taxon against `pest_type`

Mites and spiders are `arachnid`, insects `insect`, slugs and snails `gastropod`, roundworms `nematode`, vertebrates `mammal`. A spider mite recorded as `insect` is a catalogue defect and a finding in its own right — report it, do not silently correct it, and do not let it change the identification.

A family- or superfamily-rank `scientific_name` (`Aphididae`, `Sciaridae`, `Coccoidea`) is deliberate, not an error, as long as `common_name` and `pest_type` stay consistent with the rank.

### 3. Development against the recorded temperature window

`lifecycle_days` is a generation time at the recorded optimum, and the two have to be consistent with each other and with the observation's timeline. An infestation that escalated in a week is inconsistent with a candidate whose generation takes a month, at any temperature. Orders of magnitude are what this test resolves; it does not support arithmetic on a single reading.

Where the site's actual temperature is far from `optimal_temp_min`–`optimal_temp_max`, development is slower than the record implies, and a rapid escalation makes the candidate less likely rather than more.

### 4. Situation

Whether the organism can be where the plant is. A greenhouse whitefly on an indoor foliage plant is ordinary; a slug on a windowsill is not. Season and overwintering matter outdoors and almost not at all in a heated room.

**This test runs on tier 5 for pests.** The record carries no host range and no humidity ecology, so the answer comes from general knowledge of the taxon and is labelled accordingly. For diseases it runs on tier 2, because `environmental_triggers` is recorded — and the difference between the two is worth stating in the output rather than smoothing over.

## From identification to control

Once a candidate survives, the control side is better served by the record than the identification was.

**Beneficials.** `beneficials[].preys_on` states what each natural enemy actually takes. Check the named enemy against the identified pest rather than trusting the association.

*What the field holds.* Measured over all 41 pests on 2026-12-31, the values are catalogue slugs, not names: `spider_mite`, `aphid`, `mealybug`, `whitefly`, `thrips_frankliniella`, `thrips_echinothrips`. `get_pest` does not return the slug of the pest itself. Only six pests carry any beneficial, and every one listed held a value for its pest. The server selects them that way: it nests a beneficial only when its `preys_on` contains the pest's own slug (read in the source of `nolte/kamerplanter` at 9d3f29763, `get_beneficials_for_pest_slug`). An empty `beneficials[]` is a gap in the catalogue, not evidence that the pest has no natural enemy.

*When an entry matches.* One value is enough. A value matches when it names the pest itself or a group the pest belongs to, whether as a slug, a scientific name, a common name, a genus or a family: `spider_mite` and `Tetranychidae` both match `Tetranychus urticae`. A value that names another species does not match, even one of the same group: `thrips_frankliniella` does not match `Echinothrips americanus`. Neither does a value narrower than the pest as recorded, nor one whose meaning is not plain. An entry that has values of which none matches is a finding against the catalogue, since the server should not return it. A `preys_on` that is null, empty or absent is neither: the prey is not recorded, and the enemy is not recommended. The check applies to `beneficials[]` only: a release recorded in `treatments[]` is a treatment and carries no `preys_on`.

*What a match does not say.* It does not make the enemy a specialist, and its place in the list is only a weak sign. The server puts the entry with the fewest `preys_on` values first and breaks ties by name: for `Tetranychus urticae` the list opened with `Chrysopidae` and closed with the predatory mites (`Phytoseiidae`), all three with three values. Four of the five beneficials are recorded as a family, so the entry does not say which species to release. A release recorded in `treatments[]` may name one, as `Phytoseiulus persimilis` for `Tetranychus urticae`.

Indoor and outdoor differ in kind here, not degree: under glass or in a tent, beneficials are *introduced* deliberately and the question is which species and when; outdoors they are *encouraged and conserved*, and a release recommendation is usually the wrong shape of advice.

*Which setting a release needs.* The rule is the same for both lists: an entry of `beneficials[]`, and an entry of `treatments[]` whose `application_method` is `release`. An enclosed setting meets the rule. In an open setting, or one that cannot be told, a release is not recommended, unless the entry itself names one of these organisms:

| Organism | Open setting | Why |
|---|---|---|
| *Trichogramma*, any species | met | Used outdoors in orchards and maize, on more than 20,000 ha of maize in 2010 (Jehle et al. 2013) |
| *Chrysoperla carnea* | met, as larvae only | Used outdoors and in protected crops (JKI 2022). Released lacewings disperse, while larvae are likely to stay where there is prey (Cornell) |
| *Adalia bipunctata* | met, as larvae only | Released larvae significantly reduced an aphid on apple trees outdoors; eggs were less reliable (Wyss et al. 1999) |

With an unknown setting these three are met as well, and the limit to larvae is stated for the case that the plant stands outdoors. An entry that names only a family or another group gets no exception, even when a listed species belongs to it: `Coccinellidae` covers other species and adult beetles. An exception settles the setting and nothing else. It says nothing about the effect: in one trial on cabbage, releases of *Trichogramma brassicae* did not significantly reduce the larvae of *Pieris rapae*.

The reason for the block is not that every other release fails outdoors. *Phytoseiulus persimilis* is released in open strawberry fields (Cornell, UC IPM). Released enemies can disperse, and native species should be used outdoors (Herz and Jehle 2021, with reference to § 40 of the German nature conservation act, BNatSchG). Whether that section reaches a private garden is not settled here, and whether the *Trichogramma* species on sale and the other species recorded as releases are native was not checked. The exception for *Trichogramma* rests on its established use outdoors.

**Treatments.** `treatment_type` and `application_method` place a measure in the IPM hierarchy — cultural and physical before biological, biological before chemical. A recommendation that opens with a chemical, without stating why the earlier tiers are exhausted or unavailable, is incomplete regardless of whether the chemical works. This process does not assess the environmental side, so its report says that an environmental cause is checked and corrected first.

`safety_interval_days` is the pre-harvest Karenz and is checked against the plant, not quoted in the abstract. When `allows_harvest` is true and a harvest is near, a treatment whose interval exceeds the remaining time is excluded, and saying so is the recommendation. Unless `allows_harvest` is false, an interval or a time to harvest that is not known means the interval cannot be checked, and the treatment is named but not recommended. One case passes without a time to harvest: an interval recorded as 0 on an entry whose `application_method` is `release` or `cultural`. These two methods stand for measures that leave no residue to break down before the harvest. Measured on 2026-12-31, every entry with one of these two methods carried 0. Sprays, drenches and granules get no such exception even at 0, because the record does not show whether that 0 was checked: of two potassium soap sprays, one carries 0 and the other 1. The line follows the recorded method, so dabbing with spirit, recorded as `cultural`, passes too although it applies a substance; the report names that as uncertainty and never says that no product is applied. A missing `allows_harvest` (`null`, absent, or a failed species read) is handled like true: it says nothing about whether the plant is eaten.

Two measures sharing an active ingredient or a mode of action must not be recommended in sequence as if they were alternatives; that is how resistance is selected for. Where `active_ingredient` is `null`, the mode of action is unknown from the record and the rotation claim cannot be made.

**Contraindications are not recorded.** No field pairs a treatment with one it conflicts with, so the classic conflict — a broad-spectrum insecticide applied after a beneficial release, wiping out the release — has to be reasoned rather than looked up, and stated as tier 5.

## Output and boundaries

The result names the candidate, the tier that supports it, which falsification tests it survived, and which could not be run because the record is silent. A candidate that survives every runnable test is reported as *not contradicted*, with the tests that could not run listed by name.

Findings carry a severity: a claim that would lead to a wrong or harmful control measure ranks above one that is merely incomplete, which ranks above a refinement. A catalogue defect found along the way — a wrong `pest_type`, a honeydew-bearing mite — is reported as a finding against the catalogue and directed at `nolte/kamerplanter`, never corrected here.

The process writes nothing. Recording an inspection or a diary entry is a separate, `-apply`-suffixed step.

## Requirements

- **MUST** call `get_plant_inspections` before assessing, and **MUST** report an empty history as "not inspected" rather than as absence of pressure
- **MUST** resolve a candidate against `get_pest` or `get_disease` rather than from the model's own knowledge, and **MUST** name the tool it read
- **MUST** apply the feeding-mode test to every candidate, and **MUST** reject a candidate whose recorded `damage_symptoms` contradicts its feeding mode
- **MUST** report a `pest_type` inconsistent with the taxon as a finding against the catalogue, and **MUST NOT** silently substitute the correct value
- **MUST** label every claim resting on host range, humidity ecology, monitoring method, or contraindication as not recorded, since measured none of these exists on `get_pest`
- **MUST NOT** state a humidity preference for a pest as though it were recorded; for a disease **MUST** cite `environmental_triggers` where it carries one
- **MUST** distinguish *not contradicted* from *identified* in the output, and **MUST** list the tests that could not be run
- **MUST** give each candidate exactly one status of the table "The status of a candidate", with its `pest_key` or `disease_key`, in a fixed report block that other skills read
- **MUST** count only the newest inspection, and an inspection or a photo only when it speaks for today as defined under "The evidence ladder", and **MUST NOT** recommend a treatment without an assessment date from the caller
- **MUST NOT** reach the treatment threshold on a photo that shows only damage
- **MUST** check `safety_interval_days` against the plant's harvest situation unless `allows_harvest` is false, and **MUST** exclude a treatment whose interval exceeds the time remaining
- **MUST NOT** recommend a treatment when that check cannot be made, because the interval or the time to harvest is not known, and **MUST** say so as "interval cannot be checked"
- **MUST** let an interval recorded as 0 pass without a time to harvest when `application_method` is `release` or `cultural`, and **MUST NOT** extend this to another or a missing method, or to an interval that is not recorded
- **MUST** say beside its recommended measures that an environmental cause is checked and corrected first, since this process does not assess it
- **MUST** take the time to harvest only from a harvest date and an assessment date the caller supplies, and **MUST NOT** estimate it from `harvest_months` or the current date
- **MUST** handle an `allows_harvest` that is `null` or absent, including after a failed species read, like true and name it as missing, and **MUST NOT** read it as false
- **MUST NOT** call `confirm_care_task`, `add_plant_diary_entry`, or any other state-changing tool from a recipe under this spec
- **SHOULD** verify each entry in `beneficials[]` against the identified pest via `preys_on`, by the match rule under "From identification to control", quoting the value that matched, and **SHOULD** report an entry whose values do not match as a finding against the catalogue, and one without values as prey not recorded
- **SHOULD** say that the entry names no species to release when a beneficial's `scientific_name` is a family or another group, and **SHOULD NOT** present the first entry of `beneficials[]` as the specialist
- **SHOULD** state whether a control measure is meant for an enclosed or an open setting, since introduction and conservation of natural enemies are different recommendations
- **MUST NOT** recommend a release from either list in an open setting, or one that cannot be told, unless the entry itself names an organism of the table "Which setting a release needs", and **MUST** state the limit to larvae where the table has one
- **SHOULD** name the monitoring method that would raise the evidence tier, in place of a treatment, whenever the identification rests below tier 2
- **SHOULD** respect the IPM hierarchy in the order measures are offered, and **SHOULD** state why an earlier tier is unavailable when opening with a later one
- **SHOULD** consult `search_glossary` for a term the report uses in a domain-specific sense, rather than defining it locally
- **MAY** read `get_treatment` for a measure's full record when the nested `treatments[]` summary is insufficient
- **MAY** hand a suspected deficiency to [nutrient imbalance detection](../nutrient-imbalance-detection/en.md) when the symptom fits both, and **MAY** be invoked by the image process in turn

## Acceptance Criteria

- [ ] Every identification names its evidence tier and the tool that supplied the record
- [ ] No result recommends a treatment on a tier-3-or-below identification
- [ ] A plant with no inspection history yields an assessment that states the history is empty
- [ ] Every candidate has been run through the feeding-mode test, and the outcome appears in the output
- [ ] No claim about host range, humidity ecology, or monitoring method is presented as recorded
- [ ] A disease assessment citing a moisture condition cites `environmental_triggers`
- [ ] Every named treatment carries its `safety_interval_days` and a statement about the plant's harvest situation
- [ ] No treatment is recommended whose interval cannot be checked, unless `allows_harvest` is false or a recorded 0 meets an `application_method` of `release` or `cultural`, and a missing `allows_harvest` is named as missing and never read as false
- [ ] Recommendations respect the IPM ordering, or state why not
- [ ] Beneficial recommendations are checked against `preys_on` by the match rule, the matching value is quoted, an entry whose values do not match is reported against the catalogue, and one without values as prey not recorded
- [ ] A release gets the same answer on the setting from `beneficials[]` and from `treatments[]`, and in an open or unknown setting only an entry that names a listed organism is recommended
- [ ] A catalogue defect is reported as a finding, not corrected in place
- [ ] No recipe under this spec calls a state-changing tool
- [ ] The output distinguishes *not contradicted* from *identified*
- [ ] An inspection that is not the newest, is too old, or cannot be dated against an assessment date reaches no treatment, and neither does a photo of damage alone
- [ ] Every candidate in the report carries one of the four status values, its key and its tier

## Open Questions

- Whether `optimal_humidity_min`/`max` exists upstream and is simply not exposed, or is absent from the model altogether. The distinction decides whether this process should ask for a field or accept a permanent tier-5 gap.
- Whether `host_plants` will follow. Until it does, the plausibility of a pest on a given species rests entirely on general knowledge, which is the weakest link in an otherwise record-backed chain.
- What `get_plant_inspections` actually returns on a plant that *has* been inspected. Measured only against empty histories, last on 2027-01-01. The fields of an inspection, its date `inspected_at` and its `detected_pest_keys` among them, are read in upstream's source and the values of `pressure_level` in the live write schema, not in a populated response ([the server spec](../../mcp/kamerplanter-mcp-server/en.md)).
- Whether the disease and pest catalogs share a symptom vocabulary, or whether the same visible sign is described differently in each — which decides if a single symptom can be matched against both in one pass.
- Whether Home Assistant carries humidity or temperature sensors that could raise the situation test from tier 3 to tier 1, and how a sensor would be bound to a plant instance. The same open question as in the nutrient process, and the same missing mapping.
- Whether contraindications between treatments belong here, in the backend catalog, or in the glossary. Encoding them in this spec risks the drift this repository avoids for species data.

## Source

- Measured against the reference Kamerplanter instance on 2026-08-07 through `POST /api/v1/mcp`, read-only: `list_pests` (34), `get_pest` (`Tetranychus urticae`, full field set including nested `treatments[]` and `beneficials[]`), `list_diseases` (34, `environmental_triggers` observed), `get_plant_inspections` (empty history), `get_species_info` (`Allium porrum`, `Spathiphyllum wallisii`), `list_phase_definitions` (29). No write tool was called.
- Measured against the same instance on 2026-12-31, read-only: `list_pests` (41) and `get_pest` for each of them, for the values of `beneficials[].preys_on`.
- Setting of a release; read on 2027-01-01: Jehle et al. 2013, [Statusbericht Biologischer Pflanzenschutz 2013](https://ojs.openagrar.de/index.php/BerichteJKI/article/download/3056/3228); JKI 2022, [Steckbrief *Chrysoperla carnea*](https://wissen.julius-kuehn.de/mediaPublic/nuetzlingsinfo/SB/Chrysoperla_carnea_SB.pdf); Herz and Jehle 2021, [Journal für Kulturpflanzen 73 (7-8)](https://ojs.openagrar.de/volltexte/Kulturpflanzenjournal/2021/Heft7-8/09_jfk_2021_07-08_herz_and_jehle_ojs15976/jfk_2021_07-08_herz_and_jehle.html); [§ 40 BNatSchG](https://www.gesetze-im-internet.de/bnatschg_2009/__40.html); Wyss et al. 1999, [Entomologia Experimentalis et Applicata 90](https://www.unifr.ch/bio/en/assets/public/Research/Heinz-Mueller-Schaerer/publications/1999/wyss99c.pdf); Cornell, [*Chrysoperla carnea*](https://cals.cornell.edu/integrated-pest-management/outreach-education/fact-sheets/common-green-lacewing-biocontrol-agent-factsheet) and [*Phytoseiulus persimilis*](https://cals.cornell.edu/integrated-pest-management/outreach-education/fact-sheets/phytoseiulus-persimilis-predatory-mite); UC IPM, [spider mites on strawberry](https://ipm.ucanr.edu/agriculture/strawberry/spider-mites/). The trial on cabbage was run in Minnesota, read as a search excerpt only: [University of Minnesota](https://experts.umn.edu/en/publications/comparison-of-trichogramma-brassicae-hymenoptera-trichogrammatida/)
- Domain procedure inherited from `nolte/kamerplanter`, `.claude/skills/check-pest-data/SKILL.md` — the feeding-mode signature table, the taxon-to-`pest_type` mapping, the generation-time magnitudes, the indoor-versus-outdoor treatment distinction, and the IPM ordering. That skill judges the repository's own `ipm.yaml`; this spec governs the same judgement applied to what the MCP server returns.
- Companion processes: [plant health image analysis](../plant-health-image-analysis/en.md), [nutrient imbalance detection](../nutrient-imbalance-detection/en.md)
- Recipe mechanics: [the Goose recipe project pattern](../../goose/recipe-project-pattern/en.md)
- Server contract: [the Kamerplanter MCP server spec](../../mcp/kamerplanter-mcp-server/en.md)
