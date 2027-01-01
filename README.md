# kamerplanter-goose

[![ci](https://github.com/nolte/kamerplanter-goose/actions/workflows/ci.yml/badge.svg)](https://github.com/nolte/kamerplanter-goose/actions/workflows/ci.yml)
[![Goose](https://img.shields.io/badge/Goose-1.45%2B-black.svg)](https://github.com/block/goose)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-early%20stage-orange.svg)](#status)

Ask questions about your plants and get answers grounded in what you actually recorded about them — not in generic advice from the internet. Ready-made [Goose](https://github.com/block/goose) recipes you run by name.

## Purpose

What a plant needs is written down in two places.

[Kamerplanter](https://github.com/nolte/kamerplanter) knows the plants: which species, how old, when it was last fed, what the plan for its current growth phase says. [Home Assistant](https://www.home-assistant.io/) knows what the sensors see: soil moisture, temperature, the pump on the balcony.

Answering something as ordinary as *does this one need water today* means reading both, and knowing what normal looks like for that particular plant at that particular stage. Do it by hand and you are the one holding it all together. Do it with an AI assistant and you write the same setup and the same warnings over and over.

This repository writes that down once, so a run is a name and a garden rather than a prompt you compose again each time.

What you get depends on who you are:

- **You keep plants and already use Goose.** A catalog of ready recipes. Ask what is wrong with a plant, whether it is over- or underfed, or whether a pest suspicion holds up — one command each.
- **You host Kamerplanter and Home Assistant yourself.** One documented set of settings that every recipe here uses. A recipe added next month needs no new wiring from you.
- **You want to write your own recipes.** A worked-out shape to copy: how to name things, how to pass in a garden, and where the boundary between reading and writing runs.

Where your systems live is written down once, in `extensions.yaml`, and never inside a recipe — so the same recipe works against your setup as readily as against anyone else's.

## Usage

### What you need

- [Goose](https://github.com/block/goose) 1.45 or later, with an AI provider configured
- A Kamerplanter garden with its MCP server switched on (`MCP_SERVER_ENABLED=true`) and an API key
- A Home Assistant instance with the [MCP Server integration](https://www.home-assistant.io/integrations/mcp_server/) and a long-lived access token

### Getting started

Clone the repository and tell Goose where your systems live. Your key and token are looked up when the shell starts, never typed in as text — so they stay out of your shell history and out of every file here:

```sh
git clone https://github.com/nolte/kamerplanter-goose.git
cd kamerplanter-goose

# no trailing slash — the addresses get `/api/...` appended, and a double
# slash comes back as a server error rather than as the typo it is
export KAMERPLANTER_URL="https://kamerplanter.example.com"
export HA_URL="https://ha.example.com"

# fetched from a password manager, so the value itself is never written down
export KAMERPLANTER_API_KEY=$(pass path/to/kamerplanter/token-mcp)
export HA_MCP_TOKEN=$(pass path/to/homeassistant/token-mcp)

# empty, not unset: an unset env_keys variable stops every run (see below)
export GITHUB_MCP_PAT=""

export GOOSE_RECIPE_PATH="$PWD/recipes"
export GOOSE_ADDITIONAL_CONFIG_FILES="$PWD/extensions.yaml"
```

`extensions.yaml` also lists a third system, GitHub. No recipe here uses it yet; it is kept for work on the knowledge documents this repository draws on. Set `GITHUB_MCP_PAT` to the empty string — `export GITHUB_MCP_PAT=""` — and Goose skips it with a `Failed to start extension 'github'` warning, which is the right setting for everyone not doing that work. Do not leave it unset: an unset variable in any extension's `env_keys` stops every run before it starts, with `Configuration value not found: GITHUB_MCP_PAT`. Set it — as the maintainer's `.envrc` does, from `gh auth token` — and your GitHub token is sent to a Copilot endpoint. Worth knowing before you copy that line.

**Do not run `direnv allow` on the `.envrc` that ships here.** It is checked into git and filled with the maintainer's own addresses and password-manager paths. On your machine those lookups fail, both systems drop out behind a `Failed to start extension` warning that scrolls past, and the run reports that no systems are configured at all — which looks like a Goose problem and is not one. Put your own lines in, keeping the two `TASK_*` variables the file already sets, or the `task` commands below stop before they start.

Then check that your systems answer:

```sh
goose run --recipe connectivity-check --params tenant=my-garden
```

Run this one first, always. It only reads, and it prints one line per step — so a mistyped address or an expired key is named as exactly that, instead of surfacing later as a recipe that seems to think your plants are fine.

**Run recipes from inside the folder you cloned.** Most of them load their know-how from files in this repository, and Goose looks for those relative to wherever you started it. Start somewhere else and the recipe still answers — just without that knowledge, and without telling you.

### What the recipes can do

Most recipes need more than a garden name — a plant, a species, a discriminator for the run. Ask before you run; it costs nothing:

```sh
goose recipe list -v                       # everything available, with its options
goose run --recipe <name> --explain        # what this one needs, before it costs anything
```

**Start here and look after the records**

| Recipe | Changes anything? | What it answers |
|---|---|---|
| `connectivity-check` | no | Can I reach both systems, and is my key still good? |
| `garden-context-check` | no | What is known about my garden, and what is missing? |
| `plant-master-data-check` | no | Which plants are missing the records an answer would need? |
| `species-baseline-check` | no | Is what we know about this species plausible in the first place? |

**Day to day**

| Recipe | Changes anything? | What it answers |
|---|---|---|
| `daily-garden-check` | no | What deserves attention today, most urgent first? |
| `watering-decision` | no | Should this plant be watered now? |
| `watering-decision-apply` | **yes** | Confirms a care reminder after you acted on it |
| `fertilization-decision` | no | Should this plant be fed? |
| `fertilization-decision-apply` | **yes** | Records a feeding you carried out |
| `weather-impact-check` | no | What does the weather you describe mean for these plants? |

**When something looks wrong**

| Recipe | Changes anything? | What it answers |
|---|---|---|
| `plant-health-assessment` | no | What could explain this plant's condition, and what speaks against it? |
| `nutrient-imbalance-check` | no | Is this plant underfed, overfed, on target, or unable to take up what it already has? |
| `pest-pressure-check` | no | Does this pest or disease suspicion actually hold up? |
| `pest-ipm-plan` | no | What should be done about it, and in which order? |
| `diary-photo-analysis-apply` | **yes** | Looks at the photos in one diary entry and writes back what it found |
| `diary-analysis-queue-apply` | **yes** | The same, for every entry waiting in the queue |

**Plan the garden**

| Recipe | Changes anything? | What it answers |
|---|---|---|
| `crop-selection` | no | Which crops suit this site? |
| `planting-calendar` | no | When can each crop be sown, planted out and harvested? |
| `garden-plan` | no | Which planting runs follow from the crops I chose? |
| `garden-plan-apply` | **yes** | Records the runs you approved |
| `crop-rotation-plan` | no | Which plant family goes into which bed in which season? |
| `crop-rotation-plan-apply` | **yes** | Records the placements you approved; creates a bed only when you ask for it |
| `succession-plan` | no | What can follow what in the same bed, and what can be sown in stages? |
| `bed-layout-plan` | no | Which run stands in which bed, and does it fit? |
| `bed-layout-plan-apply` | **yes** | Records the layout you approved; creates a bed only when you ask for it |

**Growth, harvest and looking back**

| Recipe | Changes anything? | What it answers |
|---|---|---|
| `growth-stage-check` | no | Does the recorded growth stage match the plant? |
| `harvest-readiness-check` | no | Is this plant ready to harvest, and is a treatment's waiting period over? |
| `harvest-plan` | no | In which order do these plants come ready? |
| `garden-review` | no | What happened in this garden or season, and what follows from it? |

**Look something up from outside sources**

| Recipe | Changes anything? | What it answers |
|---|---|---|
| `plant-toxicity-check` | no | Is this plant a danger to children, dogs, cats, or grazing animals? |
| `woody-plant-care-check` | no | When and how hard should this shrub, hedge, or tree be cut, and does it survive the winter? |

**Review a recipe**

| Recipe | Changes anything? | What it answers |
|---|---|---|
| `domain-review` | writes a report file | How does a recipe read to an experienced grower? |

Recipes ending in `-apply` change something in Kamerplanter, and say so in their description. `domain-review` is the one exception to the naming: it touches no garden, but it does write its report into `.audits/` in your checkout. Everything else only reads. Two more, `provider-surface-check` and `provider-plugin-check`, exist to check what an AI assistant can actually do here — useful after an upgrade, uninteresting otherwise.

### Using the recipes without cloning

Goose can fetch recipes from this repository by name:

```sh
export GOOSE_RECIPE_GITHUB_REPO="nolte/kamerplanter-goose"
goose run --recipe connectivity-check
```

That gets you the recipe but **not** `extensions.yaml`, and a recipe with no systems attached has nothing to talk to. Point `GOOSE_ADDITIONAL_CONFIG_FILES` at a copy of that file — from a clone, or your own equivalent — or the run starts with no access to anything. The same goes for the recipes that load know-how from `.claude/skills/`: those need the clone.

If you write that file yourself, list every `${VARIABLE}` you use under that entry's `env_keys`. Leave one out and Goose sends the text `${YOUR_KEY}` as the key itself; the server answers with a plain authentication error, and it reads exactly like a wrong key rather than a missing line.

### About your API key

A Kamerplanter key carries everything its account may do, in every garden that account belongs to. Make a separate one for Goose, so you can withdraw it on its own if you ever need to.

### Writing your own recipe

A recipe is one YAML file in `recipes/`: a title, the options it takes, and the task in plain words. A recipe that only reads has to say so — and has to name the tools it must not call, one by one, because "don't change anything" is left to the assistant's judgement while a named tool is not:

```yaml
version: "1.0.0"
title: "Daily Plant Check"
description: "Compare today's care tasks against what the sensors report"

parameters:
  - key: tenant
    input_type: string
    requirement: required
    description: "Which garden this applies to"

instructions: |
  You report on plant care. You never act on a plant.

prompt: |
  For garden {{ tenant }}, list the care tasks due today, check each one
  against the matching Home Assistant sensor, and report which are really needed.

  Read-only run. Forbidden by name: `mcp__kamerplanter__confirm_care_task`,
  `mcp__kamerplanter__add_plant_diary_entry`,
  `mcp__kamerplanter__set_plant_location`.
```

Check it before committing:

```sh
goose recipe validate recipes/my-recipe.yaml   # is the file well-formed
task test                                      # does it follow the conventions used here
```

`task` reads its own settings from `.envrc`, so run it with direnv active — without that it stops before any target runs, with an error that looks like a network problem and is not one.

Goose behaves in a few ways that are not obvious and cost a debugging session each — a setting that fails silently rather than loudly, a rule that is ignored where you would expect it to hold. They are all written up, with how each one was measured, in [the recipe project pattern](spec/goose/recipe-project-pattern/en.md). Read it before adding a recipe.

## Structure

```
recipes/            one recipe per file — what this repository ships
extensions.yaml     where your systems live, written down once for every recipe
.claude/skills/     the know-how recipes draw on: how to read a photo,
                    how to judge a feeding question, how to check a pest
scripts/            a queue runner that handles one diary entry per run
tests/              the recipe conventions, as a check that can fail
spec/               how it all works, in English and German
docs/               the documentation site
AUDIENCES.md        who this is for
```

## Kamerplanter ecosystem

Kamerplanter spans several repositories. Each tile links to its project.

<!-- kamerplanter-ecosystem:start -->
| | Project |
|---|---|
| <a href="https://github.com/nolte/kamerplanter"><img src="https://raw.githubusercontent.com/nolte/kamerplanter-artwork/develop/exports/banner/kamerplanter-tile.svg" width="96" height="96" alt="Kamerplanter"></a> | **[kamerplanter](https://github.com/nolte/kamerplanter)**<br>The plant lifecycle management system itself: plan, grow, care for and harvest plants, from seed to harvest. |
| <a href="https://github.com/nolte/kamerplanter-ha"><img src="https://raw.githubusercontent.com/nolte/kamerplanter-artwork/develop/exports/banner/kamerplanter-ha-tile.svg" width="96" height="96" alt="Kamerplanter Home Assistant"></a> | **[kamerplanter-ha](https://github.com/nolte/kamerplanter-ha)**<br>Custom integration that brings plants, tanks and care tasks from Kamerplanter into Home Assistant. |
| <a href="https://github.com/nolte/kamerplanter-android"><img src="https://raw.githubusercontent.com/nolte/kamerplanter-artwork/develop/exports/banner/kamerplanter-android-tile.svg" width="96" height="96" alt="Kamerplanter Android"></a> | **[kamerplanter-android](https://github.com/nolte/kamerplanter-android)**<br>Native Android companion app: capture pest photos with a USB/UVC microscope and upload them to Kamerplanter. |
| <a href="https://github.com/nolte/kamerplanter-goose"><img src="https://raw.githubusercontent.com/nolte/kamerplanter-artwork/develop/exports/banner/kamerplanter-goose-tile.svg" width="96" height="96" alt="Kamerplanter Goose"></a> | **[kamerplanter-goose](https://github.com/nolte/kamerplanter-goose)**<br>Shareable Goose recipes that wire the Kamerplanter and Home Assistant MCP servers into repeatable plant-care runs. |
| <a href="https://github.com/nolte/kamerplanter-appliance"><img src="https://raw.githubusercontent.com/nolte/kamerplanter-artwork/develop/exports/banner/kamerplanter-appliance-tile.svg" width="96" height="96" alt="Kamerplanter Appliance"></a> | **[kamerplanter-appliance](https://github.com/nolte/kamerplanter-appliance)**<br>Bootable, self-updating appliance that runs Kamerplanter on Proxmox VE, hosted servers and mini PCs. |
| <a href="https://github.com/nolte/kamerplanter-infrastructure"><img src="https://raw.githubusercontent.com/nolte/kamerplanter-artwork/develop/exports/banner/kamerplanter-infrastructure-tile.svg" width="96" height="96" alt="Kamerplanter Infrastructure"></a> | **[kamerplanter-infrastructure](https://github.com/nolte/kamerplanter-infrastructure)**<br>Terraform modules and scripts that deploy the Kamerplanter appliance on Proxmox VE and hosting providers. |
| <a href="https://github.com/nolte/kamerplanter-artwork"><img src="https://raw.githubusercontent.com/nolte/kamerplanter-artwork/develop/exports/banner/kamerplanter-artwork-tile.svg" width="96" height="96" alt="Kamerplanter Artwork"></a> | **[kamerplanter-artwork](https://github.com/nolte/kamerplanter-artwork)**<br>Kami, the mascot: character reference, illustrations, icons and the banners of all Kamerplanter repositories. |
<!-- kamerplanter-ecosystem:end -->

## Related repositories

Kamerplanter is more than one repository. This one is the recipe layer; the rest is where your plants, your dashboards and your photos actually live.

| Repository | What it is |
|---|---|
| [nolte/kamerplanter](https://github.com/nolte/kamerplanter) | The plant management system these recipes read from — master data, growth phases, nutrient plans, care tasks, pest management, and the diary whose entries the queue recipes work through. |
| [nolte/kamerplanter-ha](https://github.com/nolte/kamerplanter-ha) | Brings Kamerplanter into Home Assistant as ordinary entities and services, if you would rather build dashboards and automations than ask questions. |
| [nolte/kamerplanter-android](https://github.com/nolte/kamerplanter-android) | Captures pest photos through a USB microscope and hands them to Kamerplanter — the close-ups a phone camera cannot get, and that `diary-photo-analysis-apply` later reads. |

## Status

Early stage, and honest about it. Some of the recipes are used against a real garden. Others have not yet run against a live server, and their guides say so. There is no released version yet, so names and options can change without warning. Every change is checked automatically before it lands.

Everything here was tried against Goose 1.45.0 with the `claude-code` provider. Another provider may behave differently in ways that are hard to spot — the recipes would still run and still answer.

## License

[MIT](LICENSE). Copyright © 2026 nolte.
