# Goose Recipe Project Pattern

Status: draft
Portfolio-Scope: local

## Context

A repository that ships reusable Goose recipes hits the same set of obstacles regardless of what the recipes do. Extension blocks get copied into every file. A credential silently fails to expand and the run reports a server outage. A constraint placed in the wrong key is ignored on a headless run. The agent turns out to hold tools nobody declared.

None of that is discoverable by reading a recipe. Each rule below was measured against **Goose 1.45.0** with the `claude-code` provider — by capturing the requests Goose actually issues, and by probing the running agent's tool surface — because the observable behaviour and the documented behaviour differ in several places.

This spec is the mechanics layer for this repository. The per-backend specs under `spec/mcp/` describe *what a server offers*; this one describes *how a Goose project is built around them*, so the same rule is not restated per backend.

Readers: anyone adding a recipe here, and anyone starting a comparable Goose repository who wants the failure modes up front rather than one debugging session at a time.

## Goals

- An MCP server is declared once per repository, not once per recipe
- A misconfigured credential produces a message naming the credential, not a false report about the server
- The read/write boundary of a recipe is visible from its filename and enforced where Goose actually enforces things
- The tools an agent really holds are knowable before a recipe is trusted with them
- A recipe that reuses a project's skills states what it needs from the environment, rather than failing silently when it is missing
- A new recipe costs a prompt, not a setup

## Non-Goals

- Recipe prompt engineering or output-format design
- Which MCP backends to use and what their tools mean — that is `spec/mcp/`
- Goose provider selection, model choice, or cost management
- Packaging recipes for consumers outside this repository's own distribution

## Measured behaviour

### Extension declaration and precedence

Extensions may be declared in a recipe's `extensions:` block or in a shared file loaded through `GOOSE_ADDITIONAL_CONFIG_FILES`. **The two do not merge.** Measured: with a shared extension and a recipe-local one both configured, only the recipe-local one connected; the shared entry produced no request at all.

A recipe therefore either declares every extension it needs, or declares none and inherits the shared set. There is no "shared plus one more".

The two locations use different shapes for the same data:

| Location | Shape |
|----------|-------|
| Shared config file | `extensions:` is a **map** keyed by name, each entry needs `enabled: true` |
| Recipe | `extensions:` is a **list**, no `enabled` key |

### Environment variable expansion

`${VAR}` inside an extension is expanded **only** when `VAR` is listed in that extension's `env_keys`. Measured against a capture server:

| Declaration | What Goose sent |
|-------------|-----------------|
| `${SECRET}`, no `env_keys` | `${SECRET}` — the literal string |
| `${SECRET}` with `env_keys: ["SECRET"]` | the value |
| `{{ param }}` as a recipe parameter | the value |

The failure is silent and misleading: the recipe validates, the extension connects, and the server answers `401` as though the credential were wrong.

**An `env_keys` variable that is not set at all aborts the whole run.** Measured 2026-11-05 on Goose 1.45.0: with any one of `HA_URL`, `HA_MCP_TOKEN`, `GITHUB_MCP_PAT` or `KAMERPLANTER_URL` removed from the environment, `goose run` stopped before the session with `Failed to fetch secret '<VAR>' from config: Configuration value not found: <VAR>` and exit code 1 — for every recipe and a plain `-t` prompt alike, not only for runs that use that server. The message shows Goose looking the value up in its own config after the environment; a value stored there through `goose configure` would satisfy it, which is the likely but unmeasured reason an unset `KAMERPLANTER_API_KEY` did not abort on the same machine.

**A variable set to the empty string drops only its extension.** That is what `export X=$(pass …)` leaves when `pass` cannot decrypt. Measured the same day for all four: the run continues, Goose attempts the extension, and it prints `Failed to start extension '<name>' … continuing without it`. An earlier observation recorded the empty case as a silent disappearance with no warning; the 2026-11-05 measurement did not reproduce that. Either way the agent may still diagnose the missing tools as "no MCP servers configured", which is wrong.

`--render-recipe` does not settle this: it prints `${VAR}` unexpanded either way.

### Prompt templating

