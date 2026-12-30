# Requirements — Plant toxicity assessment (issue #123)

## Bounded context

- **What**: a project skill, a process spec, and a read-only recipe that judge, per species, how toxic a plant is to children, dogs, cats, and grazing animals, from poison-control and veterinary sources.
- **For whom**: gardeners with children or animals, and whoever maintains the species data in `nolte/kamerplanter`.
- **Out of scope**: treatment advice; any write to a garden or to `nolte/kamerplanter`; the missing "unknown" state and the missing warning on the species page there; the 30 remaining species the issue lists as toxic without a severe rating.

## Understanding KPI

- Thresholds: `τ_low = 0.4`, `τ_high = 0.8`, self-consistency `k = 2`, question budget = `8` (5 used, one of them the teach-back)
- `U_gate = min_d c_d` over required dimensions = **0.85**
- Termination: `saturation`

### Gap matrix

`c_d` is an ordering proxy, not a probability. `k = 2` divergent readings were generated per dimension; each divergence that changed the design became a question.

| Dimension | Applicable | `c_d` | Uncertainty source | Evidence event |
|---|---|---|---|---|
| `functional` | yes | 0.9 | specification | readings diverged on input (names or `species_key`) and on comparing the record; answered, then teach-back |
| `non_functional` | n/a — the output is a cited report from a single run; the issue sets no performance or volume target | | | |
| `constraints` | yes | 0.95 | none left | issue text (read-only, no treatment advice), teach-back |
| `domain_objects` | yes | 0.9 | specification | readings diverged on grazing animals and on the severity scale; both answered, then teach-back |
| `actors` | yes | 0.85 | interpretation | issue text; the operator raised no objection to the stated context |
| `acceptance_criteria` | yes | 0.95 | none left | eight criteria in the issue, teach-back |
| `edge_cases` | yes | 0.85 | specification | readings diverged on genus-only sources; answered; edible parts confirmed in the teach-back |
| `scope_boundaries` | yes | 0.95 | specification | teach-back, which added the ten new garden species |

## Requirements

"Teach-back" is the operator's answer of 2026-12-30 to the eight-point summary; the answer confirmed all eight points and extended the last one.

- **R1** — WHEN the recipe is given one or more scientific names, the skill SHALL return one judgement per species, with a separate result for children, dogs, cats, and grazing animals.
  - _dimension_: `functional` · _status_: `confirmed` · _source_: "Namen, Abgleich wenn möglich", teach-back
- **R2** — WHERE the species is recorded in Kamerplanter and the server is reachable, the report SHALL also show the stored value and propose a correction; otherwise the judgement SHALL still be produced and the missing comparison named.
  - _dimension_: `functional` · _status_: `confirmed` · _source_: "Namen, Abgleich wenn möglich"
- **R3** — The status SHALL be one of toxic, not toxic, or unknown. WHEN a value is missing or unsupported, the skill SHALL report unknown, never not toxic.
  - _dimension_: `acceptance_criteria` · _status_: `confirmed` · _source_: issue #123, teach-back
- **R4** — The skill SHALL report "not toxic" only when three independent sources, at least one of them reliable, name both the species and the group, no reliable or supporting source reports a hazard, and every main source for the group could be read in full. (Tightened after the diff review; confirmed by the operator on 2026-12-30.) It SHALL search for hazards first, and an unread hint of a hazard SHALL block it. (Added after a later diff review.)
  - _dimension_: `acceptance_criteria` · _status_: `confirmed` · _source_: issue #123, teach-back
- **R5** — WHEN one reliable source reports a hazard, the skill SHALL issue a precautionary warning marked as such.
  - _dimension_: `acceptance_criteria` · _status_: `confirmed` · _source_: issue #123, teach-back
- **R6** — WHEN a source names only the genus, the skill SHALL count it directly for a genus entry (`spp.`), and for a single species only as a precautionary warning marked "supported at genus level only". It SHALL NOT derive "not toxic" from it.
  - _dimension_: `edge_cases` · _status_: `confirmed` · _source_: "Warnung ja, Entwarnung nie"
- **R7** — The skill SHALL report grazing animals as one result carrying the most cautious value, naming the animals it is supported for and those without evidence. It SHALL report "not toxic" only with three independent sources each for horses and for ruminants. (Tightened after the diff review; confirmed by the operator on 2026-12-30.)
  - _dimension_: `domain_objects` · _status_: `confirmed` · _source_: "Ein Urteil, Tierart genannt"
- **R8** — The severity SHALL use Kamerplanter's scale (none, mild, moderate, severe). WHEN a source describes effects, the skill SHALL map them through a fixed table in the spec and mark the grade as derived; WHEN it also grades the outcome, the more cautious value counts; a CliniTox grade measures potency, so there the effects decide where they could be read in full; WHEN it gives neither a usable grade nor effects, the severity SHALL be unknown. (Tightened after the diff review.)
  - _dimension_: `domain_objects` · _status_: `confirmed` · _source_: "Aus Symptomen ableiten, markiert"
- **R9** — WHEN sources disagree on severity, the skill SHALL propose the more cautious value and show the disagreement.
  - _dimension_: `acceptance_criteria` · _status_: `confirmed` · _source_: issue #123, teach-back
- **R10** — WHERE a plant has edible parts, the status SHALL NOT change because of them; the skill SHALL name the toxic parts and the edible ones.
  - _dimension_: `edge_cases` · _status_: `confirmed` · _source_: teach-back
- **R11** — The skill SHALL report contact and pollen allergens apart from poisoning.
  - _dimension_: `functional` · _status_: `confirmed` · _source_: issue #123, teach-back
- **R12** — On suspected poisoning the output SHALL point to the poison information centre or a vet before anything else, SHALL give no treatment advice, and SHALL NOT present an AI judgement as validation by a toxicologist or vet.
  - _dimension_: `constraints` · _status_: `confirmed` · _source_: issue #123, teach-back
- **R13** — The recipe SHALL call no state-changing tool.
  - _dimension_: `constraints` · _status_: `confirmed` · _source_: issue #123, teach-back
- **R14** — `species-baseline-verify` and `agronomy-review` SHALL refer toxicity questions to this skill.
  - _dimension_: `functional` · _status_: `confirmed` · _source_: issue #123, teach-back
- **R15** — The delivery SHALL include sourced judgements per group for the eleven severe species and the ten new garden species, posted as a comment on #123 and not stored in the repository.
  - _dimension_: `scope_boundaries` · _status_: `confirmed` · _source_: "Kommentar an #123", "Neue Gartenarten auch"

## Surviving assumptions / open risks

- "Reliable source" for R5 covers poison information centres, BfR, CliniTox, ASPCA, and sources of the same standing. The spec has to say what "same standing" means; the operator confirmed the wording, not a list.
- Whether each group can be supported at all is unknown before the research. Many results may be "unknown", and that satisfies R3.
