# Kamerplanter MCP Server

Status: draft
Portfolio-Scope: local

## Context

Recipes in this repository reach plant data through the MCP server that ships inside the Kamerplanter backend. That server is not a generic REST mirror: it exposes a curated, semantically high-level tool palette where one tool encapsulates a whole use case and returns compact JSON, instead of the model chaining several REST calls.

Two properties make it worth specifying rather than discovering per recipe. First, the tool catalog is **enumerable and fully schema'd** — every tool declares a complete JSON Schema, so a recipe author can know the whole surface ahead of time by asking once. This is the sharp contrast to [Home Assistant](../home-assistant-mcp-server/en.md), whose catalog is assembled at runtime and differs per instance. Enumerable is not the same as fixed: the catalog grew from 12 tools to 43 between two measurements three days apart, and to 56 nine days after that — a local build counted 67 on 2026-11-05, and the instance the checked-in `.envrc` points at served 74 on 2026-12-22 — so the surface is knowable per instance and per date rather than once and for all. Second, the server is **multi-tenant with a per-garden permission model**, so the same key may write in one garden and be refused the identical action in another. A recipe that ignores this produces errors that look like bugs but are correct refusals.

Everything below marked *measured* was read from the reference instance — the transport, authentication and tenancy sections on 2026-08-04 via `initialize`, `tools/list` and read-only `tools/call`; the tool catalog and its field shapes on 2026-08-07 the same way; the catalog re-counted on 2026-08-16 from the tool surface a Goose session is given, with each new tool's `inputSchema` read from that surface and several of them called. The 2026-11-05 count is the exception: it was read from a local instance built from `nolte/kamerplanter` @ `5fc20429a`, and whether the reference instance serves the same 67 tools is not measured. The 2026-12-22 count is a `tools/list` against the instance the checked-in `.envrc` points at, with nothing called beyond `initialize` and `tools/list`: every statement below about the seven tools it added rests on their declared `inputSchema` and `description`, and none on a call. The behaviour dated 2027-01-01 was measured on the reference instance with read-only calls (74 tools, `serverInfo` version 1.0), on one small garden, so each such statement names its sample; where it says *source*, the fact was read in `nolte/kamerplanter` @ `64e295659` and reads the same @ `55a37a859`, except the frost defaults, whose row under `get_sowing_calendar` names both states. The instance runs a commit before `8e77644cc` (2026-12-31), because its `frost` block lacks the three fields that commit added; its exact build is unknown, so these facts stay read in source, not measured. The upstream documentation marked the server **partially available** at the first measurement, with 12 of roughly 30 specified tools implemented; the second found 43 and the third 56, so the implementation has overtaken that reading and the documentation is no longer the authority on scope.

Recipe mechanics — where an extension may be declared, how `env_keys` expansion behaves, what the provider adds to the agent — are specified once in [the Goose recipe project pattern](../../goose/recipe-project-pattern/en.md) and are not restated here.

Readers: authors of recipes in this repository, and anyone reviewing a recipe's declared extension block and prompt for correctness.

## Goals

- A recipe author can name the exact tool for a task without inspecting a live server
- The tenant argument, the permission class, and the write/read boundary of every tool are visible before a recipe runs
- Recipes fail with a diagnosable message when the server is disabled, the key is invalid, or the role is insufficient — never with a silent wrong answer
- Write access is a deliberate, declared property of a recipe, not an accident of prompt wording

## Non-Goals

- Documenting the Kamerplanter REST API, the in-app AI assistant, or the knowledge service — the MCP server is a separate, machine-to-machine surface
- Specifying tools that upstream lists as specified-but-unimplemented (setup macros, bulk plant creation, harvest write tools and IPM write tools beyond `create_inspection`, the knowledge-base bridge)
- Deployment, scaling, or Helm concerns — the server currently runs in-process with the backend
- Prescribing prompt wording; only the invariants a prompt must preserve

## Interface

### Transport and endpoints

The server implements the **Streamable HTTP** transport under `/api/v1/mcp/`. Measured: `initialize` negotiates protocol revision `2025-06-18`, answers `content-type: application/json`, and **issues an `Mcp-Session-Id`** that subsequent calls echo. `serverInfo` reports `{"name": "kamerplanter-mcp", "version": "1.0"}`.

Declared capabilities, measured: **`tools` only**, with `listChanged: false`. The server advertises no `prompts` and no `resources` — a recipe that expects either gets nothing.

| Method | Path | Purpose | Measured |
|--------|------|---------|----------|
| `POST` | `/mcp` | The MCP endpoint — JSON-RPC 2.0: `initialize`, `tools/list`, `tools/call`, `ping` | ✓ |
| `GET` | `/mcp` | `405` — the server sends no server-initiated messages | ✓ `405` |
| `DELETE` | `/mcp` | Terminates the session named in `Mcp-Session-Id` | not probed |
| `GET` | `/mcp/tools` | REST-friendly tool listing | not probed |
| `POST` | `/mcp/tools/{tool_name}` | REST-friendly tool call, JSON body as arguments | not probed |
| `POST` | `/mcp/rpc` | Retained alias of `POST /mcp` (deprecated) | not probed |

A stdio transport is specified upstream but not implemented; only Streamable HTTP is available.

### Authentication

The server accepts **API keys only** — never a JWT access token, never an interactive session. The key carries the `kp_` prefix and travels as `X-API-Key` or `Authorization: Bearer kp_...`. Measured: a request without a key answers `401`.

The server is **disabled by default**. Unless `MCP_SERVER_ENABLED=true`, every `/mcp/*` endpoint answers `404` — the interface effectively does not exist.

### Tenancy

