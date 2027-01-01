---
title: Getting Started
audience: [plant-owner, self-hoster]
content_mode: how-to
track: user-docs
last_updated: 2027-01-01
---

# Getting Started

From a clone to your first successful run: tell Goose where your systems live, prove that both answer, then ask a first question about your garden. Nothing on this page changes anything in Kamerplanter or Home Assistant.

## What you need

- **[Goose](https://github.com/block/goose) 1.45 or later**, with an AI provider configured (`goose configure`). The recipes are tested with Goose 1.45.0 and the `claude-code` provider; other providers may hand the agent different tools.
- **A Kamerplanter garden** with its MCP server switched on (`MCP_SERVER_ENABLED=true`) and an API key. A key may do everything its account may do, in every garden of that account, so create a separate one for Goose that you can withdraw on its own.
- **A Home Assistant instance** with the [MCP Server integration](https://www.home-assistant.io/integrations/mcp_server/) and a long-lived access token.

## 1. Clone the repository

```sh
git clone https://github.com/nolte/kamerplanter-goose.git
cd kamerplanter-goose
```

Do not run `direnv allow` on the `.envrc` in the clone. It holds the maintainer's addresses and password-manager paths. On your machine those lookups fail, both systems drop out of the run behind a `Failed to start extension` warning, and the result looks like a Goose problem.

## 2. Set the environment

Run these lines in the shell you start Goose from, with your own addresses and lookups:

```sh
# no trailing slash: the recipes append `/api/...`
export KAMERPLANTER_URL="https://kamerplanter.example.com"
export HA_URL="https://ha.example.com"

# looked up from a password manager, so the value is never written down
export KAMERPLANTER_API_KEY=$(pass path/to/kamerplanter/token-mcp)
export HA_MCP_TOKEN=$(pass path/to/homeassistant/token-mcp)

# empty, but set: no recipe needs it, and an unset variable stops every run
export GITHUB_MCP_PAT=""

export GOOSE_RECIPE_PATH="$PWD/recipes"
export GOOSE_ADDITIONAL_CONFIG_FILES="$PWD/extensions.yaml"
```

With `GITHUB_MCP_PAT` empty, every run prints a `Failed to start extension 'github'` warning. That is expected. If you fill it in, your GitHub token is sent to GitHub's Copilot MCP endpoint.

If you use direnv, replace the lines in `.envrc` with your own first, and only then run `direnv allow`. Keep the two `TASK_*` variables if you want to use the `task` commands. The file is tracked by git, so never write a key into it as text. Every variable is listed in the [reference](../references/index.md#environment-variables).

## 3. Check the connection

```sh
goose run --recipe connectivity-check
```

The run prints one line per step and ends with `VERDICT: PASS` once both systems answer. Its first step lists the gardens your key can read; note the short name (slug) of yours, because other recipes take it as `tenant`.

If it ends with `VERDICT: FAIL`, or stops before it starts, look the message up in [what a failure is telling you](../guides/connectivity-check.md#what-a-failure-is-telling-you). Fix that before you run anything else: a recipe that cannot reach your data may still give an answer.

## 4. Ask about your garden

Replace `my-garden` with the slug from step 3:

```sh
goose run --recipe garden-context-check --params tenant=my-garden
```

It shows what is known about your garden and what is missing. The gaps explain why a later recipe may answer "not enough evidence".

**Always start recipes from inside the clone.** Most of them load their know-how from files in it, relative to the folder you start in. Started elsewhere, a recipe still answers, but without that knowledge and without telling you.

## Where to go next

```sh
goose recipe list -v                   # every recipe, with its description
goose run --recipe <name> --explain    # what one recipe needs, without calling the AI
```

- [Daily garden check](../guides/daily-garden-check.md): what deserves attention today
- [Guides](../guides/index.md): one page per task
- [References](../references/index.md): all recipes side by side, and which of them write

Recipes whose name ends in `-apply` change something in Kamerplanter. Read their guide before the first run.
