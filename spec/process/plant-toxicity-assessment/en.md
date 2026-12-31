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

Before any source counts, the name is matched. The accepted name and its synonyms are looked up in a taxonomic source (WCVP, which GBIF also serves, or an equivalent), by the bare name: without hybrid signs, rank markers (`subsp.`, `var.`, `f.`), and authors. Where the input names a rank, an entry at that rank goes before one at another rank.

- A source that uses a synonym counts as the table below says, with the synonym noted.
- A source that gives only a common name counts only when it also shows which species it means. "Maple" on a list says nothing about *Acer campestre*; it is reported as a remark.
- A fuzzy match, or a match at a higher rank than asked for, is not a match, except for a cultivar, which is judged as its species, and for a cultivar or trade hybrid without a species name whose genus is matched.
- A name that has no accepted entry of its own and can mean several accepted plants is judged only when exactly one of them is in the genus of the given name, the name is a synonym of that one and not misapplied to it, and none of the plants in another genus carries the epithet of the given name, at any rank and with any ending. The report then says under the heading that the name is ambiguous and names the others, and no group is `not toxic` and no allergen `no` under that name. *Dracaena marginata* is judged as *Dracaena reflexa* var. *angustifolia*, and *Aloe purpurea* is named. In every other case the name is not judged, and the report lists the plants: *Prunus dulcis* can mean the almond or *Prunus avium*, both in *Prunus*. An epithet that reappears in another genus shows that the species was moved there: *Aloe variegata* is mostly the houseplant now called *Gonialoe variegata*, while an obscure use of the name points to *Aloe vera*.
- An entry that is not itself accepted and names no accepted plant points to none. It does not count here, and the report names it. If none is left, the name is not judged.
- A genus name that is only a synonym is not judged, because its species may have moved elsewhere: *Azalea* points to *Kalmia*, but garden azaleas are *Rhododendron*.
- Where the taxonomic source does not answer, the report says that the name lookup was not reachable, and not that the name does not match.
- Where the synonyms, including those of every record below the plant, could not be read to the end, no list counts as having no entry for the plant.

| The source names | The subject is a genus entry (`spp.`) | The subject is one species |
|------------------|----------------------------------------|----------------------------|
| The species or a synonym | Evidence for that species only, named as such; a hazard also supports a precautionary warning for the genus | Counts in full. A synonym counts for the plant it belongs to, and the rules for nominal records below the table apply |
| The genus; for a single species also the genus of a synonym | Counts in full. A hazard stated for a genus that is a synonym of it supports a precautionary warning naming that genus, and never "not toxic". A hazard stated for any other former genus of its species only blocks "not toxic", unless the page shows by a species name, common name, picture, or description that it means plants of the judged genus: then it supports a precautionary warning naming the former genus, and never "not toxic". A page that grades "Azalea" and shows garden azaleas warns for `Rhododendron spp.` | Hazard: precautionary warning marked `genus level only`. No hazard: does not count |
| The family | Hazard: precautionary warning marked `family level only`. No hazard: does not count | As on the left |
| The species, where the entry is a variety or subspecies other than a nominal record | Not applicable | Hazard: precautionary warning marked `species level only`. No hazard: does not count |
| A variety, subspecies, or cultivar of the species | As in the first row | Hazard: precautionary warning naming it. No hazard: does not count |
| Another species of the genus | As in the first row | Does not count |

"Variety or subspecies" includes a form and every other rank below the species throughout this document. A **nominal record** is the one that repeats the species' name, such as *Beta vulgaris* subsp. *vulgaris* or *Hedera helix* f. *helix*. Sources rarely separate it from its species, so:

