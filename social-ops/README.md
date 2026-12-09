# social-ops (Agent Plugins 1.0)

Organic social posting for a product through a self-hosted Postiz: brand voice from the product's site and code, a monthly plan, weekly drafts kept as files, one approval per brand and week, then a batch scheduled to Facebook and Instagram (X and LinkedIn later). Every publish waits for a person: the week is sent only with the approval code of the texts the person read, a run without a person cannot post, and a guard hook refuses Postiz MCP writes and asks about other Postiz calls. Health check of channels and stuck posts.

## Install

Vendor-neutral plugin per the [Agent Plugins 1.0](https://agent-plugins.org) standard — supported by ChatGPT, Codex, Cursor, GitHub Copilot, Kiro, and VS Code. Follow your client's plugin-install flow and point it at this directory.

## Components

- 6 skill(s) under `skills/`
- MCP server config in `mcp.json`
- hooks preserved verbatim under `com.anthropic.claude-code/` (outside Agent Plugins v1 — only clients that understand this namespace will use them)

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/social-ops
