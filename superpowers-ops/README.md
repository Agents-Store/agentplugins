# superpowers-ops (Agent Plugins 1.0)

A development process on top of the superpowers plugin: TDD chosen by the kind of work without asking, reviews by size and risk, a re-review only after a Critical finding, the tests of what changed while working and the whole run once at the end, a quick lane for small edits, and a code-reviewer agent on `opus`. Adds a short summary of the rules to every session and reminds the rules right after a superpowers skill loads.

## Install

Vendor-neutral plugin per the [Agent Plugins 1.0](https://agent-plugins.org) standard — supported by ChatGPT, Codex, Cursor, GitHub Copilot, Kiro, and VS Code. Follow your client's plugin-install flow and point it at this directory.

## Components

- 3 skill(s) under `skills/`
- No MCP server
- agents/hooks preserved verbatim under `com.anthropic.claude-code/` (outside Agent Plugins v1 — only clients that understand this namespace will use them)

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/superpowers-ops
