---
artifact-type: issue-orchestration-analysis
repo: "nolte/kamerplanter-goose"
issue: "129"
classification: "spec-change"
secondary-classes: []
route: "direct"
status: approved
created: "2026-12-31"
---

# Issue Orchestration — Pre-analysis

## Issue metadata

- **Issue**: #129 — open cases in `plant-toxicity-assess`, follow-up to #123 and #127
- **URL**: https://github.com/nolte/kamerplanter-goose/issues/129
- **Labels**: enhancement, spec, skills
- **Author**: `nolte`, repository owner (trusted); no comments
- **Prior art checked**: no open PR; #127 is merged and left these cases out on purpose
- **Requirements**: `project/requirements/issue-123-plant-toxicity-assess.md` (`U_gate` 0.85) still governs. No separate artifact for #129: operator override of 2026-12-31, because the issue states each case and its expected rule.
- **Working copy**: `/home/nolte/repos/.worktrees/kamerplanter-goose/plant-toxicity-edge-cases`; detect=0; created via `task worktree:add`; ignored=1

## Classification

- **Primary class**: spec-change, confirmed by the operator on 2026-12-31
- **Rationale**: rules in the process spec change and the skill follows; no new capability
- **Asserted cause verified** (WCVP through the GBIF API, 2026-12-31):
  - Case 1 confirmed: `Dracaena marginata` points to *Dracaena reflexa* var. *angustifolia* and *Aloe purpurea*; `Prunus dulcis` to *Prunus amygdalus* and *Prunus avium*.
  - Case 2 confirmed: `Hedera helix f. helix` returns 0 entries, `Hedera helix helix` returns the accepted form 206571938.
  - Case 3 partly refuted: the example `Beta cicla` has two entries, *Beta vulgaris* subsp. *vulgaris* and *Beta trigyna*, so the current rule ends at `not matched` and never reaches case 3. `Philodendron scandens` and `Hedera helix f. helix` do reach it.
  - Case 7 confirmed: `Azalea` is a synonym of `Kalmia`; `Azalea indica` points to *Rhododendron indicum*.
  - Case 8 confirmed: `Solanum sodomeum` is `MISAPPLIED` to *S. linnaeanum* and a synonym of three other species.
  - Cases 4, 5, 6 confirmed by reading `.claude/skills/plant-toxicity-assess/SKILL.md`, step 4, "Before `not toxic`".

## Scope

- **In scope**: cases 1 to 9 in the skill and in both spec languages; the user guides and the recipe where their wording no longer fits; live runs.
- **Out of scope**: other rules of the judgement; the record comparison of `woody-plant-care-assess`; any write to a garden.

## Decisions

- D1 (operator): a name for several plants is judged only when exactly one of them is in the genus of the given name; the others are named in the remarks. Otherwise the run asks, as today.
- D2 (operator): when a nominal record is judged, a hazard stated for its species counts in full, also toward `corroborated`; never toward an all-clear.
  Narrowed by the operator after the review: no other plant may carry the epithet in another genus, and an ambiguous name never gives `not toxic`.
- D3 (operator): the server run uses the lab instance, read-only, with address and key set for that run only.
- D4: every other change follows the wording the issue proposes. No change may turn an `unknown` into `not toxic` on weaker evidence than three independent sources that name the plant and the group.

## Route

- **Decision**: direct — one outcome, one PR, no roadmap item

## Work packages

### P1 — Spec, en and de

- **Problem statement**: the spec has no rule for cases 1 to 8, and its paragraphs on the all-clear and the record comparison are too long to check for contradictions.
- **Acceptance criteria**: each case 1 to 8 has a rule in `en.md`, mirrored in `de.md`; the two long passages are lists; apart from the cases no rule is lost or changed.
- **Touched files**: `spec/process/plant-toxicity-assessment/{en,de}.md`, `spec/README.md`
- **Specialist**: `nolte-shared:spec`
- **Depends on**: none

### P2 — Skill, recipe, guides

- **Problem statement**: the skill has the same gaps; step 1 is one paragraph.
- **Acceptance criteria**: each case 1 to 8 has a rule that agrees with the spec; step 1 is a list; `tests/validate_recipes.py`, `goose recipe validate`, `mkdocs build --strict`, `pre-commit` exit 0.
- **Touched files**: `.claude/skills/plant-toxicity-assess/SKILL.md`, `recipes/plant-toxicity-check.yaml`, `docs/{en,de}/guides/plant-toxicity-check.md`
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P1

### P3 — Live runs

- **Acceptance criteria**: `Dracaena marginata` and `Hedera helix f. helix` are judged, exit 0, last line correct; the report on `Dracaena marginata` shows the stored record of the lab instance.
- **Established**: the lab instance answers `list_species` (210 species) and holds `Dracaena marginata` with stored `toxicity` (children `false`, dogs and cats `true`).
- **Touched files**: none; results go into the PR and the issue
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P2

## Existing installations / upgrade / rollback

Not applicable — the repository ships no deployable artefact.

## Dependency ordering

P1 → P2 → P3

## Risks

- Cases 4 to 6 loosen a block. Mitigation: D4, and the diff review is briefed to look for a new path to a wrong all-clear.
- Splitting long paragraphs can lose a rule. Mitigation: the review compares old and new text rule by rule.
- A `not toxic` result stays untested; the issue lists it as not tested, not as a criterion.

## Open questions

None.

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|
| genus rule judges `Aloe variegata` as *Aloe vera* (blocking) | diff review @ 515b2e0 | fixed directly, rule narrowed by the operator | WCVP: `Aloe variegata` L. to *Gonialoe variegata*, Forssk. to *Aloe vera* | none |
| block ends on a hazard that names no group (blocking) | diff review @ 515b2e0 | fixed directly | skill step 4, "Before `not toxic`" | none |
| "another group" exception covers unread pages and failed searches (blocking) | diff review @ 515b2e0 | fixed directly | same passage | none |
| MUST NOT forbids judging *Hedera helix* (blocking) | diff review @ 515b2e0 | fixed directly | WCVP: accepted entry plus a `MISAPPLIED` one | none |
| last line hides the judged plant | diff review @ 515b2e0 | fixed directly, `judged-as` | recipe, step 4 | none |
| acceptance criterion against D2; short D1 in guides; entries without an accepted plant | diff review @ 515b2e0 | fixed directly | spec, guides, skill step 1 | none |
| sentence on unplaced entries also fits `ACCEPTED` ones; no outcome when none is left | diff review @ bb283e8 | fixed directly | WCVP: `Hedera helix` L. is `ACCEPTED` with empty `accepted` | none |
| live run left out `judged-as` | live run @ bb283e8 | fixed directly, own line form in the recipe | last line of the `Dracaena marginata` run | none |
| WCVP lookup without rank markers in `woody-plant-care-assess` | class sweep | fixed directly | `Hydrangea macrophylla f. normalis`: 0 entries, without `f.`: 2 | none |

## Dispatch log

- 2026-12-31 P1 by `nolte-shared:spec` rules — en and de changed, same structure
- 2026-12-31 P2 generalist — skill, recipe, guides
- 2026-12-31 P3 on 515b2e0 — `Dracaena marginata` and `Hedera helix f. helix` judged, exit 0; record 15550 compared