- When the species is judged, the accepted name and the synonyms of its nominal record count in full for a hazard, also toward `corroborated`, and never for an all-clear.
- When a nominal record is judged, the accepted name and the synonyms of its species, and of the species' other nominal records, count in the same way: in full for a hazard, also toward `corroborated`, and never for an all-clear. The report says that the sources name the species.
- When any other variety or subspecies is judged, all these names count as names of its parent species.
- Any other synonym counts like the plant it belongs to: a synonym of the parent species like that species, a synonym of a record below the species like that record.

Two kinds of name need care:

- A **shared synonym** is one that another plant holds too, as its accepted name or as a synonym. It counts for the plant the page shows. If the page does not show it, a hazard supports a precautionary warning, never `corroborated`, and the report says that the name is shared.
- A **misapplied name** belongs to another plant and was used for this one by mistake, as *Solanum sodomeum* was for *Solanum linnaeanum*. A hazard under it blocks `not toxic`. It never supports an all-clear, and a warning only if the page shows that it means the plant judged.

A hazard that comes from a fungus growing on the plant counts, with that condition named, because whoever eats the plant is exposed to it. A pesticide or another substance applied to the plant does not count.

A page that covers several plants counts for the plants it names, and each finding on it is checked for the plant it belongs to. A trade hybrid without sources of its own is treated as a single species: a genus statement supports a hazard only, marked `genus level only`, and never "not toxic".

## Groups

The four groups are assessed separately, and nothing is carried from one to another. A plant can be harmless to a dog and fatal to a cat. A general statement supports a hazard for the groups it covers, always `precautionary`, and the report says that the source does not name the group. It never supports "not toxic".

- **Children.** "People" is a general statement here. A poison centre's list for people names children for the purpose of a hazard, because children are the main case it is written for.
- **Dogs** and **cats.** "Pets", "small animals", and "animals" are general statements here.
- **Grazing animals.** One result that carries the most cautious value found. "Animals" and "livestock" are general statements here. It names the animals the value is supported for and those without evidence. "Not toxic" requires three independent sources for horses **and** three for ruminants; one source may count for both.

## Sources

| Class | Sources | What it supports |
|-------|---------|------------------|
| Reliable | Poison information centres, for people or animals; BfR; the CliniTox database of the University of Zurich; the ASPCA Animal Poison Control plant list; veterinary faculties; the MSD/Merck manuals; peer-reviewed toxicology | One is enough for a warning; counts toward the three for "not toxic" |
| Supporting | University extension services, botanical gardens, RHS | Counts toward the three for "not toxic"; a hazard it reports prevents "not toxic", and alone it is a hint reported as a remark |
| Never sufficient | Wikipedia, AI-generated text, shops, gardening portals, forums, and search-result snippets | Nothing |

A source of the same standing as the reliable class is a body whose task is poisoning in people or animals, or a publication that went through peer review. The report says why such a source was counted. A page that does not say who wrote or published it belongs to no class and supports nothing; a hazard it reports still blocks `not toxic`, as for the class that is never sufficient.

**A page counts only when the run opened it.** A search result shows that a page exists. A page that could not be opened is listed as not reachable and supports nothing. An abstract counts and is marked as read as an abstract only; a title alone supports nothing. A page that breaks off counts only for what it shows, and is listed as incomplete. An abstract or an incomplete page supports a hazard only, never "not toxic".

**Independent** means not quoting one another. Two pages that cite the same list or the same study are one source, and so are two pages from the same institution or author. Where an institution contradicts itself, the hazard counts and both statements are shown.

### What the main sources cover

Read on 2026-12-30, by plain HTTP request. A headless run of the recipe on the same day could read neither the text of the BfR document nor the CliniTox toxicology page, which pauses for about a minute before it sends the effects. The recipe has since been allowed to open a PDF that the fetch tool saved, and a later run that day read the BfR list; the CliniTox page still timed out. A run reports such a source as not reachable, and more of its results stay `unknown`.

