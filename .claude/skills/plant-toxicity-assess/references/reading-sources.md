# Reading the sources

Read by `plant-toxicity-assess` before step 2. "Step" means a step of that skill.

## Entries and complete lists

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

## Known traps per source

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
