# Release rules: prey match and setting

Read by `pest-pressure-assess` and `pest-ipm-planning`. Both apply these two rules as written here and restate neither. When this file cannot be read, recommend no release and say so.

## Prey match

Applies to an entry of `beneficials[]` only. A release listed in `treatments[]` is a treatment and has no `preys_on`.

**A value of `preys_on` matches** when it names the pest itself or a group the pest belongs to, as a slug, a scientific name, a common name, a genus or a family; one matching value is enough. The values are catalogue slugs (`spider_mite`, `aphid`), so never expect the scientific name there: `spider_mite` and `Tetranychidae` both match `Tetranychus urticae`.

No match: a value naming another species, even one of the same group (`thrips_frankliniella` for `Echinothrips americanus`), one narrower than the pest as recorded, or one whose meaning is not plain.

| `preys_on` | Result |
|---|---|
| at least one value matches | the enemy takes this pest; quote the value |
| has values, none matches | a finding against the catalogue, not a measure |
| null, empty or absent | "prey not recorded"; the enemy is not recommended |

## Setting

Applies to every release: an entry of `beneficials[]`, and an entry of `treatments[]` with `application_method: release`.

An **enclosed** setting meets the rule: stated by the caller, or read from a site type or location that names an enclosure (greenhouse, tent, indoors), which is then named as inferred. `frost_sensitivity` and `hardiness_zones` describe the species, not where the plant stands, and never settle it.

Otherwise only an entry that itself names one of these organisms, in its name or `scientific_name`, meets it:

| The entry itself names | open setting | setting not known |
|---|---|---|
| *Trichogramma*, any species | met | met |
| *Chrysoperla carnea* or *Adalia bipunctata* | met, as larvae only | met; outdoors as larvae only |
| anything else, a family or group included (`Chrysopidae`, `Coccinellidae`, `Phytoseiidae`) | not met | not met |

Never add an organism to the table.

- **Not met**: not recommendable, with "open setting" or "setting not known". Give as reason that released enemies can disperse and that native species should be used outdoors, never that the release would not work there.
- **Met by this table**: say that the exception settles the setting and not the effect, and for the two limited to larvae that the person should order larvae, not eggs or adults.