A recipe's `prompt` is a template that Goose renders before the model sees it, and a conditional block works. Measured 2026-11-06 with `goose run --render-recipe` on a probe recipe holding `{% if view == "months" %}MONTHS BRANCH{% else %}RUNS BRANCH{% endif %}`: `view=runs` rendered `RUNS BRANCH`, `view=months` rendered `MONTHS BRANCH`. A tag must be indented like the rest of the block scalar — at column 0 the file fails to load with `Invalid recipe: found character that cannot start any token`. `--render-recipe` shows what a run is given; it makes no model call, so what the model does with the rendered text is a separate question.

This is why one recipe can serve two report shapes over the same orchestration: `garden-plan` with `view=months` replaced `season-plan`, and `garden-review` with `season` set replaced `season-review` (#87). The validator reads the unrendered text, so a policy block inside a conditional would be counted while a rendered run may never see it.

### Recipe discovery and distribution

- `GOOSE_RECIPE_PATH` accepts several directories separated by `:`
- Discovery is **flat** — `*.yaml` directly under each directory; nested folders are not walked
- `GOOSE_RECIPE_GITHUB_REPO` takes `owner/repo` and fetches recipes by name. It looks for a directory named after the recipe at the root of `origin/main`, so a flat `recipes/` directory is not served. Measured 2027-01-01 on Goose 1.45.0 against this repository: `goose run --recipe connectivity-check --explain` stopped with `fatal: not a valid object name: origin/main:connectivity-check` and `No recipe file found`
- It fetches **recipes only**. A shared extensions file is not part of that transfer, so a recipe consumed this way arrives with no servers unless the consumer supplies the config separately

### Where constraints are enforced

A recipe declaring `instructions` but no `prompt` loads and validates, then fails a headless run with `no text provided for prompt`. Constraints stated only in `instructions` have been observed to be ignored. Anything that must hold belongs in `prompt`.

### Provider surface

The provider is not necessarily a bare model endpoint. Measured with `GOOSE_PROVIDER=claude-code`, a recipe declaring no extensions and loading no shared config still reported **29 non-MCP tools**, including `Bash`, `Read`, `Write`, `Edit`, `WebFetch`, `WebSearch`, `Agent`, `Workflow`, `Skill`, and the `Task*` / `Cron*` families.

A "read-only" recipe under such a provider holds shell access, file-write access, and the ability to spawn subagents. Its read-only property is **prompt discipline, not a technical boundary**. MCP tools from Goose extensions appear as `mcp__<server>__<tool>`.

The count is not stable: a repeat inventory on 2026-08-05 returned **32** non-MCP tools from the same provider, of which only ten (`Agent`, `Bash`, `Edit`, `Read`, `ReportFindings`, `ScheduleWakeup`, `Skill`, `ToolSearch`, `Workflow`, `Write`) were directly callable — the rest were deferred behind `ToolSearch` and needed a schema fetch first. Deferred is not absent: `Bash` and `Write` are in the directly-callable set either way, so the boundary above does not move.

**What the provider replaces is the whole Goose tool set, not part of it.** In that same inventory not one Goose platform extension appeared — no `developer`, `todo`, `analyze`, or `summon` tool — although all four are `enabled: true` in `~/.config/goose/config.yaml`. Only MCP extensions survive the substitution, as `mcp__*`. Anything Goose offers as a platform tool must therefore be assumed missing under this provider until measured present.

### Plugin availability

Under the `claude-code` provider, measured:

| Capability | Result | Evidence |
|------------|--------|----------|
| Load a plugin **skill** | works | `Skill(frontend-design:frontend-design)` loaded from the plugin cache |
| Dispatch a plugin **agent** | fails | `Agent type '…' not found. Available agents: claude, Explore, general-purpose, Plan, statusline-setup` |

Only skills from plugins that are installed and enabled are visible; skills reachable in an interactive Claude Code session by another mechanism are not.

**Hooks of a user's plugins run inside a recipe run too.** Measured 2027-01-01 on Goose 1.45.0 with one headless `goose run`, a one-line prompt and one plugin enabled for the user: its log records the start of its `SessionStart`, `UserPromptSubmit` and `Stop` handlers, and the `Stop` handler queued three turns of the session for storage. The plugin's server was not running, so whether recalled text reaches the prompt was not measured. It follows that a plugin which stores sessions stores recipe runs as well. Which plugins are enabled is a matter of the settings, for example `enabledPlugins` in the project's `.claude/settings.local.json`; no recipe field for it is known.

### Agents from a project checkout

A plugin agent being unreachable says nothing about an agent defined in the checkout itself. Goose documents an agent layer of its own — Markdown files with `name`, `description`, and `model` frontmatter, discovered under `.agents/agents/`, `.goose/agents/`, and `.claude/agents/` in the project plus their `~` counterparts, and invoked conversationally by `@name` or by asking Goose to delegate. It names `.agents/agents/` as the location new project agents should use.

Measured 2026-08-07 with two probe agents whose only job is to answer with one word, identical but for their directory:

| Capability | Result | Evidence |
|------------|--------|----------|
| List a project-local **agent** type | works | `probe-agent-reachable` appeared in the registry beside the five built-ins, carrying its own `description` and `(Tools: Read)` |
| Dispatch it from `.claude/agents/` | works | `Agent(subagent_type: probe-agent-reachable)` returned `reachable` |
| Dispatch the twin from `.agents/agents/` | fails | `Agent type 'probe-agents-dir' not found. Available agents: claude, Explore, general-purpose, Plan, probe-agent-reachable, statusline-setup` |
| Dispatch a plugin agent, same run | fails | `Agent type 'nolte-shared:project-structure-reviewer' not found.` — same available list |

Three results in one run settle which layer is answering. The registry lists Claude Code's own built-ins (`Explore`, `Plan`, `general-purpose`), the dispatch goes through the provider's `Agent` tool with a `subagent_type`, and only the `.claude/` directory is read. **This is the provider's agent layer, not Goose's** — the exact counterpart of what happens to skills, where the provider's `.claude/skills/` reader survives and Goose's `load_skill` does not.

The consequence is a trap, because the two layers disagree about where a file belongs:

| Directory | Goose's documentation | Reachable from a recipe run here |
|-----------|-----------------------|-----------------------------------|
| `.claude/agents/` | supported, legacy | yes |
| `.agents/agents/` | recommended for new project agents | **no** |
| `~/.claude/plugins/*/agents/` | not Goose's mechanism | no |

Following Goose's own recommendation puts a project agent where this provider cannot see it, and the failure is a plain "not found" against a list that looks complete. Whether Goose's `@name` invocation works under a native provider is untested here; only `claude-code` is configured, so "absent under this provider" and "absent everywhere" stay indistinguishable, exactly as with `load_skill`.

Discovery is cwd-relative in the same way project skills are, and carries the same failure mode: a run started from another directory loses the agent without an error. Unlike a skill, an agent has no `disable-model-invocation` equivalent, so there is no way to hide one from a non-interactive run.

This repository ships skills rather than agents regardless, because a skill runs in the caller's context and composes with the others rather than answering from a fresh one. The two probes exist to keep the statements above measurements rather than assumptions, and are the only agents here.

### Skills from a project checkout

Goose has a skill layer of its own — a `skills` platform extension, a `goose skills list` command, and a `load_skill` tool documented as "Load a skill's full content into your context so you can follow its instructions". It discovers skills under `.claude/skills/`, `.agents/skills/`, and `.goose/skills/` in the current project, plus `~/.agents/skills/`, `~/.agents/plugins/*/skills/`, and `builtin://skills/`.

**Under the `claude-code` provider that layer is unreachable.** `goose skills list` run from a project checkout listed all 18 of its skills correctly, but a run started in that same directory reported `load_skill` absent — consistent with the whole-tool-set substitution above. `goose skills list` is a statement about discovery, not about runtime availability.

What works instead is the provider's own equivalent, which reads the same `.claude/skills/` directory relative to the **working directory of the Goose process**. Measured end to end: a recipe resolved from `GOOSE_RECIPE_PATH` in one repository, run with the cwd set to a second repository, loaded that second repository's project skill and received the recipe's `{{ parameter }}` as the skill's `$ARGUMENTS`.

One frontmatter key decides whether a project skill exists at all for a recipe run:

| Skill frontmatter | Visible to a recipe run |
|-------------------|-------------------------|
| no `disable-model-invocation` key | yes |
| `disable-model-invocation: true` | no |

Measured with two otherwise identical probe skills in one directory: the run listed the first and not the second. The key means "only a human may invoke this, by slash command" — and a recipe run has no human. Goose's own `skills list` ignores the key and shows such skills anyway, so the two views disagree, and the optimistic one is the one that does not run the recipe.

**A run's skill listing shows most project skills without their description.** Measured 2026-11-06: a headless run in this checkout, asked to repeat its skill listing verbatim, listed all 32 project skills among 113, but only 5 project skills with a description (`bed-layout-planning`, `crop-rotation-planning`, `nutrient-imbalance-assess`, `plant-context-collect`, `succession-planning`), and 40 of the 113 in all. Length does not decide it: the five kept range from 456 to 826 characters, and the four shortest (423–444) were dropped. Shortening descriptions is therefore no remedy, and no repository budget beyond the format's 1,024-character limit is set. A recipe is not affected, because it names each skill it loads; a description matters only where the model chooses a skill on its own. The other 81 entries are the user's plugin and built-in skills, which share the same listing and which no file here controls.

**A compacted context keeps only the beginning of each skill.** Claude Code's documentation states it: after a compaction the first 5,000 tokens of each loaded skill stay, and 25,000 tokens of all of them together, the most recently loaded first (<https://code.claude.com/docs/en/skills>). This repository has not observed it in a run. What stands at the end of a long skill is lost first, and so are the skills loaded at the start of a long run. The limits below count four bytes a token, which is an estimate.

The working directory is the only lever. Measured, neither `GOOSE_SEARCH_PATHS` nor `GOOSE_WORKING_DIR` changed what was discovered; the recipe schema has no `skills:` key and `goose run` no corresponding flag. A symlink at `.claude/skills` pointing into another checkout **is** followed, which relocates discovery without relocating the process — but a skill that reads its own repository's files needs that repository as cwd regardless.

### Sub-recipes

The recipe schema accepts a `sub_recipes:` list — entries carrying `name`, `path`, `values`, and `sequential_when_repeated` — and `goose run` accepts a repeatable `--sub-recipe` flag. Both are the natural way to build a queue runner that calls a single-entry recipe once per item.

**Neither works under the `claude-code` provider.** Measured 2026-08-05 with a child recipe whose only job was to `touch` a marker file: with a `sub_recipes:` block, and again with `--sub-recipe`, the run reported no sub-recipe tool and **no marker file was created**. The mechanism is registered as a Goose tool, so it disappears in the same tool-set substitution that removes `load_skill`.

The failure mode is worth naming because it is not a clean error. Asked whether a sub-recipe tool exists, a run once answered `subrecipe__echo_child` — a plausible name constructed from the recipe's own `name:` field, with no such tool present. A model's claim that it invoked a sub-recipe is not evidence that anything ran; only an observable side effect is.

A loop over N items therefore has two shapes here: iterate inside one recipe over shared skills, accepting one context for the whole batch, or start one Goose process per item from a shell script, which keeps per-item isolation at the cost of a process start.

`goose plugin install <git-url>` installs a git repository carrying `plugin.json` (or `.goose-plugin/plugin.json`, or `.plugin/plugin.json`) plus `skills/`, `agents/`, and `.mcp.json` into `~/.agents/plugins/`, which lifts discovery out of the cwd on the Goose side. It does not help here: the tool that would load those skills is the one the provider removed.

## Project layout

```
recipes/                       one recipe per file, flat — the shipped artifact
extensions.yaml                every MCP server, declared once
spec/                          this layer plus one spec per backend
.envrc                         endpoints, credential lookups, config path
```

## Requirements

- **MUST** declare each MCP server exactly once for the repository — in `extensions.yaml` — and recipes relying on it **MUST NOT** carry an `extensions:` block of their own, since a recipe-local block replaces the shared set rather than extending it
- **MUST** list every `${VAR}` an extension references in that extension's `env_keys`, wherever the extension is declared
- **MUST** resolve credentials from the environment; a literal credential **MUST NOT** appear in a recipe, in `extensions.yaml`, or in any tracked file
- **MUST** place every constraint that has to hold in the recipe's `prompt`; `instructions` **MAY** carry framing and tone but **MUST NOT** be the only place a prohibition appears
- **MUST** name the specific tools a read-only recipe may not call, rather than describing the category alone, so the prohibition does not depend on the model's classification
- **MUST** carry an `-apply` filename suffix and state the effect in `description` when a recipe calls a tool that changes a backend's state: Kamerplanter's `mcp.write` and `mcp.setup` classes, and any Home Assistant tool that actuates — turning a device on or off, setting a value, running a script, scene, or automation. Only the Kamerplanter half is machine-checkable, because that catalog is enumerable and Home Assistant's is assembled per instance; the actuating half rests on [the Home Assistant server spec](../../mcp/home-assistant-mcp-server/en.md) and on review
- **MUST NOT** take the suffix for a recipe that changes no backend state and only writes a file into the gitignored `.audits/` tree, and **MUST** say what it writes in its `description` instead. The suffix is a statement about somebody's garden, not about the filesystem, and spending it on a report nobody can lose devalues it where it matters
- **MUST** keep `recipes/` flat; grouping **MUST** be encoded in filenames, because discovery does not walk subdirectories
- **MUST** state in the repository's README that consuming recipes over `GOOSE_RECIPE_GITHUB_REPO` requires supplying the extension config separately
- **MUST NOT** treat a read-only prompt as a security boundary under a provider that supplies execution tools; a recipe handling untrusted input **MUST** run under a provider without them, or under `--no-profile`
- **MUST** state the required working directory in the `description` of a recipe that loads a project skill, since skill discovery is relative to the Goose process's cwd and a recipe run from elsewhere loses the skill without an error
- **MUST NOT** call `load_skill`, or otherwise rely on Goose's own skill layer, under a provider that substitutes the Goose tool set; a name shown by `goose skills list` **MUST NOT** be treated as evidence that the skill is loadable at runtime
- **MUST NOT** rely on `sub_recipes:` or `--sub-recipe` under such a provider, and **MUST** verify any claimed sub-recipe invocation by an observable side effect rather than by the run's own report, since a run will name a plausible sub-recipe tool that does not exist
- **MUST NOT** carry `disable-model-invocation: true` in a project skill that a recipe is meant to load, since the key makes the skill invisible to every non-interactive run
- **MUST** place a project agent under `.claude/agents/` rather than the `.agents/agents/` that Goose's own documentation recommends, since only the former is in the registry a run under this provider sees
- **MUST** name the required working directory in the `description` of a recipe that dispatches a project-local agent, for the same reason it does for a skill: `.claude/agents/` resolves against the Goose process's cwd, and no frontmatter key exists to make an agent selectively invisible when it does not
- **MUST** declare its tool policy in the `prompt` under two literal markers — `Forbidden by name:` and, for an `-apply` recipe, `Permitted by name:` — each opening a block whose body is backticked tool names and punctuation. A name inside such a block is policy; a name outside every block is a call. Deciding it by convention rather than by reading the surrounding English is what makes it checkable: twelve review rounds went into a parser that inferred it from sentence and list structure, and it misread in both directions throughout. A marker inside code — a fenced block, or an inline span whose backtick runs pair as in CommonMark — is a mention of the convention and opens no block, so a quoted template neither declares a policy nor hides the call after it. One reading is the exception: whether a skill a read-only recipe loads permits a write, where a `Permitted by name:` block counts even inside code, because the model reads it and the strict reading is the one that fails
- **MUST** keep every policy block (`Forbidden by name:`, `Permitted by name:`, `Forbidden on Home Assistant:`) outside a `{% if %}` or `{% for %}` block in its `prompt`. Every check here reads the unrendered template; a block inside a conditional is counted although the rendered prompt may not contain it.
- **MUST** load `decision-policy` in the `prompt` before the first project skill whose instruction says to apply it. Skills compose in the order they are loaded, so a policy loaded afterwards was not in the context when the earlier skill needed it, and the run shows no error.
- **MUST** keep a `SKILL.md` at or below 20,000 bytes and move detail into files under the skill's `references/`, each named in the `SKILL.md` at the step that needs it. A `SKILL.md` close to that size **SHOULD** state its hard rules before its procedure. When a reference file carries a safety condition, the `SKILL.md` **MUST** say what follows when the file was not read. A reference file **MUST NOT** name a state-changing tool, because the policy checks read only the `SKILL.md`.
- **MUST**, in a recipe whose loaded skills exceed 100,000 bytes together, tell the run to load a skill again when its text is no longer in the context
- **MUST** separate a project skill's instruction from its explanation by heading: explanation is exactly the content under a level-2 ATX heading whose text is literally `Gotchas` or `Source`, up to the next level-1 or level-2 heading, ATX or setext — matched exactly and case-sensitively; a line inside a fenced code block or an HTML comment never counts as a heading, and a setext heading can end an explanation section but never open one. Everything else is instruction: the text before the first heading, frontmatter included; every other heading; a `### Gotchas` nested under another section; and a fenced block outside the two explanation sections. Deciding it by a literal heading rather than by reading the sentence keeps it checkable, for the same reason the policy markers do
- **MUST** apply the policy-marker rule unchanged inside a skill's instruction: a state-changing name inside a `Forbidden by name:` or `Permitted by name:` block is policy, and any other, bare or server-prefixed, is a call. A skill **MAY** call only the names its own `Permitted by name:` block lists — a skill has no filename suffix, so that block is its only licence, where a recipe's is the `-apply` suffix. A line whose text a process spec mandates verbatim **MAY** be held by an allowance in the validator that stores that exact line, names that spec, and fails unless the line occurs exactly once; the allowance is per exact line, never a prefix and never per skill
- **MUST**, in a recipe without the `-apply` suffix, forbid Home Assistant actuation in the `prompt` under the literal marker `Forbidden on Home Assistant:`, and the sentence that marker sits in — up to the first `.`, `!` or `?` followed by whitespace, cut earlier at a blank line, at a list item (`-`, `*`, `+`, `1.`, `1)`) no deeper than the marker's line, or at a prose line indented less than the marker line's text — **MUST** name the five categories `on or off`, `value`, `script`, `scene` and `automation`; an abbreviation's period (`e.g.`) ends that sentence too, a marker inside code (a fenced block, or an inline span paired as above) opens none, the terms match as whole words (a plural `s` allowed) case-insensitively with whitespace collapsed, and several markers count together. The same recipe **MUST** name `TimeTillErnte` and `time_till` inside a `Forbidden by name:` block of its `prompt` and nowhere outside one — a name outside every block is a call, and `Permitted by name:` is no policy in a read-only recipe — and a project skill **MUST** name them only inside a policy block of its instruction; a skill that lists them under `Permitted by name:` permits a write, so a read-only recipe **MUST NOT** load it. Why the actuating side is a category and these two intents are named is [the Home Assistant server spec](../../mcp/home-assistant-mcp-server/en.md)'s to state. The five terms are keywords, not structure: a paragraph can contain them without forbidding anything, so the marker carries the meaning and review carries the rest. `tests/validate_recipes.py` enforces both rules
- **MUST NOT** load a skill whose `Permitted by name:` block carries a state-changing name from a recipe without the `-apply` suffix. A skill composes into the caller's context, so a permission it declares becomes the recipe's; this is the skill-side counterpart of the rule that a recipe with a `Permitted by name:` block is a writer. A recipe loads a skill when the skill's name occurs as a whole token anywhere in the recipe's text, and through another loaded skill when it occurs in that skill's instruction sections; a mention under `## Gotchas` or `## Source` creates no load
- **MUST NOT** place an instruction to call a state-changing tool in a skill's explanation section. The guard trusts that declaration and cannot see a call written there, so this half is enforced by review — the same trust a recipe author's `Forbidden by name:` block already receives
- **MUST NOT** forbid, in a skill that runs inside another skill's write cycle, that cycle's tools; the skill names them in its explanation as owned by the other skill. A prohibition composes into the caller's context and fights the obligation to finish the cycle
- **MUST NOT** dispatch a plugin-provided agent type from a recipe; only the built-in types and those defined in the working directory's `.claude/agents/` are in the registry a run sees
- **SHOULD** ship a connectivity recipe that exercises every declared server read-only and reports per-server PASS/FAIL, and **SHOULD** run it before trusting any other recipe against a new environment
- **SHOULD** ship a provider-surface recipe that inventories the agent's tools, so the execution surface is a measurement rather than an assumption
- **SHOULD** report an absent tool as an explicit step result naming the tool, never as a silent substitution
- **SHOULD** have a recipe that loads a skill report the load as a named step result, since a skill that fails to load leaves a run that still produces a plausible answer from the prompt alone
- **SHOULD** verify skill availability by measurement in the target environment before a recipe depends on it, the same way the provider's tool surface is measured rather than assumed
- **SHOULD** distinguish an unset credential from an unreachable server when reporting a failure, since an unset `env_keys` variable aborts the run with a config error that names the variable, and an empty one drops the extension behind a start warning that is easy to miss
- **MAY** declare extensions inside a single recipe when it is meant to be consumed standalone, accepting that it then forgoes the shared set entirely

## Acceptance Criteria

- [ ] Every MCP server appears exactly once across the repository
- [ ] No recipe that relies on `extensions.yaml` declares an `extensions:` block
- [ ] Every `${VAR}` used in an extension is listed in that extension's `env_keys`
- [ ] No tracked file contains a literal credential
- [ ] Every prohibition a recipe depends on appears in its `prompt`
- [ ] Every recipe calling an `mcp.write` or `mcp.setup` tool has an `-apply` filename
- [ ] Every recipe that writes anything at all says so in its `description`, whether or not it carries the suffix
- [ ] `recipes/` contains no subdirectories
- [ ] The README states the extension-config requirement for GitHub-sourced recipes
- [ ] A connectivity recipe exists and passes against the current environment
- [ ] A provider-surface recipe exists and its latest result is recorded
- [ ] No recipe calls `load_skill`
- [ ] No recipe declares `sub_recipes:` or is launched with `--sub-recipe` while the provider substitutes the Goose tool set
- [ ] Every recipe that loads a project skill names the required working directory in its `description`
- [ ] No skill loaded by a recipe carries `disable-model-invocation: true`
- [ ] No recipe dispatches a plugin-provided agent type
- [ ] Every project agent lives under `.claude/agents/`, not `.agents/agents/`
- [ ] Every state-changing tool a recipe names outside a `Forbidden by name:` or `Permitted by name:` block belongs to an `-apply` recipe
- [ ] No skill names a state-changing tool in an instruction section outside a policy block unless its own `Permitted by name:` block lists it or an exact-line allowance holds that line
- [ ] Every skill whose `Permitted by name:` block carries a state-changing name is loaded only by `-apply` recipes
- [ ] No skill's `## Gotchas` or `## Source` section instructs a call to a state-changing tool
- [ ] Every recipe without the `-apply` suffix carries `Forbidden on Home Assistant:` in its `prompt` with all five categories, and names `TimeTillErnte` and `time_till` inside a `Forbidden by name:` block and nowhere outside one
- [ ] No skill names `TimeTillErnte` or `time_till` in an instruction section outside a policy block
- [ ] No recipe has a policy marker inside a template conditional in its `prompt`
- [ ] No recipe loads a skill that applies `decision-policy` before it loads `decision-policy`
- [ ] No `SKILL.md` exceeds 20,000 bytes, and every file under a skill's `references/` is named in its `SKILL.md` and names no state-changing tool
- [ ] Every recipe that loads more than 100,000 bytes of skills says to load a lost one again
- [ ] `goose recipe validate` passes for every file in `recipes/`

## Open Questions

- Whether the provider's tool surface can be constrained per recipe rather than per run; `--no-profile` is documented as dropping default extensions, but its effect on provider-supplied tools was not measured.
- How several files are separated in `GOOSE_ADDITIONAL_CONFIG_FILES`, and whether `~/.config/goose/config.yaml` behaves identically to an additional file. Untested — the user's global config was deliberately left untouched.
- Whether MCP servers configured in the provider's own settings are exposed to the Goose agent. The probe returned none, but the provider's servers were failing at the time, so "not forwarded" and "forwarded but broken" are indistinguishable from the result.
- Whether a skill installed as a plugin becomes visible to Goose immediately or only after a session restart.
- Whether `load_skill` appears under a native model provider such as `anthropic` or `openai`, which would make Goose's own skill layer — and with it `~/.agents/plugins/` and `goose plugin install` — usable. Untested: only `claude-code` is configured here, so "absent under this provider" and "absent everywhere" are not distinguishable from the measurement.
- Whether Goose's own agent layer — `@name` invocation and the `.agents/agents/` directory it documents — works under a native model provider. Untested for the same reason `load_skill` is: only `claude-code` is configured, and under it the provider's agent layer answers instead. If it does, an agent would have two incompatible homes depending on the provider, which is worse than the current single one.
- Whether distributing skills as a provider-side plugin is a steadier route than the cwd, given that the cwd is also what a skill's own file paths resolve against. Not measured; the two concerns pull in opposite directions and no recipe here yet depends on a skill.
- Whether the deferred-tool split observed on 2026-08-05 varies by provider version or by session, and whether a tool can move between the deferred and directly-callable sets while a run is in progress.
- What decides which skills in a run's listing keep their description. Neither length nor frontmatter shape separates the kept five from the rest; an interactive session in the same checkout kept the same five plus `diary-measurements-read`.

## Source

- Measured against Goose 1.45.0 with `GOOSE_PROVIDER=claude-code`, 2026-08-04: extension precedence and `env_keys` expansion captured with a local HTTP server logging inbound headers; recipe discovery probed with `goose recipe list`; tool surface and plugin availability probed with `recipes/provider-surface-check.yaml` and `recipes/provider-plugin-check.yaml`
- Measured against Goose 1.45.0 with `GOOSE_PROVIDER=claude-code`, 2026-08-05: skill discovery probed with `goose skills list` from several working directories and with a symlinked skills directory; `load_skill` availability, the tool inventory, and the `disable-model-invocation` effect probed with headless `goose run --no-session` runs, the last against two purpose-built probe skills differing only in that key; parameter-to-`$ARGUMENTS` passing probed with a throwaway recipe on `GOOSE_RECIPE_PATH` run from a different repository's checkout; discovery paths and the plugin manifest layout read from the binary's embedded strings; sub-recipe availability probed with a child recipe whose only effect was creating a marker file, run once via a `sub_recipes:` block and once via `--sub-recipe`
- Measured against Goose 1.45.0 with `GOOSE_PROVIDER=claude-code`, 2026-08-07: project-local agent discovery and dispatch probed with `recipes/provider-plugin-check.yaml` extended by three steps, against two purpose-built probe agents identical but for their directory — `.claude/agents/probe-agent-reachable.md` and `.agents/agents/probe-agents-dir.md`; the plugin-agent dispatch in the same run supplied the third contrasting result
- Measured against Goose 1.45.0, 2026-11-06 (#87): `prompt` templating with `goose run --render-recipe` on a throwaway recipe with one `{% if %}` / `{% else %}` block, once per parameter value and once with the tag at column 0; then on the merged `garden-plan` (`view` = `runs`, `months`, an invalid value) and `garden-review` (with and without `season`), each rendered prompt compared line by line with the recipe it replaced
- Measured against Goose 1.45.0 with `GOOSE_PROVIDER=claude-code`, 2026-11-06 (#89): the skill listing a run is given, via `goose run --no-session -q -t` asking the model to repeat it verbatim without loading anything; each of the 32 project skills classified as listed with or without a description, against the length of its frontmatter `description`
- Goose documentation, *Custom Agents* (`https://goose-docs.ai/docs/guides/context-engineering/custom-agents/`), read 2026-08-07, for the documented discovery directories, the `name` / `description` / `model` frontmatter, and the recommendation to use `.agents/agents/` — the recommendation the measurement above contradicts under this provider
- `goose run --help`, `goose recipe --help`, `goose skills --help`, `goose plugin install --help` (Goose 1.45.0) for discovery and extension flags
- Per-backend contracts: `spec/mcp/kamerplanter-mcp-server/en.md`, `spec/mcp/home-assistant-mcp-server/en.md`
