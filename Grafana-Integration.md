SignalTrace includes a pre-built Grafana dashboard that visualises honeypot activity using the [Infinity datasource](https://grafana.com/grafana/plugins/yesoreyeram-infinity-datasource/). All aggregation is handled server-side — the dashboard requires no Grafana transformations.

---

## Prerequisites

- A Grafana instance (Grafana Cloud free tier works)
- The [Infinity datasource plugin](https://grafana.com/grafana/plugins/yesoreyeram-infinity-datasource/) installed
- An export API token configured in `config.local.php`:

```php
define('EXPORT_API_TOKEN', 'your-generated-token');
```

Generate a token with:

```bash
openssl rand -hex 32
```

---

## Step 1 — Configure the Infinity Datasource

In Grafana, go to **Connections → Data Sources → Add new data source** and search for **Infinity**.

Name it **SignalTrace Infinity** (the dashboard variable defaults to this name).

Under **Authentication**:
- Set **Auth type** to **Bearer Token**
- Paste your export API token

Under **Allowed Hosts**, add your SignalTrace domain:
```
https://your-signaltrace-domain.example
```

Save and test the datasource.

---

## Step 2 — Import the Dashboard

The dashboard JSON is included in the repository at `grafana/signaltrace-dashboard.json`.

In Grafana, go to **Dashboards → Import**, upload the JSON file, and fill in the two prompted variables:

| Variable | Description |
|----------|-------------|
| **Infinity Datasource** | Select your `SignalTrace Infinity` datasource |
| **SignalTrace Base URL** | Your full domain, e.g. `https://your-signaltrace-domain.example` |

There is no token variable — authentication is handled entirely by the datasource configuration.

---

## Dashboard Panels

The dashboard contains 16 panels across five rows.

| Panel | Type | Endpoint |
|-------|------|----------|
| Total Events | Stat | `/export/stats/extended` → `total` |
| Bot Events | Stat | `/export/stats/extended` → `bot_count` |
| Bot % | Stat | `/export/stats/extended` → `bot_pct` |
| Unique IPs | Stat | `/export/stats/extended` → `unique_ips` |
| Unique Tokens | Stat | `/export/stats/extended` → `unique_tokens` |
| Avg Confidence Score | Stat | `/export/stats/extended` → `avg_confidence_score` |
| Events Over Time | Timeseries | `/export/over-time` |
| Confidence Label Distribution | Donut | `/export/stats/extended` → label counts |
| Top Source IPs | Bar gauge | `/export/by-ip?limit=5` |
| Traffic by Country | Bar gauge | `/export/by-country?limit=5` |
| Top ASN Organizations | Table | `/export/by-org?limit=5` |
| Top Tokens / Paths | Bar gauge | `/export/by-token?limit=5` |
| Top Bot-Classified Tokens | Bar gauge | `/export/by-token?limit=5&label=bot` |
| Top Detection Signals | Bar gauge | `/export/by-signal?limit=8` |
| Behavioral Signal Hits | Bar gauge | `/export/behavioral-signals` |
| Recent Events | Table | `/export/json` |

---

## API Endpoints

All endpoints authenticate via `Authorization: Bearer <token>`, which the Infinity datasource sends automatically once configured.

### `/export/stats/extended`

Returns summary statistics including unique token count and bot percentage. Used by all six stat panels and the confidence donut.

```json
{
  "total": 4192,
  "bot_count": 3988,
  "suspicious_count": 180,
  "likely_human_count": 12,
  "human_count": 12,
  "unique_ips": 781,
  "unique_tokens": 24,
  "avg_confidence_score": 2.2,
  "bot_pct": 95.1
}
```

### `/export/by-ip?limit=5`

Top source IPs by hit count. Used by the Top Source IPs panel.

```json
[
  { "ip": "185.177.72.61", "ip_org": "Bucklog SARL", "ip_country": "FR", "hits": 659 }
]
```

### `/export/by-country?limit=5`

Top countries by hit count. Used by the Traffic by Country panel.

```json
[
  { "country": "FR", "hits": 699 },
  { "country": "US", "hits": 671 }
]
```

### `/export/by-org?limit=5`

Top ASN organisations by hit count. Used by the Top ASN Organizations panel.

```json
[
  { "org": "Microsoft Corporation", "asn": "8075", "hits": 244 }
]
```

### `/export/by-token?limit=5`

Top tokens by hit count. Accepts an optional `label=` filter (e.g. `label=bot`) for the bot-classified tokens panel.

```json
[
  { "token": "root", "hits": 138 },
  { "token": ".env", "hits": 32 }
]
```

### `/export/by-signal?limit=8`

Top confidence reason signals, exploded from the stored `confidence_reason` field. Excludes `country_penalty` and `ip_override` meta-reasons.

```json
[
  { "signal": "get_request", "hits": 4510 },
  { "signal": "no_referer", "hits": 4383 }
]
```

### `/export/behavioral-signals`

Returns only behavioral signal hits: `burst_activity`, `rapid_repeat`, `fast_repeat`, and `multi_token_scan`. Server-side filtered — no Grafana transformation needed.

```json
[
  { "signal": "multi_token_scan", "hits": 2735 },
  { "signal": "burst_activity", "hits": 2596 }
]
```

### `/export/over-time?from=MS&to=MS`

Events bucketed by confidence label over time. The `from` and `to` parameters are Unix timestamps in milliseconds — Grafana passes these automatically via `${__from}` and `${__to}`.

Bucket size adapts to the time range automatically:

| Span | Bucket size |
|------|-------------|
| Under 6 hours | 15 minutes |
| 6–48 hours | 1 hour |
| 2–14 days | 6 hours |
| Over 14 days | 1 day |

```json
[
  { "bucket": "2026-04-14 10:00", "label": "bot", "hits": 42 },
  { "bucket": "2026-04-14 10:00", "label": "suspicious", "hits": 3 }
]
```

### `/export/stats`

The original stats endpoint — returns the same fields as `/export/stats/extended` minus `unique_tokens` and `bot_pct`. Retained for backward compatibility.

### `/export/json`

Full event export. Used by the Recent Events table. Supports `date_from`, `date_to`, `ip`, `path`, `visitor`, and `known` filter parameters.

---

## Time Range

The dashboard defaults to **Last 168 hours** (7 days). The Events Over Time panel adapts its bucket size automatically when you change the Grafana time range.

---

## Nginx Note

If SignalTrace runs behind Nginx, the `Authorization` header must be passed through to PHP. Add this to your Nginx server block:

```nginx
fastcgi_param HTTP_AUTHORIZATION $http_authorization;
```

Or if using `proxy_pass`:

```nginx
proxy_set_header Authorization $http_authorization;
```

Without this, the Bearer token will be stripped and all API requests will return 401.

Apache passes the header through automatically when the following is present in `.htaccess` (already included in the default SignalTrace config):

```apache
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```
