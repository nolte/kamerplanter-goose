# The report block

Read by `pest-ipm-planning` in step 7. The inspection-recording tool is named under `## Gotchas` of that skill.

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
  mutation (named, never called): <the inspection-recording tool> (monitoring) | no tool measured (treatment, release)
  consequence: <only if an input states one, otherwise absent>
TREATMENT: justified | justified (release only) | not justified | not applicable
```
