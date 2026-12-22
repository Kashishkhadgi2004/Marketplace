# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code **plugin marketplace**, not an application. There is no build, lint or test step: the content is JSON manifests and Markdown prompt files that Claude Code loads directly.

## Layout and how the pieces connect

- `.claude-plugin/marketplace.json`: the marketplace manifest (marketplace name `Kashish-marketplace`). Each entry in `plugins[]` points with `source` to a plugin directory under `plugins/`. A new plugin is only discoverable once it is listed here.
- `plugins/<plugin>/.claude-plugin/plugin.json`: the plugin's own manifest. Keep `name` and `version` in step with its entry in `marketplace.json`.
- Inside a plugin, components are found by folder convention:
  - `commands/*.md`: slash commands. The file name is the command name, the YAML frontmatter `description` is shown in the command list, and the body is the prompt. Installed commands are namespaced as `website-dev:<name>`.
  - `agents/*.md`: subagents (frontmatter `name`, `description`, optional `tools`/`model`, then the system prompt).
  - MCP server config for the plugin (currently `plugins/website-dev/mcp.json`).

There is currently one plugin, `website-dev` (commands `website-starter`, `random-file`, `kashish` and `login`, agent `website-styler`).

## Known gaps in the current files

- `plugins/website-dev/agents/website-styler.md` is empty: it has no frontmatter or prompt yet.
- `plugins/website-dev/mcp.json` is empty, so it is not valid JSON. Claude Code's plugin convention is a `.mcp.json` file at the plugin root; check the current plugin docs before relying on the `mcp.json` name.
- `commands/website-starter.md` writes its frontmatter key as `description :` (space before the colon); the other files use `description:`.

## Validating and trying changes locally

- `claude plugin validate .` checks the marketplace and plugin manifests.
- To try the plugin in a session: `/plugin marketplace add <path to this repo>`, then `/plugin install website-dev@Kashish-marketplace`. After editing files, reinstall or restart the session to pick up the changes.
