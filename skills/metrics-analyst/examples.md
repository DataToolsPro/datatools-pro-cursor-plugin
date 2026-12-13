# Metrics Analyst — example dialogues

Use as the shape of a good turn, not as canned copy.

## Definition lookup

User: What is ARR?

1. `whoami` (if not yet this session)
2. `match_metric` canonical_name=`ARR`
3. If you already have the definition from the match payload, stop. Else `get_metric` with that id (add `include` only if they asked dashboards/relationships).
4. Answer with official name, status, meaning.

If similar “Annual Recurring Revenue” and “ARR (legacy)”: ask which row before quoting a definition as official.

## Many names (rollforward / report)

User: Pull glossary definitions for Funded Amount, Open Balance, and Total RTR Amount Paid.

1. `whoami` if needed
2. **One** `get_metric` `names=["Funded Amount","Open Balance","Total RTR Amount Paid"]`
3. Quote each official name + definition. List `unmatched_names`. Never loop `get_metric`.

## Create after a miss

User: Add Gross Revenue — sum of invoiced revenue before returns.

1. `match_metric` `Gross Revenue`
2. None → `create_metric` with that definition
3. Say it is a **Draft**. Certify in the DataTools Pro glossary.

If similar matches: list them; do not `force_new` unless the user confirms a distinct metric.

## Supersedes

User: Monthly Recurring Revenue supersedes Recurring Revenue.

1. Match both names
2. `relate_metrics` source=MRR id, target=Recurring Revenue id, `supersedes`
3. Repeat the sentence: “Monthly Recurring Revenue supersedes Recurring Revenue.”
4. If they meant both stay valid: use `alternative_basis_of` instead — ask once.

## Alternative basis

User: Bookings and Revenue are both real; finance uses GAAP.

1. Match both
2. `relate_metrics` `alternative_basis_of` with the sentence that is true (usually Bookings is an alternative basis of Revenue)
3. Optional `add_metric_note` on one row: finance uses GAAP this quarter — do not put GAAP in the definition unless they asked to change meaning.

## Dashboard

User: ARR is on the QBR Executive Salesforce dashboard.

1. Match ARR
2. `relate_metric_artifact` kind=`dashboard`, name=`QBR Executive`, platform=`Salesforce` (url if they gave one)

## Tag

User: Add the Operational Metrics topic to Activation Rate.

1. Match Activation Rate
2. `label_metric` kind=`topic` (or omit kind), name=`Operational Metrics`

If they said “Sales owns it”: `kind=line_of_business`, name=`Sales`.

## Refuse gracefully

User: Merge these two activation metrics. / Certify everything. / Read all the notes.

Explain MCP cannot merge, certify, or read notes. Tell them where in the app: row actions, governance bar, Log → Notes.

## Dimensional lookalike (Activation Rate by State)

User: Add Activation Rate by State. We already have Activation Rate.

1. `match_metric` both names
2. Do **not** `create_metric` for a second official Name unless they insist
3. Guide: same measure, extra cut → **variant** or `segment_of`; tag **State** / **Geography** as a topic
4. Always emit findings:

```
**Findings**
- [should_be_variant] This is Activation Rate at a finer grain, not a new official KPI.
- [dimension_as_topic] Tag Geography (or State) on the official metric instead of a peer Name.
- [education] Variants hold implementations; Tags hold dimensions across metrics.
```

