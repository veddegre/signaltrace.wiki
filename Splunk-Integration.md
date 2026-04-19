SignalTrace includes a Splunk app under `splunk/signaltrace/` with a scripted input, two Dashboard Studio dashboards, and props.conf configuration. The scripted input fetches events incrementally from the SignalTrace JSON export endpoint and indexes them into Splunk.

---

## Requirements

- Splunk Enterprise or Splunk Cloud
- SignalTrace with `EXPORT_API_TOKEN` configured in `config.local.php`
- The SignalTrace export endpoint reachable from the Splunk server
- Python 3 available at `/usr/bin/python3` on the Splunk server

---

## Installation

Copy the `splunk/signaltrace/` directory to your Splunk apps directory:

```bash
cp -r splunk/signaltrace/ /opt/splunk/etc/apps/
```

Restart Splunk:

```bash
/opt/splunk/bin/splunk restart
```

---

## Configuration

### 1. Set endpoint and token

Edit `bin/signaltrace_fetch.sh` and set:

```bash
ENDPOINT="https://your-signaltrace-domain.example/export/json"
TOKEN="your-generated-token"
```

### 2. Enable the scripted input

Edit `local/inputs.conf` (create it if it doesn't exist) and set `disabled = false`:

```ini
[script://./bin/signaltrace_fetch.sh]
disabled  = false
interval  = 300
sourcetype = signaltrace
index     = security
source    = signaltrace:export
```

The input runs every 300 seconds (5 minutes) by default. Adjust `interval` as needed.

### 3. Verify props.conf

The app ships with a `default/props.conf`. If you have a local override at `local/props.conf`, ensure it contains at minimum:

```ini
[signaltrace]
KV_MODE             = json
SHOULD_LINEMERGE    = false
MAX_TIMESTAMP_LOOKAHEAD = 30
TIME_FORMAT  = %Y-%m-%dT%H:%M:%S%z
TIME_PREFIX  = "clicked_at":"
```

Run `btool` to verify there are no errors:

```bash
/opt/splunk/bin/splunk btool check --debug 2>&1 | grep signaltrace
```

---

## Scripted Input

The scripted input (`bin/signaltrace_fetch.sh`) incrementally fetches new events and emits each as a single-line JSON event for Splunk to index.

### Incremental fetching

The script maintains two state files in `$SPLUNK_HOME/var/lib/signaltrace/`:

- `last_id` — the highest event ID indexed so far
- `last_ms` — the highest `clicked_at_unix_ms` value indexed so far

On each run, the script passes `?from=${LAST_MS}` to the export endpoint so the server filters server-side, reducing payload size on busy instances. Python then filters any remaining duplicates by ID as a safety net.

### Error handling

The script exits 0 on all error paths (network failure, empty response, invalid JSON) so Splunk does not mark the input as permanently failed. Errors are logged to stderr and appear in the Splunk internal logs.

### Locking

A lockfile at `/tmp/signaltrace_fetch.lock` prevents overlapping runs if a fetch takes longer than the interval.

---

## Fields

All fields are extracted automatically from the JSON event via `KV_MODE = json`. The following fields are indexed per event:

**Core:** `id`, `event_type`, `clicked_at`, `clicked_at_unix_ms`, `token`, `link_id`

**Network:** `ip`, `ip_asn`, `ip_org`, `ip_country`, `x_forwarded_for`, `remote_port`

**Scoring:** `confidence_score`, `confidence_label`, `confidence_reason`, `is_bot`, `bot_reason`, `first_for_token`, `prior_events_for_token`

**Request:** `request_method`, `request_uri`, `query_string`, `scheme`, `request_host`, `referer`, `user_agent`, `accept`, `accept_language`, `accept_encoding`, `sec_fetch_site`, `sec_fetch_mode`, `sec_fetch_dest`, `sec_ch_ua`, `sec_ch_ua_platform`

**Token:** `description`, `destination`, `exclude_from_feed`, `force_include_in_feed`, `include_in_email`, `include_in_token_webhook`

**Visitor:** `visitor_hash`

Note: the host field from the database is exported as `request_host` to avoid collision with Splunk's built-in `host` metadata field, which would shadow the JSON value at index time.

---

## props.conf EVALs

The app's `props.conf` includes several derived fields computed at search time:

**`confidence_reasons_mv`** — splits the comma-separated `confidence_reason` string into a multivalue field for use with `mvexpand` and `stats count by confidence_reasons_mv`:

```
EVAL-confidence_reasons_mv = split(trim(confidence_reason), ", ")
```

**CIM field aliases** — maps SignalTrace fields to Common Information Model names so the data works with standard Splunk security apps:

```
FIELDALIAS-src           = ip AS src
FIELDALIAS-src_ip        = ip AS src_ip
FIELDALIAS-http_user_agent = user_agent AS http_user_agent
FIELDALIAS-url_path      = request_uri AS url_path
FIELDALIAS-http_method   = request_method AS http_method
FIELDALIAS-uri_query     = query_string AS uri_query
FIELDALIAS-dest          = request_host AS dest
```

**Boolean coercions:**

```
EVAL-is_bot_bool         = if(is_bot==1 OR is_bot=="1", "true", "false")
EVAL-is_known_token      = if(link_id=="null" OR isnull(link_id), "false", "true")
EVAL-first_hit_for_token = if(first_for_token=="1", "true", "false")
```

**Numeric type enforcement:**

```
EVAL-confidence_score_num = tonumber(confidence_score)
EVAL-prior_events_num     = tonumber(prior_events_for_token)
EVAL-clicked_at_ms        = tonumber(clicked_at_unix_ms)
```

**Subdomain extraction:**

```
EVAL-subdomain = if(match(request_host, "^\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}$"), "(ip)", if(mvcount(split(request_host, ".")) <= 2, "(root)", mvindex(split(request_host, "."), 0)))
```

Note: EVALs apply at search time. Events already indexed before the EVALs were added will have derived fields computed on the fly when searched.

---

## Dashboards

### SignalTrace — Overview

A 1920×1080 SOC display dashboard showing the last 24 hours. No time picker inputs — always shows the last 24 hours relative to now. Panels include stat panels for total events, unique IPs, unique tokens, bot %, avg confidence score, and bot events; an events over time line chart; a confidence label distribution pie; top IPs, countries, and organisations; top tokens; top bot-classified tokens; top detection signals; and behavioral signal hits.

### SignalTrace — Event Investigation

A filterable event table for investigation. Includes a time range picker and text filters for token/path, IP address, and classification. The event table shows timestamp, ID, IP, country, org, confidence label, score, token, URI, event type, method, and user agent. Supports up to 200 events per query.

---

## Useful Searches

**Top signals by frequency:**
```spl
index=security sourcetype=signaltrace
| mvexpand confidence_reasons_mv
| stats count by confidence_reasons_mv
| sort - count
```

**Bot traffic by country:**
```spl
index=security sourcetype=signaltrace confidence_label=bot
| stats count by ip_country
| sort - count
```

**Behavioral signals in the last hour:**
```spl
index=security sourcetype=signaltrace earliest=-1h
| mvexpand confidence_reasons_mv
| where match(confidence_reasons_mv, "^(burst_activity|rapid_repeat|fast_repeat|multi_token_scan)$")
| stats count by ip, confidence_reasons_mv
| sort - count
```

**New IPs not seen before today:**
```spl
index=security sourcetype=signaltrace earliest=-24h
| stats min(clicked_at) as first_seen by ip
| where first_seen >= relative_time(now(), "-24h")
| sort - first_seen
```
