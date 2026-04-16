# API Reference

SignalTrace exposes endpoints for automation, SIEM integration, and dashboarding.

---

## Authentication

All endpoints require authentication. Use a Bearer token in the request header:

```
Authorization: Bearer <your-token>
```

Or as a query parameter:

```
?api_key=<your-token>
```

The query parameter approach is less preferred — the token will appear in plaintext in access logs and any intermediate proxy logs. Use the Bearer header wherever possible.

Configure your token in `config.local.php`:

```php
define('EXPORT_API_TOKEN', 'your-generated-token');
```

Generate one with `openssl rand -hex 32`.

**Nginx note:** Nginx strips the `Authorization` header before it reaches PHP by default. Add the following to your `fastcgi_params` or server block:

```nginx
fastcgi_param HTTP_AUTHORIZATION $http_authorization;
```

If using `proxy_pass` instead of FastCGI:

```nginx
proxy_set_header Authorization $http_authorization;
```

Apache passes the header through automatically when the `SetEnvIf` directive is present in `.htaccess`, which is included in the default SignalTrace configuration.

---

## /export/json

Returns all matching events as a JSON array. Suitable for SIEM ingestion and the Grafana Recent Events table.

```
GET /export/json
```

### Filters

| Parameter | Description |
|-----------|-------------|
| `ip=` | Filter by IP address (partial match) |
| `path=` | Filter by token/path (partial match) |
| `visitor=` | Filter by visitor hash (partial match) |
| `known=1` | Only return events for known tracked tokens |
| `date_from=` | Start date, format `YYYY-MM-DD` |
| `date_to=` | End date, format `YYYY-MM-DD` |

When no filters are provided, the export applies the configured confidence threshold and time window from Settings. When any filter is present, those settings are bypassed and all matching events are returned regardless of score.

---

## /export/csv

Returns the same data as `/export/json` in CSV format. Supports the same filter parameters. The response includes a `Content-Disposition: attachment` header with a timestamped filename.

```
GET /export/csv
```

---

## /export/stats

Returns a single JSON object with pre-aggregated summary counts. Much faster than counting rows from `/export/json` for dashboarding use cases.

```
GET /export/stats
```

```json
{
  "total": 4192,
  "bot_count": 3988,
  "suspicious_count": 180,
  "likely_human_count": 12,
  "human_count": 12,
  "unique_ips": 781,
  "avg_confidence_score": 2.2
}
```

Supports `date_from=` and `date_to=`. When no filters are provided, uses the configured export window from Settings.

---

## /export/stats/extended

Extends `/export/stats` with `unique_tokens` and `bot_pct`. Used by the Grafana stat panels and confidence donut.

```
GET /export/stats/extended
```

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

---

## /export/by-ip

Returns top source IPs by hit count, pre-aggregated and sorted descending.

```
GET /export/by-ip?limit=10
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit=` | 20 | Number of results (max 500) |
| `date_from=` | — | Start date filter |
| `date_to=` | — | End date filter |

```json
[
  { "ip": "185.177.72.61", "ip_org": "Bucklog SARL", "ip_country": "FR", "hits": 659 },
  { "ip": "51.107.84.163", "ip_org": "Microsoft Corporation", "ip_country": "CH", "hits": 231 }
]
```

---

## /export/by-country

Returns top source countries by hit count, pre-aggregated and sorted descending.

```
GET /export/by-country?limit=10
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit=` | 20 | Number of results (max 500) |
| `date_from=` | — | Start date filter |
| `date_to=` | — | End date filter |

```json
[
  { "country": "FR", "hits": 699 },
  { "country": "US", "hits": 671 }
]
```

---

## /export/by-org

Returns top ASN organisations by hit count, pre-aggregated and sorted descending.

```
GET /export/by-org?limit=5
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit=` | 5 | Number of results (max 100) |
| `date_from=` | — | Start date filter |
| `date_to=` | — | End date filter |

