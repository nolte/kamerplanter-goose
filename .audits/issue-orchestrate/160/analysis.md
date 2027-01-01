---
artifact-type: issue-orchestration-analysis
repo: "nolte/kamerplanter-goose"
issue: "160"
classification: "spec-change"
secondary-classes: [docs]
route: "direct"
status: approved
created: "2027-01-01"
---

# Issue Orchestration — Pre-analysis

## Issue metadata

- **Repository**: nolte/kamerplanter-goose
- **Issue**: #160 — Measure the server behaviour the planning and diary rules depend on
- **URL**: https://github.com/nolte/kamerplanter-goose/issues/160
- **Labels**: claude-code
- **Linked items**: none
- **Prior art checked**: `spec/mcp/kamerplanter-mcp-server/`, `.audits/issue-orchestrate/`; no open PR
- **Requirements gate**: no requirement artefact; operator override on 2027-01-01, the issue text is the requirement
- **Working copy**: `~/repos/.worktrees/kamerplanter-goose/measure-server-behaviour`, branch `docs/measure-server-behaviour`; detect=0; created via `task worktree:add`; `git check-ignore -q` on this path: ignored=1

## Classification

- **Primary class**: spec-change (confirmed by the operator)
- **Secondary class(es)**: docs
- **Rationale**: the measured facts land in `spec/mcp/`; skills, recipes and guides follow.
- **Asserted cause verified**: confirmed. The skills carry the "not recorded" wording (`diary-measurements-read/SKILL.md:21`, `rotation-history-collect/SKILL.md:27`, `garden-context/SKILL.md:56`, `harvest-planning/SKILL.md:55`, `site-analysis/SKILL.md:31,73`, `pest-pressure-assess/SKILL.md:46`).

## Measurements

Established on 2027-01-01 against the reference instance (`kamerplanter.just-a-lab.duckdns.org`, 74 tools, server 1.0), only `list_*` / `get_*` called, with operator approval for that instance. "Source" means read in `nolte/kamerplanter` @ `55a37a859`; the instance runs a commit before `8e77644cc`, since its `frost` block lacks the fields that commit added; the cited facts read the same at `64e295659`.

| # | Tool | Result |
|---|---|---|
| 1 | `list_diary_entries` | Schema: `limit` default 20, range 1–100 (0 and 101 refused with `validation.error`), `offset` default 0. Returns `entries[]`, `total`, `offset`; an offset past the end returns an empty list with the same `total`. The garden's 7 entries came newest first by `created_at`, also with `plant_key`. An entry carries `entry_key`, `plant_key`, `plant_name`, `species_name`, `entry_type`, `title`, `tags`, `measurements`, `created_at`, `photo_count`, `analysis_state`. Source: sorted by `created_at` DESC, then key. |
| 2 | `list_plants` | Every row carries `removed_on`. All 9 plants of the default list have `null`; the 2 that appear only with `include_archived: true` (default `false`) have a date. `planted_on` is kept by both, `location_key` by one; the other has no location, and whether it ever had one is unestablished. No termination type is returned. `limit` default 50, max 200. `list_plants_at_location` also takes `include_archived` and returned the archived plant with it. |
| 3 | `get_location` | `location_key`, `name`, `location_type_key`, `site_key`, `parent_location_key`, `depth`, `path`, `area_m2`, `orientation`, `light_type`, `irrigation_system`, `frost_exposed`. Of 4 locations, 3 had `area_m2` 0.0 and 3 had `frost_exposed` null; one had an empty `location_type_key`. An unknown key answers `not_found`. |
| 4 | `get_harvest_readiness` | `limit` default 50, max 200 (201 refused). Returns `ready_count`, `assessed`, `items[]` with `plant_key`, `overall_score`, `recommendation`, `estimated_days`; active plants only. All 9 plants, houseplants included, answered `immature` / 0 / null. Source: that is also the answer for a plant with no harvest observation, so it is no evidence of immaturity. Source: values `immature`, `developing`, `approaching`, `optimal`; `ready_count` counts `harvest`, `ready`, `harvest_now`, none of which the engine returns, so it stays 0. |
| 5 | `get_sowing_calendar` | `year` (2000–2100) defaults to the current year and is returned as `data.year`. For 4 queries over 2025–2028, with and without `site_key`, only the year inside the dates changed. `query` matches scientific and common names; a `species_key` returns 0 species without an error. Without `site_key` generic frost defaults apply (`05-01`, `null`, `05-15`); with the garden's site the last frost is another date and a first frost is present (values withheld, public repository), and the bars shift. |
| 6 | `get_plant_inspections` | **Not measurable read-only**: all 11 plants, archived included, return an empty history. Envelope: `plant_key`, `count`, `total`, `items[]`; `limit` max 100. Source: an item carries `inspection_key`, `inspected_at`, `pressure_level`, `detected_pest_keys`, `detected_disease_keys`, `symptoms_observed`, `findings[]` (`symptom`, `confidence`, `affected_plant_part`, `pest_key`, `disease_key`, `rationale`), `notes`; newest first by `inspected_at`. Live `create_inspection` schema: `pressure_level` is `none` / `low` / `medium` / `high` / `critical`; plant part `leaf` / `stem` / `root` / `flower` / `fruit`. |

