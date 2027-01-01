---
name: pest-ipm-planning
description: "Turns a pest or disease candidate, as the pest pressure assessment left it, into an integrated pest management plan for one plant in four ordered stages — confirmation and monitoring, environmental correction, cultural and mechanical controls, targeted treatment — reaching a treatment only at the pest process's own threshold and giving every treatment its prerequisites and its safety constraints quoted verbatim from the record (safety interval against the time to harvest, protective equipment, dosage, application method, active ingredient). Use when a recipe must say what to do about a pest or disease suspicion and in which order, or when the daily check needs the pest management domain. Never identifies a candidate or re-runs the falsification tests, labels monitoring methods and pest humidity ecology as not recorded, excludes a treatment whose interval cannot be checked, and records nothing: a monitoring step names the inspection write a later apply step would make and calls nothing."
---

# Plan integrated pest management

Answers "what should be done, in which order" for a candidate the pest process already judged. It never answers "what is it": identification, the evidence ladder, the falsification tests, the treatment threshold and the checks on beneficials, safety interval and rotation belong to `pest-pressure-assess`, and the candidate arrives with the status and tier that skill gave it. The environmental side comes from `plant-health-assessment` when the caller has its hand-off, the harvest timing from `growth-stage-assessment`, the weight of a claim from `decision-policy`.

It writes nothing. A plan is a proposal to a person; recording an inspection or a treatment is a separate, later apply step that this skill names and never calls.

Every tool below is on the `kamerplanter` MCP server, addressed as `mcp__kamerplanter__<tool>`, and read-only. Tool behaviour is quoted from `spec/mcp/kamerplanter-mcp-server/en.md` and `spec/process/pest-pressure-assessment/en.md`, measured 2026-08-07, 2026-08-16 and, for the values of `preys_on`, 2026-12-31.

## Input

- **The pest report** from `pest-pressure-assess`, as it returned it: the pest or disease candidate with its catalogue key, its status, the tier, the tests run and not run, the beneficial check, the treatments it named with their safety intervals, and the observation that would settle it.
- **The plant context block** from `plant-context-collect`: `allows_harvest`, `planted_on`, the cultivar's `days_to_maturity`, the inspections, the gaps list.
- **The IPM hand-off** from `plant-health-assessment`, optional: the `environment` and `water` candidates with what they rest on.
- **The harvest hand-off** from `growth-stage-assessment`, optional: the days since `planted_on` against `days_to_maturity`, and its assessment date.
- **Caller facts**, each optional, marked `caller`: the setting (enclosed: greenhouse, tent, indoors; or open: outdoors), the planned harvest date, the assessment date, and the **steps done**: which environmental, cultural or mechanical steps were carried out, or cannot be carried out and why. Only this statement reports a step as done; never infer it from the care log, the diary, an inspection or a changed measurement. A hand-off that itself quotes the caller saying so counts. Never read the current date.

Without the pest report, stop and say that `pest-pressure-assess` must run first. A report that names no pest or disease candidate gives the valid empty plan "no pest or disease candidate".

## Procedure

### 1. Take the candidate as given

The status is one of the four values this skill reads from the pest report, and nothing else; the pest skill's own wording stays authoritative:

| Status read | Means here | Order |
|-------------|------------|-------|
| `identified` | the report established the organism | highest |
| `not contradicted` | the candidate survived every test the record could support, which is weaker than identified | second |
| `undetermined` | the report could not decide, for lack of evidence | third |
| `rejected` | a test the report ran ruled the candidate out | lowest |

"At least `not contradicted`" below means `identified` or `not contradicted`. A report wording that maps to none of the four is reported verbatim and treated as `undetermined`.

Plan only for a candidate the pest report names, with its status and tier unchanged. Never identify, never resolve a candidate from memory, never re-run a falsification test, and never write *identified* where the report says *not contradicted*. A `rejected` candidate gets no plan, only the line saying it was rejected and by which test.

**The treatment threshold** is the pest process's own: tier 1, or tier 4 plus an uncontradicted tier 2. Say whether it is met, with the tier.

### 2. Read the record, only for the keys named

