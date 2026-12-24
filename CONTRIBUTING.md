# Contributing to the Elastic Workflow Template Library

Thanks for your interest in contributing. This document is the authoring guide for the **Workflow Template Library** that ships in Kibana (Tech Preview from 9.5). Read it before opening your first PR.

---

## Table of contents

- [Ways to contribute](#ways-to-contribute)
- [Authoring a template](#authoring-a-template)
  - [File layout](#file-layout)
  - [The `template-metadata` block](#the-template-metadata-block)
  - [Categories vocabulary](#categories-vocabulary)
  - [Install-time inputs (`install.form` + `__install__.*`)](#install-time-inputs-installform--__install__)
  - [Step types and connectors](#step-types-and-connectors)
  - [Style and idiomatic patterns](#style-and-idiomatic-patterns)
  - [Common review findings](#common-review-findings)
- [Validating locally](#validating-locally)
- [Versioning](#versioning)
- [Pull request flow](#pull-request-flow)
- [Code of conduct](#code-of-conduct)

---

## Ways to contribute

1. **Add a new template.** Submit a new YAML under `library/workflows/<slug>/<slug>.yaml` with a valid `template-metadata` block.
2. **Improve an existing template.** Tighten a description, fix a bug, swap a generic `http` step for a dedicated vendor step type, add helpful install-form fields.
3. **Extend the categories vocabulary.** When a new template genuinely needs a category not in `library/categories.yaml`, add the entry in the same PR.
4. **Improve documentation.** Point out unclear wording, missing examples, or authoring rules that need clarifying in an issue; repo admins make the changes (see [Pull request flow](#pull-request-flow)).
5. **Report issues.** File a GitHub issue for bugs, suggestions, or missing capabilities.

---

## Authoring a template

### File layout

Every template lives at:

```
library/workflows/<slug>/<slug>.yaml
```

- The `<slug>` directory name and the YAML file name **must match the `slug` value** inside the file's `template-metadata` block. (Enforced by the validation step, planned to run in CI.)
- Slug format: kebab-case, lowercase ASCII alphanumeric + hyphens. Should be descriptive and unique across the library.
- One template per directory. Future multi-version coexistence will live as `<slug>/<slug>-v<n>.yaml` siblings, but the starter set is all v1.

### The `template-metadata` block

Top of every template file. The body that follows is regular workflow YAML grammar (`consts:`, `inputs:` / `triggers:`, `steps:`, …).

```yaml
template-metadata:
  slug: ip-reputation-check                    # MUST match parent dir name
  version: "1.0.0"                             # semver; bump on every content change
  availability: ">=9.5.0"                      # semver range over Kibana versions
  name: "IP Reputation Check (AbuseIPDB)"
  description: >-
    Assess the reputation of an IP address using AbuseIPDB and enrich
    with geolocation data. Produces a low / medium / high risk verdict.
  solutions: [security]                        # optional. absent or empty = cross-solution (every solution context)
  categories: [enrichment, threat-intel]       # closed-vocab; entries MUST exist in library/categories.yaml
  install:                                     # only required when the body uses __install__.<name>
    form:
      - name: abuseipdb-connector
        label: "AbuseIPDB connector"
        description: "The AbuseIPDB connector used to query IP reputation."
        inputType: connector
        connectorType: .abuseipdb
        required: true
```

**Required fields:** `slug`, `version`, `availability`, `name`, `description`, `categories`.
**Optional fields:** `solutions`, `install`.

Notes on the optional fields:

- **`solutions`** — when present, an array of solution ids (e.g. `[security]`, `[security, observability]`). Absent or empty means the template is **cross-solution** and appears in every solution context.
- **`install`** — required if and only if the workflow body references any `__install__.<name>` placeholder. See [Install-time inputs](#install-time-inputs-installform--__install__) below.

### Categories vocabulary

`categories: [...]` is a **closed vocabulary**. Every value used in any template's `categories` array must exist as an `id` in [`library/categories.yaml`](./library/categories.yaml). The validation step (planned to run in CI) rejects any template referencing an unknown id.

If your template genuinely needs a category that is not in the vocab, **add the entry to `library/categories.yaml` in the same PR** — never invent values used only in a template. Reviewers will either accept the new entry or point you at an existing one.

### Install-time inputs (`install.form` + `__install__.*`)

When the operator installs a template into their Kibana, the catalog UI renders an install form derived from `template-metadata.install.form`. Whatever values the user submits get substituted into the workflow body wherever it references `__install__.<name>`.

Three rules to internalize:

1. **`install.form` is the single source of truth.** Every `__install__.<name>` reference in the body MUST have a matching entry in `install.form`. The installer does not auto-derive form fields from `consts:` or anywhere else; an undeclared reference fails the install.
2. **Form field names are kebab-case by convention** (e.g. `abuseipdb-connector`, `max-age-in-days`). They are internal template identifiers and are substituted away during rendering — end users never see them in the final workflow YAML.
3. **References are plain text substitution — never wrap them in `{{ }}`.** See the next section; this is the most common authoring mistake.

#### How `__install__.*` references render

Substitution is **textual and happens once, at install time — before the workflow ever runs**. The installer replaces every `__install__.<name>` occurrence in the body with the submitted value. Liquid (`{{ ... }}`) is a **runtime** templating layer evaluated on each execution against the run context (`consts`, `inputs`, `steps.*`); install fields do not exist in that context.

Therefore, **never wrap an install reference in Liquid braces**:

```yaml
# ❌ WRONG — after install this becomes path: "/_ml/anomaly_detectors/{{ my-job }}/_forecast",
# and at runtime Liquid resolves `my-job` as a (nonexistent) variable → empty string.
path: "/_ml/anomaly_detectors/{{ __install__.job-id }}/_forecast"

# ✅ Bare reference — interpolated as text at install time.
path: "/_ml/anomaly_detectors/__install__.job-id/_forecast"
```

Bare references work as a whole scalar (`maxAgeInDays: __install__.max-age-in-days` — the value keeps its type), inline inside longer strings, and inside `|`/`>` block scalars.

**Recommended pattern for anything used more than once (or embedded in strings): assign the install value to a const, then use normal Liquid on the const.** This gives the value a single, quote-safe injection point and keeps the body reading as ordinary workflow YAML:

```yaml
consts:
  job_id: __install__.job-id        # snake_case! `{{ consts.job-id }}` would not parse in Liquid

steps:
  - name: run_forecast
    type: elasticsearch.request
    with:
      path: "/_ml/anomaly_detectors/{{ consts.job_id }}/_forecast"
```

**Exception: `connector-id` always references the install field directly** (`connector-id: __install__.slack-connector`). It is resolved as a saved-object reference, not a Liquid-rendered value — this is the established pattern across all library templates.

What belongs in the install form (vs `consts:`):

- **Promote to `install.form`** anything the operator must configure for the template to work: connector ids (always), Slack channels, recipient emails, tunable thresholds you want to expose in the install UX, environment-specific URLs.
- **Keep in `consts:`** stable, non-secret config that does not vary per installation: vendor base URLs (when the dedicated connector doesn't own them), hard-coded defaults the install UX does not need to expose.

Templates that don't need any install-time inputs **omit the `install:` block entirely**.

#### `inputType` reference

| `inputType` | Purpose | Required extras |
|---|---|---|
| `text` | Free-form short string | — |
| `textarea` | Multi-line text | — |
| `number` | Numeric input | — |
| `boolean` | Toggle | — |
| `select` | Single choice from a fixed list | `options: [{ value, label }, ...]` |
| `connector` | Picks an existing Kibana stack connector | `connectorType: .<vendor>` |
| `esIndex` | An Elasticsearch index name | — (renders as a plain text input for now; index autocomplete is planned) |

Every field can carry `label`, `description`, `required` (default `false`), and `default`.

#### Connector type rule

`install.form[].connectorType` must equal `.` + the prefix of the step type that uses it. For example:

- `abuseipdb.checkIp` → `connectorType: .abuseipdb`
- `virustotal.scanFileHash` → `connectorType: .virustotal`
- `slack2.createConversation` → `connectorType: .slack2`
- `brave-search.webSearch` → `connectorType: .brave-search`

Never use `.webhook` as a connector type; always pick the dedicated `.<vendor>` connector.

### Step types and connectors

The workflow engine's step-type registry is the source of truth — refer to the JSON schema published by `@kbn/workflows` for the canonical list.

Two rules:

1. **Prefer the dedicated vendor step type.** If a vendor has a dedicated step (e.g. `abuseipdb.checkIp`, `virustotal.scanFileHash`, `slack2.createConversation`, `brave-search.webSearch`), use it. The legacy generic `http` step is an escape hatch and should only appear when no dedicated step exists.
2. **Never invent a step type or a connector type.** If you think one is missing, file an issue rather than working around it locally.

The catalog generator derives `stepTypes` and `triggerTypes` for each template — the full `type` of every step (including nested steps) and every trigger — into the catalog row. The Library UI renders the step/trigger icons on each template card from these, which is why templates no longer carry a manual `icon` field.

### Style and idiomatic patterns

- **2-space YAML indentation.**
- **No `id:`, no `metadata:` (singular), no `since`/`discontinued`/`replacement` fields.** Those are obsolete shapes from earlier drafts.
- **Drop the legacy banner headers.** No `# =================== Workflow: X` block at the top, no `# CONSTANTS / # INPUTS / # TRIGGERS / # STEPS` tutorial blocks. The `template-metadata` block is the header.
- **Keep per-step comments, trimmed.** One short paragraph per step explaining intent. Avoid restating what the YAML already says.
- **Body comments must survive install on their own.** At install time the entire `template-metadata` block — including `install.form` and every field label/description — is stripped away; only the workflow body and its comments are rendered into the operator's installed workflow. So **never write a body comment (or a runtime `console` message) that refers to `template-metadata`, an install-form field, or its label/description** — e.g. "(see install form)" or "enable the *Overwrite existing* option". Once installed, that thing no longer exists and the reference dangles. Instead, describe the value itself, and when you point the user at a knob to change, point at what survives into the installed YAML — the `consts:` entry or `inputs:` value they can edit (e.g. "set `overwrite_existing: true` in consts").
- **Snake_case for workflow-body identifiers** (input names, step names): `ip_address`, `check_abuseipdb`, `format_results`. Kebab-case is reserved for `install.form` field names.
- **Prefer the dedicated `data.*` step types over abusing `console` for value transformation.** Use `data.parseJson`, `data.set`, etc. when you want to compute or restructure data.

### Common review findings

Reviewers flag these again and again. Schema validation and `npm run build:catalog` pass on templates that have every one of them, so **go through this list before you open a PR**. Optionally, also install the template from its file and run it in a test deployment with test data and connectors, because the run does the template's real actions: on Kibana 9.6 or later (or Serverless), open the Template library, choose **Import template**, and select the YAML file. The install form and `__install__.*` substitution work as they do for catalog templates.

#### Liquid and rendering

- **Objects inside a string render as `[object Object]`.** `"Samples: {{ steps.query.output }}"` does not print the data, so an `ai.agent` prompt built this way never sees it. Use `{{ steps.query.output | json }}`.
- **Arrays render with no separator.** ES|QL `VALUES(...)` returns an array when there is more than one value, and `{{ hosts }}` renders `['host-a','host-b']` as `host-ahost-b`. Use `{{ hosts | join: ", " }}`.
- **The `date` filter uses the Kibana server's local time zone.** `{{ execution.startedAt | date: '%Y-%m-%dT%H:%M:%S.%LZ' }}` is off by the server's UTC offset on any host not running in UTC. Pass the offset: `date: '%Y-%m-%dT%H:%M:%S.%LZ', 0`.
- **Escape Liquid meant for a dashboard `custom_content` panel exactly once.** The workflow renders the request body when it runs, so a bare `{% for row in rows %}` is consumed at `PUT` time and the panel is saved empty. Use the single-string form: `{{ "{% for row in rows %}" }}`, `{{ "{{ row[\"host\"].value }}" }}` (single quotes when the tag has double quotes inside, e.g. `{{ '{% if row["sli_pct"].value < 99 %}' }}`). Escaping twice stores the literal text; the split form `{{ '{%' }} ... {{ '%}' }}` fails Kibana validation.
- **Don't work around `<your_input>`.** The run dialog only pre-fills that placeholder for string inputs without a `default`. Give optional inputs `default: ""` instead of checking for the placeholder.

#### Conditions and settings

- **`if:` conditions are KQL.** Liquid can build the KQL, but a bare rendered value like `"{{ steps.get_dashboard.error }}"` is not a condition, and the gated step never runs.
- **Check a 404 on the start of `error.message`.** A failed `kibana.request` has no `statusCode`; its message starts with `HTTP <status>: `. The KQL wildcard `HTTP*404*` also matches a 500 whose body mentions `404`, and KQL can't match the exact prefix, so compute the state in Liquid and gate on it. That way a 401, 500, or timeout fails the run instead of falling through to a create:

  ```yaml
  - name: get_dashboard
    type: kibana.request
    on-failure:
      continue: true
    with:
      method: GET
      path: /api/dashboards/auto-dbmon-postgresql
  - name: check_dashboard
    type: data.set
    with:
      state: "{% if steps.get_dashboard.error %}{% assign status = steps.get_dashboard.error.message | default: '' | slice: 0, 9 %}{% if status == 'HTTP 404:' %}missing{% else %}failed{% endif %}{% else %}found{% endif %}"
  - name: fail_on_get_error
    type: workflow.fail
    if: 'steps.check_dashboard.output.state: "failed"'
    with:
      message: "Could not check the dashboard: {{ steps.get_dashboard.error.message }}"
  - name: create_dashboard
    type: kibana.request
    if: 'steps.check_dashboard.output.state: "missing"'
    with:
      method: PUT
      path: /api/dashboards/auto-dbmon-postgresql
      # body: the dashboard definition (omitted here)
  ```
- **`concurrency` needs a `key`.** Without one the engine ignores the block. `cancel-in-progress` is not a valid property.

  ```yaml
  settings:
    concurrency:
      key: "{{ workflow.id }}"
      strategy: drop
      max: 1
  ```

- **Step timeouts must fit inside `settings.timeout`.** Two agents with `timeout: 25m` and `timeout: 20m` in a workflow with `timeout: 30m` get the second one killed mid-run.
- **Use `on-failure: continue: true` only on optional steps, or on a step whose failure a later step handles**, like the `GET` above. Then make every other failure visible, like the `workflow.fail` step above. On every step, and especially on agents, a broken run still shows as completed.
- **Manual inputs go under the manual trigger** (`triggers[type=manual].inputs`), not at the workflow root.

#### ES|QL

- **An unknown column fails the whole query.** Referencing a field that is not in the mapping fails with `Unknown column [...]`, so a probe written against one dataset stops the run on every other cluster. Start such queries with `SET unmapped_fields="nullify";` so missing fields are `null`.
- **`RLIKE` always matches the whole string, and `^` / `$` are literal characters.** `domain RLIKE """(.*\.)?microsoft\.com$"""` never matches `microsoft.com`; drop the anchors. Keep patterns tight too: `[0-9]{3}.*` matches `365-office-login.com`, not only IP addresses.
- **Read alerts from the current space only.** `.alerts-security.alerts-*` also reads other spaces' alerts. Use `.alerts-security.alerts-{{ workflow.spaceId | default: 'default' }}`.
- **MITRE fields on detection alerts are `kibana.alert.rule.threat.*`.** `threat.technique.name` is only set when the source event has it, so panels and filters on it are empty for most rules.

#### Scheduled agents and object ownership

- **Gate `ai.agent` on a deterministic check.** Run the cheap query in the workflow and call the agent only when there is something to do. An ungated agent on a 15-minute schedule is ~96 LLM runs a day, even when nothing changed.
- **Don't set `create-conversation: true` on scheduled runs.** Every run saves a conversation to the user's Agent Builder history.
- **Make the agent an install input.** `agent-id` in `install.form` (default `elastic-ai-agent`), `agent_id: __install__.agent-id` in `consts`, and `agent-id: "{{ consts.agent_id }}"` on the step.
- **Pre-approve every write API the agent calls.** An `ai.agent` step has no user to confirm anything, so Agent Builder refuses an `execute_api` call that needs confirmation unless the step lists it under `approvals.auto_approved_apis`. The run still ends as completed, and the refusal only shows up in the agent's reply. Destructive APIs always need this; with elastic/kibana#312411, every write API does, including creates (an alert rule, an SLO, an index, an ML job). Grant exact API ids, not wildcards: `alerting.*` also allows deletes. The refusal message names the id to grant. An agent that runs a workflow with write steps through `execute_workflow` needs `workflows.post-workflows-test` on `kibana`. `approvals` exists from Kibana 9.6.0, so set `availability: ">=9.6.0"` or later.

  ```yaml
  - name: sync_alert_policies
    type: ai.agent
    agent-id: "{{ consts.agent_id }}"
    with:
      approvals:
        auto_approved_apis:
          elasticsearch:
            - ml.put_job
          kibana:
            - alerting.post-alerting-rule-id
      message: |
        ...
  ```
- **Create saved objects only when they are missing.** A full `PUT` on every run overwrites the user's edits. `GET` first and create only on a 404, as in the `get_dashboard` example under [Conditions and settings](#conditions-and-settings).
- **Use readable, deterministic ids** with a prefix the template owns, e.g. `auto-prom-dashboard-http`. Hand-made or placeholder UUIDs (`a1b2c3d4-e5f6-7890-abcd-ef1234567890`) can collide with objects that already exist.
- **Never delete or rewrite objects the template doesn't own.** Scope by a tag only this template sets (`auto-prom`, not `prometheus`), and don't act on a transient signal, e.g. a panel that returns `Unknown index` because there is no data yet.

#### Alert triggers

- **An alert run can carry many alerts.** Rule actions run in summary mode by default, so `event.alerts` can hold several alerts. Loop over them, or reject the run when there is more than one; don't silently handle only `event.alerts[0]`.
- **Alert runs have no `inputs`.** Read values from the alert being handled (the current item when you loop over `event.alerts`, or `event.alerts[0]` only after checking there is exactly one) and use `inputs.*` only as the manual fallback, otherwise the alert path runs with empty values.
- **Read only fields the intended rule puts on its alerts.** ECS and `_field_caps` show that a field is defined or mapped, not that this rule's alerts carry it. Check every field you read against a sample alert from the rule the template targets, and handle a missing value explicitly. A field that is never set (e.g. `user.home`) is always empty, and the alert path silently falls back to its defaults.

#### Catalog hygiene

- **No demo, promotional, or internal references.** Templates ship to every customer: no demo-app metric names or service prefixes as defaults (e.g. `horizon*`), no competitor comparisons or pitch copy, no links to private repos or scripts, no internal task ids. Naming the product a template integrates with is fine, and needed when the user must set up its connector (e.g. AbuseIPDB in `ip-reputation-check`).
- **Copy and `availability` must match where the template installs.** Raise `availability` to the first version that has every feature the template uses, e.g. dashboard `custom_content` panels need `>=9.6.0`. `availability` only filters by Kibana version, so every template is listed on both Serverless and stateful: don't say "Serverless" in the copy of a template that works on both. A template that only works on Serverless can't be kept off stateful by its name or description; flag it in the PR so reviewers can decide whether it can ship.
- **New templates start at `version: "1.0.0"`**, whatever the PR history. See [Versioning](#versioning) for changes to existing ones.
- **Descriptions say what the template does**, not what changed in the PR. `name` is human-readable, not the slug.
- **Case comments are Markdown, not Slack mrkdwn.** `*bold*` renders italic and `:emoji:` codes render as text; use `**bold**`.
- **Render values from `consts` in messages.** "did not confirm after 5 minutes" goes stale when `consts.status_check_wait` changes; use `{{ consts.status_check_wait }}`.
- **Don't ship near-duplicate templates.** If two files differ only by one value, make it an input.

---

## Validating locally

The repo ships a small Node script that walks every template, checks its `template-metadata` block has the required fields, and produces the per-Kibana-version catalogs the CDN serves.

```bash
npm install
npm run build:catalog
```

Run it before submitting a PR. A non-zero exit means the catalog publish would fail; the error messages point at the offending file and field.

### Env-var overrides

The script resolves the live `main` Kibana semver and the supported named minors at run time. Two env vars let you skip those network calls for fast local iteration:

| Env var | Effect |
|---|---|
| `KIBANA_MAIN_VERSION=9.6.0` | Skip the fetch of `elastic/kibana@main`'s `package.json`. |
| `KIBANA_NAMED_MINORS=""` (or `"9.5,9.6"`) | Skip the GitHub branches API. Empty string = treat as zero named minors. |
| `GITHUB_TOKEN` | When set, authenticates the branches API call (5,000/h instead of 60/h). CI provides this automatically; locally, `export GITHUB_TOKEN=$(gh auth token)` works. |

The fastest fully-offline iteration:

```bash
KIBANA_MAIN_VERSION=9.6.0 KIBANA_NAMED_MINORS="" npm run build:catalog
```

### What "valid" means

The generator enforces only:

- The file parses as YAML.
- `template-metadata` is present with all required fields (`slug`, `version`, `availability`, `name`, `description`, `categories`).
- At least one template is discovered.

Deeper authoring invariants — slug ⇄ directory parity, valid `version` semver and `availability` range, `categories[]` membership in the vocab, `install.form` ⇄ `__install__` consistency — remain the generator's / reviewer's responsibility. Step and connector **type** validity is enforced by the schema validator below.

### Schema validation

`npm run validate` checks workflow YAML (both `examples/` and `library/` templates) against the generated workflow **step JSON Schema**, layering step-name uniqueness and LiquidJS syntax checks on top. It is a plain-JS port of Kibana's `@kbn/workflow-yaml-validate-cli`; see [`scripts/validate/README.md`](./scripts/validate/README.md) for the full flag list and what each layer covers.

The schema artifact is not bundled in this repo, so a source must be provided — a local bundle directory or a CDN base URL:

```bash
# validate everything against a local schema bundle (a dir containing index.json)
npm run validate -- examples library/workflows --recursive --schema /path/to/workflow_step_schemas/<version>/release

# or point at a CDN base URL (equivalently, set WORKFLOWS_SCHEMA_CDN_URL)
npm run validate -- examples library/workflows --recursive --schema-cdn-url https://<cdn-base>/
```

A non-zero exit means at least one file has an error. JSON-schema constraints on values that hold a LiquidJS expression (e.g. `{{ event.foo }}`) are reported as non-failing warnings, not errors. Execution-graph (DAG) validation is not part of this script yet.

---

## Versioning

`template-metadata.version` is a semver. Bump it on every meaningful content change to a template body:

- **Patch** (`1.0.0 → 1.0.1`) — typo fix, comment tweak, no behaviour change.
- **Minor** (`1.0.0 → 1.1.0`) — additive behaviour, new optional install field, additional step that doesn't affect existing callers.
- **Major** (`1.0.0 → 2.0.0`) — breaking change to inputs, install form, or the workflow's observable behaviour.

`template-metadata.availability` is a semver range over Kibana versions. For now, every template carries `>=9.5.0`. When future Kibana versions retire a step type or connector convention, restrict the range accordingly (`">=9.5.0 <9.8.0"`) and ship a successor template under the same slug with a bumped major.

Multi-version coexistence (the `<slug>/<slug>-v2.yaml` sibling layout) lands in Kibana 9.6; for the 9.5 starter set, every template is v1.

---

## Pull request flow

1. **Fork** the repo and clone your fork.
2. **Branch** from `main`: `git checkout -b add/<slug>` or `fix/<slug>-<short-desc>`.
3. **Author** the template under `library/workflows/<slug>/<slug>.yaml`. Follow the rules above.
4. **Run the validator**: `npm run build:catalog` (with overrides as needed). Resolve any errors.
5. **Commit** with a clear message: `Add <slug> template` or `Fix <slug>: <what changed>`.
6. **Open a PR** with:
   - The slug and one-line description.
   - Any migration decisions worth flagging (e.g. "promoted `X` from `consts:` to install form", "swapped raw `http` for dedicated `vendor.action` step").
   - Validation output (paste the last few lines of `npm run build:catalog`).
   - A short test plan (e.g. "installed in local 9.5, ran with `ip_address=8.8.8.8`, output report rendered as expected").

PRs may only change files under `library/` and `examples/`. The `path-guard` check blocks any other change (build scripts, CI, dependencies, documentation) unless a repo admin authored the PR; if you need one, open an issue or ask a repo admin to make it.

A reviewer from `@elastic/workflows-eng` is assigned automatically and will either request changes or merge. Once merged, the next push to `main` republishes the catalog and the template becomes installable from the Kibana UI on every active Kibana version whose semver satisfies your `availability:` range.

---

## Code of conduct

- Be respectful and constructive in reviews.
- Focus feedback on the contribution, not the contributor.
- No real credentials, secrets, or PII committed to YAML — use install-form fields or `consts:` placeholders.
- Report concerns via GitHub Issues.

---

Thanks for contributing.
