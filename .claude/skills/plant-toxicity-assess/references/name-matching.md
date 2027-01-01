# Matching the plant name

Read by `plant-toxicity-assess` in step 1. "Step" means a step of that skill.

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