- For a pest candidate, call `mcp__kamerplanter__get_pest` with its `pest_key`; for a disease, `mcp__kamerplanter__get_disease` with its `disease_key`. Skip the call when the pest report already quotes the full record, and say so.
- Call `mcp__kamerplanter__get_treatment` for a `treatment_key` those records name, when the nested `treatments[]` entry lacks a field the safety block needs.
- Call `mcp__kamerplanter__search_glossary` for a term the plan uses in a domain-specific sense (for example Karenz); a definition is not evidence.

Quote `treatments[]`, `beneficials[]` and `environmental_triggers[]` as returned. Read no other key and call no other tool. Report a tool error verbatim and continue with what remains; report an absent tool by name.

### 3. Order the stages

Exactly four, in this order. Each step names its stage, what it rests on and its level.

1. **Confirmation and monitoring.** The observation that would raise the evidence tier, usually the one the pest report named: an inspection of the named plant part, a sticky trap, the person checking the leaf undersides with a hand lens. A monitoring method is general knowledge of the taxon, **labelled "not recorded"** (tier 5, level 8): the pest record carries no monitoring field. Recording what was found is an inspection a later apply step would write.
2. **Environmental correction.** Rule 5 of `decision-policy`: correct an environmental cause before treating the plant. For a **disease**, cite its `environmental_triggers` verbatim (tier 2, level 4) against the plant's situation and the health hand-off's `environment` and `water` candidates. For a **pest**, any humidity or temperature correction is general knowledge, **labelled "not recorded"**: the pest record has no humidity ecology. Settle every possible cause, one by one:
   - **The causes to settle** are the `environment` and the `water` candidate of the health hand-off. For a disease whose record names at least one `environmental_triggers` entry, they are instead each of those entries, plus either candidate that is `supported` or `suspicion`. An empty, `null` or absent trigger list names none, so the two candidates count.
   - **Ruled out**: the candidate is `contradicted`, or the plant's situation for the trigger is known and does not fit.
   - **Needs a correction**: the candidate is `supported` or `suspicion`, or the trigger fits the plant's situation.
   - **Not assessed**: everything else, such as no hand-off, a candidate `not assessable`, or a trigger whose counterpart at the plant is unknown. Name what would assess it.

   Stage 2 lets stage 4 through only when no cause is not assessed and no correction is outstanding. When every cause is ruled out, report `no correction needed` and why. One cause that is settled never makes up for another that is not assessed; when a correction is outstanding as well, name both.

   A general measure that addresses no needed correction (raising humidity against mites although the environment is `contradicted`) is listed as supporting, and blocks nothing.

   **Count one correction per factor** (temperature, humidity, light, air movement, water), so hot and dry air needs two. Each has its own state, and one outstanding correction is enough to block. It is **done** when the caller's steps done name it, **unavailable** when the caller says it cannot be carried out, and otherwise **outstanding**. A measure counts for every factor it plainly addresses: shading for temperature and light, misting for humidity. A statement that does not make plain which factor it addresses, or that arrives marked as not assigned to a plant, leaves the correction outstanding; quote it and say so. For one that is done, name as uncertainty that its effect is not shown.

   `not assessed` and `outstanding` each block every stage-4 measure (step 4). A step the caller reports as done does not lift `not assessed`: nothing says it was the right correction.
3. **Cultural and mechanical controls.** Removing affected parts, isolating the plant, hosing off, barriers, traps, sanitation: general knowledge, labelled "not recorded", unless a recorded treatment's `treatment_type` plainly places it here. A step the caller does not report as done or unavailable is **proposed**. It blocks nothing: a stage-4 measure stays recommendable, and its status names the proposed steps it comes after. Only a step this plan recommends for the plant as it stands now belongs in that list: never a supporting one, one that is excluded or not recommendable, or one for the next planting (crop rotation). In an **open** setting, the conservation and encouragement of natural enemies belongs here.
4. **Targeted treatment.** Only when the threshold of step 1 is met. Below it, stop after stage 3 and say that a treatment is not justified, naming the monitoring method of stage 1 as what would change that. At the threshold, order the measures **mechanical, then biological, then chemical**: substances typed `mechanical` or `cultural` first, then beneficial releases (where the setting rule of step 4 is met) and biological treatments, chemical ones last, and say why the earlier stages are not enough before opening with a chemical. Check each beneficial against `preys_on`, as the pest process requires; one that does not list the candidate is a finding, not a measure (step 4 says when it does).

A `treatment_type` whose stage is not plain from its value is reported as **"stage not determinable from the record"**, with the value as read: the value set is not recorded. Never guess its stage.

