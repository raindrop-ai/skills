# Raindrop MCP Tools Reference

## Contents

- [Projects](#projects)
- [RQL](#rql)
- [Events](#events)
- [Costs](#costs)
- [Conversations](#conversations)
- [Users](#users)
- [Dashboards](#dashboards)
- [Datasets](#datasets)
- [Signals](#signals)
- [Signal authoring (MCP_SIGNAL)](#signal-authoring-mcp_signal)
- [Existing signal refinement](#existing-signal-refinement)
- [Traces](#traces)
- [Issues](#issues)
- [Stumbles](#stumbles)
- [Triage delegation](#triage-delegation)
- [Docs & Feedback](#docs--feedback)

Auth: org API key or OAuth 2.1 token (via PropelAuth introspection).

**Time ranges:** Most time-scoped read tools use a `period` string parameter (e.g. `"1h"`, `"24h"`, `"7d"`, `"30d"`). `raindrop_run_rql` accepts `time_range: {from, to}` for event and trace queries, with a maximum seven-day window and a default of the latest seven days. SQL predicates can narrow this window but cannot widen or move it. Keep raw-text searches within 24 hours with a selective predicate. User and conversation rollups represent lifetime or whole-conversation totals.

`query_cost` requires explicit `from` and `to` ISO timestamps, with a maximum window of 31 days (7 days for hourly trends).

Dashboard previews require an explicit `time_range: {from, to}` with ISO timestamps spanning at most seven days. Saved dashboards use their own time settings.

**Pagination:** List tools use `cursor` (not `offset`) for pagination. `raindrop_run_rql` uses `LIMIT` and has no cursor.

**Links:** Events, conversations (and each turn returned by `raindrop_get_conversation`), issues, signals, stumbles, and datasets include a `url` that opens the item in the Raindrop app. Use it as-is when linking; don't build app URLs. Rows from `raindrop_list_conversations` and metric signals have no `url`.

**Projects:** Most read tools accept an optional `project` parameter that scopes the call to a single [project](https://raindrop.ai/docs/platform/projects). Omitting `project` (or passing `"default"`) reads from the org's built-in **Production** project on aggregate/list tools. **Required on investigation-tier tools:** `raindrop_get_conversation`, `raindrop_list_events`, `raindrop_get_event`, and `raindrop_get_trace` — use a project slug provided by the user or already resolved in the current organization. Call `raindrop_list_projects` only when the slug is unknown; ask the user if several projects fit. Multi-project orgs pass a project slug to target one project at a time; reads are isolated per project. An unknown or archived slug is rejected.

**All-projects reads:** Pass `*` as `project` on the org-capable read tools — `raindrop_list_events`, `raindrop_search_events`, `raindrop_get_event_count`, `raindrop_get_event_timeseries`, `raindrop_get_event_facets`, `raindrop_list_conversations`, and `raindrop_list_users` — to read across all active projects; rows carry a `project_id`. Single-row lookups (`raindrop_get_event`, `raindrop_get_conversation`, `raindrop_get_trace`, signals, issues, stumbles, dashboard) still require a concrete project (not `*`).

---

## RQL

### `raindrop_skills`
Load the workflow guide before calling its tools, even when the right tool seems obvious. Read it before making the next tool call. Reuse a guide already in context. 'explore': direct investigation, record reads, search, counts, trends, and facets. 'rql': SQL analytics with run_rql, including rates, grouped distinct counts, and exact historical windows. A workflow answered entirely with run_rql needs only this guide. 'rql_reference': additional tables, fields, and functions; load it only when the rql guide lacks what the query needs. 'dashboards': create or edit a saved dashboard directly. 'signals': create or refine a signal when the user requests a change. 'triage': delegate to the hosted Raindrop agent only at the user's explicit request, or continue an existing Triage conversation. Investigate directly with explore otherwise. Omit topic to list available guides.

| Parameter | Type | Description |
|-----------|------|-------------|
| `topic` | string | Optional guide name; omit to list available guides |

### `raindrop_run_rql` (`run_rql` on the server)
Run one read-only Raindrop Query Language (RQL) SELECT, a SQL dialect documented at https://raindrop.ai/docs/mcp/rql-reference, over one project's events, traces, users, or conversations. Use for rates, multi-field breakdowns, grouped distinct counts, ranked time buckets, or exact historical event/trace windows that period-based tools cannot express. For a simple recent count, trend, or top values, use get_event_count, get_event_timeseries, or get_event_facets. Load raindrop_skills topic rql before writing SQL. Raw events and traces require a time_range of at most 7 days; it defaults to the last 7 days. RQL supports identity IN subqueries, but no FROM subqueries, joins, unions, or window functions. Results are redacted and limited to 100 rows by default, at most 1000; a limited result is not a population total. An org runs at most 8 queries at once.

| Parameter | Type | Description |
|-----------|------|-------------|
| `org` | string | Optional organization selection |
| `project` | string | **Required.** One concrete project slug; `*` is not supported |
| `query` | string | Required RQL `SELECT`, 1–20,000 characters |
| `time_range` | object | Optional `{from, to}` ISO timestamps (inclusive start, exclusive end), at most seven days; defaults to the latest seven days for events and traces |

Count events with `uniqExact(event_id)` and spans with `uniqExact(tuple(trace_id, span_id))`. MCP enforces a maximum seven-day window for events and traces. Pass `time_range: {from, to}` for historical or narrower windows; omission selects the latest seven days. Choose 24 hours when the user gives no timeframe. SQL predicates can narrow that window but cannot widen or move it. Query successive windows for longer investigations and reuse the same explicit window while paging. The window does not apply to lifetime user or conversation rollups. Keep raw-text and serialized-payload searches within 24 hours with a selective predicate. MCP uses the same RQL compiler as Triage. A `LIMIT` caps returned rows, not scan cost. The default is 100 rows; the explicit maximum is 1,000.

Results include `columns`, `data`, `rowCount`, limit and truncation flags, `statistics`, the enforced `timeRange` for events and traces, default-window information, and supported `reference_targets`. `rowCount` counts SQL result rows before response-size clipping. It excludes rows and groups removed by SQL LIMIT. Check `truncated` and the returned data length against `rowCount`; reaching the effective limit does not prove completeness. For a distribution of per-entity counts, group by identity and compute locally only when every group is present. Verify the group count with a distinct-identity aggregate if the result reaches its limit; otherwise use a supported identity subquery or report the limitation. RQL supports no FROM subqueries, joins, unions, or window functions. Report the requested time range and material limits in the requested output format. Errors carry a message and source span for correction. Do not retry an unchanged timeout or silently narrow the requested population. Content is redacted. Organizations with zero data retention enabled or unverified cannot run this tool.

---

## Projects

### `raindrop_list_projects` (`list_projects` on the server)
Discover project slugs in an organization when the project is unknown. Reuse a slug supplied by the user or already resolved in this organization. If several projects fit, ask the user to choose. Pass the returned 'project' value to any read tool's 'project' parameter to scope the call to that project. The 'is_default' field marks the project used when 'project' is omitted. Provide 'org' to list projects for a specific organization; omit it to use your default.

| Parameter | Type | Description |
|-----------|------|-------------|
| `org` | string | Optional organization reference; omission selects the default organization |

---

## Events

### `raindrop_list_events`
Paginated event list with optional filters. Each row is a full event: untruncated input/output, model, signals, feature flags, properties, and a `tools` map (`{ count, total_duration_ms?, error_count? }`).

Without `convo_id`: newest first, default `period: "30d"`. With `convo_id`: oldest first, no time window — page via `meta.cursor` until `has_more` is false. Use this after `raindrop_get_conversation` instead of calling `raindrop_get_event` per turn.

| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | int (1–100) | Max results (default: 25) |
| `cursor` | string | Pagination cursor from previous response |
| `user_id` | string | Filter by user |
| `convo_id` | string | Conversation ID — full untruncated turns, oldest first; page via `meta.cursor` |
| `event_name` | string | Filter by event name |
| `signal_id` | string | Filter by signal ID |
| `model` | string | Filter by AI model name |
| `feature_flags` | array | Filter by feature flag key/value pairs |
| `properties` | array | Filter by event properties, e.g. `[{ key: 'status', op: 'eq', value: 'error' }]` |
| `user_traits` | array | Filter by user trait key/value pairs |
| `include_system_prompt` | boolean | Truncated prompt snapshot (default: `false`). With `convo_id`: one top-level snapshot + `system_prompt_snapshot_turn_id`; without: per-row snapshots |
| `period` | string | How far back to look (default: `"30d"`). **Ignored when `convo_id` is set.** |
| `project` | string | **Required.** Reuse a project slug supplied by the user or resolved in this organization; discover it only when unknown, or `*` for org-wide read |

### `raindrop_get_event`
Single event by ID. Returns full input, output, properties, and matched signals, plus per-event enrichment: `user_traits` and a truncated `system_prompt_snapshot`. Use for one specific turn; to read all turns of a conversation use `raindrop_list_events` with `convo_id`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `event_id` | string | Required |
| `project` | string | **Required.** Reuse a project slug supplied by the user or resolved in this organization; discover it only when unknown |

### `raindrop_search_events`
Search events by text, regex, or semantic similarity. Use `mode: "semantic"` to find events matching a natural language description — this is the primary tool for pattern discovery.

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Search query |
| `mode` | `"text"` \| `"semantic"` \| `"regex"` | Search mode (default: `"text"`) |
| `limit` | int (1–100) | Max results (default: 25) |
| `cursor` | string | Pagination cursor |
| `user_id` | string | Filter by user |
| `event_name` | string | Filter by event name |
| `period` | string | How far back to search (default: `"24h"`) |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project, or pass `*` to read across all the org's active projects |

### `raindrop_get_event_count` (`get_event_count` on the server)
Count events matching filters over a recent period, such as the last 24h. Use for a single total without fetching event rows. For an exact historical from/to window, a rate, or grouped distinct counts, use run_rql.

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | string | Filter by user |
| `convo_id` | string | Filter by conversation |
| `event_name` | string | Filter by event name |
| `signal_id` | string | Filter by signal |
| `model` | string | Optional exact model name |
| `feature_flags` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `properties` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `user_traits` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `org` | string | Optional organization reference; omission selects the default organization |
| `period` | string | How far back to count (default: `"24h"`) |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project, or pass `*` to read across all the org's active projects |

### `raindrop_get_event_timeseries` (`get_event_timeseries` on the server)
Get event counts over a recent period, bucketed by the specified interval. Use for a volume trend; use run_rql for an exact historical from/to window, rates, or ranked time buckets. Ensure the period is larger than the interval (e.g. use '7d' or wider for weekly buckets, '30d' for monthly).

| Parameter | Type | Description |
|-----------|------|-------------|
| `interval` | `"minute"` \| `"hour"` \| `"day"` \| `"week"` \| `"month"` | Bucket size (default: `"day"`) |
| `user_id` | string | Filter by user |
| `event_name` | string | Filter by event name |
| `signal_id` | string | Filter by signal |
| `model` | string | Optional exact model name |
| `feature_flags` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `properties` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `user_traits` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `org` | string | Optional organization reference; omission selects the default organization |
| `period` | string | Time range (default: `"7d"`) |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project, or pass `*` to read across all the org's active projects |

### `raindrop_get_event_facets` (`get_event_facets` on the server)
Get the top values of one event field with counts over a recent period. Use to discover event names, users, models, or triggered signal IDs. Top values are not a complete population. Use run_rql for multiple grouping fields, distinct counts per group, or an exact historical from/to window. Use list_signals for signal names, groups, sentiment, and activity counts.

| Parameter | Type | Description |
|-----------|------|-------------|
| `field` | `"event_name"` \| `"user_id"` \| `"signal_id"` \| `"ai_model"` | Field to facet |
| `limit` | int (1–100) | Top N values (default: 20) |
| `user_id` | string | Filter by user |
| `event_name` | string | Filter by event name |
| `signal_id` | string | Filter by signal |
| `model` | string | Optional exact model name |
| `feature_flags` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `properties` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `user_traits` | array | Optional `{key, op, value}` filters; `op` is `eq` or `neq` |
| `org` | string | Optional organization reference; omission selects the default organization |
| `period` | string | How far back to look (default: `"24h"`) |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project, or pass `*` to read across all the org's active projects |

---

## Costs

### `raindrop_query_cost` (`query_cost` on the server)

Analyze project-scoped LLM spend and token usage, using provider/gateway-reported costs plus catalog-priced usage.

| Operation | Result |
|-----------|--------|
| `summary` | Total spend, tokens, and pricing coverage for the window |
| `breakdown` | Cost by `model` or `provider`, ranked by total cost descending |
| `timeseries` | Chronological `hour` or `day` trend |
| `events` | Recent associated events with spend, newest first; paginate with `next_cursor` until null |

| Parameter | Type | Description |
|-----------|------|-------------|
| `operation` | `"summary"` \| `"breakdown"` \| `"timeseries"` \| `"events"` | Required |
| `from` | ISO datetime | Required; inclusive start |
| `to` | ISO datetime | Required; exclusive end, after `from`, at most 31 days later |
| `filters` | object | Optional exact `model` and/or `provider` string arrays (max 50 values per array, 500 characters per value); unsupported for timeseries |
| `group_by` | `"model"` \| `"provider"` | Required for breakdown |
| `interval` | `"hour"` \| `"day"` | Required for timeseries; hourly windows are limited to 7 days |
| `limit` | int (1–100) | Default 20; max 50 for breakdown and 100 for events |
| `cursor` | string | Event pagination cursor from `next_cursor`; keep the project, window, and filters unchanged |
| `org` | string | Optional organization selector; must be authorized |
| `project` | string | Project slug; omit for the default project. `*` is unsupported |

Results include `cost_basis: "reported_plus_catalog"`, a cost note, and `quality` with pricing coverage and caveats. Check `unpriced_model_calls` and `pricing_coverage_ratio` before quoting a total: missing usage or catalog coverage makes `total_cost_usd` incomplete, and an entirely unpriced total is null. Cache usage ratios are only meaningful when cache reporting is complete. Event results omit calls not associated with an event; summary quality reports those calls.

Cost attribution by user, conversation, or function is unsupported. Use `get_event` or `get_trace` after selecting a cost event to investigate it. Events are ordered by recency, not spend.

Example:

```json
{
  "operation": "breakdown",
  "group_by": "model",
  "from": "2026-07-01T00:00:00.000Z",
  "to": "2026-07-08T00:00:00.000Z",
  "project": "default"
}
```

---

## Conversations

**Three-tier read model:** `raindrop_get_conversation` (wide, truncated turns) → `raindrop_list_events` with `convo_id` (middle, full I/O) → `raindrop_get_event` / `raindrop_get_trace` (single-turn enrichment / forensics). All three require `project`.

### `raindrop_list_conversations`
Paginated conversation list. Sorted by most recent message first.

| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | int (1–100) | Max results (default: 25) |
| `cursor` | string | Pagination cursor |
| `user_id` | string | Filter by user |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project, or pass `*` to read across all the org's active projects |

### `raindrop_get_conversation`
Conversation overview: metadata plus slim chronological turns (event `id`, `event_name`, `timestamp`, truncated I/O, tool-call counts). Start here, then go deeper with `raindrop_list_events` (`convo_id`) for full turns or `raindrop_get_trace` on a turn's `id`. No system prompt here — use `raindrop_get_trace` with `span_type: "SYSTEM_PROMPT"`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `conversation_id` | string | Required |
| `event_limit` | int (1–100) | Max turns to include (default: 50) |
| `cursor` | string | Pagination cursor from a previous response's `page_info.next_cursor` |
| `project` | string | **Required.** Reuse a project slug supplied by the user or resolved in this organization; discover it only when unknown |

Returns `page_info` (`total_messages`, `returned`, `has_more`, `next_cursor`) for paging through long conversations.

---

## Users

### `raindrop_list_users`
Paginated user list.

| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | int (1–100) | Max results (default: 25) |
| `cursor` | string | Pagination cursor |
| `user_id` | string | Filter to a specific user ID |
| `order_by` | `"last_seen"` \| `"first_seen"` | Sort field (default: `"last_seen"`) |
| `order_direction` | `"asc"` \| `"desc"` | Sort direction (default: `"desc"`) |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project, or pass `*` to read across all the org's active projects |

### `raindrop_get_user`
Single user with traits, first/last seen timestamps, and event count.

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | string | Required |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

---

## Dashboards

Load `raindrop_skills` with `topic: "dashboards"` before authoring. Use `topic: "rql"` or `"rql_reference"` for query syntax. All tools accept optional `org` to select an accessible organization. API keys and OAuth can create and edit organization-shared dashboards without a separate dashboard write scope; private dashboards remain accessible only to their signed-in owner. Authoring tools save immediately. Refresh cached tool inventories after the overview rename.

### `raindrop_list_dashboards` (`list_dashboards` on the server)
List Raindrop dashboards the viewer can see (own plus org-visible), including the built-in Usage board (id default-usage). Omit project to list across every project and all-projects boards. Pass project to list that project only; reuse a known project slug or call list_projects when it is unknown. Without dashboard_id or name, the catalog is titles and JSON for the model: id, title, visibility, updated_at, url, project_id, panel_count, and panels as title, kind, and visualization. project_id is null for all-projects boards. No query text and no numbers. The interactive app renders only for a named-board snapshot: pass dashboard_id or name for headline values in the current window. Snapshots apply saved dashboard-wide filters and return them with the board; each query reports skippedDashboardFilters for unsupported kinds. dashboard_id wins if both are set. Name is a case-insensitive exact title. If a board the user names is missing, tell them private boards (not shared with the org) only appear for their owner. Load raindrop_skills topic dashboards to create or edit a dashboard. Read its full definition with get_dashboard before editing. API keys can create and edit org-shared dashboards.

| Parameter | Type | Description |
| --- | --- | --- |
| `org` | string | Optional organization selection. |
| `project` | string | Optional project selection. Omit to list across projects. |
| `dashboard_id` | string | Optional saved dashboard UUID or `default-usage`. |
| `name` | string | Optional case-insensitive exact title. |
| `period` | string | Optional snapshot range: `1h`, `6h`, `24h`, `3D`, `7D`, or `30D`. Defaults to the saved range. |

### `raindrop_get_dashboard`

Read a saved dashboard before editing. Returns `{data: ...}` containing `dashboard_id`, `project_id`, title, description, visibility, revision, `time_settings`, saved `filters`, panels as `{id, panel}` in layout order, and a scoped URL. The built-in Usage board is available through `list_dashboards` and cannot be edited.

| Parameter | Type | Description |
| --- | --- | --- |
| `org` | string | Optional organization selection. |
| `project` | string | Required concrete project; `*` is unsupported. |
| `dashboard_id` | string | Saved dashboard UUID. Supply this or `name`; ID wins when both are set. |
| `name` | string | Case-insensitive exact title. Ambiguous titles require selection by ID. |

### `raindrop_preview_dashboard_panel_query`

Validate and execute one exact panel query with dashboard time-range semantics. Preview does not apply dashboard-wide filters. Omit timestamp and end_timestamp filters from `WHERE` and `HAVING`; the dashboard supplies them. Match visualization fields to query output aliases. Count events with `uniqExact(event_id)` and spans with `uniqExact(tuple(trace_id, span_id))`.

| Parameter | Type | Description |
| --- | --- | --- |
| `org` | string | Optional organization selection. |
| `project` | string | Required concrete project owning the dashboard. |
| `query` | string | Required final RQL query, 1–20,000 characters. |
| `time_range` | object | Required `{from, to}` ISO timestamps, positive duration of at most seven days. |

Raw-text filters require at most 24 hours and a selective predicate. For longer saved ranges, preview a bounded subset and disclose it. Results include bounded rows, columns, query statistics, and preview metadata. They validate the query and do not establish the full dashboard's values or cost. Retention restrictions, redaction, query capacity controls, timeouts, and result limits apply. Narrow or simplify a timed-out query before retrying.

### `raindrop_annotate_dashboard` (`annotate_dashboard` on the server)

Leave a note at a moment on a dashboard, or on every dashboard of the project when `dashboard_id` is omitted. Notes appear as markers on applicable time-series panels, including shared links. API keys and OAuth can write notes without a separate dashboard write scope. Read the board's existing `notes` from a named `list_dashboards` snapshot or `get_dashboard` before investigating.

| Parameter | Type | Description |
| --- | --- | --- |
| `org` | string | Optional organization selection. |
| `project` | string | Required concrete project; `*` is unsupported. |
| `dashboard_id` | string | Optional saved dashboard UUID. Omit for a project-wide note. |
| `panel_id` | string | Optional panel ID from the dashboard. Requires `dashboard_id`. |
| `at` | string | Required ISO timestamp when the change began, not when it was noticed. |
| `until` | string | Optional ISO timestamp ending a span, such as a rollout. Omit for a single moment. |
| `body` | string | Required note, 1–2,000 characters. Use one or two plain sentences with the numbers and cause. |
| `url` | string | Optional HTTP(S) marker link, at most 2,048 characters. Defaults to the first evidence link. |
| `evidence` | array | Required 1–10 objects with `kind` (1–40 characters), `label` (1–200 characters), and `url` (HTTP(S), at most 2,048 characters). |

Write one note per supported finding, not one per commit. Investigate before recording a cause; if evidence is inconclusive, answer without writing a note. The tool saves immediately and is not idempotent, so check the board's notes before retrying an uncertain write. The result contains `success`, `annotation_id`, `dashboard_id` (null for a project note), `project_id`, `at`, and a scoped `url`.

### `raindrop_create_dashboard`

Save a new organization-shared dashboard. The server assigns panel IDs and layout. Creation is not idempotent: after an uncertain response, check the catalog before retrying.

| Parameter | Type | Description |
| --- | --- | --- |
| `org` | string | Optional organization selection. |
| `project` | string | Required concrete owning project. |
| `title` | string | Required dashboard title. |
| `description` | string or null | Optional description. |
| `time_settings` | object | Optional dashboard range and refresh settings; defaults to the last seven days with refresh off. |
| `panels` | array | Required complete panels in display order. Query panels include `kind: "query"`, title, query, and visualization; text panels include `kind: "text"`, title, and body. |

Preview each exact query before saving. The result contains `success`, `ui_type: "dashboard_created"`, `dashboard_id`, `project_id`, title, revision, `panel_ids`, and URL.

### `raindrop_edit_dashboard`

Apply actions to an existing dashboard and save them atomically. Read `get_dashboard` first. Query updates include the complete query and visualization together; preview every new or changed query.

| Parameter | Type | Description |
| --- | --- | --- |
| `org` | string | Optional organization selection. |
| `project` | string | Required concrete owning project. |
| `dashboard_id` | string | Required saved dashboard UUID. |
| `expected_revision` | integer | Required revision from the latest definition read. |
| `summary` | string | Required short summary of the change. |
| `actions` | array | Required ordered edit actions. |

Supported actions are `add_panel`, `update_query_panel`, `update_text_panel`, `duplicate_panel`, `remove_panel`, `set_panel_size`, `tidy_layout`, `update_dashboard_details`, `set_filters`, and `set_time_settings`. Target existing panels by their returned `panel_id`. For size changes use `compact`, `standard`, `wide`, or `full`; never supply grid coordinates.

Use `set_filters` for whole-dashboard defaults. Its `filters` array replaces the complete saved list, so preserve filters the user did not ask to remove; `[]` clears all filters. For example, `{"action":"set_filters","filters":[{"kind":"userId","values":["example-user"]}]}` scopes supported panels to that user without changing their queries. Defaults persist for everyone opening the dashboard. Combine filters and panels in the same edit, or use only `set_filters` for a filter-only request; no query preview is needed when queries stay unchanged. For a new dashboard, create it first, then set filters using the returned revision. Filter kinds include properties, user traits, feature flags, signals, event names, conversation IDs, user IDs, models, tool names/counts, error counts, and error status. Discover uncertain keys and values before saving.

Line and bar visualizations accept `seriesColors`, a map of legend labels to six-digit hex values. Only set it when the user names colors; otherwise use `palette`. Labels use readable field names without a group, the group alone with one numeric field, and `<group> · <field>` with several. Overlay groups start with the query name or ref and append the series-field value when present. Matching ignores case and treats underscores as spaces.

On a revision conflict, reload and rebuild the actions. Do not just change `expected_revision`. Validation failures save nothing. The result contains `success`, `ui_type: "dashboard_edit_proposal"`, `dashboard_id`, `project_id`, summary, revision, `affected_panel_ids`, and URL. When actions include `set_filters`, the result also returns the saved `filters`, including `[]` when cleared. Otherwise it omits that field. Despite that response label, the edit is already saved.

---

## Datasets

Datasets are versioned tables that can hold custom rows, saved events, traces, and labels. All tools accept optional `org` and `project`. Dataset writes need an OAuth connection with `write` (older write grants still work) or a personal API key. Load `raindrop_skills` with `topic: "datasets"` for worked examples.

### `raindrop_list_datasets`

List datasets with their IDs, slugs, column roles, row counts, and current versions. Pass `dataset_id` to read one page of rows, or use `read_dataset` for filtering or version selection.

| Parameter | Type | Description |
| --- | --- | --- |
| `dataset_id` | string | Optional dataset ID or slug to inspect |
| `limit` | number | Max rows to return, 1–100 (default 50) |
| `cursor` | string | Pagination cursor from a previous response |

### `raindrop_read_dataset`

Read rows from the current ready version or a specific older version. Returns `dataset`, `rows`, `next_cursor`, and a dataset `url` when available. Each row has `id`, `values`, and `tags`. Trace cells are summarized unless you request rows by ID.

| Parameter | Type | Description |
| --- | --- | --- |
| `dataset` | string | Required dataset slug from `list_datasets` |
| `version_id` | string | Optional ready version ID |
| `row_ids` | array | Optional 1–100 row IDs; returns full trace cells for those rows |
| `where` | object | Optional exact-match filters: `values` maps column names to scalar values or null; `tags` is an array of strings |
| `columns` | array | Optional column names to include |
| `limit` | integer | Max rows to return, 1–100 (default 50) |
| `cursor` | string | Pass `next_cursor` exactly as returned to keep paging through the same version |

### `raindrop_upload_dataset`

Create a dataset by slug or write a batch of rows to an existing dataset. Give rows stable IDs if you may retry; omitting an ID generates one. Except in `merge` mode, each row must supply every dataset column. A validation failure reports the bad rows and saves nothing.

| Parameter | Type | Description |
| --- | --- | --- |
| `dataset` | string | Required slug, at most 64 characters; lowercase letters and digits separated by single dashes |
| `name` | string | Optional display name for a new dataset, 1–200 characters |
| `description` | string | Optional description for a new dataset, up to 2,000 characters |
| `column_roles` | object | Optional map from column names to roles. Use at most one `input`; mark an expected `output` with `is_reference: true`. A `label` needs a type: `boolean`, `score` (1–5), `number`, or `preference`. Untagged columns are metadata. |
| `rows` | array | Optional batch of up to 1,000 rows, each `{id?, values, tags?}`. `values` maps column names to cell values. |
| `mode` | string | `upsert` (default) writes whole rows and keeps unlisted rows. `replace` drops unlisted rows. `merge` changes only supplied cells and tags. |
| `issue` | string | Optional issue UUID to link to the dataset |
| `expected_version_id` | string | Optional version ID to reject a write based on stale data |

Row writes return a `version_id` and `status`. A new version can be `pending` while Raindrop applies it. Read that version with `read_dataset` once it is ready. If the write reports a version conflict, read the current version and rebuild the change before retrying.

### `raindrop_update_dataset_rows`

Patch cells or tags on existing rows. Omitted cells and tags stay unchanged. Use `null` to clear a cell and `tags: []` to clear tags. Returns the version ID and status.

| Parameter | Type | Description |
| --- | --- | --- |
| `dataset` | string | Required dataset slug |
| `rows` | array | Required 1–1,000 patches, each `{id, values?, tags?}` |
| `expected_version_id` | string | Optional version ID to reject a write based on stale data |

### `raindrop_delete_dataset_rows`

Remove rows in a new version. Older versions still contain those rows. Returns the version ID and status.

| Parameter | Type | Description |
| --- | --- | --- |
| `dataset` | string | Required dataset slug |
| `row_ids` | array | Required 1–1,000 row IDs to remove |
| `expected_version_id` | string | Optional version ID to reject a write based on stale data |

### `raindrop_delete_dataset`

Permanently delete whole datasets, including all versions, rows, and saved event copies. Returns the deleted slugs in `deleted`. To remove individual rows without erasing history, use `delete_dataset_rows` instead.

| Parameter | Type | Description |
| --- | --- | --- |
| `datasets` | array | Required 1–50 dataset slugs to delete |

### `raindrop_create_dataset`

Create a shared dataset. Not idempotent: after an uncertain response, check `list_datasets` before retrying.

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | string | Required dataset name, 1–100 characters |
| `description` | string | Optional description, up to 500 characters |

### `raindrop_update_dataset`

Rename a dataset or change its description. Omit a field to keep its current value; pass `description: null` to clear it. Pass at least one of `name` or `description`. Returns `{data: ...}` with the updated dataset.

| Parameter | Type | Description |
| --- | --- | --- |
| `dataset_id` | string | Required dataset UUID |
| `name` | string | Optional new name, 1–100 characters |
| `description` | string or null | Optional new description, up to 500 characters; `null` clears it |

### `raindrop_update_dataset_members`

Add or remove events and whole traces in bulk. Additions snapshot the current artifact into the dataset. Duplicate adds and missing removes are safe no-ops.

| Parameter | Type | Description |
| --- | --- | --- |
| `dataset_id` | string | Required dataset UUID |
| `operation` | string | Required: `add` or `remove` |
| `items` | array | Required, 1–25 items: `{artifact_kind: "event", event_id}` or `{artifact_kind: "trace", trace_id}` |

### `raindrop_annotate_items`

Set the label shown on saved events, traces, or custom rows. Calling it again replaces the item's current label.

| Parameter | Type | Description |
| --- | --- | --- |
| `dataset_id` | string | Required dataset UUID |
| `annotations` | array | Required, 1–100 entries of `{target, value}`. `target` is `{target_kind: "event", event_id}`, `{target_kind: "trace", trace_id}`, or `{target_kind: "custom", row_id}`. `value` is `{label, color}` with a 1–100 character label and color `green`, `red`, `blue`, `orange`, `purple`, or `gray` |

---

## Signals

### `raindrop_get_application_overview`
Snapshot of your application: event/user/conversation counts with period-over-period trends, recent AI-discovered issues, and top active signals. Use this for an application overview. This tool was renamed from `raindrop_get_dashboard`; that name now reads a saved dashboard definition.

| Parameter | Type | Description |
|-----------|------|-------------|
| `period` | string | Time window (default: `"24h"`) |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

### `raindrop_list_signals`
All signals for your organization (topics, regex, instrumented, metrics). Sorted by most recently created.

| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | int (1–100) | Max results (default: 25) |
| `cursor` | string | Pagination cursor |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

### `raindrop_get_signal`
Signal metadata + occurrence count + timeseries trend in a single call. Use to understand a signal's scope and trajectory before diving into events.

| Parameter | Type | Description |
|-----------|------|-------------|
| `signal_id` | string | Required |
| `period` | string | Time window for counts and timeseries (default: `"24h"`) |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

Returns: signal definition, `occurrence_count`, and a `timeseries` array (hourly for periods ≤24h, daily otherwise).

### `raindrop_list_signal_groups`
Signal groups for your organization. Groups are collections of related signals (e.g. "errors", "performance").

| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | int (1–100) | Max results (default: 25) |
| `cursor` | string | Pagination cursor |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

### `raindrop_get_signal_group`
Single signal group with its member signals.

| Parameter | Type | Description |
|-----------|------|-------------|
| `group_id` | string | Required |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

### Signal creation

| Tool | Purpose |
|------|---------|
| `raindrop_skills` | Call first with `topic: "signals"` to load the workflow. |
| `raindrop_create_signal` | Author, test, and install a new signal in the background. Returns `status: "creating"` and a `session_id` when started. |
| `raindrop_get_signal_creation_status` | Read creation status once when the user asks for an update, using that `session_id` and the same required `project`; `org` is optional. |

`raindrop_create_signal` requires `intent` and a specific `project`; `org` is
optional. `positive_event_ids` and `negative_event_ids` default to empty arrays
and accept up to 25 IDs each. Examples must be events from the selected project
in the last 30 days. Positive IDs should match, negative IDs should not match,
and an event cannot appear in both lists. OAuth callers need `write:signals`;
API-key callers can also create signals.

Use one RQL query to read up to 100 events from the selected project over the
last 24 hours. Use those events to understand the requested signal, clarify
scope, and create it.

Before creating, establish what counts, what is excluded, and whether to judge
the current turn or the conversation. Broad labels such as "hallucinations" or
"bad responses" need one or two focused questions when matching boundaries
remain unclear. Wait for the answers; do not choose an unstated boundary.
Preserve explicit scope rules and exclusions; ask before changing them or adding
an exception. Reuse information already supplied. If an example
remains ambiguous, ask before creating. Use an inspected event when
available: "Should this event count because the user is still frustrated, or
should it be excluded because the assistant resolved the problem?" Include
the clarified boundary in `intent` and use the answer to seed that event as
positive or negative. Leave uncertain examples unlabeled. Without an event,
ask about the ambiguous behavior using the agent context; no example is required.

Keep `intent` close to the user's detection goal, adding only scope clarifications
they supplied. Do not expand agent context or examples into extra rules, a case
list, or implementation instructions. Put inspected examples in the seed lists.

Reuse other clear examples already inspected in the current conversation.
Do not invent IDs or infer labels from aggregate counts or SQL summaries.
Both lists may be empty. Once the scope is clear, no extra search or labeling
round is required before creation.

Call once after the user requests creation. Acknowledge that it started,
retain the returned `session_id`, and return to the conversation. Raindrop
finishes in the background. Do not wait, sleep, or poll.

Only when the user asks for an update, call `raindrop_get_signal_creation_status`
once with that ID and the same project. Report the result in `data` and return.
Explain `phase`: preparing, scanning, reviewing, installing, or terminal.
Scan totals apply to the current classifier revision and reset after refinement;
a zero total does not mean earlier revisions scanned no events.
`scan.scanned_total` counts events in completed batches, and `scan.matched_total`
counts confirmed examples. Optional `progress` describes the current batch,
including its activity and provisional matches. Do not report provisional matches
as confirmed or invent a completion percentage. If `status` is `creating`, do not
wait or repeat the check. Only `created` confirms installation and includes
`signal_id`. Report
`failed` or `cancelled` without automatically retrying creation. If `data` is
null, the session could not be found in that project. No review app or follow-up
call is required.

### Existing signal refinement

| Tool | Purpose |
|------|---------|
| `raindrop_refine_signal` | Refine an existing accepted user JavaScript signal, usually using false positives found during a signal investigation. Also accepts direct feedback through event labels or a comment. Automatically applies the resulting definition to the same signal; returns `status: "refining"` when started. |

`raindrop_refine_signal` requires `signal_id` (UUID) and `project`. `org` is
optional. `positive_event_ids` and `negative_event_ids` default to empty arrays
and accept at most 500 event IDs each. `comment` defaults to an empty string
and accepts at most 4,000 characters. Provide at least one event ID or a
nonblank comment; event IDs must belong to the selected project. OAuth callers
need `write:signals`; API-key callers can also use this write tool.

Use `negative_event_ids` for the false positives already identified. Add a
`comment` when it helps explain the desired change. Positive examples are optional; do
not gather them just to satisfy a refinement step. Reuse known scope and
events, and accept direct refinement requests without requiring discovery.

A successful call returns `signal_id` and `status: "refining"`. Call once,
acknowledge that refinement has started, and continue with the user's other
work. Raindrop completes and applies the refinement automatically in the
background.

This uses the same headless refinement flow as the Signals page. No polling or
follow-up call is needed.

---

## Traces

### `raindrop_get_trace`
OpenTelemetry trace spans for an event or trace ID. Returns the full span tree: LLM calls, tool calls, and internal spans. **Required:** `project`.

Provide `event_id` or `trace_id` — if both are provided, `event_id` takes precedence.

Pass `span_type: "SYSTEM_PROMPT"` to get the full untruncated system prompt for an event as a single synthetic span.

Oversized responses come back with span payloads truncated inline and a `note` — call again with `span_id` (or `span_type` / `status`) to read one payload in full.

For a suspicious tool call, re-fetch its `span_id` with `include_context: true` to compare the
call's input/output with the model decision before it and the answer afterward. This adds up
to eight ancestors and the nearest preceding/following model generations in the closest
parent branch with a neighbor. Context comes from the anchor's trace in the same project,
including other events in that trace. It is returned alongside the anchor in chronological
`data`, with IDs identifying the relationships in `context`. These are temporal neighbors,
not proof of causation. Existing `span_type`, `status`, and `limit` apply to the anchor lookup;
extra context is not filtered by them.

```json
{"project":"support","event_id":"<event-id>","span_id":"<refund-span-id>","include_context":true}
```

Discovery is bounded to 24 hours before/after the anchor's start and 2,000 spans. Check
`context.incomplete`, `scan_limit_reached`, `ancestor_limit_reached`, and the returned
`window_start_ns` / `window_end_ns`. Missing parent records or capped reads can leave context
incomplete. A null neighbor means none was found within those bounds, not that no model call
occurred. If the scan cap is exceeded, only the anchor is returned; use ordinary `get_trace`
with `cursor` to inspect the trace. To re-read a truncated payload, use its `span_id` without
`include_context`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `event_id` | string | Event ID to get traces for |
| `trace_id` | string | OpenTelemetry trace ID to look up directly |
| `span_id` | string | Return this span; optionally add related spans with `include_context` |
| `include_context` | boolean | With `span_id`, include ancestors and nearby model generations in the same branch. Default false. Cannot combine with `cursor` or `SYSTEM_PROMPT`. |
| `span_type` | `"INTERNAL"` \| `"LLM_GENERATION"` \| `"LLM_GENERATION_STREAM"` \| `"TOOL_CALL"` \| `"SYSTEM_PROMPT"` | Filter to a specific span type; `"SYSTEM_PROMPT"` returns the full system prompt |
| `status` | `"UNSET"` \| `"OK"` \| `"ERROR"` | Filter by span status — use `"ERROR"` to find failures |
| `limit` | int (1–200) | Max spans to return (default: 50) |
| `project` | string | **Required.** Reuse a project slug supplied by the user or resolved in this organization; discover it only when unknown |

---

## Issues

### `raindrop_list_issues`
AI-discovered investigation reports for **broad shifts in your event distribution** (a tool's error rate climbing, a model overrepresented in failures, a topic spiking). Automatically generated when Raindrop detects a distribution change worth investigating. This catalog does **not** include one-off [Stumbles](#stumbles) — pair it with `raindrop_search_stumbles` for a complete "what's going wrong?" picture.

> Note: requires the `new_issues_nav` feature flag to be enabled for your org.

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | `"active"` \| `"all"` | `"active"` excludes ignored/rejected issues (default: `"active"`) |
| `limit` | int (1–100) | Max results (default: 25) |
| `cursor` | string | Pagination cursor |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

### `raindrop_get_issue`
Full AI-generated investigation report. Includes title, description, tags, timeline of events, and related events.

| Parameter | Type | Description |
|-----------|------|-------------|
| `issue_id` | string | Required |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

---

## Stumbles

Stumbles are **one-off bad experiences** — a single interaction where something went wrong for one user, not a distribution-wide change. This is the counterpart to [Issues](#issues): issues answer "what changed at scale?", stumbles answer "what specific bad experiences did users just have?". The two catalogs don't overlap, so a thorough investigation queries both.

### `raindrop_search_stumbles`
Search stumbles by keyword or date range. Returns up to 50 per page, sorted most-recent first. Each stumble references the underlying event/interaction, so follow it into `raindrop_get_event`, `raindrop_get_conversation`, and `raindrop_get_trace` to see what actually broke.

The response also includes `cadence_minutes` and `last_run_at`: stumbles are detected on a scan cadence, not in real time, so frame findings as "as of `<last_run_at>`".

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Text to match in stumble title, subtitle, and description (case-insensitive) |
| `created_after` | string (ISO) | Only stumbles created after this time. Defaults to `max(24h ago, 2 × cadence_minutes ago)` so low-cadence orgs cover at least two scan windows |
| `created_before` | string (ISO) | Only stumbles created before this time |
| `page` | int | Page number (default: 1); each page returns up to 50 |
| `project` | string | Reuse a known project slug; discover it with `raindrop_list_projects` only when unknown; omit for the default project |

---

## Triage delegation

### `raindrop_ask_agent_question` (`ask_agent_question` on the server)
Delegate to Raindrop's hosted Triage agent only when the user explicitly asks for Raindrop Triage or wants to continue an existing Triage conversation. Starts a conversation or sends a follow-up. For a new conversation, pass the user-selected project in project; omission allows reads across all projects. Naming a project only in the message does not scope the conversation. Returns a turn_id; poll get_agent_progress with it as agent_turn_id until done, error, or cancelled. Reuse conversation_id for follow-ups. For dashboard creation and editing, use the direct create_dashboard and edit_dashboard tools with the dashboards skill. Hosted Triage can also save dashboard changes when explicitly delegated; API keys can save org-shared dashboards.

Load `raindrop_skills` topic `triage` first. A project named only in the message does not scope
the conversation. Pass its slug in `project` when starting a project-specific investigation.

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | string | Required, nonblank question and context for Triage |
| `conversation_id` | string | Existing Triage conversation to continue; omit for a new one |
| `project` | string | Selected project for a new conversation; omission permits all projects. Ignored on follow-ups. |
| `org` | string | Optional organization reference; omission selects the default organization |

---

## Docs & Feedback

### `raindrop_search_docs`
Search Raindrop documentation. Use when you need to look up SDK usage, configuration options, or integration details.

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Search query |

### `raindrop_submit_feedback`
Submit feedback to the Raindrop team. Posts directly to their internal channel.

| Parameter | Type | Description |
|-----------|------|-------------|
| `feedback` | string | Description of the issue, what didn't work, or what was unclear |
| `category` | `"bug"` \| `"docs"` \| `"unclear"` \| `"feature_request"` \| `"other"` | Feedback category |

## Simulation and evaluation authoring

### `replay_event`

Replay a captured event against a ready World. Required: `event_id`, `world_id`,
and `project`. Optional: `org`, `event_timestamp` (required for events older than
seven days), `commit_sha` (40 lowercase hexadecimal characters identifying a
pushed agent commit), and `world_version_id` (UUID selecting saved World files).
Omitting revision overrides selects the current World and its source commit.
The response contains `replay_id`, `url`, `world_id`, `world_version_id`,
`commit_sha`, `event_id`, `status`, and `started_at`. Poll `get_replay_progress`
with `replay_id`; return the replay URL to the user.

### `publish_eval_dataset`

Publish an immutable evaluation dataset from event IDs. Raindrop captures replay
context server-side; no assembled trace is passed by the agent. Requires the
existing eval write permission. Captures are redacted and scoped to the selected
project.

Required inputs: `slug`, `name`, and `cases`. Optional: `requestKey` (generated if omitted),
`expectedCurrentVersionId` (omit to use the current head; null requires a new dataset; a version ID guards against concurrent updates),
`org`, and `project`. Pass project explicitly when capturing events outside the default project.

Each case has `id`, `name`, `properties`, `sourceEventId`, optional `sourceEventTimestamp`,
optional `expectation`, and optional `expectedVerdict`. Expectation requires description;
basis (`human`, `policy`, `code`, `inferred`) and reference are optional provenance.
Expected verdict is `{ pass: boolean }`, `{ score: 1..5 }`, or `{ value: number }`.
It describes the recorded example for evaluator validation, not a future simulation's outcome.
Captures and expectations are immutable and scoped to the selected project. Missing or partial
capture evidence fails publication. Reuse requestKey only to resume the same publication.

Returns dataset identity, version/fingerprint, and case manifests. Expectations reach only
grading via trace.caseContext; ctx.judge receives that context automatically.

### `create_eval`

Create a complete program with its reference dataset and automatically validate it remotely.
Required: name, intent, program_source, reference_dataset (dataset slug or ID).
Optional: slug, description, rules (3–12 policy steps if supplied), execution_mode
(deterministic by default, judge when calling ctx.judge), output_type (boolean by default,
score or number also supported), org, project. Output type is immutable.

Reference datasets require expectedVerdict for every case, matching the output type,
at most 50 cases, and both pass/fail examples for boolean evaluators. Returns the eval
and queued validation. Read get_eval for ready, reference_dataset_id, and validations.
Validation history contains disagreements and execution errors without ordinary UI runs.

### `update_eval_program`

Required: eval (slug or ID), name, intent, execution_mode, program_source.
Optional: expected_program_version (concurrency guard), org, project. Output type cannot change.
Reference-backed evaluators automatically validate edits before publishing; a failed candidate
leaves the existing ready program usable. The response includes validation history.

### Simulation SDK

Use runSimulationEval(client, { evals: [evalSlug, otherEvalSlug], worldId, commitSha }) with a pushed agent SHA.
Pass 1–20 eval slugs or IDs; each uses its latest ready version to grade the same simulation outputs.
A shared validated reference revision is the default dataset. Pass datasetId when references differ
or to select separate coverage. The single eval shorthand and explicit version pins remain supported.
Version pins are recorded server-side. Use { baselineExecutionId, commitSha } for a new run with baseline criteria and
World version. compareEvalRuns returns the scoped UI comparison link.

run_eval grades existing traces and creates ordinary UI runs. Do not use it for smoke tests;
create_eval and update_eval_program already validate their reference examples.
