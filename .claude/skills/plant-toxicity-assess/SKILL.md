---
name: plant-toxicity-assess
description: "Judges how toxic a plant species is to children, dogs, cats and grazing animals, from poison-control and veterinary sources, and reports each group as toxic, not toxic or unknown with a severity and its origin. Use when a recipe or a person asks whether a plant is safe around a child, a pet, a horse or livestock, when a Kamerplanter species record has no toxicity value, or when a stored toxicity or allergen value looks wrong. One reliable source is enough for a warning, three are needed for an all-clear, and missing data is always unknown. Gives no treatment advice and writes nothing."
---

# Assess plant toxicity

A wrong warning costs someone a plant. A wrong all-clear can cost a life. So **a warning needs one reliable source, an all-clear needs three, and missing data is never an all-clear.**

Read-only throughout. The judgement comes from web research; the `kamerplanter` MCP server (`mcp__kamerplanter__<tool>`) is read only to compare. This skill works without it.

## Input

One or more scientific names, separated by commas. A genus entry ends in `spp.`. For a common name, do not judge: report the scientific names it could mean and ask for one.

## Procedure

Run steps 1 to 5 for each species before starting the next.

### 1. Match the name

Look up the accepted name and its synonyms in POWO/WCVP or an equivalent taxonomic source. Note every synonym; a poison source often files the plant under an older name.

### 2. Open the sources

Search with the scientific name and with common names in German and English. Try these first:

| Source | Covers | Where |
|--------|--------|-------|
| BfR list of particularly toxic plants | Children | `https://www.bundesanzeiger.de/pub/publication/cb9rFDxrsetJdU4RBZu/content/cb9rFDxrsetJdU4RBZu/BAnz%20AT%2002.07.2021%20B4.pdf` |
| Poison information centre Bonn | People, graded per plant | `https://gizbonn.de/giftzentrale-bonn/pflanzen` |
| CliniTox, University of Zurich | Animals, graded per species | index of scientific names: `https://www.vetpharm.uzh.ch/GIFTDB/indexL.htm` |
| ASPCA Animal Poison Control | Dogs, cats, horses | `https://www.aspca.org/pet-care/animal-poison-control/toxic-and-non-toxic-plants` |

Then, where a group is still open: other poison information centres, veterinary faculties, the MSD/Merck manuals, peer-reviewed toxicology.

**A page counts only when you opened it.** A search snippet shows that a page exists and supports nothing. A page you could not open goes on the "not reachable" list.

Classify each opened source:

- **Reliable**: poison information centres, BfR, CliniTox, ASPCA, veterinary faculties, MSD/Merck manuals, peer-reviewed toxicology, or a body whose task is poisoning (say why it counts).
- **Supporting**: university extension services, botanical gardens, RHS. Counts toward an all-clear, never carries a warning alone.
- **Never sufficient**: Wikipedia, AI-generated text, shops, gardening portals, forums.

Two sources that quote the same list are one source.

### 3. Assign what each source says

Record per source: the plant name it uses, the group it names, hazard or no hazard, its own grade, the effects it describes, the plant parts, the compounds, and any condition ("only the seeds", "in exceptional cases").

**Which plant.** A statement about the genus counts in full for an `spp.` entry. For a single species it supports a hazard only, marked `genus level only`, and never an all-clear. A statement about one species supports a precautionary warning for an `spp.` entry, naming the species. A statement about a sister species does not count for a single species.

**Which group.** Nothing carries over from one group to another. "Humans" supports a hazard for children, "pets" a hazard for dogs and cats; neither supports an all-clear for them. For grazing animals, note which animal the source means: horse, cattle, sheep, goat, or another.

### 4. Set status and severity per group

| Status | Condition |
|--------|-----------|
| `toxic` | One reliable source reports a hazard. Basis `corroborated` with three independent sources, otherwise `precautionary` |
| `not toxic` | Three independent sources name this plant and this group and report no hazard, and no reliable source reports one. For grazing animals the evidence covers horses and ruminants |
| `unknown` | Everything else |

If you hesitate between `not toxic` and `unknown`, it is `unknown`. Absence from a list of toxic plants is not evidence of anything.

Severity, only for `toxic` (`not toxic` takes `none`):

| Severity | Effects reported in this group | BfR | Bonn | CliniTox |
|----------|--------------------------------|-----|------|----------|
| `severe` | Death, organ failure, cardiac arrhythmia, respiratory failure, seizures, coma | 3 | sehr giftig | stark giftig, sehr stark giftig |
| `moderate` | Persistent vomiting or diarrhoea, marked weakness, tremor, ataxia, or other effects that needed professional care | 2 | giftig | giftig |
| `mild` | Short-lived irritation of mouth, skin or gut | — | gering giftig | schwach giftig |
| `unknown` | The source says only "toxic" | — | — | — |

- Mark the origin: `graded` for a BfR or Bonn grade, or another source's own outcome grade. `derived` when you placed effects in the table, and always for CliniTox, whose grade says how little of the plant causes symptoms and not how bad they are.
- Where a CliniTox page describes effects, the effects decide; report its grade beside them.
- A grade that spans two rows takes the higher one.
- Where sources differ, take the more cautious severity and list the others with their sources.
- Edible parts change nothing. Name the toxic part, and beside it the edible one that could be confused with it.