**Where a recorded treatment goes.** One that applies a substance is a targeted treatment and belongs in stage 4, whatever its `treatment_type`: every `application_method` other than `cultural` and `release`, and a `cultural` one whose name names a substance put on the plant (dabbing with spirit). So diatomaceous earth or a kaolin spray typed `mechanical` stands in stage 4. A release stands in stage 4 too. One that applies no substance goes where its `treatment_type` places it; when it carries out a correction of stage 2 (climate control), it stands in stage 2 and has that correction's state, or is supporting when no correction is needed or the cause is not assessed.

The setting comes from the caller. Without it, state it as inferred from the site type or the location. `frost_sensitivity` and `hardiness_zones` alone do not settle it: the setting is then `not stated`. In both cases say that introduction and conservation are different recommendations.

### 4. Give every measure its block

The list an entry comes from decides its block. An entry of `treatments[]` is a **treatment** and gets the full block below, whatever its name or type: a biological one, or one named after an organism, included. An entry of `beneficials[]` is a **release** and gets the block after it, unless its `preys_on` has values of which none matches the candidate.

**A treatment** carries all three parts, in this shape:

- **Prerequisites**: (a) the identification meets the threshold, with the tier named; (b) stage 2 is done, unavailable or not needed, with the reason. **A stage 2 that was not assessed blocks the treatment**, which is then "not recommendable: environmental side not assessed", naming what would assess it (the health assessment's hand-off, or the plant's situation for a disease's `environmental_triggers`). **An outstanding correction blocks it too**: "not recommendable: environmental correction outstanding", naming the correction and that the caller's report of it as done lifts the block. Steps of stage 3 that are only proposed do not block: the status is then "recommendable, only after" them; (c) the harvest situation: `allows_harvest` as read, or `missing` when it is `null` or absent, and the time to harvest, computed only from the caller's planned harvest date minus the assessment date, or from the growth-stage harvest hand-off (`days_to_maturity` minus the days since `planted_on`), each stated with its source. The `days_to_maturity` fallback assumes one harvest at maturity: name as uncertainty that it ignores an early or continuous harvest (baby leaf, herbs, cut-and-come-again), and that the caller's harvest date is the better source. Never from the harvest-readiness read, whose fields are not recorded. Without an assessment date there is no time to harvest. (d) The product label and the local plant-protection rules: always listed as "outside the record — confirm before applying". It is shown for the person to check and never decides whether the measure is recommendable; (a) to (c), and for a release the setting rule below, decide that.
- **Safety constraints**, quoted verbatim from the record and never scaled, converted or invented: `safety_interval_days`, `protective_equipment[]`, `dosage_per_liter`, `application_method`, `active_ingredient`. A field the record does not carry is `not recorded`.
- **Exclusions**. Check the interval here again, with the time to harvest of (c), even when the pest report already did: that report knows only the caller's dates. The treatment's status in this plan replaces the pest report's verdict on that treatment (the candidate's status stays as reported); where they differ, say so and name the time to harvest that decided it.
  - `safety_interval_days` greater than the time to harvest: **excluded**, and saying so is the result for that treatment.
  - `allows_harvest` true and no time to harvest established: **"not recommendable: interval cannot be checked"**, with one exception. A `safety_interval_days` **recorded as 0** passes without a time to harvest when `application_method` is `release` or `cultural` as read: say "0 days recorded, method release" or "0 days recorded, method cultural". Never write that no product is applied when the name names a substance (spirit); name that as uncertainty instead. A spray, drench, granule or any other method, or one that is not recorded, gets no exception, whatever the interval.
  - `allows_harvest` true and `safety_interval_days` not recorded (null or absent): **"not recommendable: interval cannot be checked"** as well. A missing interval is never read as zero.
  - `allows_harvest` missing (`null`, absent, or the species read failed): **handled like true**, so the three lines above apply. The treatment can be recommendable only when the interval and the time to harvest are both known and the interval fits, or when the exception for a recorded 0 applies. Name `allows_harvest` as missing data in every such block, and never read it as false: an edible plant may be behind it.
  - `allows_harvest` false, as read: the interval check does not apply; say so. This is the only value of `allows_harvest` that lifts it.
  - Two measures sharing an `active_ingredient` are never offered as alternatives; where `active_ingredient` is `null`, say that the rotation claim cannot be made.
  - A broad-spectrum measure beside a beneficial release: state the conflict as general knowledge, **not recorded** (contraindications are not in the record).

