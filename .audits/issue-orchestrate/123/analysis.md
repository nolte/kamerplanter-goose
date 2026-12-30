---
artifact-type: issue-orchestration-analysis
repo: nolte/kamerplanter-goose
issue: "123"
classification: feature-request
secondary-classes: []
route: direct
status: approved
created: 2026-12-30
---

# Issue Orchestration — Pre-analysis: #123

## Issue metadata

- **Repository**: nolte/kamerplanter-goose
- **Issue**: #123 — Add a plant toxicity assessment skill (children, dogs, cats, grazing animals)
- **URL**: https://github.com/nolte/kamerplanter-goose/issues/123
- **Labels**: enhancement, claude-code, skills
- **Linked items**: none (`closedByPullRequestsReferences` is `[]`, no comments, no open PR). Author: `nolte`, the repository owner (trusted).
- **Prior art checked**: `git grep -i toxic origin/develop`: only the "absence is not non-toxic" rule in `species-baseline-verify` and its spec, and the claim discipline in `agronomy-review`. No toxicity skill, spec, or recipe.
- **Requirements**: `project/requirements/issue-123-plant-toxicity-assess.md`, `U_gate` 0.85, elicited 2026-12-30.
- **Working copy**: `~/repos/.worktrees/kamerplanter-goose/plant-toxicity-assess`; detect=0; created via `task worktree:add`; ignored=1 after narrowing `/.audits/` in `.gitignore` on this branch (operator decision, 2026-12-30; it was ignored=0 on `develop`).

## Classification

- **Primary class**: feature-request
- **Secondary class(es)**: none
- **Rationale**: a new capability: one skill, one spec, one read-only recipe, and first results.
- **Asserted cause verified** (against `nolte/kamerplanter` `origin/develop` at `cbb627772`):
  - Confirmed: the `Toxicity` model's three booleans default to `False` (`src/backend/app/domain/models/species.py:289-291`), and it has no field for grazing animals.
  - Confirmed: all eleven severe species are in the seed files with no `toxicity` value (YAML walk over `seed_data/*.yaml`: 299 names, 15 with a value).
  - Refuted as still open: whether `get_species_info` exposes `toxicity`. The server returns it as an explicit `null` when unpopulated (`src/backend/app/mcp_server/tools/species.py`, `SAFETY_CRITICAL_FIELDS`, commit `3652cee4b`, 2026-08-08, in `v0.2.0`). This repository measured on 2026-08-07, one day earlier, and still calls the question unresolved.
  - Unestablished: the total of 41 species, and what the live instance returns today. A count over all fact sheets and a `get_species_info` call would settle them; neither was made, and no package rests on them.

## Scope

- **In scope**: R1 to R15 of the requirements document; the `.gitignore` narrowing; correcting the "unresolved" statement about `toxicity` where this repository makes it.
- **Out of scope**: the 30 other species; changes in `nolte/kamerplanter`; treatment advice.

## Route

- **Decision**: direct
- **Rationale**: one coherent outcome, one PR strand, no roadmap in this repository.

## Work packages

### P1 — Process spec (en + de)

- **Problem statement**: the rules for a toxicity judgement exist only in the issue and the requirements document, and `spec/` is the authority here.
- **Acceptance criteria**: `spec/process/plant-toxicity-assessment/{en,de}.md` in the neighbouring shape and a row in `spec/README.md`; covers R1 to R13, including which sources count as reliable, the genus rule, the grazing-animal rule, the fixed effect-to-severity table with "derived" marking, and the mapping to Kamerplanter's fields with what they cannot hold (unknown per group, grazing animals); both languages match in headings, requirement bullets, and checkboxes.
- **Touched files / artifacts**: `spec/process/plant-toxicity-assessment/en.md`, `de.md`, `spec/README.md`
- **Specialist**: `nolte-shared:spec`
- **Depends on**: none

### P2 — Skill `plant-toxicity-assess`

