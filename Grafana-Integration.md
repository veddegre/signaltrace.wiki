SignalTrace includes a pre-built Grafana dashboard using the [Infinity datasource](https://grafana.com/grafana/plugins/yesoreyeram-infinity-datasource/). The dashboard connects directly to SignalTrace's aggregation export endpoints using Bearer token authentication.

---

## Requirements

- Grafana with the **Infinity datasource** plugin installed
- SignalTrace with `EXPORT_API_TOKEN` configured in `config.local.php`
- The SignalTrace base URL reachable from the Grafana server

---

## Setup

### 1. Install the Infinity datasource

In Grafana, go to **Connections > Add new connection**, search for **Infinity**, and install it. Create a new datasource instance named `SignalTrace Infinity`.

In the datasource settings, add an **Authentication** header:

```
Header: Authorization
Value: Bearer YOUR_EXPORT_API_TOKEN
```

Replace `YOUR_EXPORT_API_TOKEN` with the value of `EXPORT_API_TOKEN` from your `config.local.php`.

### 2. Import the dashboard

In Grafana, go to **Dashboards > Import** and upload `grafana/signaltrace_overview_infinity.json` from the repository.

Set the **Infinity Datasource** variable to your `SignalTrace Infinity` datasource instance.

Set the **SignalTrace Base URL** variable to your SignalTrace base URL (e.g. `https://your-signaltrace-domain.example`).

### 3. Nginx header passthrough (if applicable)

If SignalTrace is behind an Nginx reverse proxy, ensure the `Authorization` header is passed through. Add to your Nginx location block:

```nginx
proxy_pass_header Authorization;
```

Without this, the Bearer token will be stripped before reaching PHP and all export endpoints will return 401.

---

## Export Endpoints

All endpoints require Bearer token authentication via `Authorization: Bearer YOUR_TOKEN` header or `?api_key=YOUR_TOKEN` query parameter.

All endpoints accept optional `?from=` and `?to=` parameters as Unix millisecond timestamps for time range filtering.

### Summary Statistics

**`GET /export/stats`**
Top-level summary statistics for the selected time range.

| Field | Description |
|---|---|
| `total` / `total_events` | Total event count |
| `unique_ips` | Distinct source IPs |
| `unique_tokens` | Distinct tokens or paths |
| `bot_events` / `bot_count` | Bot-classified hits |
| `suspicious_events` / `suspicious_count` | Suspicious-classified hits |
| `uncertain_events` / `uncertain_count` | Uncertain-classified hits |
| `human_events` / `human_count` | Human-classified hits |
| `avg_score` / `avg_confidence_score` | Average confidence score |
| `bot_pct` | Bot hits as a percentage of total |
| `min_score` | Lowest confidence score |
| `max_score` | Highest confidence score |

Note: dual field names (e.g. `total` and `total_events`) are both present for compatibility with different dashboard configurations.

**`GET /export/stats/extended`**
Extends `/export/stats` with `top_countries` and `top_orgs` arrays (top 5 each).

### Aggregations

**`GET /export/by-ip`**
Top IPs by hit count. Optional `?limit=` (default 20, max 100).

Fields: `ip`, `org`, `country`, `hits`, `bot_hits`, `suspicious_hits`, `min_score`, `last_seen`

**`GET /export/by-country`**
Hit counts by country code. Optional `?limit=`.

Fields: `country`, `hits`, `unique_ips`, `bot_hits`, `suspicious_hits`, `avg_score`

**`GET /export/by-token`**
Hit counts by token or path. Optional `?limit=` and `?label=` to filter by classification.

Fields: `token`, `hits`, `unique_ips`, `bot_hits`, `suspicious_hits`, `avg_score`, `last_seen`

**`GET /export/by-org`**
Hit counts by ASN organisation. Optional `?limit=`.

Fields: `org`, `asn`, `hits`, `unique_ips`, `bot_hits`, `avg_score`

**`GET /export/by-signal`**
Individual confidence_reason signal hit counts, aggregated across all events. Optional `?limit=`.

Fields: `signal`, `hits`

**`GET /export/behavioral`**
IPs that triggered behavioral signals (burst_activity, rapid_repeat, fast_repeat, multi_token_scan).

Fields: `ip`, `org`, `country`, `hits`, `min_score`, `last_seen`, `confidence_reason`

**`GET /export/over-time`**
Hourly event counts in wide format for time series panels.

Fields: `bucket` (ISO timestamp), `bot`, `suspicious`, `uncertain`, `human`

---

## Dashboard Panels

The pre-built dashboard includes 16 panels:

| Panel | Type | Endpoint |
|---|---|---|
| Total Events | Stat | `/export/stats/extended` |
| Bot Events | Stat | `/export/stats/extended` |
| Bot % | Stat | `/export/stats/extended` |
| Unique IPs | Stat | `/export/stats/extended` |
| Unique Tokens | Stat | `/export/stats/extended` |
| Avg Confidence Score | Stat | `/export/stats/extended` |
| Events Over Time | Time series | `/export/over-time` |
| Confidence Label Distribution | Pie chart | `/export/stats/extended` |
| Top Source IPs | Bar gauge | `/export/by-ip` |
| Traffic by Country | Bar gauge | `/export/by-country` |
| Top ASN Organizations | Table | `/export/by-org` |
| Top Tokens / Paths | Bar gauge | `/export/by-token` |
| Top Bot-Classified Tokens | Bar gauge | `/export/by-token?label=bot` |
| Top Detection Signals | Bar gauge | `/export/by-signal` |
| Behavioral Signal Hits | Bar gauge | `/export/behavioral` |
| Recent Events | Table | `/export/json` |

---

## Dashboard Variables

The dashboard uses two template variables configured at import time:

**`DS_INFINITY`** — the Infinity datasource instance. Set to your `SignalTrace Infinity` datasource.

**`SIGNALTRACE_URL`** — your SignalTrace base URL without a trailing slash (e.g. `https://your-signaltrace-domain.example`). All panel URLs are built from this variable.

---

## Time Range

The dashboard defaults to the last 168 hours (7 days). Use the Grafana time picker to adjust. All panels pass `?from=${__from}&to=${__to}` to the export endpoints as Unix millisecond timestamps so the data matches the selected range.