- **BfR list of particularly toxic garden plants** (Bundesanzeiger, BAnz AT 02.07.2021 B4). For small children. It lists only plants that can cause moderate or severe poisoning, so a plant that is absent from it is not thereby harmless.
- **Poison information centre Bonn**, plant list. For people, with a grade per plant, many entries at genus level.
- **CliniTox**, several pages per plant or genus, whose numbers often differ, so the effects page is opened through the link on the description page. For animals, with a grade per species, effects per animal, and on some pages a section on people. It counts as covering children too, unless its pages for the plant were read in full and have no such section. A plant it calls non-toxic has only a description page (`_bot`), and the verdict names no animal.
- **ASPCA plant list**. For dogs, cats, and horses. It says about itself that it is not all-inclusive. It has one unpaged list per animal; the general overview is paged, and its first page holds only a few plants. The site uses two address paths and forwards between them, and a plant without its own page can lead to the general list.

## Status

| Status | Condition |
|--------|-----------|
| `toxic` | At least one reliable source reports a hazard for this subject and group |
| `not toxic` | Three independent sources, at least one of them reliable, name the subject and the group and state that the plant is harmless to it; no reliable or supporting source reports a hazard; nothing below blocks it; and every main source above that covers the group was read in full |
| `unknown` | Everything else, including a missing value, an unreachable source, and one or two sources that report no hazard |

A test for one toxin, and a conclusion drawn from missing literature, do not state that a plant is harmless. Neither counts toward `not toxic`.

### Reading the main sources

Where one of the main sources above that covers the group could not be read in full, the hazard may stand on that page, and a group that would otherwise be `not toxic` is `unknown`. A warning from another reliable source stands, and the group is `toxic`.

- A main source whose list was read and has no entry for the plant counts as read, and so does CliniTox where it calls the plant non-toxic and the description page was read. Neither counts toward `not toxic`.
- A list counts as read only when all of it was seen, or, for ASPCA, the whole part on toxic plants. One page of a paged list is not the list, and neither is a summary of it or an answer about it. The run has to see the end of the list itself.
- Where the list has an entry with a page of its own, the source is read only once that page was read. Effects described there are a hazard, whatever the list calls the plant.

A list has an entry for the plant when it names one of these, and in doubt it is an entry:

- the accepted name, a synonym, or a name misapplied to the plant
- the genus, or the genus of a synonym
- the family as a whole, not the family field of another plant's entry
- the species of a variety or subspecies
- a variety, subspecies, or cultivar of the species
- for a genus entry, any species of the genus or a former name of one
- a German or English common name of the plant
- a near spelling of one of these

An entry that reports a hazard and cannot be tied to the plant for certain blocks `not toxic`, supports no warning, and is reported as a remark. An entry under a shared synonym is the exception and counts as said above.

### The search before `not toxic`

Before `not toxic`, the run searches for hazards under every kind of name that makes a list entry for the plant:

- the accepted name, every synonym, and every misapplied name; for one below species rank its species name is enough
- the German and English common names
- the genus, the genus of a synonym, and the family
- the parent species of a variety or subspecies
- the accepted subspecies, varieties, and forms of a species

For an `spp.` entry the genus and every former genus stand in for the names of its species, and the common names and the family are searched as well. Cultivars and near spellings need no search of their own.

### What blocks `not toxic`

The following block `not toxic` for a group. They support no warning, and the report names them. A hazard that is clearly about another group only does not block. That does not hold for a page that could not be read in full, or for a search that was left out or failed: these block every group they could cover, whatever the title says.

- a title or a search snippet that points to a hazard under any name that makes a list entry for the plant
- a page of any other reliable source about the plant that could not be read in full
- an opened page that reports a hazard under a common name that could mean this plant
- an opened page of a source that is never sufficient that reports a hazard under any name that makes a list entry for the plant, except under a shared synonym where the page shows that it means the other plant
- a hazard under a misapplied name, or for a former genus, where it supports no warning
- a search for hazards that was left out or failed

