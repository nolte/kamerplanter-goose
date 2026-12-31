---
artifact-type: issue-orchestration-analysis
repo: "nolte/kamerplanter-goose"
issue: "128"
classification: "bug"
secondary-classes: ["spec-change"]
route: "direct"
status: approved
created: "2026-12-31"
---

# Issue Orchestration — Pre-analysis

## Issue metadata

- **Issue**: #128 — `pest-ipm-planning` has no rule for a missing `allows_harvest`
- **URL**: https://github.com/nolte/kamerplanter-goose/issues/128
- **Labels**: bug, spec, skills
- **Author**: `nolte`, repository owner (trusted); no comments
- **Prior art checked**: no open PR; `harvest-planning` handles the absent value already
- **Requirements**: no artifact. Operator override asked at the gate: the issue states the rule and four testable criteria.
- **Working copy**: `/home/nolte/repos/.worktrees/kamerplanter-goose/ipm-missing-allows-harvest`; detect=0; created via `task worktree:add`; ignored=1

## Classification

- **Primary class**: bug
- **Rationale**: a safety rule misses one of three possible input states
- **Asserted cause verified**:
  - The gap in the text is confirmed: `.claude/skills/pest-ipm-planning/SKILL.md:72-74` and `spec/process/plant-health-and-ipm-planning/en.md:82` name only `true` and `false`.
  - The feared behaviour was **not** seen. Three fixture runs on `8abcccd` (value `null` without a harvest date; absent without one; `null` with a harvest date but no interval) all gave "not recommendable: interval cannot be checked". They relied on the hard rule against unchecked intervals, and two of them said that the skill has no rule for this case. One run per case, so this does not show that it always holds.
  - `pest-pressure-assess` has the same gap, and a wider one: its line 79 and its hard rule cover neither a missing `allows_harvest`, nor a missing interval, nor an unknown time to harvest.
  - How a missing value arises: the reference instance returned a value for all 204 species whose answer could be parsed (6 of 210 could not), none `null`, and the server model defaults to `true`. The likely source of a missing value is a failed or skipped species read.

## Scope

- **In scope**: the rule in both skills and both specs (en, de), the output format, the guide and recipe wording that restates it
- **Out of scope**: `nutrient-imbalance-detection` and `plant-health-image-analysis` name `allows_harvest` only in a SHOULD and a MAY that recommend no treatment; stored values that are wrong

## Decision

- D1 (issue): `null` and absent count like `true`. A treatment is recommendable only when both the interval and the time to harvest are known and the interval fits. `allows_harvest` is always named as missing. It is never read as `false`.
- Consequence: an ornamental without the value gets no recommended treatment until a harvest date is given or the record is filled in.

## Route

- **Decision**: direct — one rule, one PR

## Work packages

### P1 — Specs, en and de

- **Acceptance criteria**: `plant-health-and-ipm-planning` and `pest-pressure-assessment` state D1 as a requirement and carry an acceptance criterion for it; en and de have the same structure
- **Specialist**: `nolte-shared:spec`
- **Depends on**: none

### P2 — Skills, recipe, guides

- **Acceptance criteria**: both skills state D1 in the procedure and the hard rules; the IPM report format can show a missing value; recipe and guides (en, de) agree; `validate_recipes.py`, `goose recipe validate`, `mkdocs build --strict`, `pre-commit` exit 0
- **Touched files**: `.claude/skills/{pest-ipm-planning,pest-pressure-assess}/SKILL.md`, `recipes/pest-ipm-plan.yaml`, `docs/{en,de}/guides/pest-ipm-plan.md`
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P1

### P3 — Fixture runs

- **Acceptance criteria**: `null` without a harvest date is not recommendable and names `allows_harvest` as missing; `null` with a known, fitting interval is recommendable and names it as missing; `false` still skips the check; `pest-pressure-assess` with `null` recommends no treatment with an unchecked interval
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P2

## Existing installations / upgrade / rollback

Not applicable — the repository ships no deployable artefact.

## Dependency ordering

P1 → P2 → P3

## Risks

- Stricter for ornamentals without the value, see D1. The reference instance has none today.
- Class guard: no mechanical guard; the rule steers a model's judgement. Every place that names `allows_harvest` is swept instead.

## Open questions

None.

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|

## Dispatch log
