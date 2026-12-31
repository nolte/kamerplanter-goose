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

**Find the accepted name.** Look the name up in WCVP or an equivalent taxonomic source. POWO refuses automated requests; GBIF hosts WCVP as a dataset: `https://api.gbif.org/v1/species?datasetKey=f382f0ce-323a-4091-bb9f-add557f3a9a2&name=<name>`.

- That query knows only the bare name. Leave out `×` or `x`, `subsp.`, `ssp.`, `var.`, `f.`, the author and a cultivar name (`Fragaria ananassa`, `Beta vulgaris vulgaris`, `Hedera helix helix`). If the input names a rank and an entry has it, ignore the entries at other ranks.
- GBIF's `species/match` searches its own backbone instead. Accept its answer only with `matchType` `EXACT` at the rank asked for. If the name was found only there, use its `acceptedUsageKey`, or its `usageKey` where that is absent, with `datasetKey=d7dddbf4-2cf0-4f39-9b2a-bb099caae36c` in the searches below.
- For an `spp.` entry, search both for the genus name without `spp.`. There, an answer at rank `GENUS` with exactly that genus name is a match, also when `matchType` is `HIGHERRANK`.
- Every other `FUZZY` or `HIGHERRANK` answer is no match: report the suggested name and judge nothing.

**Decide which plant it is.** An entry that is not `ACCEPTED` and names no accepted plant, such as one with the status `DOUBTFUL`, points to none: leave it out here and name it in the remarks. If no entry is left, the name is not matched. Take the first line that fits:

1. An entry has the status `ACCEPTED`: judge that one.
2. The name is a genus name that is only a synonym (`Azalea`, `Sansevieria`): not matched, because its species may have moved to another genus than the one it points to. *Azalea* points to *Kalmia*, but garden azaleas are *Rhododendron*. Name the genus it points to and the one its garden plants belong to now, and ask for one.
3. All entries point to the same accepted species, variety or subspecies: judge that one and name it in the heading. The same holds for a `SYNONYM` answer of `species/match`.
4. The entries point to different plants, and all of this holds: exactly one of these plants is in the genus of the given name; its entry is a synonym, not `MISAPPLIED`; and none of the plants in another genus carries the epithet of the given name, at any rank and with any ending. Judge the one in the genus and name it in the heading. Say directly under the heading that the given name is ambiguous, name every other plant with its author, and ask for the accepted name. The given name stays ambiguous, so under it no group is `not toxic` and no allergen is `no`; they are `unknown` instead. *Dracaena marginata* is judged as *Dracaena reflexa* var. *angustifolia*, and *Aloe purpurea* is named.
5. The entries point to different plants in any other way: not matched. List each accepted name it can mean, with its author, and ask for one. *Prunus dulcis* can mean the almond (*Prunus amygdalus*) or *Prunus avium*. An epithet that reappears in another genus shows that the species was moved there: *Aloe variegata* is mostly the houseplant now called *Gonialoe variegata*, and only an obscure use of the name points to *Aloe vera*. *Viburnum macrophyllum* can mean *Hydrangea macrophylla*.

A cultivar with a species name (`Nerium oleander 'Album'`) is matched when its species is; judge it as that species. A cultivar or trade hybrid without one (`Lilium 'Stargazer'`) is matched when its genus is; judge it by the hybrid rule in step 3. For any other name of which only the genus is found, propose the `spp.` entry.

**Collect the synonyms.** The query by name returns none. One search returns those of a record and of everything below it: `https://api.gbif.org/v1/species/search?datasetKey=f382f0ce-323a-4091-bb9f-add557f3a9a2&highertaxonKey=<key>&status=SYNONYM&status=HOMOTYPIC_SYNONYM&status=HETEROTYPIC_SYNONYM&status=PROPARTE_SYNONYM&status=MISAPPLIED&limit=30&offset=0`, with the WCVP `key` of the accepted record.

