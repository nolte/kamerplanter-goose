---
artifact-type: issue-orchestration-analysis
repo: "nolte/kamerplanter-goose"
issue: "135"
classification: "bug"
secondary-classes: [spec-change]
route: "direct"
status: approved
created: "2026-12-31"
---

# Issue Orchestration — Pre-analysis

## Issue metadata

- **Repository**: nolte/kamerplanter-goose
- **Issue**: #135 — No rule for when preys_on matches the pest
- **URL**: https://github.com/nolte/kamerplanter-goose/issues/135
- **Labels**: bug, spec, skills
- **Linked items**: follow-up of #134 (merged); sibling #136 (open)
- **Prior art checked**: no open PR, no roadmap
- **Requirements gate**: no requirement artifact. Operator override given in the single gate: the issue carries four testable criteria.
- **Working copy**: `/home/nolte/repos/.worktrees/kamerplanter-goose/preys-on-match`; detect=0; created via `task worktree:add`; ignored=1

## Classification

- **Primary class**: bug
- **Secondary class(es)**: spec-change
- **Rationale**: two skills decide a recommendation by a match they never define.
- **Asserted cause verified**: the missing rule is confirmed by reading (`pest-ipm-planning` step 4 (c), `pest-pressure-assess` step 4). Two assumptions of the issue are refuted, see below.

## Measurements

Read in `nolte/kamerplanter` at 9d3f29763 (source, not a live server):

- **Values are catalogue slugs, not names.** `src/backend/app/domain/models/beneficial.py` ("`preys_on` referenziert pest-Slugs"). Seeded, `pest_taxonomy.py`: Coccinellidae `aphid, spider_mite, mealybug`; Chrysopidae `aphid, spider_mite, thrips_frankliniella`; Syrphidae `aphid`; Phytoseiidae `spider_mite, thrips_frankliniella, thrips_echinothrips`; Encarsia formosa `whitefly`.
- **The server already does the match.** `ipm_repository.py`, `get_beneficials_for_pest_slug`: a beneficial is nested in `get_pest` only when its `preys_on` contains the pest's own slug. `get_pest` does not return that slug.
- The order is not a sign of the specialist: the server sorts by the number of `preys_on` values, and ties fall back to the name (live read: `Chrysopidae` first, `Phytoseiidae` last for spider mites). The spec's measurement of 2026-08-07 ("lead with `Coccinellidae`") is older.
- Four of the five beneficials are recorded at family rank, so the record names no species to buy.
- Runs of the current skill, three per case: real slugs give recommendable in 3/3; a family name in 3/3; only foreign slugs give a finding in 3/3. **The feared divergence was not reproduced.**
- **Live read (P1)**, approved server, 2026-12-31: 41 pests, six with beneficials, the same slugs as in the source; every nested entry held a value for its pest.

## Scope

- **In scope**: the match rule in both skills and both specs (en, de); the outdated `Coccinellidae` statement; a line that a family-rank beneficial names no species to buy
- **Out of scope**: #136; catalogue content in `nolte/kamerplanter` (for example, `green_peach_aphid` gets no beneficial although ladybirds are recorded for `aphid`): reported to the operator

## Rule

A value matches when it names the candidate itself or a group the candidate belongs to: its slug (`spider_mite` for *Tetranychus urticae*), scientific name, common name, genus or family. A value naming another species of the same group does not match (`thrips_frankliniella` for *Echinothrips americanus*). The matching value is quoted. Only entries nested in the candidate's own record count. If none of an entry's values match, that is a finding against the catalogue, since the server should not return such an entry.

## Route

- **Decision**: direct
- **Rationale**: one outcome, one PR strand, no roadmap item

## Work packages

### P1 — Live read

- **Problem statement**: hypothesis that the deployed server returns the slugs the source seeds
- **Acceptance criteria**: `preys_on` read for all pests with `list_pests` and `get_pest` only, or the read recorded as not made
- **Touched files / artifacts**: none
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: none

### P2 — Specs en and de

- **Problem statement**: neither spec records the values or defines a match
- **Acceptance criteria**: `pest-pressure-assessment` owns the rule and the values with their source; `plant-health-and-ipm-planning` refers to it; en and de have equal counts
- **Touched files / artifacts**: `spec/process/{pest-pressure-assessment,plant-health-and-ipm-planning}/{en,de}.md`
- **Specialist**: nolte-shared:spec
- **Depends on**: P1

### P3 — Skills

- **Problem statement**: both skills check `preys_on` without saying what matches
- **Acceptance criteria**: both state the rule; `tests/validate_recipes.py` passes
- **Touched files / artifacts**: `.claude/skills/{pest-ipm-planning,pest-pressure-assess}/SKILL.md`
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P2

### P4 — Test runs

- **Problem statement**: the rule must hold in a run
- **Acceptance criteria**: real slugs and a family name match; foreign slugs, and another species of the same group, do not
- **Touched files / artifacts**: none
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P3

## Existing installations / upgrade / rollback

not applicable — the repository ships no deployable artefact (recipe catalog run from a checkout)

## Dependency ordering

P1 → P2 → P3 → P4

## Risks

- The values come from source if P1 cannot run; the spec then says so.

## Open questions

Which server P1 may read; asked in the single gate.

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|
| null `preys_on` had two answers | diff review @ 6e0c5b4 | fixed directly | pest-ipm-planning/SKILL.md:66 against :85; null run gives prey not recorded | none |
| list order called meaningless | diff review @ 6e0c5b4 | fixed directly | kamerplanter ipm.py:100-119 | none |
| dates and scope of measurements outdated | diff review @ 6e0c5b4 | fixed directly | pest-pressure-assessment en/de:16 | none |
| server spec field list outdated | diff review @ 6e0c5b4 | fixed directly | kamerplanter-mcp-server en/de:193; live read | none |
| prey check reach over treatments[] unclear | diff review @ 6e0c5b4 | fixed directly | pest-pressure-assess step 4 | none |
| species to release said to be missing from the record | P4 run | fixed directly | live record of Tetranychus urticae, treatment 9126 | none |
| releases in treatments[] with interval 0 are refused without a harvest date | P4 run | open, reported to operator | pp-mite run; changes the interval rule, outside the approved plan | none |

## Dispatch log

- 2026-12-31 P1 generalist — `list_pests` and 41 `get_pest` reads; slugs confirmed
- 2026-12-31 P2 nolte-shared:spec — four files, equal counts in en and de
- 2026-12-31 P3 generalist — both skills; validators green
- 2026-12-31 P4 generalist — real slugs 3/3 and family name 1/1 match; foreign slugs 1/1 and another species of the group 3/3 do not
