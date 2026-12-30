# Requirements — Woody-plant care assessment (issue #122)

## Bounded context

- **What**: a project skill, a process spec, and a read-only recipe that judge one woody-plant care question (species, measure, region) from published sources: pruning, rejuvenation, hedge cutting, tree care, winter hardiness.
- **For whom**: owners of private gardens in Central Europe, and whoever maintains the pruning data in `nolte/kamerplanter`.
- **Out of scope**: legal permission and legal cutting periods; toxicity (`plant-toxicity-assess`); nutrition, watering, and pests; any write to a garden or to `nolte/kamerplanter`.

## Understanding KPI

- Thresholds: `τ_low = 0.4`, `τ_high = 0.8`, self-consistency `k = 2`, question budget = `8` (4 used, one of them the teach-back)
- `U_gate = min_d c_d` over required dimensions = **0.85**
- Termination: `saturation`

### Gap matrix

`c_d` is an ordering proxy, not a probability. `k = 2` divergent readings were generated per dimension; each divergence that changed the design became a question.

| Dimension | Applicable | `c_d` | Uncertainty source | Evidence event |
|---|---|---|---|---|
| `functional` | yes | 0.9 | specification | readings diverged on comparing the stored record; answered, then teach-back |
| `non_functional` | n/a — the output is a cited report from a single run; the issue sets no performance or volume target | | | |
| `constraints` | yes | 0.95 | none left | issue text (read-only, no legal permission), teach-back |
| `domain_objects` | yes | 0.9 | specification | readings diverged on when a question counts as decided; answered, then teach-back |
| `actors` | yes | 0.85 | interpretation | issue text; the operator raised no objection to the stated context |
| `acceptance_criteria` | yes | 0.95 | none left | seven criteria in the issue, teach-back |
| `edge_cases` | yes | 0.9 | specification | readings diverged on apparent conflicts between sources; answered, then teach-back |
| `scope_boundaries` | yes | 0.9 | specification | issue text; where the eight judgements are recorded was settled in the teach-back |

## Requirements

"Teach-back" is the operator's answer of 2026-12-30 to the summary of these requirements.

- **R1** — WHEN the recipe is given a species, a measure, and optionally a region, the skill SHALL return one judgement: decided, or open with the reason. Without a region it SHALL judge for Central Europe.
  - _dimension_: `functional` · _status_: `confirmed` · _source_: issue #122, teach-back
- **R2** — The skill SHALL call a question decided only when three independent sources agree (`established`). With two agreeing sources it SHALL stay open and name the tendency as `probable`.
  - _dimension_: `domain_objects` · _status_: `confirmed` · _source_: "Nur bei drei Quellen"
- **R3** — WHEN the sources themselves name a condition that explains a difference (region, cultivar group, tree species, goal), the skill SHALL split the question and judge each condition on its own. A conflict under the same condition SHALL lead to open, with both positions named and never averaged.
  - _dimension_: `edge_cases` · _status_: `confirmed` · _source_: "Frage aufteilen"
- **R4** — Every judgement SHALL carry its sources and one confidence level of `species-baseline-verify`.
  - _dimension_: `acceptance_criteria` · _status_: `confirmed` · _source_: issue #122
- **R5** — Months derived from a flowering or harvest period SHALL be marked as derived. UK and US months SHALL be marked as such and SHALL NOT be carried over to Central Europe unchecked.
  - _dimension_: `acceptance_criteria` · _status_: `confirmed` · _source_: issue #122
- **R6** — The output SHALL say that an AI compiled it and SHALL NOT present it as validated by a human expert.
  - _dimension_: `acceptance_criteria` · _status_: `confirmed` · _source_: issue #122
- **R7** — The skill SHALL name no legal permission. WHEN a recommendation falls into a possible restriction period, it SHALL say so and point to the hint data in `nolte/kamerplanter`.
  - _dimension_: `constraints` · _status_: `confirmed` · _source_: issue #122
- **R8** — WHERE the Kamerplanter server is reachable, the report SHALL show the stored value beside the judgement; otherwise the judgement SHALL still be produced and the missing comparison named. A correction SHALL be a proposal to `nolte/kamerplanter`, only for a decided judgement.
  - _dimension_: `functional` · _status_: `confirmed` · _source_: "Ja, wenn erreichbar"
- **R9** — The recipe SHALL call no state-changing tool.
  - _dimension_: `constraints` · _status_: `confirmed` · _source_: issue #122
- **R10** — `agronomy-review` and the new skill SHALL each state the boundary to the other.
  - _dimension_: `scope_boundaries` · _status_: `confirmed` · _source_: issue #122
- **R11** — The delivery SHALL include a recorded judgement or an open research point for each of the eight questions in the issue, posted as a comment on #122 and not stored in the repository.
  - _dimension_: `scope_boundaries` · _status_: `confirmed` · _source_: issue #122, teach-back

## Surviving assumptions / open risks

- ZTV-Baumpflege (FLL) is a paid standard. If only secondary sources quote it, it does not count as read, and a crown-care judgement may stay open.
- Under R2 several of the eight questions may end open. That satisfies R11.