- Read page by page until `endOfRecords`; a larger page is cut off by the fetch tool. That field stands before the results, so also check that you saw as many names as `count` says.
- The field `accepted` names the plant each synonym belongs to.
- The same search with `status=ACCEPTED` alone lists the varieties and subspecies.
- For a plant below species rank, search with the key of its species.
- For an `spp.` entry, search with the key of the genus and note every former genus in the names: *Scindapsus aureus* belongs to `Epipremnum spp.`, although *Scindapsus* is still a genus of its own.
- A large genus has thousands of names. Read them all only before `not toxic`, and until then use the synonyms of the genus itself (`/species/<key>/synonyms?limit=30&offset=0`, page by page; this answer has no `count`). If you did not read them all, the group cannot be `not toxic`, and the report says so.
- Where a source has a hazard under a name whose common name fits the genus, such as *Azalea* for *Rhododendron*, look that name up with its species.
- Note every synonym and every misapplied name; a poison source often files the plant under an older name. While one of these searches was not read to its end, no list counts as having no entry for the plant.

**Names below the species.** These definitions hold for all steps:

- "Variety or subspecies" includes a form and every other rank below the species.
- A **nominal record** repeats the species' name; there can be more than one. Examples: *Beta vulgaris* subsp. *vulgaris* or *Hedera helix* f. *helix*. WCVP files many former species names there: *Beta vulgaris* has no synonym of its own, its nominal record over a hundred, among them *Beta cicla*.
- When the species is judged, a statement under the accepted name or a synonym of its nominal record counts in full for a hazard, also toward `corroborated`, and never for an all-clear.
- When a nominal record is judged (*Hedera helix* f. *helix*, or *Philodendron scandens*, which leads to *Philodendron hederaceum* var. *hederaceum*), a statement under the accepted name or a synonym of its species, or of the species' other nominal records, counts in the same way: in full for a hazard, also toward `corroborated`, and never for an all-clear. Say in the remarks that the sources name the species.
- When a variety or subspecies other than the nominal record is judged, all these names count as names of its parent species.
- A **shared synonym** is one that, without its author, another plant holds too, as its accepted name or as a synonym: *Jacobaea vulgaris* is an old name of *Senecio vulgaris* and the accepted name of ragwort, *Prunus dulcis* an old name of the almond and of *Prunus avium*. Before a hazard counts under a synonym, look that name up as above. If it is shared, the page's common name, picture or description decides which plant it means, and the hazard counts for that plant only. If the page does not show it, the hazard supports a precautionary warning, never `corroborated`, with a remark that the name is shared. A shared synonym never supports an all-clear.
- A **misapplied name** has the status `MISAPPLIED`. It properly belongs to another plant: *Solanum sodomeum* was used for *Solanum linnaeanum*. It makes a list entry, and a hazard under it blocks `not toxic`. It supports no warning, unless the page shows that it means the plant you judge, and never an all-clear.
- Every other synonym counts like the plant it belongs to.

If the lookup service does not answer, the result is `name lookup not reachable`, which is not the same as no match. Judge nothing, and say that this is not an all-clear.

### 2. Open the sources

Search with the scientific name and with common names in German and English. Try these first:

| Source | Covers | Where |
|--------|--------|-------|
| BfR list of particularly toxic plants | Children | `https://www.bundesanzeiger.de/pub/publication/cb9rFDxrsetJdU4RBZu/content/cb9rFDxrsetJdU4RBZu/BAnz%20AT%2002.07.2021%20B4.pdf` |
| Poison information centre Bonn | People, graded per plant | `https://gizbonn.de/giftzentrale-bonn/pflanzen` (each entry links to a page with symptoms) |
| CliniTox, University of Zurich | Animals, graded per species. Counts as covering children too, unless its pages for the plant were read in full and have no section on people | index of scientific names: `https://www.vetpharm.uzh.ch/GIFTDB/indexL.htm`; open the effects page through the link on the plant's `_bot` page |
| ASPCA Animal Poison Control | Dogs, cats, horses | one unpaged list per animal: `https://www.aspca.org/pet-care/animal-poison-control/dogs-plant-list`, `https://www.aspca.org/pet-care/animal-poison-control/cats-plant-list`, `https://www.aspca.org/pet-care/animal-poison-control/horse-plant-list` |

