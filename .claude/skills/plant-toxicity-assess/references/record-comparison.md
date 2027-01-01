# Comparing with the Kamerplanter record

Read by `plant-toxicity-assess` in step 6. "Step" means a step of that skill. Every tool named here only reads.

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
