# Woody-Plant Care Assessment

Status: draft
Portfolio-Scope: local

## Context

Garden owners ask when and how hard to cut a shrub, a hedge, or a tree, whether it recovers from a hard cut, and whether it survives the winter. Published advice differs, often because the sources mean another region, another cultivar group, or another goal. The pruning data in `nolte/kamerplanter` was compiled by an AI on 2026-12-30, and several of its questions stayed open for that reason. This spec governs how a run answers one such question from published sources, and how it says that the sources do not settle it.

A wrong month usually costs a year of flowers. A wrong hard cut can cost the plant. Both look equally certain in a fluent answer, so **a question is decided only when three independent sources agree**.

## Goals

- One judgement per question, decided or open, with its sources and a confidence level.
- Differences between sources explained by the condition the sources name, or left open with both positions.
- A visible origin for every month: stated for the region, stated for another region, or derived.
- A proposal that `nolte/kamerplanter` can act on, only where the question is decided.

## Non-Goals

- Legal permission, legal cutting periods, and nest protection rules. They belong to the hint data in `nolte/kamerplanter`.
- Toxicity, which [plant toxicity assessment](../plant-toxicity-assessment/en.md) governs.
- Nutrition, watering, and pests as such. A disease matters here only where a cut lets it in or is a reason for or against the cut.
- Review of a recipe or a report, which [grower persona review](../grower-persona-review/en.md) governs.
- The safety of a particular tree. No run can see it.
- Writing to a garden or to `nolte/kamerplanter`.

## The question

A question has a plant, a measure, and a region. The plant is a scientific name, a genus, or a named group of woody plants such as "deciduous garden trees" or "stone fruit". A cultivar or cultivar group belongs to the plant when it is given. Without a region, the question is asked for Central Europe, meaning Germany, Austria, and Switzerland.

The measure is one of these: pruning time or strength, rejuvenation or coppicing, formative pruning, hedge cutting, crown care and deadwood, sap flow, wound closure and disease entry through cuts, or winter hardiness and frost protection.

## Sources

| Kind | Examples | Counts |
|------|----------|--------|
| Main | State horticulture institutes and garden academies, plant protection services, state forestry and nature agencies, universities and extension services, botanical gardens, RHS, arboricultural literature and standards, peer-reviewed work | yes |
| Supporting | Nurseries and breeders for the plants they grow, specialist societies, nature conservation bodies, city and district garden advisers, gardening magazines and portals with a named horticultural author or editorial desk | yes, but never all three |
| Not counted | Wikipedia, AI-generated text, forums, general media, garden centres and other sellers, pages that name no author or publisher | neither for nor against |

ZTV-Baumpflege (FLL) is the German standard for tree care and is sold, not published freely. A page that quotes it is a source of its own kind, not the standard.

Two sources are independent when neither quotes the other, they do not repeat a common text, and they come from different institutions, authors, and site operators. A joint trial is one source, whoever reports it. A participant's own separate trial counts beside it only when the joint trial is cited from another publisher.

## Judging

### Conditions before conflict

Sources that seem to conflict often answer different questions. Where the sources themselves name the condition that explains the difference, the question is split along it, and each part is judged on its own. Typical conditions are the region or climate, the cultivar group, the tree species, the age of the plant, the strength of the cut, and the goal: flowers, fruit, wound closure, shape, or bird protection.

A condition that no source names is a guess, and the parts it would create stay one question. A reason that a source gives can be such a condition: a warning against losing the flowers speaks about flowers, not about the health of the plant. Averaging two positions produces a third one that no source holds.

### Confidence and result

The level names are those of [species baseline verification](../species-baseline-verification/en.md). `established` asks for more here, a main source and no contradiction, because the result is advice for a cut that cannot be undone:

| Confidence | Basis | Result |
|------------|-------|--------|
| `established` | Three or more independent sources agree, at least one of them a main source, and no main or supporting source contradicts them under the same condition | decided |
| `probable` | Two agree, or three with minor divergence, and none contradicts them | open, with the tendency |
| `uncertain` | Sources conflict under the same condition, or only one was found | open, with every position |
| `unverifiable` | No usable source | open, as a research point |

A question is `decided` when all its parts are, `partly decided` when some are, and `open` otherwise.

### Species and group

A statement about a group supports a judgement on a species that belongs to it, marked `group level`, and at least one of the three sources has to name the species or its genus. A statement about one species does not support a judgement on its group. A group statement that names neither the species nor its genus does not contradict a judgement that three independent sources naming them carry. Where the judgement needs a group-level source to reach three, a contrary group statement contradicts it. The same holds inside a species for young trees, cultivar groups, and grafted plants. For a genus with a cultivar name, at least one source has to name the cultivar, its species, or its cultivar group.

### Acceptable and better

