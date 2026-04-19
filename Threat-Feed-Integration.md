SignalTrace exposes a live threat feed of observed malicious IPs in multiple formats for direct consumption by firewalls, SIEMs, and threat intelligence platforms. All feed endpoints share the same authentication and filtering logic.

---

## Authentication

All feed endpoints require authentication. Two methods are supported:

**Admin Basic Auth** — same credentials used to log into the admin panel.

**Export API token** — set `EXPORT_API_TOKEN` in `config.local.php` and use one of:
```
Authorization: Bearer YOUR_TOKEN        # preferred — not logged by Apache
/feed/ips.txt?api_key=YOUR_TOKEN        # fallback — appears in access logs
```

---

## Endpoints

### IPv4 Feeds

| Format | Endpoint |
|--------|----------|
| Plain text (one IP per line) | `/feed/ips.txt` |
| Nginx `deny` directives | `/feed/ips.nginx` |
| iptables `DROP` rules | `/feed/ips.iptables` |
| CIDR notation (/32) | `/feed/ips.cidr` |

### IPv6 Feeds

| Format | Endpoint |
|--------|----------|
| Plain text | `/feed/ipv6.txt` |
| Nginx `deny` directives | `/feed/ipv6.nginx` |
| ip6tables `DROP` rules | `/feed/ipv6.iptables` |
| CIDR notation (/128) | `/feed/ipv6.cidr` |

### Threat Intel Formats

| Format | Endpoint |
|--------|----------|
| MISP Event JSON | `/feed/misp.json` |
| STIX 2.1 Bundle | `/feed/stix.json` |

See the [Threat Intel Export wiki page](https://github.com/veddegre/signaltrace/wiki/Threat-Intel-Export) for full details on the MISP and STIX formats.

---

## Filtering

All endpoints apply the same filtering:

**Time window** — only IPs observed within `threat_feed_window_hours` are included (default 168h / 7 days).

**Minimum confidence** — only IPs meeting `threat_feed_min_confidence` are included (default: suspicious). Options: bot only, suspicious and above, uncertain and above, human and above.

**Minimum hits** — IPs must have at least `threat_feed_min_hits` hits within the window (default 1).

**ASN exclusions** — IPs from ASNs marked with "Exclude from feed" in ASN Rules are always excluded.

**IP allow overrides** — IPs with an active Allow override are always excluded.

**Token exclusions** — IPs whose only qualifying hits came through tokens marked "Exclude from threat feed" are excluded.

**Manual block overrides** — IPs with an active Block override are always included, regardless of other settings.

**MISP and STIX only:** These formats are additionally capped at bot and suspicious, regardless of the minimum confidence setting. See below.

---

## Per-Token Feed Control

Tokens have two feed flags that override the default behaviour:

**Exclude from threat feed** (`exclude_from_feed`) — IPs that hit this token will not appear in any feed, even if they are classified as bot or suspicious. Useful for tokens sent to known partners or internal systems where hits are expected.

**Always include in threat feed** (`force_include_in_feed`) — IPs that hit this token always appear in the plain text/iptables/CIDR feeds regardless of classification. Human-classified hits from canary tokens go in. Force-include wins over exclude if both are set. For MISP and STIX exports, force-include tokens are still capped at suspicious.

Configure these per-token in the Create or Edit token form. Both columns are visible in the token summary table.

---

## MISP and STIX Confidence Cap

MISP and STIX exports are capped at **bot and suspicious** only. Uncertain and human-classified IPs are excluded from these formats because they feed into platforms that act on indicators automatically. A human-classified IP on a canary token is interesting for investigation but should not be automatically blocked across partner organisations.

The plain text, Nginx, iptables, and CIDR feeds use the full configurable threshold and are more appropriate for uncertain hits.

---

## Feed Settings

Configure in **Settings → Threat Feed**:

| Setting | Default | Description |
|---------|---------|-------------|
| Threat feed enabled | On | Master switch. When off, all feed endpoints return empty responses. |
| Minimum confidence | suspicious | Lowest classification to include in the plain text/iptables feeds. |
| Time window (hours) | 168 | How far back to look. Use 87600 for effectively unlimited. |
| Minimum hit count | 1 | Require at least this many hits within the window before including an IP. |

The Settings tab also shows a live count of IPs currently in the feed broken down by IPv4 and IPv6, and Copy/Open links for all endpoints when a base URL is configured.

---

## Automation Examples

**Nginx — refresh blocklist hourly:**

```bash
#!/bin/bash
curl -sf -H "Authorization: Bearer YOUR_TOKEN" \
  https://your-signaltrace-instance/feed/ips.nginx \
  > /etc/nginx/conf.d/signaltrace-blocklist.conf
nginx -t && nginx -s reload
```

**iptables — apply on boot:**

```bash
#!/bin/bash
curl -sf -H "Authorization: Bearer YOUR_TOKEN" \
  https://your-signaltrace-instance/feed/ips.iptables | bash
```

**Splunk — scripted input polling the JSON export:**

See the [Splunk Integration wiki page](https://github.com/veddegre/signaltrace/wiki/Splunk-Integration) for the included scripted input and dashboard.

**MISP — import via API:**

```bash
curl -X POST https://your-misp-instance/events/add \
  -H "Authorization: YOUR_MISP_API_KEY" \
  -H "Content-Type: application/json" \
  -d @<(curl -sf -H "Authorization: Bearer YOUR_TOKEN" \
    https://your-signaltrace-instance/feed/misp.json)
```