Then, where a group is still open: other poison information centres, veterinary faculties, the MSD/Merck manuals, peer-reviewed toxicology.

**A page counts only when you opened it.** A search snippet shows that a page exists and supports nothing. A page you could not open goes on the "not reachable" list. An abstract counts, marked `abstract only`; a title alone does not. A page that broke off counts only for what it shows, and goes on the same list as incomplete. An abstract or an incomplete page supports a hazard only, never an all-clear.

What you could not read can still block an all-clear; see "Before `not toxic`" in step 4.

Classify each opened source:

- **Reliable**: poison information centres for people or animals (such as Pet Poison Helpline), BfR, CliniTox, ASPCA, veterinary faculties, MSD/Merck manuals, peer-reviewed toxicology, or a body whose task is poisoning (say why it counts).
- **Supporting**: university extension services, botanical gardens, RHS. Counts toward an all-clear and, when it reports a hazard, prevents one. Never carries a warning alone.
- **Never sufficient**: Wikipedia, AI-generated text, shops, gardening portals, forums, and any page that does not say who wrote or published it.

Two sources that quote the same list or study, or that come from the same institution or author, are one source. If an institution contradicts itself, the hazard counts and both statements are shown.

### 3. Assign what each source says

Record per source: the plant name it uses, the group it names, hazard or no hazard, its own grade, the effects it describes, the plant parts, the compounds, and any condition ("only the seeds", "in exceptional cases").

**Which plant.** The definitions under "Names below the species" in step 1 come first. A statement about the genus counts in full for an `spp.` entry. For such an entry, a hazard stated for a genus that is a synonym of it (*Bryophyllum* for `Kalanchoe spp.`) supports a precautionary warning, naming that genus, and never an all-clear. A hazard stated for a former genus that is still accepted, or that is a synonym of another genus (*Scindapsus* for `Epipremnum spp.`), only blocks `not toxic`, because only some species came from it. Exception: the page shows by a species name, common name, picture or description that it means plants of the judged genus. Then it supports a precautionary warning, naming the former genus, and never an all-clear: a page that grades "Azalea" and shows garden azaleas warns for `Rhododendron spp.`. For a single species a statement about its genus, or about a genus it was formerly placed in, supports a hazard only, marked `genus level only`, and never an all-clear. A statement about the whole family does the same, marked `family level only`, for a single species and for an `spp.` entry. For a variety or subspecies other than a nominal record, a statement about its species supports a hazard only, marked `species level only`. A statement about a variety, subspecies or cultivar of the species supports a precautionary warning for the species, naming the variety, and never an all-clear. A statement about one species supports a precautionary warning for an `spp.` entry, naming the species. A statement about a sister species does not count for a single species. A common name without a species ("maple") does not count either; report it as a remark. A fungus growing on the plant counts as a hazard with that condition named; an applied chemical does not. A page that covers several plants counts for the plants it names. A trade hybrid without sources of its own is treated as a single species, so a genus statement supports a hazard only.

**Which group.** Nothing carries over from one group to another. General statements support a hazard for the groups they cover, always `precautionary` and marked `group not named`: "people" for children, "pets" or "small animals" for dogs and cats, "animals" for dogs, cats and grazing animals, "livestock" for grazing animals. They never support an all-clear. One exception: a poison centre's list for people names children, for a hazard only. For grazing animals, note which animal the source means: horse, cattle, sheep, goat, or another.

### 4. Set status and severity per group

