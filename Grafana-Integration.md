# Grafana Integration

SignalTrace includes a pre-built Grafana dashboard that visualises honeypot activity using the [Infinity datasource](https://grafana.com/grafana/plugins/yesoreyeram-infinity-datasource/). The dashboard pulls from three dedicated aggregation endpoints that do server-side grouping, avoiding the need for Grafana transformations.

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

## API Endpoints

The dashboard uses three aggregation endpoints in addition to the standard export:

### `/export/stats`

Returns a single JSON object with summary counts. Used by all four stat panels and the pie chart.

```json
{
  "total": 4181,
  "bot_count": 3978,
  "suspicious_count": 199,
  "likely_human_count": 4,
  "human_count": 0,
  "unique_ips": 775,
  "avg_confidence_score": 2.2
}
```

### `/export/by-ip?limit=10`

Returns top IPs by hit count, pre-sorted descending. Used by the Top Source IPs panel.

```json
[
  { "ip": "185.177.72.61", "ip_org": "Bucklog SARL", "ip_country": "FR", "hits": 659 },
  ...
]
```

### `/export/by-country?limit=10`

Returns top countries by hit count, pre-sorted descending. Used by the Top Countries panel.

```json
[
  { "country": "FR", "hits": 699 },
  { "country": "US", "hits": 667 },
  ...
]
```

### `/export/json`

The full event export. Used by the Recent Events table. Supports the same filter parameters as the admin dashboard (`date_from`, `date_to`, `ip`, `path`, `visitor`).

All endpoints authenticate via `Authorization: Bearer <token>` header, which the datasource sends automatically once configured.

---

## Dashboard Panels

| Panel | Type | Endpoint |
|-------|------|----------|
| Total Events | Stat | `/export/stats` → `total` |
| Bot Events | Stat | `/export/stats` → `bot_count` |
| Unique IPs | Stat | `/export/stats` → `unique_ips` |
| Avg Confidence Score | Stat | `/export/stats` → `avg_confidence_score` |
| Confidence Label Distribution | Pie chart | `/export/stats` → label counts |
| Top Source IPs | Bar gauge | `/export/by-ip` |
| Top Countries | Bar gauge | `/export/by-country` |
| Recent Events | Table | `/export/json` |

---

## Time Range

The dashboard defaults to **Last 168 hours** (7 days), matching SignalTrace's default export window. The aggregation endpoints respect the `date_from` and `date_to` filter parameters if you want to scope queries to a specific range.

---

## Nginx Note

If SignalTrace runs behind Nginx, the `Authorization` header must be passed through to PHP. Add this to your Nginx server block:

```nginx
fastcgi_param HTTP_AUTHORIZATION $http_authorization;
```

Or if using proxy_pass:

```nginx
proxy_set_header Authorization $http_authorization;
```

Without this, the Bearer token will be stripped and all API requests will return 401.

Apache passes the `Authorization` header through automatically when the following is present in `.htaccess` (already included in the default SignalTrace config):

```apache
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```
