SignalTrace provides authenticated export endpoints that integrate cleanly with Splunk scripted inputs. This guide walks through setup, ingestion, deduplication, and useful searches.

---

## Prerequisites

### Configure an Export API Token

In `config.local.php`:

```php
define('EXPORT_API_TOKEN', 'your-generated-token');
```

Generate a token:

```bash
openssl rand -hex 32
```

SignalTrace supports:

- **Preferred:** `Authorization: Bearer <token>`
- **Fallback:** `?api_key=<token>`

Use the Bearer header to avoid exposing tokens in logs.

---

## Verify the Endpoint

Before configuring Splunk:

```bash
curl -s \
  -H "Authorization: Bearer your-token" \
  https://yourdomain.example/export/json | head -20
```

Expected: valid JSON (`[` ... `]`)

If this fails:

- confirm `EXPORT_API_TOKEN`
- ensure Apache forwards the Authorization header:

```apache
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```

---

## Splunk Scripted Input

### Create the Fetch Script

Path:

```
$SPLUNK_HOME/etc/apps/your_app/bin/signaltrace_fetch.sh
```

Script:

```bash
#!/bin/bash
set -euo pipefail

SPLUNK_HOME="${SPLUNK_HOME:-/opt/splunk}"
ENDPOINT="https://yourdomain.example/export/json"
TOKEN="your-generated-token"

CURL="/usr/bin/curl"
PYTHON="/usr/bin/python3"

STATE_DIR="$SPLUNK_HOME/var/lib/signaltrace"
STATE_FILE="$STATE_DIR/last_id"
LOCKFILE="/tmp/signaltrace_fetch.lock"

TMPFILE="/tmp/signaltrace_fetch.$$"
ERRFILE="/tmp/signaltrace_fetch_err.$$"
NEWSTATE="/tmp/signaltrace_lastid.$$"

cleanup() {
  rm -f "$TMPFILE" "$ERRFILE" "$NEWSTATE"
}
trap cleanup EXIT

# Prevent overlapping runs
exec 9>"$LOCKFILE"
flock -n 9 || exit 0

mkdir -p "$STATE_DIR"

# Initialize state file
if [ ! -f "$STATE_FILE" ]; then
  echo "0" > "$STATE_FILE"
fi

LAST_ID=$(cat "$STATE_FILE")

"$CURL" -sS --fail \
  --connect-timeout 15 \
  --max-time 60 \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Accept: application/json" \
  "$ENDPOINT" >"$TMPFILE" 2>"$ERRFILE" || {
    echo "signaltrace_fetch: curl failed" >&2
    cat "$ERRFILE" >&2
    exit 1
  }

if [ ! -s "$TMPFILE" ]; then
  echo "signaltrace_fetch: empty response body" >&2
  exit 1
fi

"$PYTHON" - "$TMPFILE" "$LAST_ID" "$NEWSTATE" <<'PY'
import json
import sys

json_file = sys.argv[1]
last_id = int(sys.argv[2])
state_out = sys.argv[3]

with open(json_file, "r", encoding="utf-8") as f:
    data = json.load(f)

max_id = last_id

for event in data:
    event_id = int(event.get("id", 0))
    if event_id > last_id:
        print(json.dumps(event))
        if event_id > max_id:
            max_id = event_id

with open(state_out, "w", encoding="utf-8") as f:
    f.write(str(max_id))
PY

mv "$NEWSTATE" "$STATE_FILE"
```

Make executable:

```bash
chmod +x signaltrace_fetch.sh
```

---

## inputs.conf

```ini
[script://./bin/signaltrace_fetch.sh]
disabled = false
interval = 300
sourcetype = signaltrace
index = security
source = signaltrace:export
```

Notes:

- `interval` is in seconds (300 = 5 minutes)
- runs as Splunk service account
- environment is minimal — use full binary paths

---

## props.conf

```ini
[signaltrace]
KV_MODE = json
TIME_FORMAT = %Y-%m-%dT%H:%M:%S%z
TIME_PREFIX = "clicked_at":"
MAX_TIMESTAMP_LOOKAHEAD = 30
SHOULD_LINEMERGE = false
```

The script outputs newline-delimited JSON, so no additional transforms are needed.

---

## Deduplication (Important)

SignalTrace’s export endpoint returns all events within the configured time window.

Without handling this, Splunk will re-ingest duplicates on every poll.

### Correct Approach: Script-Level Deduplication

The fetch script:

- tracks the last ingested `id`
- only emits events where `id > last_id`
- updates the checkpoint after each run

This ensures:

- no duplicate indexing
- reduced license usage
- consistent ingestion behavior

### State File

Stored at:

```
$SPLUNK_HOME/var/lib/signaltrace/last_id
```

### Resetting Ingestion

To re-import all data:

```bash
rm -f /opt/splunk/var/lib/signaltrace/last_id
```

---

## Available Fields

| Field | Description |
|------|-------------|
| `ip` | Client IP |
| `confidence_score` | Numeric score |
| `confidence_label` | bot / suspicious / likely-human / human |
| `confidence_reason` | Triggered signals |
| `token` | Path accessed |
| `user_agent` | Raw UA string |
| `ip_org` | ASN org |
| `ip_asn` | ASN |
| `ip_country` | Country |
| `request_method` | HTTP method |
| `clicked_at` | Timestamp |
| `event_type` | click / pixel |
| `is_bot` | 1 or 0 |

---

## Sample Searches

### Bot traffic (24h)

```spl
index=security sourcetype=signaltrace confidence_label=bot earliest=-24h
| table clicked_at ip ip_org ip_country token confidence_score confidence_reason
| sort -clicked_at
```

---

### Top scanning IPs

```spl
index=security sourcetype=signaltrace confidence_label=bot earliest=-7d
| stats count by ip ip_org ip_country
| sort -count
| head 20
```

---

### Signal breakdown

```spl
index=security sourcetype=signaltrace confidence_label=bot earliest=-7d
| makemv delim=", " confidence_reason
| mvexpand confidence_reason
| stats count by confidence_reason
| sort -count
```

---

### Phishing simulation clicks

```spl
index=security sourcetype=signaltrace token="/your-token" earliest=-30d
| search confidence_label=human OR confidence_label=likely-human
| table clicked_at ip ip_country ip_org confidence_score user_agent
| sort -clicked_at
```

---

## Threat Feed Integration

SignalTrace provides:

```
/feed/ips.txt
```

Convert to lookup:

```bash
#!/bin/bash
curl -s -u admin:yourpassword https://yourdomain.example/feed/ips.txt \
  | awk 'BEGIN{print "ip"} {print}' \
  > $SPLUNK_HOME/etc/apps/your_app/lookups/signaltrace_blocklist.csv
```

Use in Splunk:

```spl
index=firewall
| lookup signaltrace_blocklist ip OUTPUT ip as matched_ip
| search matched_ip=*
| stats count by src_ip matched_ip
```

---

## Troubleshooting

### curl failed

- check network access
- verify TLS/CA certs
- confirm endpoint URL

### empty response

- verify SignalTrace has data
- confirm export window settings

### JSON errors

- usually caused by empty or invalid responses
- ensure `--fail` is used in curl

### Bearer auth issues

Ensure Apache config includes:

```apache
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```

---

## Summary

- Use Bearer authentication
- Use JSON export endpoint
- Convert to line-delimited JSON
- Deduplicate using a checkpoint file
- Align polling interval with expected data volume