| Status | Condition |
|--------|-----------|
| `toxic` | One reliable source reports a hazard. Basis `corroborated` when three independent sources, at least one of them reliable, each report a hazard for this subject (for a single species, not only its genus, family, parent species, or a variety or cultivar of it, where a nominal record and its species count for each other; for an `spp.` entry, not only its family or single species of the genus) and this group. For grazing animals: three for horses, or three for ruminants, and the report says for which. Otherwise `precautionary` |
| `not toxic` | All of these: three independent sources, at least one of them reliable, name this subject and this group and state that it is harmless; no reliable or supporting source reports a hazard; nothing under "Before `not toxic`" blocks it; every source in the step 2 table that covers the group was read in full. For grazing animals: three sources for horses and three for ruminants, where one source may count for both |
| `unknown` | Everything else |

If you hesitate between `not toxic` and `unknown`, it is `unknown`. Absence from a list of toxic plants is not evidence of anything. A test for one toxin, or "no reports found in the literature", is not a statement that the plant is harmless. A step 2 source you could not read in full may hold the hazard, so a group that would otherwise be `not toxic` stays `unknown`. A warning from another reliable source stands: the group is `toxic`. A step 2 source counts as read when its list or index was read and has no entry for the plant, or when CliniTox calls the plant non-toxic and its `_bot` page was read. Neither is evidence for an all-clear.

A list has an entry for the plant when it names one of these. If you are not sure, it is an entry.

- the accepted name, a synonym, or a misapplied name of the plant
- the genus, or the genus of a synonym
- the family as a whole, not the family field of another plant's entry
- the species of a variety or subspecies
- a variety, subspecies or cultivar of the species
- for an `spp.` entry, any species of the genus or a former name of one
- a German or English common name of the plant
- a near spelling of one of these; lists contain misspelled names

An entry that reports a hazard and that you cannot tie to the plant for certain blocks `not toxic`, supports no warning, and goes into a remark. An entry under a shared synonym is the exception: step 1 says how it counts.

Where a list entry has its own page, open it too; the source is read only then, and effects described there are a hazard even where the list says "ungiftig". A list counts as read only when you saw all of it; one page of a paged list is not the list. For the ASPCA lists the whole part "Plants Toxic to …", up to the heading "Plants Non-Toxic to …", is enough to look for a hazard. They are sorted by common name, so check the scientific name of every entry. The fetch tool shows only the first part of a long page, summarises the next and drops the rest. A summary, or an answer about the page, is not reading it. Call the tool again with the same address and an `offset` where the shown text ended, step by step, until you saw the end marker yourself: for ASPCA the heading "Plants Non-Toxic to …", for the other lists the last entry. Start each time a little before the last entry you saw, so that this entry appears again, and ignore a larger `offset` that the tool suggests. With a gap between two parts, or without the end marker, the list was not read in full.

**Before `not toxic`**, search for the opposite. Search every kind of name that makes a list entry for the plant (see above): the accepted name, the German and English common names, the genus, the genus of a synonym, the family, the parent species of a variety or subspecies, the accepted subspecies, varieties and forms of a species, every synonym, and every misapplied name; for a synonym or misapplied name below species rank its species name is enough. For an `spp.` entry, the genus and every former genus noted in step 1 stand in for the names of its species; search the common names and the family as well. Several names may share one query. Cultivars and near spellings need no search of their own. Search with "toxic", "poisoning", "giftig" and "Vergiftung"; several words may share one query. Open what a reliable or supporting source has on it. Then check both lists.

An all-clear counts only when:

- it covers the whole plant without a condition. "Ripe fruit is safe" or "safe in small amounts" does not count, and a source that calls the plant harmless but describes an effect in the group reports a hazard. A sentence about any plant material in general, such as the ASPCA note that eating any plant may upset the stomach, says nothing about this plant: it is neither a hazard nor a condition.
- you read the page's own sentences on effects, symptoms, warnings and exceptions. Read the page's text to its end, with `offset` as for the lists; an answer about the page, or one that only says "non-toxic", is not reading it.
- nothing suggests that the page repeats another list. Otherwise both are one source.
- where the page names the plant only by a synonym or a common name, that name does not also stand for another plant. A page that prints the accepted name passes, whatever common name stands beside it ("Spider Plant (*Chlorophytum comosum*)"), and even where WCVP lists the accepted name as misapplied to another plant, unless the page shows that it means the other plant.

