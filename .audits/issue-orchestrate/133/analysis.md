---
artifact-type: issue-orchestration-analysis
repo: "nolte/kamerplanter-goose"
issue: "133"
classification: "bug"
secondary-classes: [spec-change]
route: "direct"
status: approved
created: "2026-12-31"
---

# Issue Orchestration — Pre-analysis

## Issue metadata

- **Repository**: nolte/kamerplanter-goose
- **Issue**: #133 — pest-ipm-planning asks for a safety interval on a beneficial release
- **URL**: https://github.com/nolte/kamerplanter-goose/issues/133
- **Labels**: bug, spec, skills
- **Linked items**: found in the review of #132 (merged); no open pull request
- **Prior art checked**: #132 lists this point as left open; no open PR, no roadmap
- **Requirements gate**: no requirement artifact exists. Operator override given in the single gate: the author is the repository owner and the issue carries five testable criteria.
- **Working copy**: `/home/nolte/repos/.worktrees/kamerplanter-goose/ipm-beneficial-release`; detect=0; created via `task worktree:add`; ignore check: ignored=1

## Classification

- **Primary class**: bug
- **Secondary class(es)**: spec-change
- **Rationale**: the skill and spec contradict themselves about one measure; the fix resolves the contradiction and adds no capability.
- **Asserted cause verified**: confirmed by reading at 0352be1. `.claude/skills/pest-ipm-planning/SKILL.md` step 3 puts a beneficial release in stage 4, step 4 says "Every measure in stage 4 carries all three parts", and the interval exclusion has no exception; the step 7 format lists beneficials apart, with no status. Spec sections D and E say the same. The record fields are at `spec/process/pest-pressure-assessment/en.md:57`. How a run behaves is established by P1: three of three runs refused the release with "interval cannot be checked"; they did not differ.

## Scope

- **In scope**: the prerequisites and status of a beneficial release in the plan, in the skill, the spec (en, de), the recipe's report step and the guides (en, de)
- **Out of scope**: `pest-pressure-assess` (it checks the interval on treatments only and needs no change); the checks on `treatments[]`; release rates and timing, which the record does not hold

## Route

- **Decision**: direct
- **Rationale**: one outcome, one PR strand, no roadmap item

## Design

A release is an entry of `beneficials[]`; a treatment is an entry of `treatments[]`, whatever its name or type. The source list decides which checks apply.

| Check | Release | Treatment (biological too) |
|---|---|---|
| threshold met | yes | yes |
| earlier stages done or unavailable; stage 2 not assessed blocks | yes | yes |
| `preys_on` lists the candidate | yes; missing `preys_on` is not recommendable | no |
| enclosed setting | yes, inferred is named as uncertainty; open or unknown is not recommendable | no |
| harvest situation and interval | no, and the plan says so | yes |
| quoted safety fields | no, the record has none | yes |
| supplier instructions / label and local rules | listed to confirm, decides nothing | same |

`TREATMENT: justified` counts a recommendable release, as the current wording ("at least one stage-4 measure") already does; the skill then says so explicitly.

## Work packages

### P1 — Baseline run

- **Problem statement**: hypothesis that the unchanged skill refuses a release, or decides it differently between runs
- **Acceptance criteria**: three runs on one text fixture (matching beneficial, harvested plant, no harvest date), each result recorded
- **Touched files / artifacts**: none in the repository
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: none

### P2 — Spec en and de

- **Problem statement**: sections D, E and G apply the interval and safety fields to every stage-4 measure
- **Acceptance criteria**: both files state the rule above and carry one acceptance criterion for it; same bullet and checkbox counts
- **Touched files / artifacts**: `spec/process/plant-health-and-ipm-planning/{en,de}.md`
- **Specialist**: nolte-shared:spec
- **Depends on**: P1

### P3 — Skill, recipe, guides

- **Problem statement**: the skill has no rule and no output place for a release
- **Acceptance criteria**: the skill states the release prerequisites and that the interval check does not apply; treatments keep the full check; the format shows a status per release; `TREATMENT: justified` says it counts a release; recipe and guides agree; `tests/validate_recipes.py` passes
- **Touched files / artifacts**: `.claude/skills/pest-ipm-planning/SKILL.md`, `recipes/pest-ipm-plan.yaml`, `docs/{en,de}/guides/pest-ipm-plan.md`
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P2

### P4 — Runs on the changed skill

- **Problem statement**: the rule must hold in a run, not only in the text
- **Acceptance criteria**: fixture runs give: release recommendable on the P1 fixture; biological treatment there not recommendable; release not recommendable with stage 2 not assessed, with a `preys_on` mismatch, and in an open setting
- **Touched files / artifacts**: none in the repository
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P3

## Existing installations / upgrade / rollback

not applicable — the repository ships no deployable artefact (recipe catalog run from a checkout)

## Dependency ordering

P1 → P2 → P3 → P4

## Risks

- The exemption could leak to a biological treatment: P4 runs both in one plan.
- Two languages could drift: counts are compared before the PR.

## Open questions

none beyond the design above, which the single gate confirms

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|
| mismatching `preys_on` had two rules, no kind | diff review @ 9599874 | fixed directly | SKILL.md:66 against :85; fixture runs now give one observation | none |
| guides said only treatments are blocked by stage 2 | diff review @ 9599874 | fixed directly | docs/en/guides/pest-ipm-plan.md:22 against SKILL.md:166 | none |
| enclosed setting could be inferred from species fields | diff review @ 9599874 | fixed directly | SKILL.md:62 and :86; runs: hardiness only gives setting not known, site type greenhouse gives recommendable | none |
| same organism in both lists | diff review @ 9599874 | dismissed | no such record seen; a get_pest read over several pests would settle it | none |
| closing-line conditions overlapped | diff review @ 9599874 | fixed directly | SKILL.md:146 | none |
| `preys_on` match rule across ranks missing (predates) | diff review @ 9599874 | open, reported to operator | no recorded values; a get_pest read over several pests would settle it | none |
| stage 2 assessed but correction outstanding (predates) | diff review @ 9599874 | open, reported to operator | SKILL.md:70 has no status for it; needs an operator decision | none |
| care-planning named only treatments | diff review @ 9599874 | fixed directly | .claude/skills/care-planning/SKILL.md:28 | none |

## Dispatch log

- 2026-12-31 P1 generalist — 3/3 baseline runs refuse the matching release
- 2026-12-31 P2 nolte-shared:spec — en and de updated, 17 headings, 59 bullets, 18 checkboxes each
- 2026-12-31 P3 generalist — skill, recipe, guides; validators green
- 2026-12-31 P4 generalist — 3/3 runs recommend the release and refuse both treatments; open setting, stage 2 not assessed, and missing preys_on with unknown setting refuse it with the stated reason
