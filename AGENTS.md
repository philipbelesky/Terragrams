# Agent Instructions

This file tells you *how* to work. Always read the project `README.md` to understand *what* you are working on.

Also read `PRD.md` and `TESTING.md` when they exist. Other root Markdown and `docs/` are reference material to read when the task touches their subject; `docs/archive/` is historical and never required reading.

## Technology Stack (general)

- I prefer to use pnpm over npm. Only use npm when the current project does; default to pnpm for all other uses
- Node and pnpm are provided by [mise](https://mise.jdx.dev/) on these machines: the machine-wide pins live in `~/.config/mise/config.toml`, and a project that needs another release pins it in its own `mise.toml` (`mise ls --current` shows what applies here). pnpm self-switches to a repo's `packageManager` version. `engines.node` is the compatibility contract. A repo with `devEngines.runtime` makes pnpm download and run its own Node for package scripts regardless of what mise put on PATH; personal repos have retired that in favour of a mise pin. If `node --version` disagrees with a repo's pins, or a company repo's `.node-version` names something else, don't work around it - stop and notify me so it can be fixed.
- Note that the `README.md` will detail additional choices for this specific project
- Do not ever use `!important` when writing CSS

## Tooling

The repo's `.mcp.json` and plugin settings declare the MCP servers and plugins available to you; rely on that list rather than this file. Look up library and framework documentation through the configured docs server rather than from recall.

For Linear tickets and project context, use the `linear` CLI (see the `linear-cli` skill), not an MCP.

### Working Procedure

Before presenting web work as complete, run verification:

1. Format, lint, and typecheck the work
2. Run the tests and any validation you can (including browser-based testing)
3. Then present the work as complete

Refer to `README.md` for the specific commands to use

### Browser-Based Testing

You have access to `agent-browser` and a corresponding skill - it is an automation tool designed for agents. I expect you to use it to validate your work whenever you are changing anything on a frontend, or making a change that affects a frontend. At the least, check that any affected routes render without errors before presenting the work as complete. You can also use the Claude or Codex plugins for Chrome, Chrome Dev Tools MCP, Puppeteer MCP, etc if they offer you something `agent-browser` doesn't.

The applications you are testing will either have a dummy login or a login bypass method for local development. If you are blocked by a login, ping me, rather than skipping past it or doing a workaround.