For a title, a snippet, or an unread page the block ends once the page itself, not its abstract, was read in full and shows no hazard for the plant, or only hazards that are clearly about other groups. A general statement such as "animals" covers the groups named under Groups, and for this block a hazard that names no group covers every group. For a single species, but not for a hybrid or cultivar without a species name, a page also ends the block when it ties the hazard only to other species and says nothing about the genus or family as a whole. A species named by a misapplied name of the plant is not such another species. One named by a shared synonym is, but only where the page shows by its common name, picture, or description that it means the other plant.

### What counts as an all-clear

A statement counts as an all-clear only if all of these hold:

- It covers the whole plant without a condition.
- The page's own sentences on effects and warnings were read.
- Where the page names the plant only by a synonym or a common name, that name stands for no other plant. A page that prints the accepted name passes, whatever common name stands beside it, unless the page shows that it means another plant.
- The page does not seem to repeat another list. If it does, it is not a source of its own.

A sentence about any plant material in general is neither a hazard nor a condition. Harm that needs a condition, such as bloat or nitrate, is a hazard. Mechanical harm, such as spines or choking, is a remark. Needle crystals of calcium oxalate are poisoning, not mechanical harm.

### Basis

A `toxic` status carries its basis: `corroborated` when three independent sources, at least one of them reliable, each report a hazard for this subject and this group; otherwise `precautionary`. For grazing animals the three sources are for horses or for ruminants, and the report says for which. For a single species, a statement about its genus, its family, the species of a variety, or a variety or cultivar of it, never counts toward `corroborated`; a nominal record and its species are the exception, in both directions; for a genus entry, a statement about its family or about a single species never does. **A precautionary warning is a warning**, not a weaker status, and the report never words it as a suspicion the reader may ignore.

Where a reliable source reports a hazard and others report none, the status is `toxic` and the disagreement is shown.

Edible parts do not change the status. Rhubarb is `toxic` with the leaf blade as the toxic part, and the edible stalk is named beside it. Where the toxic part is itself food for people, as with grapes and dogs, the report says so.

## Severity

The scale is Kamerplanter's: `none`, `mild`, `moderate`, `severe`. `none` is used only with `not toxic`. Severity applies to one group; it is never stated for the plant as a whole, and an `unknown` status has none. Only a reliable source sets a severity.

Every severity carries its origin:

- **`graded`** — a source graded the outcome for this group, and the table below translates its scale.
- **`derived`** — this process placed the reported effects or the reported potency in the table. This is the run's own reading, and the report says so.

| Severity | Reported effects in the group | BfR category | Bonn grade | CliniTox grade, always `derived` |
|----------|-------------------------------|--------------|------------|----------------------------------|
| `severe` | Death, organ failure, cardiac arrhythmia, respiratory failure, seizures, coma, paralysis, permanent damage, abortion | 3 | sehr giftig | stark giftig, sehr stark giftig |
| `moderate` | Persistent vomiting or diarrhoea, marked weakness, tremor, ataxia, or other effects that needed professional care | 2 | giftig | giftig |
| `mild` | Short-lived irritation of mouth, skin, or gut | — | gering giftig | schwach giftig |
| `unknown` | The source says only "toxic" | — | — | — |

Origin is decided per source. Where a source grades the group and also describes effects, both are placed in the table and the more cautious one is taken: `graded` if the grade decided, `derived` if the effects did; the other is reported beside it. Loss of consciousness counts as coma. Where only the grade could be read and not the entry's own page, the grade is a lower bound, and the report says that the true value may be higher. Effects that fit no row take the row whose effects are as grave as their worst part, in doubt the higher one, and the report says so. A grade that spans two rows takes the higher one. CliniTox grades **how little of the plant causes symptoms**, not how bad they are, which is why its grade is always `derived`. Where the same CliniTox page also describes effects and could be read in full, the effects decide and the grade is reported beside them; effects read only in part set a severity at least as high as the grade, and the report says that the true value may be higher.