**A recorded treatment placed in stage 2 or 3** applies no substance. It gets the same block there, with the safety constraints and the exclusions. Prerequisites (a) and (b) do not apply to it: it is itself an environmental or cultural step, so stage 2 never blocks it.

**An entry of `treatments[]` with `application_method: release`** keeps the treatment block, and its block also names the setting. The setting rule below is one more prerequisite for it, with the same words when it is not met.

**The setting rule** holds for a release from either list. An **enclosed** setting meets it. Otherwise only an entry that itself names one of these organisms, in its name or `scientific_name`, meets it:

| The entry itself names | open setting | setting not known |
|---|---|---|
| *Trichogramma*, any species | met | met |
| *Chrysoperla carnea* or *Adalia bipunctata* | met, as larvae only | met; outdoors as larvae only |
| anything else, a family or group included (`Chrysopidae`, `Coccinellidae`, `Phytoseiidae`) | not met | not met |

Not met gives "not recommendable: open setting", with conservation in stage 3 instead, or "not recommendable: setting not known". Give as reason that released enemies can disperse and that native species should be used outdoors, never that the release would not work there. Where the rule is met by this table, say that the exception settles the setting and not the effect, and for the two limited to larvae that the person should order larvae, not eggs or adults. Never add an organism to the table.

**A release** is recommendable when all four of its prerequisites hold:

- (a) the identification meets the threshold, with the tier named;
- (b) the earlier stages, exactly as for a treatment: a stage 2 that was not assessed or has an outstanding correction blocks it with the same words, and proposed steps of stage 3 make it "recommendable, only after" them;
- (c) `preys_on` lists the candidate: at least one value matches, as defined below the list. With values of which none matches, it is a finding against the catalogue, not a measure: it gets no block, and one observation in the findings. A `preys_on` that is null, empty or absent gives "not recommendable: prey not recorded";
- (d) the setting rule above is met. An enclosed setting inferred from a site type or location that names an enclosure (greenhouse, tent, indoors) is enough, and is named as uncertainty. `frost_sensitivity` and `hardiness_zones` describe the species, not where the plant stands, so they never settle it.

**A value matches** when it names the pest itself or a group the pest belongs to, as a slug, a scientific name, a common name, a genus or a family; one matching value is enough. The values are catalogue slugs (`spider_mite`, `aphid`), so never expect the scientific name there: `spider_mite` and `Tetranychidae` both match `Tetranychus urticae`. A value naming another species does not match, even one of the same group (`thrips_frankliniella` for `Echinothrips americanus`), nor does one narrower than the pest as recorded, nor one whose meaning is not plain.

When several fail, name each. **The interval check does not apply to a release**, and its block says so: the harvest situation, `allows_harvest` and the safety constraints decide nothing here, because a beneficial record has no such fields. Never list them as `not recorded` or as missing data. Name the release rate and the timing as not in the record, and never supply them. When `scientific_name` is a family or another group, say that the entry names no species to release, and name each entry of `treatments[]` that names a species of that group, if there is one; such an entry stays a treatment with its own block and status, which may differ because it names the species. Never present the first entry of `beneficials[]` as the specialist: the order rests on the number of `preys_on` values, then on the name. The supplier's instructions and the local rules are listed as "outside the record — confirm before releasing" and decide nothing.

### 5. Give each step its kind

| Step | Kind |
|------|------|
| a monitoring step for a candidate the report names | recommendation, with no consequence unless an input states one |
| an environmental or cultural step, candidate at least `not contradicted` in the pest report | recommendation |
| an environmental or cultural step, candidate below that | observation |
| a recorded treatment placed in stage 2 or 3, candidate at least `not contradicted`, no exclusion applying | recommendation |
| a stage-4 treatment at the threshold, prerequisites (a) to (c) holding, for `application_method: release` also the setting rule, and no exclusion applying, also when it comes only after proposed steps | recommendation |
| a release with its prerequisites (a) to (d) holding | recommendation |
| a stage-4 treatment or a release below the threshold, or any recorded treatment or release excluded or not recommendable | observation, with the reason |
| a beneficial with no matching `preys_on` value | observation |

**The named mutation**: a monitoring step names the inspection-recording tool as the write a later apply step would make; a treatment or a release names `no tool measured`, since the measured catalog has no tool that records either. Both are named, never called.