- **Problem statement**: recipes and other skills need one procedure for the judgement.
- **Acceptance criteria**: `.claude/skills/plant-toxicity-assess/SKILL.md` with input, procedure, and a fixed output block per species; implements P1 without restating its reasoning; names every state-changing Kamerplanter tool in one `Forbidden by name:` block; works without the server; `tests/validate_recipes.py` passes.
- **Touched files / artifacts**: `.claude/skills/plant-toxicity-assess/SKILL.md`
- **Specialist**: no matching specialised agent — generalist remediation (`nolte-claude-dev` authors skills for plugin roots, not for this repository's `.claude/skills/`)
- **Depends on**: P1

### P3 — Recipe `plant-toxicity-check`

- **Problem statement**: there is no headless way to get the judgement for one or more species.
- **Acceptance criteria**: `recipes/plant-toxicity-check.yaml`, read-only, takes comma-separated scientific names, prints one judgement per species and a greppable last line; the contract test, `goose recipe validate`, and `--explain` pass; one real headless run is made and its result, or what prevented it, is recorded; `nolte-goose:recipe-audit` is run as the independent check.
- **Touched files / artifacts**: `recipes/plant-toxicity-check.yaml`
- **Specialist**: no matching specialised agent — generalist remediation (`nolte-goose:recipe-implement` needs `project/recipes/<slug>/` plans this repository does not have), with `nolte-goose:recipe-audit` as the check
- **Depends on**: P2

### P4 — Referrals and the outdated `toxicity` statement

- **Problem statement**: toxicity questions have to reach the new skill, and existing text calls a settled question open.
- **Acceptance criteria**: `species-baseline-verify` and `agronomy-review` refer toxicity questions to `plant-toxicity-assess`; the "unresolved" wording is replaced by what the server source shows, with the date and the note that the live instance was not re-measured, in the skill, `spec/process/species-baseline-verification/{en,de}.md`, and `spec/mcp/kamerplanter-mcp-server/{en,de}.md`; `null` and an absent field both still mean unknown; a grep finds no remaining copy.
- **Touched files / artifacts**: the two skills and four spec files above
- **Specialist**: `nolte-shared:spec` for the spec files; no matching specialised agent — generalist remediation for the two skills
- **Depends on**: P2

### P5 — Documentation and indexes

- **Acceptance criteria**: `docs/{en,de}/guides/plant-toxicity-check.md`, both guide indexes, both reference indexes, `mkdocs.yml`, the README recipe table, and the `CLAUDE.md` skill list; `mkdocs build --strict` passes.
- **Touched files / artifacts**: as listed
- **Specialist**: no matching specialised agent — generalist remediation (`nolte-shared:audience-doc-author` needs an `audience-identify` artifact)
- **Depends on**: P3

### P6 — Judgements for 21 species

- **Problem statement**: the issue asks for the eleven severe species; the operator added the ten new garden species.
- **Acceptance criteria**: each species has a result per group with sources, produced by the P2 procedure; every cited page was opened, not only found in search results; a second read-only pass checks each citation against its page; posted as a comment on #123 after the quality gate is green, marked as an AI-made proposal.
- **Touched files / artifacts**: none in the repository
- **Specialist**: no matching specialised agent — generalist remediation
- **Depends on**: P2

## Existing installations / upgrade / rollback

not applicable — the repository ships no deployable artefact (recipe catalog, consumed from a checkout). No existing recipe or skill name changes.

## Dependency ordering

P1 → P2 → (P3, P4, P6 independent) ; P3 → P5.

## Risks

- **A wrong "not toxic" can harm a child or an animal.** Mitigation: three sources naming species and group, never derived from a genus source, never from a missing value.
- **Sources may refuse automated access or be image-only** (CliniTox and the poison centres were not probed). Mitigation: an unreachable source supports nothing; the result stays unknown and says so.
- **The live server was unreachable in this session** (`INVALID_CONFIG`). Mitigation: the comparison with Kamerplanter is optional by R2, and no live behaviour is claimed without a run.
- **A severity derived from symptoms is the skill's own reading.** Mitigation: fixed table, marked "derived", never presented as expert validation.

## Open questions

- none

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|
| Judging 21 species showed ambiguous rules (general statements, genus evidence, title-only and unattributed sources) | P6 research | fixed in 85cdec8 | result files of the four batches | - |
| CliniTox `_tox` pages pause for a minute and break off with status 200 | P6 research | fixed: named as a limit | `curl -m 20` on `0142_tox.htm` | - |
| Seven blocking paths to a wrong all-clear (B1-B7), sixteen non-blocking | diff review at 85cdec8 | fixed after operator approval | review report | - |
| Fuzzy-match rule rejected `Rhododendron spp.` (C1), five wording gaps | second diff review at f110ed8 | fixed | `species/match?name=Rhododendron` returns `HIGHERRANK` | - |
| Citation check: 10 wrong and 35 imprecise statements in the judgements | two read-only checks | fixed before posting | check-1, check-2 | - |
| `pest-ipm-planning` has no rule for a `null` or absent `allows_harvest` | P4 corpus grep | out of scope, reported to the operator | `.claude/skills/pest-ipm-planning/SKILL.md:72-74` | none yet |

## Dispatch log

- P1, P4 (spec part): `nolte-shared:spec`
- P2, P3, P4 (skill part), P5, P6: no matching specialised agent - generalist remediation
- P3 check: `nolte-goose:recipe-audit`, five runs, no findings
