# Changelog

All notable changes to the public DataTools Pro Cursor plugin are listed here.

## 1.1.1 — 2026-12-13

- Metrics Analyst skill refreshed from the current product: covers all 22 production MCP tools (adds review flags and product feedback) and uses the current field name **Business Context** (`description`). Adds `reference.md` and `examples.md` next to `SKILL.md`.
- README: Docs link now points to https://datatoolspro.com/tutorials; sign-in supports Google, Microsoft, enterprise SSO, or an email code; install steps updated.
- Logo: `logo.png` and `avatar.png` are now the official DataTools Pro star (256×256). The placeholder `logo.svg` is removed.
- CI: workflow runs with read-only permissions and actions pinned to commit SHAs. `scripts/validate.mjs` checks that all manifest versions match, the skill uses Business Context, and no file links to private resources.

## 1.1.0 — 2026-10-24

- Dual package format: Agent Plugins root `plugin.json` plus `.cursor-plugin/plugin.json` (and `.claude-plugin/plugin.json` for the Claude bundle).
- `mcp.json` uses Agent Plugins `$schema`, `type: streamable-http`, and the production URL `https://mcp.us1.datatoolspro.com/mcp`. OAuth is discovered at connect time. No secrets in the repo.
- Metrics Analyst skill aligned with production MCP, including `search_metrics` routing, Findings, Draft-or-Active `create_metric`, and initiative tools.
- README install, privacy, support, and local test steps.
- CI job runs `scripts/validate.mjs`.

## 1.0.0 — 2026-09-25

Initial public plugin: `.cursor-plugin/plugin.json`, production MCP URL, first Metrics Analyst skill.
