# Plant Toxicity Assessment

Status: draft
Portfolio-Scope: local

## Context

People ask whether a plant is safe around a child, a dog, a cat, or a grazing animal. The Kamerplanter record often cannot answer: `toxicity` is unpopulated for most species, and an unpopulated value has been read as "not toxic". This spec governs how a run answers the question from poison-control and veterinary sources, and how it says that it does not know.

The two possible errors are not equal. A wrong warning costs someone a plant. A wrong all-clear can cost a life. Every rule below is asymmetric for that reason: **a warning needs one reliable source, an all-clear needs three, and missing data is never an all-clear**.

## Goals

- One judgement per species, separate for children, dogs, cats, and grazing animals, each with its sources.
- "Unknown" as a full result, visibly different from "not toxic".
- A severity whose origin can be checked: graded by a source, or derived here.
- A proposal that `nolte/kamerplanter` can act on, naming what its data model cannot hold.

## Non-Goals

- Treatment, first aid, or dose advice.
- Writing to a garden or to `nolte/kamerplanter`.
- Judging whether a plant part is edible. An edible part is named where it could be confused with a toxic one.
- Identifying a plant. The input is a name; whether the plant in front of someone carries that name is outside this process.
- Plausibility of the rest of the species record, which [species baseline verification](../species-baseline-verification/en.md) governs.

## The input and the name

The input is one or more scientific names. A genus entry is written with `spp.` (`Rhododendron spp.`). A common name is not accepted as the subject of a judgement, because one common name covers plants of different toxicity.

Before any source counts, the name is matched: the accepted name and its synonyms are looked up in a taxonomic source (POWO/WCVP or an equivalent), and a source that uses a synonym counts for the species with the synonym noted. A source that gives only a common name counts only when it also shows which species it means.

| The source names | The subject is a genus entry (`spp.`) | The subject is one species |
|------------------|----------------------------------------|----------------------------|
| The species or a synonym | Evidence for that species only, named as such; a hazard also supports a precautionary warning for the genus | Counts in full |
| The genus | Counts in full | Hazard: precautionary warning marked `genus level only`. No hazard: does not count |
| Another species of the genus | As in the first row | Does not count |

## Groups

The four groups are assessed separately, and nothing is carried from one to another. A plant can be harmless to a dog and fatal to a cat.

- **Children.** A statement about people in general supports a hazard for children. It does not support "not toxic" for children unless the source addresses them.
- **Dogs** and **cats.** A statement about "pets" supports a hazard for both. It does not support "not toxic" for either.
- **Grazing animals.** One result that carries the most cautious value found. It names the animals the value is supported for and those without evidence. "Not toxic" requires evidence for horses **and** ruminants.

## Sources

| Class | Sources | What it supports |
|-------|---------|------------------|
| Reliable | Poison information centres; BfR; the CliniTox database of the University of Zurich; the ASPCA Animal Poison Control plant list; veterinary faculties; the MSD/Merck manuals; peer-reviewed toxicology | One is enough for a warning; counts toward the three for "not toxic" |
| Supporting | University extension services, botanical gardens, RHS | Counts toward the three for "not toxic"; alone, a hint reported as a remark |
| Never sufficient | Wikipedia, AI-generated text, shops, gardening portals, forums, and search-result snippets | Nothing |

A source of the same standing as the reliable class is a body whose task is poisoning in people or animals, or a publication that went through peer review. The report says why such a source was counted.

**A page counts only when the run opened it.** A search result shows that a page exists. A page that could not be opened is listed as not reachable and supports nothing.

**Independent** means not quoting one another. Two pages that cite the same list are one source.

### What the main sources cover

Read on 2026-12-30, by plain HTTP request:

- **BfR list of particularly toxic garden plants** (Bundesanzeiger, BAnz AT 02.07.2021 B4). For small children. It lists only plants that can cause moderate or severe poisoning, so a plant that is absent from it is not thereby harmless.
- **Poison information centre Bonn**, plant list. For people, with a grade per plant, many entries at genus level.
- **CliniTox**, one page per plant or genus. For animals, with a grade per species and notes for single animal species.
- **ASPCA plant list**. For dogs, cats, and horses. It says about itself that it is not all-inclusive. The addresses moved to `/pet-care/animal-poison-control/`; an older path answered `404`.

## Status

| Status | Condition |
|--------|-----------|
| `toxic` | At least one reliable source reports a hazard for this subject and group |
| `not toxic` | Three independent sources name the subject and the group and report no hazard, and no reliable source reports one |
| `unknown` | Everything else, including a missing value, an unreachable source, and one or two sources that report no hazard |