Also seen: `list_hardiness_zones` returns 26 zones with `key`, `zone`, `zone_number`, `subzone`, `temp_min_c`, `temp_max_c`, `temp_min_f`, `temp_max_f`, `description_de`, `created_at`, `updated_at`.

## Scope

- **In scope**: the six points with date in the server spec; every spec, skill, recipe and guide that calls one of them not recorded; passing `site_key` to `get_sowing_calendar` where a garden's frost dates are wanted, since the skills today report the generic default as the garden's date.
- **Out of scope**: writing an inspection to measure point 6; what `days_to_maturity` counts from; the shape of a planting run; fixing `ready_count` in the server.

## Route

- **Decision**: direct
- **Rationale**: one outcome, one PR, no roadmap item.

## Work packages

### P1 — Record the measurements in the specs

- **Problem statement**: the server spec lacks the six points, and process specs call them unmeasured.
- **Acceptance criteria**: each point stands in `spec/mcp/kamerplanter-mcp-server/en.md` with 2027-01-01 and its origin (measured or source); point 6 is marked as read in source; no process spec still calls a measured point unmeasured; `de.md` in sync.
- **Touched files / artifacts**: `spec/mcp/kamerplanter-mcp-server/`, and the affected `spec/process/*/` (garden-and-season-review, plant-health-and-ipm-planning, garden-decision-policy, plant-planning-and-planting-calendar, nutrient-imbalance-detection, site-analysis-and-crop-selection, species-baseline-verification, crop-rotation-planning, growth-stage-and-harvest where stale)
- **Specialist**: nolte-shared:spec
- **Depends on**: none

### P2 — Update the skills and recipes

- **Problem statement**: the skills fall back to the cautious result where the behaviour is now known.
- **Acceptance criteria**: no skill or recipe calls a measured point not recorded; rules use the measured fields (`removed_on`, `total`, newest first, `site_key`); a readiness of `immature` / 0 / null is never read as evidence; inspection fields are marked as read in source; `tests/validate_recipes.py` passes.
- **Touched files / artifacts**: `.claude/skills/` (diary-measurements-read, rotation-history-collect, crop-rotation-planning, garden-review, garden-context, site-analysis, harvest-planning, pest-ipm-planning, pest-pressure-assess, species-baseline-verify, plant-lifecycle-resolve), `recipes/garden-review.yaml`
- **Specialist**: nolte-claude-dev:claude-plugin-developer
- **Depends on**: P1

### P3 — Update the guides

- **Problem statement**: guides repeat the "not measured" wording.
- **Acceptance criteria**: no guide calls a measured point unmeasured, en and de match, `mkdocs build --strict` passes.
- **Touched files / artifacts**: `docs/{en,de}/guides/crop-rotation-plan.md` and further hits of the same grep
- **Specialist**: nolte-shared:audience-doc-author
- **Depends on**: P1

## Existing installations / upgrade / rollback

not applicable — the repository ships no deployable artefact (Goose recipe catalog)

## Dependency ordering

P1 → P2, P3 (P2 and P3 are independent)

## Risks

- Small sample (7 entries, 2 archived plants, 4 locations): each statement names its sample.
- Source and instance may differ: source facts are marked as such.
- Garden data in a public repository: only field names and counts are recorded; the garden's frost dates are withheld, no plant or location names or keys.

## Open questions

- none. Decided at the gate: point 6 is recorded as read in source, not measured; a follow-up issue asks for the live measurement; #160 is closed.

## Findings

| Finding | Source | Outcome | Reproduction | Issue |
|---|---|---|---|---|

## Dispatch log