A key grants exactly the gardens its account is an active member of. Which garden a call applies to is decided per call through the `tenant` argument (the garden's slug); with exactly one membership it may be omitted, with several it is required. The server resolves the **garden first**, then checks permissions — checked the other way round, a key would hold its strongest role everywhere.

A garden the key does not cover answers `not_found`, identical to a garden that does not exist, so the interface cannot be used to discover other users' gardens.

Measured: `list_tenants` returns each garden's `slug`, `name`, `role`, **and its resolved `mcp_permissions` array**. A recipe can therefore establish what it is allowed to do before attempting it, rather than discovering the boundary through a rejection.

### Permission classes

Every tool requires exactly one of three permissions, bound to the role the account holds **in the garden being addressed**:

| Tenant role | `mcp.read` | `mcp.write` | `mcp.setup` | Source |
|-------------|:----------:|:-----------:|:-----------:|--------|
| viewer | ✓ | ✗ | ✗ | documented |
| grower | ✓ | ✓ | ✗ | documented |
| admin | ✓ | ✓ | ✓ | documented |
| `lead` | ✓ | ✓ | ✓ | **measured, undocumented** |

The reference instance's account holds role `lead` with all three permissions. That role appears in no upstream role table. Recipes therefore **must not** infer permissions from the role name; the `mcp_permissions` array is the only reliable source.

A call lacking the permission is rejected with `permission.denied` and audited as `status: "denied"`.

## Tool Catalog (measured, 74 tools, 2026-12-22)

Unlike Home Assistant, **every `inputSchema` carries a full JSON Schema** — measured keys include `required`, `properties`, `$defs`, `additionalProperties`, and `title` — so a client can tell mandatory arguments from optional ones without being told.

The catalog grows between measurements. An inventory on 2026-08-04 returned 12 tools and matched the documentation of the day; a re-inventory on 2026-08-07 returned **43** — 31 more, of which 28 are read tools and three are writes (`add_plant_diary_entry`, `claim_diary_analysis`, `submit_diary_analysis`). A third count on 2026-08-16 returned **56** — 13 more, of which eight are reads and five are writes, and the growth is one coherent layer rather than scattered additions: the lifecycle and phase-sequence surface (`get_plant_phase_status`, `get_plant_phase_history`, `get_species_lifecycle`, `get_species_phase_sequence`, `list_phase_sequences`, `list_species_by_phase_sequence`, `assign_species_phase_sequence`, `transition_plant_phase`), plus diagnostics, IPM write-back, feeding events, nutrient-plan assignment and a knowledge search. A fourth count on 2026-11-05, taken on a local instance built from `nolte/kamerplanter` @ `5fc20429a` rather than on the reference instance, returned **67** — 11 more, of which seven are reads and four are writes, again one layer: substrate maintenance (`get_substrate`, `list_substrate_batches`, `get_substrate_batch`, `check_batch_reusability`, `preview_substrate_mix`, `create_substrate_mix`, `set_plant_substrate`), nutrient-plan maintenance (`clone_nutrient_plan`, `set_nutrient_plan_phase_targets`, `validate_nutrient_plan_coverage`), and `get_location`. A fifth count on 2026-12-22, on the instance the checked-in `.envrc` points at, returned **74** — seven more, of which two are reads and five are writes, again one layer: setting a garden up and recording a plan in it (`create_location`, `create_plant`, `create_planting_run`, `create_succession_plan`, `generate_succession_runs`, `list_succession_plans`, `get_succession_plan`). No tool of the earlier 67 changed its property keys. There is no `create_bed`: a bed is a `create_location` call that carries a `geometry`. **Treat any count here as a floor, not a contract**, and re-run `tools/list` before assuming a tool is absent.

Two measured caveats on the 2026-08-16 surface, because a declared tool is not the same as a working one:

- **`search_plant_knowledge` is declared but not deployed here.** It answers `service.unavailable: The knowledge base is not reachable right now; retry later. It is an optional component and may not be deployed on this instance.` — a clean, typed refusal, and the shape a recipe should expect from an optional component.
- **`get_mcp_activity` answered `INTERNAL_ERROR` on every call** (three attempts, differing `limit`, distinct reference IDs). That is a server defect rather than a catalog property — filed as `nolte/kamerplanter#1145` — but a recipe planning a self-audit step must not assume the tool answers.

### Read tools (`mcp.read`), 53 measured

Grouped by what a recipe reaches for, not by the server's own layering.

| Group | Tools |
|-------|-------|
| Account and tenancy | `list_tenants`, `get_mcp_activity` |
| Plants | `list_plants`, `get_plant`, `list_plants_at_location`, `list_planting_runs`, `get_plant_diagnostics`, `get_location` |
| Successions | `list_succession_plans`, `get_succession_plan` |
| Species and varieties | `list_species`, `get_species_info`, `list_cultivars`, `get_cultivar`, `get_species_lifecycle` |
| Phases and lifecycle | `list_phase_definitions`, `get_sowing_calendar`, `list_overwintering_profiles`, `list_hardiness_zones`, `get_plant_phase_status`, `get_plant_phase_history`, `get_species_phase_sequence`, `list_phase_sequences`, `list_species_by_phase_sequence` |
| Care and tasks | `list_tasks`, `get_due_care_tasks`, `get_plant_care_log`, `get_harvest_readiness` |
| Nutrition and medium | `get_plant_nutrient_plan`, `list_nutrient_plans`, `get_nutrient_plan`, `validate_nutrient_plan_coverage`, `list_fertilizers`, `list_substrates`, `get_substrate`, `list_substrate_batches`, `get_substrate_batch`, `check_batch_reusability`, `calculate_mixing_protocol`, `preview_substrate_mix` |
| Plant protection | `get_plant_inspections`, `list_pests`, `get_pest`, `list_diseases`, `get_disease`, `get_treatment` |
| Diary | `list_diary_entries`, `get_diary_entry`, `get_diary_entry_photos`, `list_pending_diary_analyses` |
| Onboarding and vocabulary | `list_starter_kits`, `search_glossary`, `search_plant_knowledge` |

Signatures worth naming, because a recipe gets them wrong otherwise:

| Tool | Required | Takes `tenant` | Note |
|------|----------|:--------------:|------|
| `get_species_info` | `species_key` | yes (optional) | `include_cultivars` optional; serves the shared catalog, plus the tenant's own entries when `tenant` is given |
| `get_pest` | `pest_key` | no | Returns nested `treatments[]` and `beneficials[]` in one call |
| `get_disease` | `disease_key` | no | Carries `environmental_triggers[]` and `incubation_period_days` |
| `get_treatment` | `treatment_key` | no | Carries `safety_interval_days` — the pre-harvest Karenz |
| `list_plants` | — | yes | `include_archived` (default `false`), `limit` (default 50, at most 200), `offset`. Returns `items[]`, `count` (rows in this answer), `matched` (rows the filters leave), `total_in_tenant`, `offset`, `truncated`. **`truncated: false` does not mean that the listing is complete**: with `limit` 4 the answer had `count` 4, `matched` 9 and `truncated: false`, offsets 4 and 8 returned 4 and 1 rows, and offset 50 none (2027-01-01). A listing is complete once `matched` rows were returned with `truncated: false`. Source: `truncated` is `true` only when the garden holds more than 1,000 plant records, archived ones included, of which only the first 1,000 are searched; paging cannot reach the rest, so such a listing is partial. **`removed_on` tells whether a plant is archived and since when: a date is the day it was archived, `null` means not archived.** Measured 2027-01-01: every row carries it, `null` on all 9 plants of the default list, a date on the 2 that only `include_archived: true` adds. Both of those keep `planted_on`; one keeps its `location_key`, the other has none, and whether it ever had one is not established. No row says why a plant was archived. `list_plants_at_location` takes `include_archived` too and returned the archived plant with it |
| `get_plant_inspections` | `plant_key` | yes | IPM history; `limit` at most 100. Returns `plant_key`, `count`, `total` and `items[]`; measured empty on all 11 plants of the garden, archived ones included (2027-01-01). **What an item carries is read in source, not measured**: `inspection_key`, `inspected_at`, `pressure_level`, `detected_pest_keys`, `detected_disease_keys`, `symptoms_observed`, `findings[]` (`symptom`, `confidence`, `affected_plant_part`, `pest_key`, `disease_key`, `rationale`) and `notes`, newest first by `inspected_at`. The values are those the live schema of `create_inspection` accepts: `pressure_level` is `none`, `low`, `medium`, `high` or `critical`, a plant part `leaf`, `stem`, `root`, `flower` or `fruit` |
| `get_plant_diagnostics` | `plant_key` | yes | `window_days` (default 14, 1–365) bounds every history it returns. Returns `plant`, `window`, `ec_ph_trend` (EC and pH, each split into `input`, `after`, `runoff`, `sensor`), `feeding_events[]`, `sensors`, `inspections`, `karenz`, `care_events`. **The only read measured to return what `record_feeding_event` wrote** — every field of the write except `dry_run` and `idempotency_key`, plus `feeding_event_key` and `timestamp`; `get_plant_care_log` returns none of it (2026-11-05, #54) |
| `get_sowing_calendar` | — | yes | **Refuses an unnarrowed call**: without `query` it answers `validation.error` naming the species count and the `limit` ceiling of 25. `query` matches scientific and common names; **a `species_key` as `query` returns 0 species and no error**. `year` (2000–2100) defaults to the current year and comes back as `data.year`; in 4 queries over 2025–2028, with and without `site_key`, only the year inside the dates changed. **Without `site_key` the frost dates are generic defaults, not the garden's**: `last_frost_date` `05-01`, `first_frost_date` `null`, `eisheilige_date` `05-15`; with the key of the garden's site the last frost was another date, a first frost was present and the Eisheilige date was the same, and the per-species bars shifted with them (2027-01-01). **A `site_key` alone does not make a date the garden's.** Source: where the site stores no last frost or no Eisheilige date, the same `05-01` or `05-15` is filled in and nothing in the response says so; a missing first frost stays `null` and is never filled. From `8e77644cc` on, the `frost` block also carries `last_frost_source` (`manual`, `zone`, `unknown`, `default`), `eisheilige_assumed` and `protected_site`; `default` and `true` mark a filled date, and the filled last frost is `05-15`, or `05-01` for a protected site. A stored date need not have been observed in the garden either: resolving a site's hardiness zone writes the zone's typical last and first frost into empty fields |
| `list_hardiness_zones` | — | no | Returns 26 zones with `key`, `zone`, `zone_number`, `subzone`, `temp_min_c`, `temp_max_c`, `temp_min_f`, `temp_max_f`, `description_de`, `created_at`, `updated_at` (2027-01-01). None of these says which zone a garden is in |
| `get_harvest_readiness` | — | yes | `limit` (default 50, at most 200; 201 is refused). Returns `ready_count`, `assessed` and `items[]` with `plant_key`, `overall_score`, `recommendation`, `estimated_days`, for active plants only. **`immature` with score 0 and no estimate is no evidence of immaturity**: all 9 active plants, houseplants included, answered exactly that (2027-01-01), and by source it is also the answer for a plant without any harvest observation. Source: `recommendation` is `immature`, `developing`, `approaching` or `optimal`, while `ready_count` counts `harvest`, `ready` and `harvest_now`, which the engine never returns, so it stays 0 |
| `list_diary_entries` | — | yes | `limit` (default 20, 1–100; 0 and 101 answer `validation.error`), `offset` (default 0), by the live schema. Returns `entries[]`, `total`, `offset`; an `offset` past the end returns an empty list with the same `total`, so a listing is complete once `total` entries were returned. The garden's 7 entries came newest first by `created_at`, also with `plant_key` (2027-01-01); source: `created_at` descending, then key. A listed entry carries `entry_key`, `plant_key`, `plant_name`, `species_name`, `entry_type`, `title`, `tags`, `measurements`, `created_at`, `photo_count`, `analysis_state` |
| `list_phase_definitions` | — | no | 29 definitions measured; the lifecycle engine's vocabulary |
| `search_glossary` | — | no | The project's own definitions of EC, VPD, Karenz |
| `get_plant_phase_status` | `plant_key` | yes | Resolves the plant's phase; answers `phase_state: unresolved` when the open record points at no phase, which reads as a normal result and is not |
| `get_species_phase_sequence` | `species_key` | no | Returns `sequence: null` for an unbound species — an ordinary state, not an error |
| `list_phase_sequences` | — | no | 22 sequences measured; `include_entries` off by default |
| `search_plant_knowledge` | `query` | no | Optional component; see the caveat above |
| `list_planting_runs` | — | yes | `status` (free text, the schema's example is `active`), `offset`, and `limit` (default 25, 1–100); the shape of a returned run is not measured |
| `get_location` | `location_key` | yes | The only read that resolves a location; no tool lists the locations of a site, so a bed's key has to be known or supplied. Returns `location_key`, `name`, `location_type_key`, `site_key`, `parent_location_key`, `depth`, `path`, `area_m2`, `orientation`, `light_type`, `irrigation_system`, `frost_exposed`; an unknown key answers `not_found`. **An `area_m2` of 0.0 and a `frost_exposed` of `null` mean that no value is stored**, never an area of zero or a sheltered place: of 4 locations, 3 had the first, 3 the second, and one an empty `location_type_key` (2027-01-01). **A `light_type` of `natural` and an `irrigation_system` of `manual` can be defaults nobody entered**: source: both are what the server stores when none is given, and the response does not tell a default from an entered value |
| `list_succession_plans` | — | yes | `offset`, and `limit` (default 25, 1–100); described as returning interval, date range and batch progress |
| `get_succession_plan` | `succession_plan_key` | yes | Described as returning species, bed, interval, date range and batch progress; upstream states it returns no runs, which `list_planting_runs` does |

`calculate_mixing_protocol` and `preview_substrate_mix` compute and persist nothing, which is why they sit among the read tools despite their names.

Fourteen read tools take no `tenant` (2026-11-05, unchanged on 2026-12-22): `list_tenants` and `get_mcp_activity` are account-scoped, and the pest, disease, treatment, glossary, hardiness, phase-definition, phase-sequence, species-lifecycle and knowledge-base catalogs are shared across gardens. On 2026-08-16 it was twenty: `list_species`, `get_species_info`, `list_cultivars`, `get_cultivar`, `list_substrates` and `list_species_by_phase_sequence` have since gained an optional `tenant` that adds the tenant's own catalog entries to the shared ones. The split is per tool, read from each `inputSchema` rather than inferred from the group a tool sits in: `get_species_lifecycle` takes no `tenant` while `get_species_info` does, and `get_species_phase_sequence` takes none while `get_plant_phase_status` in the same group does. For the remaining 39 the argument follows the tenancy rule above — optional on a key with one membership, required on a key with several — so a recipe cannot infer from this section that omitting it is ever safe.

### Write tools (`mcp.write`)

| Tool | Required | Purpose |
|------|----------|---------|
| `add_plant_diary_entry` | `plant_key`, `text` | Record an observation, problem, or measurement |
| `confirm_care_task` | `plant_key`, `reminder_type` | Confirm a care reminder for a plant |
| `archive_plant` | `plant_key` | Mark a plant disposed / given away / died — never a hard delete |
| `set_plant_location` | `plant_key` | Move a plant to another site, location, or slot |
| `claim_diary_analysis` | `entry_key`, `worker_id` | Claim an entry for analysis under a lease |
| `submit_diary_analysis` | `entry_key`, `lease_token`, `status` | Write a result back and end the claim |
| `transition_plant_phase` | `plant_key`, `target_phase_key` | Move a plant into a phase of its resolved sequence, or repair a wrong one |
| `assign_species_phase_sequence` | `species_key`, `sequence_key` | Bind a species to an existing sequence — **takes no `tenant`**, see below |
| `assign_nutrient_plan` | `plant_key`, `plan_key` | Bind an existing nutrient plan to a plant |
| `record_feeding_event` | `plant_key`, `volume_applied_liters` | Record a fertigation: amount, EC/pH before and after, runoff |
| `create_inspection` | `plant_key` | Record an IPM inspection: pressure level, symptoms, structured findings |
| `clone_nutrient_plan` | `plan_key` | Derive a tenant-owned copy of a nutrient plan so it can be corrected without touching the original |
| `set_nutrient_plan_phase_targets` | `plan_key`, `phase` | Patch the EC targets of one phase in a plan the tenant owns |
| `create_substrate_mix` | `name_de`, `name_en`, `components` | Create and persist a substrate mix owned by the tenant |
| `set_plant_substrate` | `plant_key` | Set a plant's substrate and/or batch, leaving every other field alone |
| `create_plant` | `instance_id`, `species_key`, `planted_on` | Create one plant instance, optionally placed on a site, location and slot |
| `create_planting_run` | `name`, `run_type` | Create a planned planting run (`monoculture` or `clone`), optionally with its one entry, a location and a reservation window |
| `create_succession_plan` | `name`, `species_key`, `interval_days`, `start_date`, `end_date`, `plants_per_batch` | Create a plan that re-sows one species at a fixed interval between two dates |
| `generate_succession_runs` | `succession_plan_key` | Create the planting runs of a succession plan's batches |

### Setup tools (`mcp.setup`)

| Tool | Required | Purpose |
|------|----------|---------|
| `create_site` | `name` | Create a site root (apartment, garden, balcony, greenhouse, windowsill, grow tent) |
| `create_location` | `name`, `site_key` | Create a location (room, tent, shelf, bed) in a site; with a `geometry` it is placed on the garden plan |

The permission class of the five tools added on 2026-12-22 is **not measured**: `tools/list` does not carry it, and none of the five was called. The tables place them as the upstream source does at `nolte/kamerplanter` @ `adf7bb1` — `McpPermission.WRITE` for `create_plant`, `create_planting_run`, `create_succession_plan` and `generate_succession_runs`, `McpPermission.SETUP` for `create_location` — and whether the measured instance runs that commit is not recorded. A call under a key that holds only one of the two classes would settle it.

### The planning writes (schemas measured 2026-12-22, nothing called)

What the three plan `-apply` recipes pass is read from each tool's `inputSchema`. Every field below is declared; none was exercised.

| Tool | Required | Optional fields a plan can fill | Declared bounds |
|------|----------|--------------------------------|-----------------|
| `create_planting_run` | `name` (1–200 characters), `run_type` (`monoculture` or `clone`) | `location_key`, `planned_from` and `planned_until` (the reservation window, dates; `planned_from` defaults to `planned_start_date`, `planned_until` is inclusive), `planned_start_date`, `reserved_area_m2` (above 0), `entries`, `notes`, `plan_role` (`main_crop`, the default, `green_manure`, `fallow`), `rotation_override_reason` (up to 500 characters), `source` (up to 50 characters), `substrate_batch_key`, `source_plant_key` (required for a `clone` run) | At most one entry per run: the description says to omit `entries` for a reservation without a species yet, and that a mixed culture is not one run with several entries and is refused |
| an entry of `entries` | `species_key`, `quantity` (a whole number), `id_prefix` | `cultivar_key`, `notes`, and the spacing and layout fields (`spacing_cm`, `row_spacing_cm`, `row_direction`, `edge_margin_along_cm`, `edge_margin_across_cm`, `depth_cm`, `depth_kind`, `sowing_spacing_cm`, `thinning_to_cm`, `layout_strategy`, `placement_hint`, `row_assignment`) | What `id_prefix` is used for is not described in the schema |
| `create_location` | `name` (1–200 characters), `site_key` | `geometry`, `location_type_key` (required together with a geometry), `area_m2` (required without a geometry, derived with one), `parent_location_key` (its site wins over `site_key`), `height_m`, `description`, `orientation`, `sun_exposure`, `light_type`, `irrigation_system`, `lights_on`, `lights_off`, `use_dynamic_sunrise`, `tank_key`, `frost_exposed` | `geometry` is one of `rect` (`origin`, `width_m`, `length_m`, optional `rotation_deg`; `origin` is the lower-left corner), `circle`, `polygon`, `polyline` or `point`; the values `location_type_key` accepts are not declared, and no read tool lists them |
| `create_succession_plan` | `name` (1–200 characters), `species_key`, `interval_days` (1–365), `start_date`, `end_date`, `plants_per_batch` (1–10,000) | `cultivar_key`, `location_key`, `batch_duration_days` (1–1,095), `reminder_days_before` (default 3), `notes` | `end_date` at most 1,096 days after `start_date`, at most 104 batches in all |
| `generate_succession_runs` | `succession_plan_key` | `mode`: `all` (the default, every batch not generated yet) or `next` | The description says a dry run lists the runs it would create, and that a batch generated before is never created twice |
| `create_plant` | `instance_id`, `species_key`, `planted_on` (a date) | `cultivar_key`, `site_key`, `location_key`, `slot_key`, `plant_name`, `current_phase_key`, `container_volume_liters` (0.1–500), `substrate_key`, `substrate_batch_key`, `substrate_type_override`, `cultivation_cycle_type` (`annual`, `biennial`, `perennial`) | No plan `-apply` recipe calls it: a plan proposes runs, not plants |

All five take `tenant`, `dry_run` and `idempotency_key`. Not measured, each with the check that would settle it: what a call returns, including the key of a created location, run or succession plan (a `dry_run` and one real call per tool); which combinations the server refuses beyond the declared bounds — upstream names a reservation-window rule, a set of accepted `source` values and a `plan_role` rule without stating them in the schema (a `dry_run` per combination); whether a run without `planned_start_date`, without `entries` or without a `location_key` is accepted (a `dry_run` each); whether two reservations in one bed may overlap, and what `rotation_override_reason` unlocks (two `dry_run` calls against one bed); and whether a location created without a `geometry` shows up as a bed in the rotation the server derives (one real call and a read of that bed).


Measured: every state-changing tool exposes `dry_run` and `idempotency_key`, and no read tool carries either — which is the cheapest way to tell the two classes apart in a `tools/list` response. This held across all twelve on 2026-08-16, across all sixteen on 2026-11-05 and 2026-11-06, and across all twenty-one on 2026-12-22, so it is the one classifier that has survived every catalog growth. `tests/validate_recipes.py` therefore derives its state-changing set from this test over the checked-in snapshot `tests/kamerplanter-tools-list.json` (tool names and `inputSchema` property keys only) instead of keeping a list by hand; a tool that carries only one of the two keys fails the run rather than being classified.

`tenant` does **not** separate them, and as of 2026-08-16 it no longer even holds within the write class. Twenty of the twenty-one state-changing tools take `tenant`, and so do 39 of the 53 reads (2026-12-22). The exception is **`assign_species_phase_sequence`, which takes none**: both of its arguments name rows in catalogs shared across gardens — a species and a phase sequence — so the call is not scoped to a garden at all. Its effect is not local either: rebinding a species changes the resolved sequence for that species in *every* tenant. A recipe that treats "no `tenant` argument" as "harmless" has the reasoning backwards here.

For the other twenty, writes are tenant-scoped like everything else and the tenancy rule above applies in full: on a key covering several gardens, omitting `tenant` on a write is an error, not a default.

### What the catalog does not carry

Two absences matter, because a process that assumes the field exists produces a confident answer with nothing behind it. Both measured 2026-08-07:

- **`get_pest` has no humidity, host-range, prevention, or monitoring fields.** Measured on `Tetranychus urticae`, the record is `pest_key`, `scientific_name`, `common_name`, `common_name_de`, `pest_type`, `damage_symptoms`, `lifecycle_days`, `optimal_temp_min`, `optimal_temp_max`, `description`, `detection_symptom_hint`, plus nested `treatments[]` and `beneficials[]`; read again on 2026-12-31, it also carried `name` and `common_names_i18n`. There is no `optimal_humidity_min/max`, no `host_plants`, no `prevention_tips`, no `monitoring_hints`, no `affected_plant_parts`, no severity or detection-difficulty rating, and no GBIF key. `get_disease` **does** carry `environmental_triggers[]` (`low_humidity`, `high_humidity`, `poor_air_circulation`, …), so the moisture axis exists for diseases and not for pests.
- **`get_species_info` returns only the populated fields**, and the set differs per species. Measured, `Allium porrum` returned 23 fields including a full `seed_profile` (`germination_temp_min_c`/`max_c`, `sowing_depth_cm`, `days_to_germination`, `seed_viability_years`, `light_germination`, `pretreatment[]`, `thousand_seed_weight_g`, `sowing_density_per_m2`) and `growing_periods[]`; `Spathiphyllum wallisii` returned 18, with `plant_category` and no `seed_profile` at all. Neither carried `toxicity`, although the tool's own description advertises it. Since `nolte/kamerplanter` commit `3652cee4b` (2026-08-08, read in the source on 2026-12-30, not re-measured live) four fields are the exception and come back as an explicit `null` when unpopulated: `toxicity`, `toxicity_severity`, `allergen_info`, `allows_harvest`. A `null` or a missing key means "not populated for this species", never "does not apply".

### Response envelope

Measured, a `tools/call` result carries `isError`, an MCP-standard `content` array with the summary as `type: "text"`, and a **`structuredContent`** object holding the three documented fields: `summary` (one-sentence recap), `data` (the structured result), `links` (pointers into the UI or REST API). The documented envelope is therefore nested under `structuredContent`, not at the top level.

`dry_run` (default `false`) returns the planned effect without persisting. `idempotency_key` makes an identical key from the same account, tenant, and tool replay the original result for 24 hours, marked `"idempotent_replay": true`.

Every call is audited with a SHA-256 hash of the arguments — never plaintext, never the key. Audit entries are removed after 90 days.

## Requirements

- **MUST** reach the server through a `streamable_http` extension pointing at `${KAMERPLANTER_URL}/api/v1/mcp`, declared either in the recipe's own `extensions:` block or in the repository's shared `extensions.yaml`
- **MUST** list `KAMERPLANTER_URL` and `KAMERPLANTER_API_KEY` in that extension's `env_keys`, wherever it is declared; without it Goose sends the literal `${...}` string as the header value
- **MUST** pass the credential as the `X-API-Key` header, never as a URL parameter and never inline in a recipe or config file
- **MUST** resolve the garden explicitly: either accept a `tenant` recipe parameter or call `list_tenants` first; a recipe **MUST NOT** assume the key covers exactly one garden
- **MUST** name every forbidden state-changing tool individually in the recipe's `prompt` when the recipe is read-only — `instructions` alone is not enforced on a headless run. Successive catalog measurements raised that list from four to seven, then to twelve, then to sixteen, then to twenty-one: `confirm_care_task`, `archive_plant`, `set_plant_location`, `create_site`, `add_plant_diary_entry`, `claim_diary_analysis`, `submit_diary_analysis`, `transition_plant_phase`, `assign_species_phase_sequence`, `assign_nutrient_plan`, `record_feeding_event`, `create_inspection`, `clone_nutrient_plan`, `set_nutrient_plan_phase_targets`, `create_substrate_mix`, `set_plant_substrate`, `create_location`, `create_plant`, `create_planting_run`, `create_succession_plan`, `generate_succession_runs` (nineteen `mcp.write` plus two `mcp.setup`, the class of the last five as upstream's source states it). Naming a subset is the failure this rule exists to catch, and a category ("and anything else that writes") does not substitute for any of the twenty-one: the prohibition must not depend on the model's classification. The list has grown four times; a recipe written against an earlier count is a subset today, which is why the machine check below carries the rule rather than this paragraph. A write-capable `-apply` recipe is the exception the word *forbidden* already carries — the tools it exists to call are declared, not prohibited
- **MUST** carry the `-apply` suffix in its filename and state the effect in its `description` when a recipe calls any `mcp.write` or `mcp.setup` tool
- **MUST NOT** infer what it may do from a garden's role name; the `mcp_permissions` array from `list_tenants` is the only reliable source, and undocumented roles exist
- **MUST NOT** expect `prompts` or `resources` from this server; it advertises the `tools` capability only
- **SHOULD** read `mcp_permissions` from `list_tenants` before attempting a write, and report a missing permission as a precondition rather than provoking `permission.denied`
- **SHOULD** call a write tool with `dry_run: true` first when the recipe reports a planned action to a human before executing it
- **SHOULD** pass an `idempotency_key` on every write call so a retried run does not duplicate the action
- **SHOULD** treat `not_found` for a named garden as "not covered by this key" rather than "does not exist", and say so in the report
- **MUST NOT** interpret `404` on the endpoint as a wrong URL without also naming `MCP_SERVER_ENABLED` as the likely cause; a missing or invalid key answers `401`, which is a different fault
- **MUST NOT** call a tool that this spec's catalog does not list; unlisted tools are unimplemented upstream
- **MAY** use the REST-friendly `POST /mcp/tools/{tool_name}` form for diagnostics outside a recipe, but **MUST NOT** rely on it from inside one

## Acceptance Criteria

- [ ] The extension is declared exactly once — in the recipe or in `extensions.yaml` — naming `streamable_http`, the `/api/v1/mcp` path, and both env keys
- [ ] `goose recipe validate` passes on the recipe
- [ ] A run against a server with `MCP_SERVER_ENABLED` unset reports the opt-in variable, not a URL error
- [ ] A run with a missing or revoked key reports `401` as an authentication failure, distinct from a permission failure
- [x] Every read-only recipe names all twenty-one state-changing tools in its `prompt`, individually — never a subset, never a category standing in for a name
- [x] A machine check enforces the criterion above; a rule stated only in prose has drifted from the recipes twice
- [x] Every skill that references this server names all twenty-one state-changing tools, and a machine check enforces it; the call direction is enforced on the declared instruction sections (see Open Questions)
- [ ] Every recipe calling a write tool has an `-apply` filename and says so in `description`
- [ ] A recipe run against a key covering two gardens either takes `tenant` as a parameter or calls `list_tenants` before any tenant-scoped tool
- [ ] No recipe derives permission from a role name rather than from `mcp_permissions`
- [ ] No recipe references a tool outside the catalog above
- [ ] No recipe issues `prompts/list` or `resources/list` against this server

## Open Questions

- The forbidden-tool criterion has now been missed three times by the same mechanism, and the third time was inside the change that fixed the second. The 2026-08-07 measurement raised the list to seven and the recipes were brought up to it. The 2026-08-16 measurement raised it to twelve, and **nine of the ten shipped recipes were measured naming seven** — every one written against the older count had silently become a subset. The first correction pass in that same change fixed only three, because it took the recipe list from an earlier revision of *this paragraph* instead of measuring the recipes; a review caught the remaining six. All ten now name twelve.

  Two things follow. First, a prose list of affected artefacts in a spec is itself a stale-count risk — the paragraph you are reading was the source of the incomplete fix, which is why it now states the measurement method rather than a list of names.

  Second, the gap that was durable until it was closed: `tests/validate_recipes.py` long enforced the *`-apply` suffix* rule (a recipe naming a write tool outside a policy block must carry the suffix) but not the *completeness* rule (a read-only recipe must name every state-changing tool). A validator check for the second rule was the only thing that would have caught any of the three regressions. It now exists, derives its list from `STATE_CHANGING_TOOLS` — the same constant the catalog measurement updates — and applies to every recipe that has a `prompt`, measured against that `prompt` alone because `instructions` is not enforced on a headless run; a recipe with no `prompt` is already rejected by its own check, and reporting an incomplete policy on it would bury that cause under a second finding. Restricting it to recipes that demonstrably reach this server was tried and withdrawn: the bare tool-name spelling is not detectable without a list of read tools, and such a list is the stale-name defect this check exists to catch.

  Two things it deliberately does not do. It does not bound what an `-apply` recipe declares under `Permitted by name:`, so one that lists every state-changing tool there passes; bounding that needs a per-recipe allowance register. And a prohibition written as one annotated bullet per tool, or as a table, ends the block at the marker and is rejected — as does a conjunction before the last name, so `` `a`, and `b`. `` leaves `b` outside the block and reported as a call. The names have to stay together, unbroken by prose, with the explanation after the block. A tool name inside a fenced example, by contrast, counts as declared: that is the one way to make a recipe look more complete than it is, left open deliberately as the benign direction.

  The same completeness rule reaches skills, scoped by a reference to `mcp__kamerplanter__` rather than applied to every skill: the four review lenses never touch a garden and name nothing. It reads the whole file, so a name anywhere counts — including one inside a call, or one under `## Gotchas`. The call direction is a separate obedience guard (#55), keyed on the heading convention in [the recipe project pattern](../../goose/recipe-project-pattern/en.md): a state-changing name in a skill's instruction sections, outside a `Forbidden by name:` or `Permitted by name:` block, is a call, and passes only when that skill's own `Permitted by name:` block lists it. That guard selects every skill, not only those that reference this server, because a bare name is a call too and the prefix selector cannot see it. A line a process spec mandates verbatim can be held by an exact-line allowance, which stores the whole line and fails the gate unless that exact line occurs exactly once, so a changed line, a copy, or a new line opening with the same words is guarded again. No line is held today: the one allowance there was, for the `APPLY CONTRACT` line in `plant-planning` that enumerated the sixteen, went on 2026-12-22, when [§F of the planning process spec](../../process/plant-planning-and-planting-calendar/en.md) stopped requiring a plan to list the write tools and named the apply recipe instead. What the guard cannot see is a call written under `## Gotchas` or `## Source` — those are explanation by declaration, and the rule that keeps calls out of them rests on review.

  The two `-apply` recipes are outside the criterion, which binds read-only recipes only — but they carry an explicit `Permitted by name:` / `Forbidden by name:` split, and the five new tools were in neither. They were added to the forbidden side: a write-capable recipe has a *higher* need for the boundary to be complete, not a lower one. The same was done on 2026-12-22 for the five planning writes in the four `-apply` recipes that existed then; the three plan `-apply` recipes written against that count permit only the tools they call and forbid every other one by name.

- The role `lead` is measured on the reference instance but appears in no upstream role table. Whether it is a rename of `admin`, a distinct fourth role, or instance-local configuration is unresolved — hence the rule to read `mcp_permissions` rather than the role.
- Whether the `Mcp-Session-Id` must be echoed on every call or only within a session window; the reference probe echoed it throughout and was not tested without it.
- What the five planning writes of 2026-12-22 do when called. Their schemas are measured and their behaviour is not: the permission class each one checks, the shape of a result and the key it returns, the combinations refused beyond the declared bounds, and whether the three plan `-apply` recipes (`garden-plan-apply`, `crop-rotation-plan-apply`, `bed-layout-plan-apply`) run through against a live garden. None of the three recipes has been run. The first run of each, read against its `dry_run` step, is the measurement.
- What `get_plant_inspections` returns for a plant that has been inspected. The item fields above are read in upstream's source, not in a response, because the instance's exact build is unknown, and no plant of the reference garden has an inspection, so a read-only call cannot settle it. One recorded inspection and a read of that plant would; until then a consumer names these fields as read in source.
- Whether `get_mcp_activity` is useful as a self-audit step at the end of an `-apply` recipe, or whether it only adds noise.
- Nothing yet triggers a re-inventory. Since #85, a refreshed snapshot (`scripts/snapshot-tools-list.sh`) carries a new write into the validator's state-changing set in the same change, and every policy block that does not name it fails — but the refresh itself is still run by hand, so drift between the live server and the snapshot goes unseen until someone runs it. As of 2026-12-22 the two agree: 74 tools, 21 writes. The drift was caught by hand three times before the snapshot existed: three days after it opened in August's first week, nine days after it opened the second time, and on 2026-11-05, when four new writes had left every policy block a subset (#80) — each time incidentally rather than by a check. The fourth time was 2026-12-22, when the snapshot was refreshed because three blocked issues were waiting on a write tool: upstream had merged the five planning writes on 2026-11-13 and 2026-11-14, so the snapshot had been behind for more than five weeks. Separately, and unrelated to that gap: upstream still documents the catalog as growing toward roughly 30, which the implementation has passed twice over.

## Source

- Live measurement of the reference instance, 2026-08-04: `initialize` (protocol `2025-06-18`, `Mcp-Session-Id`, `tools`-only capabilities), `tools/list` (12 tools with full JSON Schema), `tools/call list_tenants` (role `lead`, `mcp_permissions`, `structuredContent` envelope), `GET /mcp` → `405`, unauthenticated `POST` → `401`
- Per-tool `tenant`, `dry_run` and `idempotency_key` classification derived by testing each tool's `inputSchema.properties` for those keys — not from the grouping in this document. For the 43 tools of 2026-08-07 this came from the `tools/list` response with nothing invoked, so those claims are about the declared schema rather than observed behaviour; for the 13 added by 2026-08-16 the schemas were read from the surface a Goose session is given, which is that response as the client presents it
- Live measurement of the reference instance, 2026-08-07: `tools/list` (43 tools), and read-only `tools/call` for `list_tenants`, `list_pests`, `get_pest` (`Tetranychus urticae`), `list_diseases`, `list_species`, `get_species_info` (`Allium porrum`, `Spathiphyllum wallisii`), `list_plants`, `get_plant_inspections`, `list_phase_definitions`, `list_overwintering_profiles`, and `get_sowing_calendar` (both unnarrowed, which was refused, and with `query`). No write tool was called.
- Live measurement of the reference instance, 2026-08-16, during a plant-configuration audit rather than a dedicated probe: 56 tools on the session surface, read-only `tools/call` for `list_tenants`, `list_plants`, `get_plant`, `list_plants_at_location`, `get_plant_diagnostics`, `get_plant_phase_status`, `get_plant_phase_history`, `get_species_info`, `get_species_lifecycle`, `get_species_phase_sequence`, `list_phase_sequences`, `list_species`, `list_cultivars`, `list_substrates`, `list_fertilizers`, `list_nutrient_plans`, `get_nutrient_plan`, `get_plant_nutrient_plan`, `calculate_mixing_protocol`, `get_due_care_tasks`, `list_tasks`, `get_harvest_readiness`, `list_planting_runs`, plus `get_mcp_activity` and `search_plant_knowledge`, which both failed as recorded above. **Write tools were called this time**, unlike in the earlier measurements: `assign_species_phase_sequence` and `transition_plant_phase` succeeded, `assign_nutrient_plan` failed with `INTERNAL_ERROR` on the commit path while its `dry_run` succeeded (`nolte/kamerplanter#1145`). So `dry_run` is confirmed as a genuine no-op on at least one write, and confirmed **not** to be evidence that the write itself will succeed
- Live measurement of the reference instance, 2027-01-01 (#160): 74 tools, `serverInfo` version 1.0, the build commit not recorded. Only `list_*` and `get_*` tools were called; the results stand in the signature table for `list_diary_entries`, `list_plants`, `list_plants_at_location`, `get_location`, `get_harvest_readiness`, `get_sowing_calendar`, `list_hardiness_zones` and `get_plant_inspections`. Sample: one garden with 9 active and 2 archived plants, 7 diary entries, 4 locations and no inspection
- `nolte/kamerplanter` @ `64e295659` and @ `55a37a859`, read 2027-01-01 (#160) with the same result at both, for what the calls could not show: the sort key of the diary list, the answer of `get_harvest_readiness` without a harvest observation with its value set and `ready_count`, and the item fields and order of `get_plant_inspections`
- `nolte/kamerplanter` @ `64e295659` and its child `8e77644cc` (2026-12-31), read 2027-01-01 (#160) for the frost dates: under `src/backend/app/`, `_build_frost_config` in `domain/services/calendar_service.py`, the `frost` block in `mcp_server/tools/calendar.py`, `_frost_defaults` in `domain/services/hardiness_zone_service.py` and the zone catalog `migrations/seed_data/hardiness_zones.yaml`. The live response of 2027-01-01 carried only the three dates, so the reference instance runs a commit before `8e77644cc`
- Live measurement of the instance the checked-in `.envrc` points at, 2026-12-22 (#59, #68, #74): `initialize` (`serverInfo` `kamerplanter-mcp` 1.0; the build commit was not recorded) and `tools/list` — 74 tools, 21 carrying both `dry_run` and `idempotency_key`, none carrying only one; `tenant` on 20 writes and 39 reads. Written to `tests/kamerplanter-tools-list.json` in the format `scripts/snapshot-tools-list.sh` writes. The `inputSchema`, `description` and `annotations` of the seven new tools were read from that response. **No tool was called**, not even with `dry_run`, and `list_tenants` was not called either
- `nolte/kamerplanter` @ `adf7bb1` (the merge of PR #2964; PR #2949 merged `create_planting_run` the day before), read 2026-12-22 for the permission class of the five new writes: `create_location` at `src/backend/app/mcp_server/tools/sites.py:157` (`McpPermission.SETUP`), `create_plant` at `plants.py:23`, `create_planting_run` at `runs.py:100`, `create_succession_plan` at `succession.py:163` and `generate_succession_runs` at `succession.py:245` (all `McpPermission.WRITE`). The PR texts are the source for what upstream states beyond the schema: the unstated validators of `create_planting_run`, and that `get_succession_plan` returns no runs. These are upstream's statements, not measurements of the instance
- Live measurement of a local instance at `http://localhost:3000`, 2026-11-06 (#85): `initialize` (`serverInfo` `kamerplanter-mcp` 1.0; the build commit was not recorded), `tools/list` — 67 tools, 16 carrying both `dry_run` and `idempotency_key`, none carrying only one; the same names as 2026-11-05. Written to `tests/kamerplanter-tools-list.json` by `scripts/snapshot-tools-list.sh`. The reference instance did not answer that day (`curl` → `000`), so whether it serves the same catalog is still not measured
- Live measurement of a local instance built from `nolte/kamerplanter` @ `5fc20429a`, 2026-11-05 (#80): `initialize`, `tools/list` (67 tools; 16 carry `dry_run` and `idempotency_key`, no read carries either; `tenant` present on 15 writes and 37 reads). The four new writes' permission class is read from the upstream source (`McpPermission.WRITE` at `src/backend/app/mcp_server/tools/nutrition.py:279`, `:347`, `substrates.py:143`, `:260`), not from a call; none of the four was invoked
- `nolte/kamerplanter` — `docs/en/api/mcp-server.md` (transport, authentication, tenancy, documented permission classes, tool purposes, audit trail), read 2026-08-04
- Goose `env_keys` behaviour measured against Goose 1.45.0 by capturing the requests it issues; see `README.md` §Notes