Where sources lead to different severities, the more cautious one is proposed, whether it is `graded` or `derived`, and every differing value is shown with its source. The report also names how often the source saw the severe outcome, where the source says so, because the worst case is rarely the usual one. Where a main source that covers the group, or the page that set the severity, could not be read in full, the report says that the true value may be higher, unless it is already `severe`. A graver effect from a supporting source is named as a remark.

A grade with a condition ("in exceptional cases", "only in certain animals", "only the seeds in large amounts") keeps its condition in the report, and so does an effect. A CliniTox grade marked "speziesspezifisch" (depends on the animal species) or "in Ausnahmefällen" (in exceptional cases) sets no severity and no lower bound; the severity comes from the effects that were read, and where none could be read the severity is `unknown`. The same holds for "schwach giftig" and "giftig" where the page describes no effects for the group or none could be read, because the grade does not say how bad the outcome is and a missing page may describe deaths.

## Allergens

Contact and pollen allergens are reported in their own lines, each `yes`, `no`, or `unknown`, with sources. They do not change the status or the severity of any group. Skin irritation from a toxic sap is a poisoning effect and belongs to the status; an allergy is a sensitisation of some people and belongs here. The rule that missing data is `unknown` applies unchanged, `yes` needs one reliable source, and `no` needs three independent sources, at least one of them reliable, that name the plant and deny this allergy, and no reliable or supporting source that reports it; the run searches for the contact or pollen allergy first, in German and English, and the conditions for an all-clear statement and the blocks named under Status apply with the allergy in place of the hazard. A stored allergen is cleared only under that condition. A genus statement is marked as such and never supports `no` for a single species. A food allergy is reported as a remark.

## Comparison with the Kamerplanter record

The comparison is optional. Where the server is reachable and the species is in the catalog, the report shows the stored `toxicity` and `allergen_info` beside the judgement. Names are compared without hybrid signs, rank markers, and authors.

- The accepted name always counts, and so does a synonym of the plant itself. A misapplied name never does.
- Where another plant holds the synonym too, the common names, genus, or family stored in the record decide which plant it means. An entry they do not settle is a remark only.
- When a species is judged, an entry under the accepted name or a synonym of its nominal record is compared too, but only a warning or a higher severity may be proposed for it. The same holds for an entry of the species when its nominal record is judged.
- Any other entry for a parent species or for another record below the species is another plant's record. It is a remark and gets no proposal.
- Where the run is given a tenant, the garden's own catalog entries are compared too. Otherwise the report says that only the shared catalog was.
- Without a match or a reachable server the judgement is complete without the comparison, and the report names the reason: server not reachable, or species not in the catalog.

A stored value is not a source. It is the thing being checked, and it never counts toward a status.

A `null` `toxicity` and an absent one both mean "no data". The server returns it as an explicit `null` since `nolte/kamerplanter` commit `3652cee4b` of 2026-08-08; an older server omits it. The reference instance returned `null` for species without a value on 2026-12-31.

A proposal is directed at `nolte/kamerplanter` and follows the asymmetry: a hazard may be proposed from one reliable source and is marked `precautionary`; clearing a stored hazard needs the full condition for `not toxic`. Proposing a hazard from one source is the exception to the baseline process's rule that only three sources license a correction, and it holds only for adding a warning and for raising a stored severity. A stored severity is lowered only when three independent sources, at least one of them reliable, support the lower value, every main source was read in full, no source gives the stored value or a higher one, and none of children, dogs, and cats is `unknown` or has the severity `unknown`. The one stored value covers all three groups, so each of them that is `toxic` needs its own three sources. Otherwise it stays, and the value found is named beside it. A list without an entry supports no value.

The data model there cannot hold everything this process reports (read in its source on 2026-12-30):

