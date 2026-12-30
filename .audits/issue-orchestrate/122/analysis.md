---
artifact-type: issue-orchestration-analysis
repo: "nolte/kamerplanter-goose"
issue: "122"
classification: "feature-request"
secondary-classes: [docs]
route: "direct"
status: approved
created: "2026-12-30"
---

# Issue Orchestration — Pre-analysis

## Issue metadata

- **Repository**: nolte/kamerplanter-goose
- **Issue**: #122 — Add a woody-plant care assessment skill (pruning, hedges, tree care, winter hardiness)
- **URL**: https://github.com/nolte/kamerplanter-goose/issues/122
- **Labels**: enhancement, claude-code, skills
- **Linked items**: #123 (sibling, merged as #124 and #127); no comments, no open pull request (`gh pr list`: `[]`)
- **Prior art checked**: `plant-toxicity-assess` (skill, spec, recipe, docs at 776f80f) is the pattern to follow; `species-baseline-verify` owns the confidence levels. The unpublished branch `docs/garden-shrub-care` of nolte/kamerplanter holds the seed data and an AI review. Its values are leads, not evidence.
- **Requirements**: `project/requirements/issue-122-woody-plant-care-assess.md`, `U_gate` 0.85
- **Working copy**: `/home/nolte/repos/.worktrees/kamerplanter-goose/woody-plant-care-assess`; detect=0; created via `task worktree:add`; ignore check: ignored=1

## Classification

- **Primary class**: feature-request
- **Secondary class(es)**: docs
- **Rationale**: asks for a new skill, spec, and recipe; no existing behaviour is wrong
- **Asserted cause verified**: confirmed. The issue says no skill covers the questions: `agronomy-review/SKILL.md` line 1 of the body ("weighted toward indoor growing") and its procedure reads recipes and reports; no other skill under `.claude/skills/` names pruning as its subject.

## Scope

- **In scope**: skill, process spec (en, de), read-only recipe, guides (en, de), index entries, boundary in `agronomy-review`, judgements on the eight questions as an issue comment
- **Out of scope**: law, toxicity, nutrition, watering, pests; edits to nolte/kamerplanter

## Route

- **Decision**: direct
- **Rationale**: one outcome, one pull request, no roadmap in this repository

## Work packages

### P1 — Process spec

- **Problem statement**: no spec governs how a woody-plant care question is judged
- **Acceptance criteria**: `spec/process/woody-plant-care-assessment/{en,de}.md` cover R1–R10 with acceptance criteria; `spec/README.md` lists it; en and de have the same structure
- **Touched files / artifacts**: `spec/process/woody-plant-care-assessment/`, `spec/README.md`
- **Specialist**: nolte-shared:spec
- **Depends on**: none

### P2 — Skill and boundary

- **Problem statement**: no skill turns a question into a sourced judgement
- **Acceptance criteria**: `woody-plant-care-assess/SKILL.md` implements the spec; both it and `agronomy-review` state the boundary; `python tests/validate_recipes.py` passes
- **Touched files / artifacts**: `.claude/skills/woody-plant-care-assess/SKILL.md`, `.claude/skills/agronomy-review/SKILL.md`, `CLAUDE.md`
- **Specialist**: no matching specialised agent — generalist remediation (`claude-plugin-developer` covers the plugin monorepo only)
- **Depends on**: P1

### P3 — Recipe and docs

- **Problem statement**: the skill has no entry point
- **Acceptance criteria**: `recipes/woody-plant-care-check.yaml` passes `goose recipe validate`, the house checks, and `recipe-audit`; one headless run ends in the fixed final line; `mkdocs build --strict` passes
- **Touched files / artifacts**: `recipes/woody-plant-care-check.yaml`, `README.md`, `mkdocs.yml`, `docs/{en,de}/guides/`, `docs/{en,de}/references/index.md`
- **Specialist**: no matching specialised agent — generalist remediation (`recipe-implement` needs a recipe plan); check by nolte-goose:recipe-audit
- **Depends on**: P2

### P4 — Eight judgements

- **Problem statement**: the eight open questions block the pruning data in nolte/kamerplanter
- **Acceptance criteria**: each question has a judgement or an open research point under the skill's rules, every cited page opened; posted on #122 after the gate is green
- **Touched files / artifacts**: none in the repository
- **Specialist**: no matching specialised agent — generalist remediation, four research agents that follow the skill
- **Depends on**: P2

## Existing installations / upgrade / rollback

not applicable — the repository ships no deployable artefact (recipe catalog)

## Dependency ordering

P1 → P2 → P3 and P4 in parallel

## Risks

- ZTV-Baumpflege is not freely readable: judge from readable sources and name it as not read.
- The comparison with a real record cannot be tested here; the Kamerplanter server is not configured in this session.
- No security-sensitive path is touched.

## Open questions

none

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|
| Fourteen rule gaps (source classes, acceptable versus better, conditional bans, partial reads, joint trials and others) | P4 research agents | fixed directly | 16d047e^ and its parent; applied to the eight questions | none |
| Foreign hardiness ratings, joint trials, group against species, conflicting months, derived months in proposals, GBIF synonyms, and five minor ones | diff review @ a7bdbb6 | fixed directly | `species/match?name=Abelia grandiflora` answers SYNONYM of *Abelia chinensis*, WCVP answers ACCEPTED; the others by reading the two rules against each other | none |
| Group statements that no longer block, cultivar of a genus, record wider than the plant, suitable month, open-ended start | diff review @ 16d047e | fixed directly | rule text against the named case | none |
| Proposal wording for a cultivar when nothing was compared | diff review @ 5137c5f | fixed directly | SKILL.md step 7 | none |

## Dispatch log

- P1: `nolte-shared:spec`.
- P2, P3: no matching specialised agent — generalist remediation; recipe checked by `nolte-goose:recipe-audit`, no findings.
- P4: four `general-purpose` research agents; load-bearing quotes checked again against the live pages.
- Diff review: one independent read-only agent, three passes.
