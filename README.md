# DataTools Pro for Cursor

Cursor plugin that connects the [DataTools Pro](https://datatoolspro.com) Metrics Glossary over MCP so the assistant can look up governed KPI definitions, relate dashboards and reports, tag metrics, and work with initiatives in the same workspace you use in the app.

Production MCP (Streamable HTTP): `https://mcp.us1.datatoolspro.com/mcp`

Authentication is **OAuth 2.0** with PKCE. Cursor registers as a public client (dynamic client registration). This repository does not contain client credentials, API keys, or access tokens. You sign in on DataTools Pro’s consent screen with your work account (Google, Microsoft, enterprise SSO, or an email code), pick a workspace, and grant `metrics:read` (and write scopes only if you want creates and updates). The assistant never receives database credentials. Workspace isolation is enforced in the product.

The server cannot delete or merge records. Creating or updating metrics and initiatives needs extra consent.

- Docs: https://datatoolspro.com/tutorials
- Privacy: https://us1.datatoolspro.com/privacy-policy
- Support: https://us1.datatoolspro.com/support and support@datatoolspro.com
- Terms: https://us1.datatoolspro.com/terms
- Homepage: https://datatoolspro.com

## Install

The fastest way is to add the MCP server by hand (see **Connect without a plugin listing** below). You can also install this repository as a local plugin (see **Try it locally**).

After you connect, complete the browser OAuth consent screen and ask: “Call whoami on DataTools Pro” or “What is our official definition of activation rate?”

## What this plugin does

After OAuth, the assistant can:

- Search and read the Metrics Glossary (`search_metrics`, `match_metric`, `list_metrics`, `get_metric`)
- Quote **Definition** (what the number is) separately from **Business Context** (why it matters)
- Show related dashboards and reports, metric-to-metric relationships, topics, and lines of business
- Create or update metrics and initiatives when you granted write scopes
- Leave a metric log note (it cannot dump existing notes)
- Flag a metric for steward review, and list or resolve review flags
- Send product feedback to DataTools Pro for your workspace

The bundled **metrics-analyst** skill tells the agent to look up the glossary before inventing a KPI, to emit Findings on lookalike names, and to refuse delete/merge.

This public repository is the source of truth for everything public-facing about the plugin (manifests, skill, README, logo, changelog, and CI). The DataTools Pro application and MCP server are not in this repo.

## What is in this repo

| Path | Purpose |
| --- | --- |
| `plugin.json` | Agent Plugins 1.0.0 manifest (portable skills + MCP) |
| `.cursor-plugin/plugin.json` | Cursor Plugin manifest (Marketplace) |
| `.claude-plugin/plugin.json` | Claude plugin bundle manifest |
| `mcp.json` | Remote MCP, `type: streamable-http`, production URL, no secrets |
| `.mcp.json` | Claude connector URL (same host, `type: http`) |
| `skills/metrics-analyst/SKILL.md` | Glossary-first instructions for the agent |
| `skills/metrics-analyst/reference.md` | Tool table and worked prompts for the skill |
| `skills/metrics-analyst/examples.md` | Example dialogues for the skill |
| `assets/logo.png` | Marketplace logo (256×256 PNG) |
| `scripts/validate.mjs` | Manifest and packaging checks used in CI |

## Try it locally

Copy this folder to:

- macOS / Linux: `~/.cursor/plugins/local/datatools-pro`
- Windows: `%USERPROFILE%\.cursor\plugins\local\datatools-pro`

Reload Cursor (Developer: Reload Window), open **Customize**, and enable **DataTools Pro**. Complete OAuth, then ask: “Call whoami on DataTools Pro.”

On Enterprise, an admin must allow local plugin imports.

## Connect without a plugin listing

In Cursor, open **Settings → MCP** (or a project `.cursor/mcp.json`) and add:

```json
{
  "mcpServers": {
    "datatools-pro": {
      "url": "https://mcp.us1.datatoolspro.com/mcp"
    }
  }
}
```

Restart Cursor. Cursor discovers OAuth from the server’s protected-resource metadata (`401` + `WWW-Authenticate`). Only trust `mcp.us1.datatoolspro.com`. Check the address bar before you enter a sign-in code.

## Privacy

The plugin itself stores no glossary data. Tool calls go to DataTools Pro’s production MCP worker, which reads and writes your workspace through the same tenant controls as the web app. See the privacy policy for collection, retention, and deletion. To revoke access, disconnect the MCP server in Cursor Customize and sign out of DataTools Pro connected apps.

## Support

Email support@datatoolspro.com or use https://us1.datatoolspro.com/support. Include the workspace name from `whoami` and the time of the failed tool call. Do not send access tokens.

Repository: https://github.com/DataToolsPro/datatools-pro-cursor-plugin
