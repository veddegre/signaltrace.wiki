SignalTrace exposes two authenticated export endpoints that are well-suited for Splunk scripted inputs. This page covers setting up ingestion, recommended index and source type configuration, and useful searches once data is flowing.

---

## Prerequisites

You'll need an export API token configured in `config.local.php`:

```php
define('EXPORT_API_TOKEN', 'your-generated-token');
```

Generate one with `openssl rand -hex 32`. The token authenticates via an `Authorization: Bearer` header, which is not logged by Apache's access log — preferred over the `?api_key=` query parameter for this reason.

Verify the endpoint is working before configuring Splunk:

```bash
curl -s -H "Authorization: Bearer your-token" https://yourdomain.example/export/json | head -20
```

---

## Scripted Input

The JSON endpoint is the better choice for Splunk. The CSV endpoint works but requires more field extraction work.

### Input script

Create the script at `$SPLUNK_HOME/etc/apps/your_app/bin/signaltrace_fetch.sh`:

```bash
#!/bin/bash

ENDPOINT="https://yourdomain.example/export/json"
TOKEN="your-generated-token"

curl -s \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Accept: application/json" \
  "${ENDPOINT}"
```

Make it executable:

```bash
chmod +x signaltrace_fetch.sh
```

### inputs.conf

```ini
[script://./bin/signaltrace_fetch.sh]
disabled = false
interval = 300
sourcetype = signaltrace
index = security
source = signaltrace:export
```

The interval is in seconds. 300 (5 minutes) is a reasonable starting point. The export endpoint applies the configured time window from Settings, so overlap between polls returns duplicate events — see the deduplication note below.

### props.conf

```ini
[signaltrace]
KV_MODE = json
TIME_FORMAT = %Y-%m-%dT%H:%M:%S%z
TIME_PREFIX = "clicked_at":"
MAX_TIMESTAMP_LOOKAHEAD = 30
SHOULD_LINEMERGE = false
```

SignalTrace exports a JSON array. Splunk's default JSON handling expects newline-delimited JSON, so you may need to either modify the fetch script to output one event per line or use a transforms.conf to split the array. The simplest approach is to modify the script:

```bash
#!/bin/bash

ENDPOINT="https://yourdomain.example/export/json"
TOKEN="your-generated-token"

curl -s \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Accept: application/json" \
  "${ENDPOINT}" | python3 -c "
import json, sys
data = json.load(sys.stdin)
for event in data:
    print(json.dumps(event))
"
```

This outputs one JSON object per line, which Splunk ingests cleanly as individual events.

---

## Index and Source Type Recommendations

Use a dedicated `security` index or a purpose-built `signaltrace` index depending on your environment. The source type `signaltrace` keeps it easy to filter in searches.

If you're ingesting other threat intelligence feeds into the same index, tagging events at ingest time makes correlation easier. Add to `transforms.conf`:

```ini
[signaltrace_tag]
REGEX = .
DEST_KEY = MetaData:Sourcetype
FORMAT = sourcetype::signaltrace
```

---

## Useful Fields

Once indexed, each event will have these fields available for searching:

| Field | Description |
|-------|-------------|
| `ip` | Client IP address |
| `confidence_score` | Numeric score, 0–100 |
| `confidence_label` | bot, suspicious, likely-human, human |
| `confidence_reason` | Comma-separated list of signals that fired |
| `token` | The path that was hit |
| `user_agent` | Raw user agent string |
| `ip_org` | ASN organisation name from MaxMind |
| `ip_asn` | ASN number |
| `ip_country` | Two-letter country code |
| `request_method` | GET, POST, etc. |
| `clicked_at` | Timestamp of the event |
| `event_type` | click or pixel |
| `is_bot` | 1 or 0 |

---

## Sample Searches

**All bot-classified events in the last 24 hours:**
```
index=security sourcetype=signaltrace confidence_label=bot earliest=-24h
| table clicked_at, ip, ip_org, ip_country, token, confidence_score, confidence_reason
| sort -clicked_at
```

**Top scanning IPs by hit count:**
```
index=security sourcetype=signaltrace confidence_label=bot earliest=-7d
| stats count by ip, ip_org, ip_country
| sort -count
| head 20
```

**Unique IPs that hit high-risk paths:**
```
index=security sourcetype=signaltrace earliest=-7d
| search confidence_reason="*path:*"
| stats dc(token) as distinct_paths, min(confidence_score) as lowest_score by ip, ip_org
| sort -distinct_paths
```

**Signals breakdown — what's driving bot classifications:**
```
index=security sourcetype=signaltrace confidence_label=bot earliest=-7d
| makemv delim=", " confidence_reason
| mvexpand confidence_reason
| stats count by confidence_reason
| sort -count
```

**Phishing simulation — human and likely-human clicks on a specific token:**
```
index=security sourcetype=signaltrace token="/your-token" earliest=-30d
| search confidence_label=human OR confidence_label=likely-human
| table clicked_at, ip, ip_country, ip_org, confidence_score, user_agent
| sort -clicked_at
```

**Country distribution of bot traffic:**
```
index=security sourcetype=signaltrace confidence_label=bot earliest=-30d
| stats count by ip_country
| sort -count
| head 15
```

---

## Deduplication

The export endpoint returns all events within the configured time window regardless of whether they've been ingested before. If you poll every 5 minutes with a 168-hour window, every poll returns the full week of data and Splunk will index duplicates.

The cleanest solution is to use Splunk's `TRANSFORMS` to set a unique event ID and deduplicate on ingest. Add the `id` field from SignalTrace as the dedup key:

In `props.conf`:
```ini
[signaltrace]
TRANSFORMS-dedup = signaltrace_dedup
```

In `transforms.conf`:
```ini
[signaltrace_dedup]
REGEX = "id"\s*:\s*(\d+)
FORMAT = signaltrace_id::$1
DEST_KEY = MetaData:Index
```

Alternatively, narrow the export window in SignalTrace's Settings to match your poll interval with a small buffer (e.g. a 10-minute window with a 5-minute poll interval), and use Splunk's built-in deduplication:

```
| dedup id
```

---

## Threat Feed as a Lookup

The `/feed/ips.txt` endpoint can be used as a Splunk lookup to enrich other data sources with SignalTrace's classifications.

Create a script to fetch the feed and write it as a CSV lookup:

```bash
#!/bin/bash
curl -s -u admin:yourpassword https://yourdomain.example/feed/ips.txt \
  | awk 'BEGIN{print "ip"} {print}' \
  > $SPLUNK_HOME/etc/apps/your_app/lookups/signaltrace_blocklist.csv
```

Schedule this as a scripted input or a cron job, then use it in searches:

```
index=your_firewall_index
| lookup signaltrace_blocklist ip OUTPUT ip as matched_ip
| search matched_ip=*
| stats count by src_ip, matched_ip
```

This lets you find traffic in other data sources that matches IPs SignalTrace has flagged, without needing to join the data streams at query time.