Whether a date is acceptable and which date is better are two parts. A source that recommends one date does not say that another harms the plant. A question can also rest on a premise the sources do not carry; the report names it.

### Timing and months

A point in the plant's year, such as "right after flowering" or "before bud break", holds across regions. A month does not, and neither does winter hardiness: for both, only sources for the region of the question count. A foreign hardiness rating counts when its source states that it applies to that region. Timing and months are therefore judged apart: the timing can be decided while the months stay open.

Every month carries one origin:

- `stated`: a source for the region of the question names it. Only these count toward a confidence level for months. One whose months leave out the shared month contradicts it, unless it names a condition, or merely prefers another month when the question is only whether this one is suitable.
- `UK`, `US`, or another foreign region: shown, and never carried over.
- `derived`: calculated from a decided timing and a sourced flowering or harvest period. It is not evidence and has no confidence level of its own.

### Work that needs a professional

Work off the ground, on large limbs, on deadwood over a path or a seat, or on a tree with signs of decay belongs to an arborist. The report says so whatever the result.

## Comparison with the Kamerplanter record

Where the server is reachable, the report shows the stored fields that bear on the question beside the judgement. A stored value is what is being checked and never a source. A correction is proposed only for a decided part, and never for a record that covers more plants than the judged one. A month with the origin `derived` can be part of a proposal when it is named as derived and no source for the region names a month that leaves it out.

## Output and boundaries

The report opens with the notice that an AI compiled it and no expert reviewed it. It names no legal permission. Where the cut in question, or a date the report names for it, falls into the bird breeding season, March to September, or where the cut removes a plant or a large part of it, the report says that legal restrictions may apply and points to the hint data in `nolte/kamerplanter`.

## Requirements

- The report **MUST** give one result, `decided`, `partly decided`, or `open`, and one confidence level per part.
- A part **MUST NOT** be `decided` below `established`.
- A question **MUST** be split only along a condition that a cited source names.
- A conflict under the same condition **MUST** lead to `open` with each position and its sources named, and **MUST NOT** be averaged.
- Every cited page **MUST** have been opened during the run. A search snippet supports nothing.
- Every month **MUST** carry its origin, and a month from another region **MUST NOT** support one for the region of the question. The same holds for a hardiness statement, unless its source states that it applies to that region.
- A premise of the question that the sources do not carry **MUST** be named.
- An open part **MUST** name what is missing and where to look for it.
- The report **MUST** state that it is AI-compiled, and **MUST NOT** present the judgement as reviewed or validated by a human expert.
- The report **MUST NOT** state that a cut is legally permitted or prohibited, and **MUST** carry the pointer to the hint data where a restriction may apply.
- The report **MUST** recommend an arborist for the work named above.
- A correction **MUST** be a proposal to `nolte/kamerplanter`, and only for a decided part.
- An unreachable server **MUST** be named, and **MUST NOT** stop the judgement.
- A recipe under this spec **MUST NOT** call a state-changing tool.
- The boundary to `agronomy-review` **MUST** be stated in both skills.

## Acceptance Criteria

- [ ] Every judgement carries its sources and one confidence level per part
- [ ] No part is `decided` with fewer than three independent, agreeing sources
- [ ] Every open conflict names both positions with their sources
- [ ] Every split names the source that states the condition
- [ ] Every month carries its origin, and UK and US months are visibly foreign
- [ ] Every open part names what is missing and where to look
- [ ] The report says that it is AI-compiled and claims no expert validation
- [ ] The report names no legal permission or prohibition, and points to the hint data where a restriction may apply
- [ ] Every cited page was opened during the run
- [ ] A run without a reachable server still produces the judgement and names the missing comparison
- [ ] No recipe under this spec calls a state-changing tool
- [ ] `woody-plant-care-assess` and `agronomy-review` each state the boundary to the other

## Open Questions

- Whether a dissenting supporting source should block a decision as a main source does. The rule here leans to caution.
- What ZTV-Baumpflege itself says on the season of crown care. It was not read.
- What the live reference instance returns for `pruning_months`. The field was read in the server's source, and the instance was not queried.
- When the hint data on legal restrictions reaches `nolte/kamerplanter`. On 2026-12-31 it existed only in the draft pull request [nolte/kamerplanter#3458](https://github.com/nolte/kamerplanter/pull/3458).

## Source

- Issue [#122](https://github.com/nolte/kamerplanter-goose/issues/122) and [the requirements elicited for it](../../../project/requirements/issue-122-woody-plant-care-assess.md)
- `nolte/kamerplanter` at `ab9360c74`: `src/backend/app/mcp_server/tools/species.py` (`pruning_months`, `bloom_months`, `harvest_months`, `hardiness_zones`, `frost_sensitivity`)
- Confidence levels: [species baseline verification](../species-baseline-verification/en.md)
- Recipe mechanics: [the Goose recipe project pattern](../../goose/recipe-project-pattern/en.md)