A `toxic` status carries its basis: `corroborated` when three independent sources report the hazard, otherwise `precautionary`. **A precautionary warning is a warning**, not a weaker status, and the report never words it as a suspicion the reader may ignore.

Where a reliable source reports a hazard and others report none, the status is `toxic` and the disagreement is shown.

Edible parts do not change the status. Rhubarb is `toxic` with the leaf blade as the toxic part, and the edible stalk is named beside it.

## Severity

The scale is Kamerplanter's: `none`, `mild`, `moderate`, `severe`. `none` is used only with `not toxic`. Severity applies to one group; it is never stated for the plant as a whole.

Every severity carries its origin:

- **`graded`** — a source graded the outcome for this group, and the table below translates its scale.
- **`derived`** — no such grade exists, and this process placed the reported effects or the reported potency in the table. This is the run's own reading, and the report says so.

| Severity | Reported effects in the group | BfR category | Bonn grade | CliniTox grade, always `derived` |
|----------|-------------------------------|--------------|------------|----------------------------------|
| `severe` | Death, organ failure, cardiac arrhythmia, respiratory failure, seizures, coma | 3 | sehr giftig | stark giftig, sehr stark giftig |
| `moderate` | Persistent vomiting or diarrhoea, marked weakness, tremor, ataxia, or other effects that needed professional care | 2 | giftig | giftig |
| `mild` | Short-lived irritation of mouth, skin, or gut | — | gering giftig | schwach giftig |
| `unknown` | The source says only "toxic" | — | — | — |

A grade that spans two rows takes the higher one. CliniTox grades **how little of the plant causes symptoms**, not how bad they are, which is why its grade is always `derived`. Where the same page also describes effects, the effects decide and the grade is reported beside them.

Where sources lead to different severities, the more cautious one is proposed and every differing value is shown with its source.

A grade with a condition ("in exceptional cases", "only in certain animals", "only the seeds in large amounts") keeps its condition in the report.

## Allergens

Contact and pollen allergens are reported in their own lines, each `yes`, `no`, or `unknown`, with sources. They do not change the status or the severity of any group. Skin irritation from a toxic sap is a poisoning effect and belongs to the status; an allergy is a sensitisation of some people and belongs here. The rule that missing data is `unknown` applies unchanged, and `no` needs the same three sources as `not toxic`.

## Comparison with the Kamerplanter record

The comparison is optional. Where the server is reachable and the species is in the catalog, the report shows the stored `toxicity` and `allergen_info` beside the judgement. Otherwise the judgement is complete without it, and the report names the reason: server not reachable, or species not in the catalog.

A stored value is not a source. It is the thing being checked, and it never counts toward a status.

A `null` `toxicity` and an absent one both mean "no data". The server returns it as an explicit `null` since `nolte/kamerplanter` commit `3652cee4b` of 2026-08-08; an older server omits it.

A proposal is directed at `nolte/kamerplanter` and follows the asymmetry: a hazard may be proposed from one reliable source and is marked `precautionary`; clearing a stored hazard needs the full condition for `not toxic`. This is the exception to the baseline process's rule that only three sources license a correction, and it holds for adding a warning only.

The data model there cannot hold everything this process reports (read in its source on 2026-12-30):

| Reported here | In `Toxicity` there |
|---------------|---------------------|
| Status `unknown` for one group | No representation. `is_toxic_children`, `is_toxic_dogs`, and `is_toxic_cats` are booleans that default to `false` |
| Grazing animals | No field |
| Severity per group | One `severity` for all groups; the proposal gives the highest |
| Basis and origin | No field |

So a proposal that fills one group and leaves another `unknown` names the unknown group explicitly, because the stored `false` would read as an all-clear. The flat `toxicity_severity` field uses another scale (low, moderate, high) and is never mapped to or from this one.

## Output and boundaries

The report opens with what to do on suspected poisoning: call the poison information centre, or for an animal a vet, before anything else. It gives no treatment, no first aid, no dose, and no waiting time.

Then, per species: the matched name; one row per group with status, basis, severity, origin, and sources; toxic parts and compounds; edible parts that could be confused; allergens; disagreements; sources that could not be reached; and the comparison with the record.

The report states that the judgement was compiled by an AI from the cited sources and has not been reviewed by a toxicologist or a vet. No wording such as "verified", "confirmed safe", or "cleared" appears in it.

## Requirements