```json
[
  { "org": "Microsoft Corporation", "asn": "8075", "hits": 244 },
  { "org": "Bucklog SARL", "asn": "57369", "hits": 179 }
]
```

---

## /export/by-token

Returns top tokens/paths by hit count. Accepts an optional label filter.

```
GET /export/by-token?limit=5
GET /export/by-token?limit=5&label=bot
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit=` | 5 | Number of results (max 100) |
| `label=` | — | Filter by confidence label (`bot`, `suspicious`, `likely-human`, `human`) |
| `date_from=` | — | Start date filter |
| `date_to=` | — | End date filter |

```json
[
  { "token": "root", "hits": 138 },
  { "token": ".env", "hits": 32 }
]
```

---

## /export/by-signal

Returns top confidence reason signals, exploded from the comma-separated `confidence_reason` field. Excludes `country_penalty` and `ip_override` meta-reasons.

```
GET /export/by-signal?limit=8
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit=` | 8 | Number of results (max 100) |
| `date_from=` | — | Start date filter |
| `date_to=` | — | End date filter |

```json
[
  { "signal": "get_request", "hits": 4510 },
  { "signal": "no_referer", "hits": 4383 },
  { "signal": "sec_fetch_missing", "hits": 4345 }
]
```

---

## /export/behavioral-signals

Returns only behavioral signal hits: `burst_activity`, `rapid_repeat`, `fast_repeat`, and `multi_token_scan`. Server-side filtered — no transformation needed.

```
GET /export/behavioral-signals
```

```json
[
  { "signal": "multi_token_scan", "hits": 2735 },
  { "signal": "burst_activity", "hits": 2596 },
  { "signal": "rapid_repeat", "hits": 2411 },
  { "signal": "fast_repeat", "hits": 539 }
]
```

---

## /export/over-time

Returns events bucketed by confidence label over time. The `from` and `to` parameters are Unix timestamps in milliseconds.

```
GET /export/over-time?from=1713052800000&to=1713139200000
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `from=` | now − 7 days | Start of range in Unix ms |
| `to=` | now | End of range in Unix ms |

Bucket size adapts automatically to the span:

| Span | Bucket size |
|------|-------------|
| Under 6 hours | 15 minutes |
| 6–48 hours | 1 hour |
| 2–14 days | 6 hours |
| Over 14 days | 1 day |

```json
[
  { "bucket": "2026-04-14 10:00", "label": "bot", "hits": 42 },
  { "bucket": "2026-04-14 10:00", "label": "suspicious", "hits": 3 },
  { "bucket": "2026-04-14 11:00", "label": "bot", "hits": 38 }
]
```

---

## /feed/ips.txt

Returns a deduplicated list of IPs at or above the configured confidence threshold. Requires admin Basic Auth credentials.

```
GET /feed/ips.txt
```

Respects per-token and per-ASN feed exclusion flags. IPs with an active `allow` override are excluded. IPs with an active `block` override are always included regardless of score.

### All Feed Formats

| Endpoint | Format |
|----------|--------|
| `/feed/ips.txt` | Plain text, one IP per line |
| `/feed/ips.nginx` | Nginx `deny` directives |
| `/feed/ips.iptables` | iptables-restore format |
| `/feed/ips.cidr` | CIDR notation (`/32`) |
| `/feed/ipv6.txt` | IPv6 plain text |
| `/feed/ipv6.nginx` | IPv6 Nginx deny |
| `/feed/ipv6.iptables` | IPv6 iptables-restore |
| `/feed/ipv6.cidr` | IPv6 CIDR (`/128`) |

See [Threat Feed Integration](https://github.com/veddegre/signaltrace/wiki/Threat-Feed-Integration) for consumption examples.

---

## Notes

- All endpoints are stateless and safe to poll on a schedule
- The aggregation endpoints are significantly faster than `/export/json` for dashboarding
- All aggregation endpoints share the same filter logic as `/export/json` — date filters bypass the configured confidence threshold