### 6. Weigh it

Apply `decision-policy` to every recommendation: evidence (level, source, retrieved-at, one entry each), confidence from the highest level that supports it, uncertainty (what would change it), missing data (each input it did not have, with the observation that would supply it). Read pest tiers as levels from the table "How the existing ladders relate": tier 1 is level 3, tier 2 is level 4, tier 4 has no level, tier 5 is level 8.

### 7. Report

Return, in this order:

```
IPM PLAN
  plant:       <plant key>
  candidate:   <pest or disease, key, status and tier as the pest report gave them> | no pest or disease candidate
  threshold:   met (tier <n>) | not met (tier <n>) | not applicable
  setting:     enclosed | open (caller) | inferred: <from what> | not stated
  as of:       <date> (caller | growth-stage hand-off) | none
  time to harvest: <days, from planned harvest date | from days_to_maturity> | not established (<reason>) | not applicable (allows_harvest false, as read)
STAGE 1 — CONFIRMATION AND MONITORING
  <step, what it rests on, level; a method labelled "not recorded">
STAGE 2 — ENVIRONMENTAL CORRECTION
  <correction, environmental_triggers as read (disease) or "not recorded" (pest)>: done (caller: <words>) | unavailable (caller: <reason>) | outstanding | supporting only
  | no correction needed (<reason>) | not assessed (<reason>)
STAGE 3 — CULTURAL AND MECHANICAL CONTROLS
  <step, source, level>: done (caller) | unavailable (caller: <reason>) | proposed
STAGE 4 — TARGETED TREATMENT
  not justified: <why, and the monitoring step that would change it> | not applicable
  | TREATMENT <treatment_key> <name> (<treatment_type> | stage not determinable from the record)
      prerequisites: identification <tier>; stage 2 <done | unavailable: reason | no correction needed | outstanding: blocks, <correction> | not assessed: blocks, <what would assess it>>; stage 3 <done | unavailable: reason | proposed: <steps>>; allows_harvest <true | false | missing (null | absent | read failed): checked like true>; time to harvest <days, source, uncertainty | not established>; product label and local rules: outside the record — confirm before applying<; setting (method release only) <enclosed | open | not known> (caller | inferred: <from what>), rule <met | met by exception<, as larvae only> | not met>>
      safety:        safety_interval_days <as read>; protective_equipment <as read>; dosage_per_liter <as read>; application_method <as read>; active_ingredient <as read | null: rotation claim cannot be made>
      interval check: fits | 0 days recorded, method <release | cultural> | exceeds | cannot be checked | does not apply (allows_harvest false)
      status:        recommendable<, only after: <proposed stage-3 steps>> | excluded (<interval exceeds time to harvest>) | not recommendable: <each that fails: interval cannot be checked (<time to harvest not established | interval not recorded>) | environmental side not assessed | environmental correction outstanding (<correction>) | open setting | setting not known>
  | RELEASE <common_name> (<scientific_name>)
      prerequisites: identification <tier>; stage 2 and stage 3 <as for a treatment>; preys_on <as read, the matching value named>; setting <enclosed | open | not known> (caller | inferred: <from what>), rule <met | met by exception<, as larvae only> | not met>; supplier's instructions and local rules: outside the record — confirm before releasing
      interval check: does not apply (release)
      not in the record: release rate, timing
      species to release: <scientific_name> | not named by this entry (only <family or group>)<; named by treatment <treatment_key>: <species>, see its status>
      status:        recommendable<, only after: <proposed stage-3 steps>> | not recommendable: <environmental side not assessed | environmental correction outstanding (<correction>) | prey not recorded | open setting | setting not known>
  beneficials: <each, preys_on checked: lists the candidate (<matching value>) | does not (finding) | not recorded>
  not recorded: <contraindications; the beneficial against broad-spectrum conflict, where it applies>
FINDINGS
  domain: pest management | subject: <plant key> | kind: recommendation or observation
  statement / evidence / confidence / what would change it / missing data
  mutation (named, never called): <the inspection-recording tool named under Gotchas> (monitoring) | no tool measured (treatment, release)
  consequence: <only if an input states one, otherwise absent>
TREATMENT: justified | justified (release only) | not justified | not applicable
```