| Reported here | In `Toxicity` and `AllergenInfo` there |
|---------------|---------------------|
| Status `unknown` for one group | No representation. `is_toxic_children`, `is_toxic_dogs`, and `is_toxic_cats` are booleans that default to `false` |
| Allergen `unknown` | No representation. `contact_allergen` and `pollen_allergen` default to `false` |
| Grazing animals | No field |
| Severity per group | One `severity` for all groups; the proposal gives the highest among children, dogs, and cats, and names a higher one for grazing animals, and every `toxic` group whose severity is `unknown`, beside it |
| Basis and origin | No field |

So a proposal that fills one group and leaves another `unknown` names the unknown group explicitly, because the stored `false` would read as an all-clear. The flat `toxicity_severity` field uses another scale (low, moderate, high) and is never mapped to or from this one.

## Output and boundaries

The report opens with what to do on suspected poisoning: call the poison information centre, or for an animal a vet, before anything else. It gives no treatment, no first aid, no dose, and no waiting time.

Then, per species: the matched name; one row per group with status, basis, severity, origin, and sources; toxic parts and compounds; edible parts that could be confused; allergens; disagreements; sources that could not be reached; and the comparison with the record.

The report states that the judgement was compiled by an AI from the cited sources and has not been reviewed by a toxicologist or a vet. No wording such as "verified", "confirmed safe", or "cleared" appears in it.

## Requirements

- **MUST** report children, dogs, cats, and grazing animals separately, and **MUST NOT** carry a finding from one group to another
- **MUST** report a missing, `null`, or unsupported value as `unknown`, and **MUST NOT** report it as not toxic
- **MUST** require, before reporting `not toxic`, three independent sources, at least one of them reliable, that name the subject and the group and call the plant harmless, and no reliable or supporting source reporting a hazard
- **MUST NOT** report `not toxic` when a main source that covers the group could not be read in full, and **MUST NOT** report it when a title, a search snippet, or an unread page of a reliable source about the plant leaves a hazard open, **MUST** search for hazards before it reports `not toxic`, and **MUST NOT** count an abstract or an incomplete page toward it
- **MUST** report `toxic` when one reliable source reports a hazard for the group, and **MUST** mark it `precautionary` unless three independent sources, at least one of them reliable, each report a hazard for the subject and the group
- **MUST NOT** count a test for a single toxin, or a conclusion drawn from missing literature, toward `not toxic`
- **MUST** say so when a hazard rests on a general statement that does not name the group
- **MUST** mark a hazard for a single species that rests on a genus, family, or parent-species statement as `genus level only`, `family level only`, or `species level only`, except a statement on the species of a judged nominal record, which counts in full for a hazard, and **MUST NOT** derive `not toxic` from such a statement
- **MUST** match the name against accepted names and synonyms before counting a source, and **MUST NOT** count a source that gives only an ambiguous common name
- **MUST NOT** judge a name without an accepted entry of its own that can mean several accepted plants, except under the genus rule above, and then **MUST** name the others and **MUST NOT** report `not toxic`
- **MUST** name, for grazing animals, the animals with and without evidence, and **MUST NOT** report `not toxic` for them without three independent sources each for horses and for ruminants
- **MUST** state the origin of every severity as `graded` or `derived`, and **MUST** report the severity as `unknown` when the source describes neither a usable grade nor effects
- **MUST** propose the more cautious severity where sources differ, and **MUST** show the differing values with their sources
- **MUST NOT** propose a lower severity than the stored one unless three independent sources, at least one of them reliable, support it for each `toxic` group among children, dogs, and cats, every main source was read in full, no source gives the stored value or a higher one, and none of children, dogs, and cats is `unknown` or has the severity `unknown`
- **MUST** name toxic parts, and **MUST** name an edible part that could be confused with them, without changing the status
- **MUST** report contact and pollen allergens apart from poisoning
- **MUST** cite only pages the run opened and whose author or publisher is stated, and **MUST** list a source it could not open, or that broke off, as not reachable or incomplete
- **MUST** point to the poison information centre or a vet before anything else, and **MUST NOT** give treatment, first-aid, or dose advice
- **MUST** state that the judgement is AI-compiled and not reviewed by a toxicologist or vet
- **MUST NOT** assert a toxicity fact from recall
- **MUST NOT** call any state-changing tool; corrections are proposals directed at `nolte/kamerplanter`
- **MUST** name every group and every allergen that stays `unknown` in a proposal, because the target model stores it as `false`, and **MUST** say of a stored `false` that it may be the default
- **SHOULD** search with the scientific name and with common names in German and English
- **SHOULD** compare with the Kamerplanter record when it is reachable, and **MUST** complete the judgement when it is not
- **MAY** use a source outside the reliable class's named list when it has the same standing, saying why it was counted

