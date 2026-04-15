SignalTrace can be visualized in Grafana using one of two datasource approaches depending on your deployment.

---

## Choosing an Approach

| | Infinity Datasource | SQLite Datasource |
|---|---|---|
| **Works with** | Any SignalTrace deployment | Same-host or network-accessible SQLite file |
| **Data source** | `/export/json` HTTP endpoint | Database file directly |
| **Requires** | Export API token | File path access to `database.db` |
| **Best for** | Remote Grafana, Docker, cloud | Grafana on same host as SignalTrace |
| **Refresh lag** | Export window setting | Real-time |

---

## Option A — Infinity Datasource (recommended)

The Infinity datasource plugin polls the `/export/json` endpoint over HTTP. Works with any SignalTrace deployment.

### 1. Install the plugin

```bash
grafana-cli plugins install yesoreyeram-infinity-datasource
sudo systemctl restart grafana-server
```

Or in Grafana Cloud: **Administration → Plugins → search "Infinity"**.

### 2. Add the datasource

1. Go to **Connections → Data Sources → Add new**
2. Search for **Infinity** and select it
3. Name it `SignalTrace Infinity`
4. No URL needed at the datasource level — URLs are set per panel
5. Click **Save & Test**

### 3. Configure authentication

SignalTrace export endpoints accept a Bearer token. Set your export API token in each panel's URL options header:

```
Authorization: Bearer your-export-api-token
```

The dashboard template variable `SIGNALTRACE_TOKEN` handles this automatically once you set it after import.

### 4. Import the dashboard

1. Go to **Dashboards → Import**
2. Upload `grafana_dashboard_infinity.json` or paste its contents
3. Select your **Infinity** datasource when prompted
4. Set the `SIGNALTRACE_URL` variable to your SignalTrace base URL (e.g. `https://yourdomain.example`)
5. Set the `SIGNALTRACE_TOKEN` variable to your export API token

### 5. Notes on the export window

The `/export/json` endpoint returns data within the configured export time window (default 168 hours). To change what Grafana sees, adjust the **Export Window Hours** setting in SignalTrace Settings. The endpoint does not support arbitrary time ranges — for time-based filtering, use the SQLite approach instead.

---

## Option B — SQLite Datasource

The SQLite datasource reads the database file directly. Only practical when Grafana runs on the same host as SignalTrace, or when the `data/` directory is accessible via a network mount.

### 1. Install the plugin

```bash
grafana-cli plugins install frser-sqlite-datasource
sudo systemctl restart grafana-server
```

### 2. Add the datasource

1. Go to **Connections → Data Sources → Add new**
2. Search for **SQLite** and select it
3. Name it `SignalTrace SQLite`
4. Set the **Path** to your database file: `/var/www/signaltrace/data/database.db`
5. Click **Save & Test**

Grafana needs read access to the file. The database is owned by `www-data` with mode `664`, so add the Grafana service user to the `www-data` group:

```bash
sudo usermod -aG www-data grafana
sudo systemctl restart grafana-server
```

### 3. Import the dashboard

1. Go to **Dashboards → Import**
2. Upload `grafana_dashboard_sqlite.json` or paste its contents
3. Select your **SignalTrace SQLite** datasource when prompted

### 4. Notes on the SQLite approach

The SQLite datasource reads the live database in real time. The dashboards query the last 24 hours using `datetime('now', '-24 hours')`. To change the window, edit the query in each panel.

Because Grafana reads the database directly while Apache also writes to it, enable WAL mode to avoid lock contention — SignalTrace enables this by default (`PRAGMA journal_mode = WAL`), so no additional configuration is needed.

---

## Dashboard Contents

Both dashboards include the same panels:

**Stat row**
- Total Events
- Bot Events
- Unique IPs
- Avg Confidence Score
- Bot %

**Charts**
- Confidence Label Distribution (donut)
- Events Over Time (timeseries, coloured by label)
- Top Source IPs (horizontal bar)
- Top Countries (horizontal bar)
- Top ASN Organisations (horizontal bar)
- Behavioral Signal Hits — burst activity, rapid repeat, fast repeat, multi-token scan
- Recent Events (table with colour-coded labels)

---

## Colour Reference

The dashboards use the same colour palette as the SignalTrace admin UI:

| Label | Colour |
|---|---|
| `bot` | `#ef4444` (red) |
| `suspicious` | `#f59e0b` (amber) |
| `likely-human` | `#38bdf8` (sky blue) |
| `human` | `#22c55e` (green) |

---

## Alerting

Grafana alerting can be configured on any panel. Useful alert conditions:

**Bot spike** — alert when bot events in the last 15 minutes exceed a threshold:
```sql
SELECT COUNT(*) FROM clicks 
WHERE confidence_label = 'bot' 
AND clicked_at >= datetime('now', '-15 minutes')
```

**Behavioral signals** — alert when burst or rapid repeat hits appear:
```sql
SELECT COUNT(*) FROM clicks 
WHERE clicked_at >= datetime('now', '-15 minutes')
AND (confidence_reason LIKE '%burst_activity%' 
  OR confidence_reason LIKE '%rapid_repeat%')
```

**New IP override hits** — alert when a blocked IP makes a request:
```sql
SELECT COUNT(*) FROM clicks 
WHERE clicked_at >= datetime('now', '-15 minutes')
AND confidence_reason LIKE '%ip_override:block%'
```

Configure alert contact points in **Alerting → Contact Points** and attach them to alert rules on each panel.