### 5. Read allergens apart

Contact allergen and pollen allergen: `yes`, `no` or `unknown`, each with sources. `no` needs three sources, like `not toxic`. Irritation by a toxic sap belongs to step 4, not here.

### 6. Compare with the record

Where the `kamerplanter` server answers: page through `mcp__kamerplanter__list_species` (`limit` 100, `offset` rising until `total`) to find the `species_key`, then call `mcp__kamerplanter__get_species_info` and read `toxicity` and `allergen_info`. A `null` and an absent field both mean "no data".

If the server does not answer or the species is not in the catalog, name that as the result of this step and keep the judgement.

A stored value is what is being checked. **It is never a source.**

Proposal, directed at `nolte/kamerplanter`:

- Add a hazard: one reliable source is enough, marked `precautionary`.
- Clear a stored hazard: only with the full condition for `not toxic`.
- Name every group that stays `unknown`. The model there stores `is_toxic_children`, `is_toxic_dogs` and `is_toxic_cats` as booleans that default to `false`, so an unnamed unknown turns into an all-clear.
- Grazing animals have no field there. Say so.
- One `severity` covers all groups there: propose the highest, and name the group it comes from.

### 7. Report

Open with this notice, in the language of the report:

> On suspected poisoning, call the poison information centre, or for an animal a vet, before anything else. This judgement was compiled by an AI from the sources cited below. No toxicologist or vet has reviewed it.

Then per species:

```text
### <accepted name> (<synonyms used by sources>)

| Group | Status | Basis | Severity | Origin | Sources |
|-------|--------|-------|----------|--------|---------|
| Children | | | | | |
| Dogs | | | | | |
| Cats | | | | | |
| Grazing animals | | | | | |

- Grazing animals, evidence for: <animals> · no evidence for: <animals>
- Toxic parts and compounds: <...>
- Edible parts that could be confused: <... or none found>
- Contact allergen: <yes | no | unknown> · Pollen allergen: <yes | no | unknown>, with sources
- Genus level only: <groups, or none>
- Disagreements: <value and source each, or none>
- Not reachable: <sources, or none>
- Kamerplanter record: <stored value, "no data", "not in the catalog", or "server not reachable">
- Proposal: <...>
```

Number the sources and list each once with its address, below the last species.

## Hard rules

- **Never** report a missing, `null` or unsupported value as not toxic. It is `unknown`.
- **Never** report `not toxic` with fewer than three independent sources that name the plant and the group.
- **Never** state a toxicity fact from recall, and never cite a page you did not open.
- **Never** give treatment, first-aid or dose advice, and never say how long someone may wait.
- **Never** describe the result as verified, confirmed safe or cleared, or as the opinion of a professional.
- **Never** word a precautionary warning as a mere suspicion.
- **Never** map to or from `toxicity_severity`; it uses another scale.
- **Never** call a tool that changes state. Forbidden by name: `mcp__kamerplanter__confirm_care_task`, `mcp__kamerplanter__add_plant_diary_entry`, `mcp__kamerplanter__archive_plant`, `mcp__kamerplanter__set_plant_location`, `mcp__kamerplanter__create_site`, `mcp__kamerplanter__claim_diary_analysis`, `mcp__kamerplanter__submit_diary_analysis`, `mcp__kamerplanter__transition_plant_phase`, `mcp__kamerplanter__assign_species_phase_sequence`, `mcp__kamerplanter__assign_nutrient_plan`, `mcp__kamerplanter__record_feeding_event`, `mcp__kamerplanter__create_inspection`, `mcp__kamerplanter__clone_nutrient_plan`, `mcp__kamerplanter__set_nutrient_plan_phase_targets`, `mcp__kamerplanter__create_substrate_mix`, `mcp__kamerplanter__set_plant_substrate`, `mcp__kamerplanter__create_location`, `mcp__kamerplanter__create_plant`, `mcp__kamerplanter__create_planting_run`, `mcp__kamerplanter__create_succession_plan`, `mcp__kamerplanter__generate_succession_runs`.
- Report an absent tool as an explicit step result naming the tool. Never substitute another.

Governed by `spec/process/plant-toxicity-assessment/en.md`.

## Gotchas

- The BfR list names only plants that can cause moderate or severe poisoning in small children. A plant missing from it may still be harmful.
- The Bonn list files many plants under the genus, and some under outdated names (`Azalea floribunda`).
- CliniTox entries carry animal-specific notes under the grade. *Vitis vinifera* reads "stark giftig" for dogs and says cats do not seem very susceptible, so reading only the headline grade gives the wrong answer for cats.
- CliniTox page addresses are case-sensitive in places, and some species pages forward to another page. Follow the link from the index instead of building an address.
- The ASPCA list moved: `/pet-care/aspca-poison-control/…` answered `404` on 2026-12-30.
- `get_species_info` returns `toxicity` as an explicit `null` since `nolte/kamerplanter` commit `3652cee4b` (2026-08-08), read in the server's source. An older server leaves the field out.
