This guide walks through ingesting SignalTrace data into Splunk using a scripted input, along with recommended configurations, deduplication strategies, and troubleshooting tips.

---

## Overview

SignalTrace exposes authenticated export endpoints that are ideal for SIEM ingestion. This integration uses the JSON export endpoint and converts it into newline-delimited JSON for clean ingestion into Splunk.

---

## Prerequisites

### 1. Enable API Access

In `config.local.php`:

```php
define('EXPORT_API_TOKEN', 'your-generated-token');
```

Generate a token:

```bash
openssl rand -hex 32
```

### 2. Configure Apache

Apache strips the `Authorization` header before it reaches PHP by default. Add this line inside your `<VirtualHost>` block or the integration will silently fail regardless of whether your token is correct:

```apache
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```

Reload Apache after adding it:

```bash
sudo systemctl reload apache2
```

### 3. Test the Endpoint

```bash
curl -s \
  -H "Authorization: Bearer your-token" \
  -H "Accept: application/json" \
  https://yourdomain.example/export/json | head -20
```

---

## Scripted Input

### Script Location

```
$SPLUNK_HOME/etc/apps/signaltrace/bin/signaltrace_fetch.sh
```

### Working Script

This version handles curl failures cleanly, avoids Splunk JSON parsing issues, converts a JSON array into newline-delimited JSON, works around Splunk's certificate environment issue, uses a checkpoint file to avoid re-ingesting the same SignalTrace event IDs, and prevents overlapping runs.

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

# Prevent Splunk SSL env vars from breaking curl
unset SSL_CERT_FILE
unset SSL_CERT_DIR
unset CURL_CA_BUNDLE

CA_BUNDLE="/etc/ssl/certs/ca-certificates.crt"

"$CURL" -sS --fail \
  --cacert "$CA_BUNDLE" \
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

`interval` is in seconds — 300 is 5 minutes. The script runs as the Splunk service account. Full paths are used for `curl` and `python3` because Splunk runs scripts in a limited environment.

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

---

## Deduplication

SignalTrace's export endpoint returns all events within the configured time window. Without deduplication, Splunk will re-index the same events on every poll.

The script handles this by storing the highest ingested SignalTrace event ID and only emitting events with a higher `id`. The checkpoint is stored at:

```
$SPLUNK_HOME/var/lib/signaltrace/last_id
```

To force a full re-import:

```bash
rm -f /opt/splunk/var/lib/signaltrace/last_id
```

---

## Useful Fields

| Field | Description |
|-------|-------------|
| `id` | SignalTrace event ID |
| `ip` | Client IP |
| `confidence_score` | Numeric score, 0–100 |
| `confidence_label` | bot, suspicious, likely-human, or human |
| `confidence_reason` | Triggered detection signals |
| `token` | Path accessed |
| `user_agent` | Raw user-agent string |
| `ip_org` | ASN organisation name |
| `ip_asn` | ASN number |
| `ip_country` | Two-letter country code |
| `request_method` | HTTP method |
| `clicked_at` | Event timestamp |
| `event_type` | click or pixel |
| `is_bot` | 1 or 0 |

---

## Sample Searches

**Bot traffic in the last 24 hours:**
```spl
index=security sourcetype=signaltrace confidence_label=bot earliest=-24h
| table clicked_at ip ip_country token confidence_score confidence_reason
| sort -clicked_at
```

**Top source IPs:**
```spl
index=security sourcetype=signaltrace earliest=-7d
| stats count by ip
| sort -count
| head 20
```

**Signal breakdown — what's driving classifications:**
```spl
index=security sourcetype=signaltrace
| makemv delim=", " confidence_reason
| mvexpand confidence_reason
| stats count by confidence_reason
| sort -count
```

**Recent human and likely-human activity:**
```spl
index=security sourcetype=signaltrace (confidence_label=human OR confidence_label="likely-human") earliest=-30d
| table clicked_at ip ip_country ip_org token confidence_score user_agent
| sort -clicked_at
```

---

## Optional Threat Feed Lookup

The `/feed/ips.txt` endpoint can be ingested as a Splunk lookup to enrich other data sources:

```bash
curl -s -u admin:yourpassword https://yourdomain.example/feed/ips.txt \
  | awk 'BEGIN{print "ip"} {print}' \
  > signaltrace_blocklist.csv
```

Then use it in searches:

```spl
| lookup signaltrace_blocklist ip OUTPUT ip as matched_ip
| search matched_ip=*
```

---

## Common Issues

### JSON decode errors

```
json.decoder.JSONDecodeError: Expecting value
```

The script returned empty output, curl failed, or the endpoint returned invalid JSON. The recommended script above handles these cases with `--fail`, an empty response check, and stderr logging.

### Bearer token works in manual test but not in Splunk

Apache is not forwarding the `Authorization` header to PHP. Add the `SetEnvIf` directive to your vhost config — see the Prerequisites section above.

### curl certificate error in Splunk

```
curl: (77) error setting certificate file: /opt/splunk/openssl/cert.pem
```

Splunk injects SSL environment variables that point curl at its own CA bundle, which isn't always accessible or valid for system curl. The recommended script handles this by unsetting those variables and explicitly passing `--cacert` with the system CA bundle.

### Too many concurrent historical searches

```
The maximum number of concurrent historical searches on this instance has been reached.
```

Dashboard Studio launched more searches than the Splunk instance allows simultaneously. Reduce the number of panels, split large dashboards across tabs, or combine searches where possible.

---

## Notes

The JSON endpoint is recommended over CSV for Splunk ingestion. Always prefer `Authorization: Bearer` over the `?api_key=` query parameter — the header is not logged by Apache, the query parameter is. SignalTrace data will include normal internet scanning and reconnaissance traffic — that is expected and part of the value of the tool.