- **MUST** report children, dogs, cats, and grazing animals separately, and **MUST NOT** carry a finding from one group to another
- **MUST** report a missing, `null`, or unsupported value as `unknown`, and **MUST NOT** report it as not toxic
- **MUST** require three independent sources that name the subject and the group, and no reliable source reporting a hazard, before reporting `not toxic`
- **MUST** report `toxic` when one reliable source reports a hazard for the group, and **MUST** mark it `precautionary` below three independent sources
- **MUST** mark a hazard for a single species that rests on a genus statement as `genus level only`, and **MUST NOT** derive `not toxic` from a genus statement for a single species
- **MUST** match the name against accepted names and synonyms before counting a source, and **MUST NOT** count a source that gives only an ambiguous common name
- **MUST** name, for grazing animals, the animals with and without evidence, and **MUST NOT** report `not toxic` for them without evidence for both horses and ruminants
- **MUST** state the origin of every severity as `graded` or `derived`, and **MUST** report the severity as `unknown` when the source describes neither a grade nor effects
- **MUST** propose the more cautious severity where sources differ, and **MUST** show the differing values with their sources
- **MUST** name toxic parts, and **MUST** name an edible part that could be confused with them, without changing the status
- **MUST** report contact and pollen allergens apart from poisoning
- **MUST** cite only pages the run opened, and **MUST** list a source it could not open as not reachable
- **MUST** point to the poison information centre or a vet before anything else, and **MUST NOT** give treatment, first-aid, or dose advice
- **MUST** state that the judgement is AI-compiled and not reviewed by a toxicologist or vet
- **MUST NOT** assert a toxicity fact from recall
- **MUST NOT** call any state-changing tool; corrections are proposals directed at `nolte/kamerplanter`
- **MUST** name every group that stays `unknown` in a proposal, because the target model stores it as `false`
- **SHOULD** search with the scientific name and with common names in German and English
- **SHOULD** compare with the Kamerplanter record when it is reachable, and **MUST** complete the judgement when it is not
- **MAY** use a source outside the reliable class's named list when it has the same standing, saying why it was counted

## Acceptance Criteria

- [ ] Every species has a result for all four groups
- [ ] No result is `not toxic` with fewer than three independent sources naming the subject and the group
- [ ] A species for which nothing was found is `unknown` in all four groups
- [ ] Every `toxic` result cites at least one reliable source and carries its basis
- [ ] Every severity carries its origin, and a differing severity is shown with its source
- [ ] A species result that rests on a genus statement says so
- [ ] The grazing-animal result names the animals with and without evidence
- [ ] Allergens appear apart from the poisoning result
- [ ] The report opens with the poison information centre and the vet, and contains no treatment advice
- [ ] The report says that it is AI-compiled and not professionally reviewed
- [ ] Every cited page was opened during the run
- [ ] A run without a reachable server still produces the judgement and names the missing comparison
- [ ] No recipe under this spec calls a state-changing tool

## Open Questions

- Whether the placement of CliniTox's potency grades in the severity table is right. It is an engineering decision that leans to caution, and no toxicologist has reviewed it.
- Whether the effects column separates `moderate` and `severe` where a professional would. The same limit applies.
- How `nolte/kamerplanter` will represent `unknown` per group and grazing animals. Until it does, a proposal loses both when it is stored.
- What the live reference instance returns for `toxicity` today. The `null` behaviour was read in the server's source, and the instance was not queried.

## Source

- Issue [#123](https://github.com/nolte/kamerplanter-goose/issues/123) and [the requirements elicited for it](../../../project/requirements/issue-123-plant-toxicity-assess.md)
- BfR, *Bekanntmachung einer Liste besonders giftiger Gartenpflanzen und einheimischer Pflanzen in der freien Natur*, 19 May 2021, [BAnz AT 02.07.2021 B4](https://www.bundesanzeiger.de/pub/publication/cb9rFDxrsetJdU4RBZu/content/cb9rFDxrsetJdU4RBZu/BAnz%20AT%2002.07.2021%20B4.pdf): categories 2 and 3 and their definitions
- CliniTox, University of Zurich, [explanation of the grades](https://www.vetpharm.uzh.ch/GIFTDB/PFLANZEN/pfl_erl.htm)
- Poison information centre Bonn, [plant list](https://gizbonn.de/giftzentrale-bonn/pflanzen)
- ASPCA Animal Poison Control, [toxic and non-toxic plants](https://www.aspca.org/pet-care/animal-poison-control/toxic-and-non-toxic-plants)
- `nolte/kamerplanter` at `cbb627772`: `src/backend/app/domain/models/species.py` (`Toxicity`, `AllergenInfo`), `src/backend/app/common/enums.py` (`ToxicitySeverity`), `src/backend/app/mcp_server/tools/species.py` (`SAFETY_CRITICAL_FIELDS`)
- Companion process: [species baseline verification](../species-baseline-verification/en.md)
- Recipe mechanics: [the Goose recipe project pattern](../../goose/recipe-project-pattern/en.md)