These block `not toxic` for a group. They support no warning; name them in the remarks. A hazard that is clearly about another group only does not block. That does not hold for a page you could not read in full, or for a search left out or failed: these block every group they could cover, whatever the title says.

- a title or snippet that points to a hazard under any name that makes a list entry for the plant (see above)
- a page of a reliable source about the plant that you could not read in full
- an opened page that reports a hazard under a common name that could mean this plant
- an opened page of a source that is never sufficient and that reports a hazard under any name that makes a list entry for the plant, except under a shared synonym where the page shows that it means the other plant
- a hazard under a misapplied name of the plant (step 1), or for a former genus of an `spp.` entry that is no synonym of it (step 3), where it supports no warning
- a search from the paragraph above that you left out or that failed

A title, a snippet or an unread page stops blocking only when you read the page itself in full, not its abstract, and it shows no hazard for the plant, or only hazards that are clearly about other groups. A general statement such as "animals" covers the groups named in step 3, and for this block a hazard that names no group covers every group. For a single species, but not for a hybrid or cultivar without a species name, a page also ends the block when it ties the hazard only to other species and says nothing about the genus or family as a whole. A species named by a misapplied name of the plant is not such another species. One named by a shared synonym is, but only where the page shows by its common name, picture or description that it means the other plant: a page on *Prunus dulcis* that shows the almond does not block *Prunus avium*.

Harm that needs a condition, such as bloat or nitrate build-up, is a hazard; name the condition. Mechanical harm, such as spines or choking, is not poisoning; name it in the remarks. Needle crystals of calcium oxalate are poisoning, not mechanical harm.

Severity, only for `toxic`, and only from a reliable source (`not toxic` takes `none`, `unknown` takes a dash):

| Severity | Effects reported in this group | BfR | Bonn | CliniTox |
|----------|--------------------------------|-----|------|----------|
| `severe` | Death, organ failure, cardiac arrhythmia, respiratory failure, seizures, coma, paralysis, permanent damage, abortion | 3 | sehr giftig | stark giftig, sehr stark giftig |
| `moderate` | Persistent vomiting or diarrhoea, marked weakness, tremor, ataxia, or other effects that needed professional care | 2 | giftig | giftig |
| `mild` | Short-lived irritation of mouth, skin or gut | — | gering giftig | schwach giftig |
| `unknown` | The source says only "toxic" | — | — | — |

- Mark the origin: `graded` for a BfR or Bonn grade, or another source's own outcome grade. `derived` when you placed effects in the table, and always for CliniTox, whose grade says how little of the plant causes symptoms and not how bad they are.
- Where a CliniTox page describes effects, the effects decide; report its grade beside them.
- Where a CliniTox page describes no effects for this group, or none could be read, "schwach giftig" and "giftig" set no severity: they do not say how bad the outcome is, and a missing page may describe deaths. Without another source the severity is `unknown`, and the report shows the grade. "stark giftig" and "sehr stark giftig" still give `severe`. Effects you did see set a severity, at least as high as the grade. In every such case say that the CliniTox effects are missing or incomplete and that the true value may be higher.
- A CliniTox grade marked "speziesspezifisch" or "in Ausnahmefällen" sets no severity. Effects you did see then set it on their own, without the grade as a lower bound; if none could be read, the severity is `unknown`.
- Where a source other than CliniTox grades this group and also describes effects, place both and take the more cautious one: `graded` if the grade decided, `derived` if the effects did. Report the other beside it. Loss of consciousness counts as coma. Where only the grade could be read and not the entry's own page, the grade is a lower bound: say that the described effects are missing and that the true value may be higher.
- Effects that fit no row take the row whose effects are as grave as their worst part, and in doubt the higher one. Say so.
- A grade that spans two rows takes the higher one.
- Where sources differ, take the more cautious severity, graded or derived, and list the others with their sources. Add how often the severe outcome was seen, and under which condition ("after very large amounts"), where the source says it.
- Where a step 2 source that covers the group, or the page that set the severity, could not be read in full, say that the true value may be higher, unless it is already `severe`. Where a supporting source reports a graver effect, name it in the remarks.
- Edible parts change nothing. Name the toxic part, and beside it the edible one that could be confused with it. Where the toxic part is itself food for people, say so.

