# API Reference

SignalTrace exposes simple endpoints for automation and integration.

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

The query parameter approach is less preferred — the token will appear in plaintext in Nginx and Apache access logs, web server error logs, and any intermediate proxy logs. Use the Bearer header wherever possible.

Configure your token in `config.local.php`:

```php
define('EXPORT_API_TOKEN', 'your-generated-token');
```

Generate one with `openssl rand -hex 32`.

**Nginx note:** Nginx strips the `Authorization` header before it reaches PHP by default. Add the following to your `fastcgi_params` or server block so the token is passed through correctly:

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

Returns all matching events as a JSON array. Used by the Grafana Recent Events table and suitable for SIEM ingestion.

### Example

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

When no filters are provided, the export applies the configured confidence threshold and time window from Settings. When any filter is present, those settings are bypassed and all matching events are returned regardless of score — this means date-filtered exports include all confidence levels, not just the configured threshold.

---

## /export/csv

Returns the same data as `/export/json` in CSV format. Supports the same filter parameters.

### Example

```
GET /export/csv
```

The response includes a `Content-Disposition: attachment` header with a timestamped filename.

---

## /export/stats

Returns a single JSON object with pre-aggregated summary statistics. Used by the Grafana stat panels and pie chart. Much faster than counting rows from `/export/json` for large datasets.

### Example

```
GET /export/stats
```

### Response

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

### Filters

Supports `date_from=` and `date_to=`. When no filters are provided, uses the configured export window from Settings.

---

## /export/by-ip

Returns top source IPs by hit count, pre-aggregated and sorted descending. Used by the Grafana Top Source IPs panel.

### Example

```
GET /export/by-ip?limit=10
```

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit=` | 20 | Number of results to return (max 500) |
| `date_from=` | — | Start date filter |
| `date_to=` | — | End date filter |

### Response

```json
[
  { "ip": "185.177.72.61", "ip_org": "Bucklog SARL", "ip_country": "FR", "hits": 659 },
  { "ip": "51.107.84.163", "ip_org": "Microsoft Corporation", "ip_country": "CH", "hits": 231 }
]
```

---

## /export/by-country

Returns top source countries by hit count, pre-aggregated and sorted descending. Used by the Grafana Top Countries panel.

### Example

```
GET /export/by-country?limit=10
```

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit=` | 20 | Number of results to return (max 500) |
| `date_from=` | — | Start date filter |
| `date_to=` | — | End date filter |

### Response

```json
[
  { "country": "FR", "hits": 699 },
  { "country": "US", "hits": 667 }
]
```

---

## /feed/ips.txt

Returns a deduplicated plaintext list of IPs classified at or above the configured confidence threshold, one per line. Requires admin Basic Auth credentials.

### Example

```
GET /feed/ips.txt
```

### Behavior

- Filtered by confidence threshold and time window configured in Settings
- Respects per-token and per-ASN feed exclusion flags
- IPs with an active `allow` override are excluded
- IPs with an active `block` override are always included regardless of score

### Additional Feed Formats

| Endpoint | Format |
|----------|--------|
| `/feed/ips.txt` | Plain text, one IP per line |
| `/feed/ips.nginx` | Nginx `deny` directives |
| `/feed/ips.iptables` | iptables-restore format |
| `/feed/ips.cidr` | CIDR notation (`/32`) |
| `/feed/ipv6.txt` | IPv6, plain text |
| `/feed/ipv6.nginx` | IPv6, Nginx deny |
| `/feed/ipv6.iptables` | IPv6, iptables-restore |
| `/feed/ipv6.cidr` | IPv6, CIDR (`/128`) |

See [Threat Feed Integration](https://github.com/veddegre/signaltrace/wiki/Threat-Feed-Integration) for consumption examples.

---

## Notes

- All endpoints are stateless and safe to poll on a schedule
- The aggregation endpoints (`/export/stats`, `/export/by-ip`, `/export/by-country`) are significantly faster than the full export for dashboarding use cases