## Acceptance Criteria

- [ ] Every species has a result for all four groups
- [ ] No result is `not toxic` with fewer than three independent sources naming the subject and the group, at least one of them reliable, with a main source for the group not read in full, with an unread hint of a hazard, or without the search for hazards
- [ ] A name without an accepted entry of its own that can mean several plants is judged only under the genus rule, never as `not toxic`, and the report names the other plants
- [ ] A species for which nothing was found is `unknown` in all four groups
- [ ] Every `toxic` result cites at least one reliable source and carries its basis
- [ ] Every severity carries its origin, and a differing severity is shown with its source
- [ ] A result that rests on a genus, family, or parent-species statement, or on a source that does not name the group, says so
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
- Whether taking the worst reported effect says too little about the usual course. In the first 21 species most `toxic` results came out `severe`, including some whose sources call the severe outcome rare. The rule was confirmed for #123, and the frequency is reported beside it.
- How `nolte/kamerplanter` will represent `unknown` per group and grazing animals. Until it does, a proposal loses both when it is stored.

## Source

- Issue [#123](https://github.com/nolte/kamerplanter-goose/issues/123) and [the requirements elicited for it](../../../project/requirements/issue-123-plant-toxicity-assess.md); issue [#129](https://github.com/nolte/kamerplanter-goose/issues/129) for the special cases of names and blocks
- BfR, *Bekanntmachung einer Liste besonders giftiger Gartenpflanzen und einheimischer Pflanzen in der freien Natur*, 19 May 2021, [BAnz AT 02.07.2021 B4](https://www.bundesanzeiger.de/pub/publication/cb9rFDxrsetJdU4RBZu/content/cb9rFDxrsetJdU4RBZu/BAnz%20AT%2002.07.2021%20B4.pdf): categories 2 and 3 and their definitions
- CliniTox, University of Zurich, [explanation of the grades](https://www.vetpharm.uzh.ch/GIFTDB/PFLANZEN/pfl_erl.htm)
- Poison information centre Bonn, [plant list](https://gizbonn.de/giftzentrale-bonn/pflanzen)
- ASPCA Animal Poison Control, [toxic and non-toxic plants](https://www.aspca.org/pet-care/animal-poison-control/toxic-and-non-toxic-plants), with unpaged lists for [dogs](https://www.aspca.org/pet-care/animal-poison-control/dogs-plant-list), [cats](https://www.aspca.org/pet-care/animal-poison-control/cats-plant-list), and [horses](https://www.aspca.org/pet-care/animal-poison-control/horse-plant-list)
- `nolte/kamerplanter` at `cbb627772`: `src/backend/app/domain/models/species.py` (`Toxicity`, `AllergenInfo`), `src/backend/app/common/enums.py` (`ToxicitySeverity`), `src/backend/app/mcp_server/tools/species.py` (`SAFETY_CRITICAL_FIELDS`)
- Companion process: [species baseline verification](../species-baseline-verification/en.md)
- Recipe mechanics: [the Goose recipe project pattern](../../goose/recipe-project-pattern/en.md)