### 5. Read allergens apart

Contact allergen and pollen allergen: `yes`, `no` or `unknown`, each with sources. `yes` needs one reliable source. `no` needs three independent sources, at least one of them reliable, that name the plant and deny this allergy, and no reliable or supporting source that reports it. Before `no`, search the same names: for the contact allergen with "contact allergy", "contact dermatitis", "Kontaktallergie" and "Kontaktdermatitis", for the pollen allergen with "pollen allergy", "hay fever", "Pollenallergie" and "Heuschnupfen". The conditions and blocks under "Before `not toxic`" apply to `no` as well, with this allergy in place of the hazard. Mark evidence that is genus level only; it never supports `no` for a single species. A food allergy goes into a remark. Irritation by a toxic sap belongs to step 4, not here.

### 6. Compare with the record

Where the `kamerplanter` server answers, page through `mcp__kamerplanter__list_species` (`limit` 100, `offset` rising until `total`) to find the `species_key`. Look for the name as given, the accepted name and every synonym of the plant itself. Leave out `x`, `×`, `subsp.`, `ssp.`, `var.`, `f.`, `spp.` and the author on both sides before you compare: the catalog may hold `Fragaria x ananassa` or `Rhododendron spp.`.

- The accepted name always matches. A synonym with the status `MISAPPLIED` does not match.
- For a shared synonym, the common names, genus or family stored in the record decide which plant it means (*Dracaena marginata* is a synonym in *Dracaena* and in *Aloe*). If they do not settle it, name the entry in the remarks, and propose no correction for it.
- When you judge a species, an entry under the accepted name or a synonym of its nominal record (step 1) is compared too, but only to add a warning or raise a severity, never to clear or lower a stored value. The same holds the other way round: when you judge a nominal record, for example because an old name led to it (*Philodendron scandens*), an entry of its species is compared within the same limit.
- Any other entry under a name of the parent species, or of another record below the species, is a record of another plant: name it in the remarks, and propose no correction for it.
- A genus entry matches a genus entry only, never a species of the genus.

Then call `mcp__kamerplanter__get_species_info` and read `toxicity` and `allergen_info`. A `null` and an absent field both mean "no data". If you were given a tenant, pass it as `tenant` to both tools: only then do they include the garden's own species. Without one, say that only the shared catalog was compared. If the server rejects the tenant, say so and compare with the shared catalog only.

Say which name matched, and report every record if several names match. Report a stored `false` as `false (may be the default, not an all-clear)`: the model there defaults to it.

If the server does not answer or the species is not in the catalog that `list_species` returns, name that as the result of this step and keep the judgement.

A stored value is what is being checked. **It is never a source.**

Proposal, directed at `nolte/kamerplanter`:

