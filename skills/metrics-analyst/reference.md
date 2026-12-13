# Metrics Analyst — MCP reference

Companion to [SKILL.md](SKILL.md). Field names and meaning: `business_definition` = Definition, `description` = Business Context, variant `logic_expression` = Logic.

## Tools

### Identity

| Tool | Scope | Notes |
| --- | --- | --- |
| `whoami` | `profile` | user_id, tenant_id, tenant_name, email |

### Glossary reads (`metrics:read`)

| Tool | Args | Returns |
| --- | --- | --- |
| `match_metric` | `canonical_name` | Exact (name or alias), similar, or none. Use for exact/near-exact names and before create. |
| `search_metrics` | `search`, `limit` (default 25, max 100) | Keyword discovery across name, definition, description, and aliases. Not list/filter. |
| `list_metrics` | `search` (canonical-name substring only), `limit` (default 25, max 100), `topic_id` or `topic` | List/filter. Rows include **business_definition**. Do not get_metric each row. |
| `get_metric` | `names` (up to 50) **or** `metric_id` **or** `metric_ids`; optional `include` `reports` / `relationships` | Known ids or names. One call for a rollforward. No notes. |
| `list_metric_reports` | `metric_ids` (1–50), optional `asset_types` | Linked dashboards/reports. Filter values are **storage** types: `dashboard`, `report`, `tableau_view`, `semantic_view`, `custom_link`. Writes use product `kind` instead. |
| `list_metric_relationships` | optional `metric_id` | Edges + plain-English sentence. Source = left-hand name. |
| `list_categories` | `kind` `topic` (default) or `line_of_business`, `search`, `limit` (max 500) | Workspace Tags or divisions. Not extra taxonomy. |
| `list_metric_review_flags` | optional `metric_id`, `status` (`pending` default, `acknowledged`, `resolved`, `dismissed`, `all`) | Open or all review flags in the workspace. No Log notes. |
| `list_governance_statuses` | none | Every governance status (stored value, app label, meaning in this workspace, official or not, listed or hidden, how it is set), whether the review workflow is on, and the status new metrics get per source. No Retired or Archived status exists. |

### Glossary writes (`metrics:write`)

| Tool | Args | Guards |
| --- | --- | --- |
| `create_metric` | `canonical_name`, `business_definition` (Definition — what it is), optional `description` (Business Context — why it matters), `origin_system`, `force_new` | Server match-first. Exact → existing. Similar → candidates. Insert = **Draft**, or **Active** when review workflow is off. |
| `update_metric` | `metric_id` + name/def/desc/origin, `business_owner`, `add_alias`, `steward_email`, `confirm_token` | No merge/certify. Extra name ≠ rename. Unknown steward email → not_found. A name, Definition or Business Context change is two calls: the first writes nothing and returns `confirmation_required`, `preview`, `pending_changes` and `confirm_token`; after the user's explicit yes, repeat the same arguments with `confirm_token`. Never changes status: an Active name/definition edit by a non-owner (or on a KPI) waits in Review, returned in `pending_changes` with `held_for_review: true`. |
| `relate_metrics` | `source_metric_id`, `target_metric_id`, `relationship_type`, optional `description` | No delete. Types: see SKILL.md. |
| `relate_metric_artifact` | `metric_id`, `kind` (`dashboard`\|`report`\|`model`\|`custom`), `name`, optional `url`, `platform` | Tableau + dashboard/report stores as `tableau_view`. http(s) URLs only. |
| `label_metric` | `metric_id`, optional `kind` (default topic), `name` or `category_id` | Get-or-create. No unlink. |
| `add_metric_note` | `metric_id`, `note` | Write-only. Success = id + timestamp, not the thread. |
| `flag_metric_review` | `metric_id`, `reason` (`definition_issue` \| `name_issue` \| `stale` \| `other`), optional `note` | Opens a review flag without changing the metric's status. Use when `update_metric` would need certify permission. |
| `resolve_metric_review_flag` | `flag_id` | Marks a flag resolved. Needs write consent and certify permission (owner/admin, `can_publish_metrics`, or steward). Does not certify. |
| `submit_feedback` | `category` (`suggestion` \| `bug` \| `question` \| `other`), `body` | Product feedback for this workspace only. Not a metric review flag. |

### Initiatives (sibling product)

| Tool | Scope |
| --- | --- |
| `list_initiatives`, `get_initiative` | `initiatives:read` — rows include challenge title, benefit, impact text, levels 1–5, team, lines of business, and topics |
| `create_initiative`, `update_initiative` | `initiatives:write` — optional `metric_ids` (max 3), narrative fields, `business_challenge` / `business_impact` (1–5), `team`, `lines_of_business`, and `topics`. Responses echo those fields. Priority is not stored. |

There is **no** `list_metric_notes`, certify, merge, or unmerge tool. Extra names, business owner and steward have no tool of their own: set them with `update_metric` (`add_alias`, `business_owner`, `steward_email`).

## Artifact kinds vs report filters

When **writing**, use product kinds: `dashboard`, `report`, `model`, `custom`.

When **filtering reads**, `list_metric_reports` `asset_types` uses storage enums. If unsure, omit the filter.

## App-only (send the user there)

Certify / send for review / apply plan, merge / unmerge / suppress, removing an extra name (alias), Lineage tab, Recommendations, Sources import, Publish, unlink labels/edges/assets, extra taxonomy, bulk edit, export. Adding an extra name and setting the business owner or steward work over MCP with `update_metric`.