Give one finding per step. A recommendable release counts as a justified measure: `TREATMENT: justified` when at least one stage-4 treatment is recommendable, with or without a release; `justified (release only)` when a release is recommendable and no stage-4 treatment is; `not justified` when a candidate exists but the threshold is not met or every stage-4 measure is excluded or not recommendable. A recorded treatment placed in stage 2 or 3 never counts here; `not applicable` when there is no candidate. Return no field that was not read. The facts two runs over the same input must agree on are the stages and their steps, the state of each correction, the threshold, the kinds, the exclusions, the quoted safety values, the evidence levels and the missing-data list; retrieval times and prose may differ, and byte-identical prose is not claimed.

## Hard rules

- Never identify a candidate, re-run a falsification test, or write *identified* where the report says *not contradicted*.
- Never reach stage 4 below the pest process's threshold.
- Never state a monitoring method, a pest's humidity preference or a contraindication as recorded.
- Never scale, convert or invent a dosage, an interval or a protective measure; quote them.
- Never recommend a stage-4 measure while stage 2 is not assessed or a needed correction is outstanding, and never take a correction as done unless the caller says so.
- Never recommend a treatment whose interval exceeds, or cannot be checked against, the time to harvest, unless `allows_harvest` is false as read or a recorded 0 meets an `application_method` of `release` or `cultural`, never read a missing interval as zero, and never read a missing `allows_harvest` as false.
- Never apply the interval check to a release, and never lift it for an entry of `treatments[]` because that entry is biological.
- Never recommend a release from either list in an open or unknown setting, unless the entry itself names an organism of the setting table.
- Never offer two measures sharing an `active_ingredient` as alternatives.
- Never read the current date into the facts.
- Call no Home Assistant tool.
- Call no tool that changes state. Forbidden by name: `mcp__kamerplanter__confirm_care_task`, `mcp__kamerplanter__archive_plant`, `mcp__kamerplanter__set_plant_location`, `mcp__kamerplanter__create_site`, `mcp__kamerplanter__add_plant_diary_entry`, `mcp__kamerplanter__claim_diary_analysis`, `mcp__kamerplanter__submit_diary_analysis`, `mcp__kamerplanter__transition_plant_phase`, `mcp__kamerplanter__assign_species_phase_sequence`, `mcp__kamerplanter__assign_nutrient_plan`, `mcp__kamerplanter__record_feeding_event`, `mcp__kamerplanter__create_inspection`, `mcp__kamerplanter__clone_nutrient_plan`, `mcp__kamerplanter__set_nutrient_plan_phase_targets`, `mcp__kamerplanter__create_substrate_mix`, `mcp__kamerplanter__set_plant_substrate`, `mcp__kamerplanter__create_location`, `mcp__kamerplanter__create_plant`, `mcp__kamerplanter__create_planting_run`, `mcp__kamerplanter__create_succession_plan`, `mcp__kamerplanter__generate_succession_runs`.

## Gotchas

- The inspection-recording tool a monitoring finding names as its mutation is `mcp__kamerplanter__create_inspection`. The finding carries that name in its output; this skill never calls it, and it sits closest to this skill's subject, which is why it is forbidden by name above.
- No tool in the measured catalog records a treatment or a release, so the mutation of either is `no tool measured`. The server spec's Non-Goals still list IPM write tools as unimplemented although its write table records the inspection write as measured; that line is stale.
- Most plans stop after stage 3: without a recorded inspection the pest process rarely reaches tier 1, and a photo alone is tier 4. `TREATMENT: not justified` is the ordinary result, and the monitoring step is the useful part.
- The `pest-ipm-plan` recipe runs no health assessment, so for a pest there is no hand-off and stage 2 stays `not assessed`: a stage-4 treatment or release against a pest is then never recommendable from that recipe alone, whatever steps the caller reports as done. That is deliberate (rule 5 of `decision-policy`). The daily check runs the health assessment first and hands it over, but without supplied weather or a watering measurement both candidates there are usually `not assessable`, with the same effect.
- The value set of `treatment_type` is not recorded, so "stage not determinable from the record" is expected for some values until a live run shows them.
- The harvest-readiness read exists in the catalog, but its response fields are not recorded; a time to harvest is never taken from it.
- This skill itself was not run against a live instance; treat the first real run as the measurement.

## Source

Governed by `spec/process/plant-health-and-ipm-planning/en.md` §A, §D, §E, §G, §H and §I.