- Add a hazard: one reliable source is enough, marked `precautionary`.
- Clear a stored hazard: only with the full condition for `not toxic`, and a stored allergen only with the full condition for `no`.
- Raise a stored severity: one reliable source is enough, as for a new hazard.
- Lower a stored severity: only when three independent sources, at least one of them reliable, support the lower value, every step 2 source was read in full, no source gives the stored value or a higher one, and none of children, dogs and cats is `unknown` or has the severity `unknown`. The one stored value covers all three, so each of them that is `toxic` needs its own three sources. A list without an entry supports no value. Otherwise keep the stored value and name the one found beside it.
- Name every group and every allergen that stays `unknown`. The model there stores `is_toxic_children`, `is_toxic_dogs`, `is_toxic_cats`, `contact_allergen` and `pollen_allergen` as booleans that default to `false`, so an unnamed unknown turns into an all-clear.
- Grazing animals have no field there. Say so.
- One `severity` covers all groups there: propose the highest among children, dogs and cats, and name the group it comes from. Name a higher value for grazing animals beside it, never as the stored value. Name every `toxic` group whose severity is `unknown`; the stored value does not cover it.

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

- Grazing animals, evidence for: <animals> · no evidence for: <animals> · corroborated for: <horses, ruminants, both, or none>
- Toxic parts and compounds: <...>
- Edible parts that could be confused: <... or none found>
- Contact allergen: <yes | no | unknown> · Pollen allergen: <yes | no | unknown>, with sources
- Genus, family or species level only: <groups, or none> · Group not named: <groups, or none>
- Disagreements: <value and source each, or none>
- Remarks: <evidence that does not count and why, or none>
- Not reachable or incomplete: <sources, or none>
- Kamerplanter record: <stored value, "no data", "not in the shared catalog", "not in the catalog of tenant <name>", or "server not reachable">
- Proposal: <...>
```

Number the sources and list each once with its address, below the last species.

## Hard rules

- **Never** report a missing, `null` or unsupported value as not toxic. It is `unknown`.
- **Never** report `not toxic` with fewer than three independent sources that name the plant and the group; for grazing animals, three for horses and three for ruminants.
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
- CliniTox entries carry animal-specific notes under the grade. For *Fagus sylvatica* the plant is graded weakly toxic and the horse strongly toxic, so reading only the headline grade misses the horse.
- CliniTox has several pages per plant: a `_bot` page (description, toxic parts, grade) and a `_tox` page (effects per animal). Their numbers often differ: *Zamioculcas* has `0190_bot.htm` and `0123_tox.htm`, and `0190_tox.htm` is another plant. Follow the `_tox` link under "Toxikologie / Giftigkeit" on the `_bot` page, not one under the plants it can be confused with, never build the address, and check that the page names the plant, its genus or its family. The `_tox` page pauses for about a minute after "Hauptwirkstoffe" and then sends the effects. A short timeout cuts it off there without an error. If the effects per animal are missing, the page is incomplete; the `_bot` page still carries the grade. Say so.
- CliniTox pages cover several plants, and a finding can belong to another one: the cattle finding on the *Hemerocallis* page is about *Narthecium*.
- A plant that CliniTox calls non-toxic has only the `_bot` page, and the verdict names no animal. It counts for no group.
- The BfR document is a PDF. The web fetch tool may save it to a file instead of showing its text; read that saved file. If its text still cannot be read, report it as not reachable.
- In headless runs on 2026-12-30 the CliniTox `_tox` page timed out. Report it as not reachable. Never fill the gap from memory.
- The Bonn grade does not cover the worst case: azaleas are "gering giftig" there, and the same page names seizures.
- The ASPCA lists are far longer than one fetch shows: on 2026-12-30 the cat list stopped at "Hellebore", and the end of the page was not read at all.
- GBIF's synonyms of a genus can be incomplete: those of *Rhododendron* do not include *Azalea*. Search the common names too.
- The ASPCA overview `toxic-and-non-toxic-plants` and its pages per letter are paged (`?page=1` and on), and the first page holds only a few plants. The three lists per animal are not paged and hold a toxic and a non-toxic part.
- The ASPCA site uses two paths, `/animal-poison-control/` and `/aspca-poison-control/`, and forwards between them. A plant without its own page can show the general list with no error: check that the page names the plant.
- `get_species_info` returns `toxicity` as an explicit `null` since `nolte/kamerplanter` commit `3652cee4b` (2026-08-08), read in the server's source. An older server leaves the field out.
