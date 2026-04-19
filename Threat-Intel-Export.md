SignalTrace can export its threat feed in two structured intelligence formats for consumption by threat intelligence platforms, SIEMs, and sharing communities.

---

## Endpoints

| Format | Endpoint | Content-Type |
|--------|----------|--------------|
| MISP Event | `/feed/misp.json` | `application/json` |
| STIX 2.1 Bundle | `/feed/stix.json` | `application/json` |

Both endpoints use the same authentication as the existing feed endpoints — admin Basic Auth or the `EXPORT_API_TOKEN` bearer token. Both return the file as a download (`Content-Disposition: attachment`).

---

## Confidence Cap

**MISP and STIX exports are capped at bot and suspicious classifications only**, regardless of the threat feed minimum confidence setting in Settings.

Uncertain and human-classified IPs are deliberately excluded from these formats because they are consumed by platforms that act automatically on the data. Feeding uncertain signals into a MISP instance or OpenCTI could result in legitimate IPs being blocked or shared with partner organisations.

The plain text, Nginx deny, iptables, and CIDR feeds use the full configurable threshold and are more appropriate for uncertain hits.

Tokens with "Always include in threat feed" enabled are also capped at suspicious for intel formats — force-include bypasses the threshold for the plain text feeds but not MISP or STIX.

---

## MISP Event Format

The MISP export produces a single MISP event containing all qualifying IPs as `ip-src` attributes.

**Event-level fields:**
- `info` — event title including the app name and export timestamp
- `threat_level_id` — derived from worst classification across all IPs in the batch: 1 (High) for bot, 2 (Medium) for suspicious, 3 (Low) for uncertain, 4 (Undefined) if empty
- `analysis` — always `2` (Completed)
- `distribution` — always `0` (Your organisation only) — change before sharing externally
- `date` — today's date

**Per-attribute fields:**
- `type` — `ip-src`
- `category` — `Network activity`
- `value` — normalised IP address (IPv4 or IPv6)
- `comment` — human-readable summary: `Classification: bot | Score: 0 | Hits: 12 | Org: DigitalOcean | Country: NL`
- `first_seen` / `last_seen` — RFC3339 UTC timestamps of first and most recent observation
- `to_ids` — `true` (suitable for IDS/firewall rules)
- `distribution` — `0`

**Importing into MISP:**

Use the MISP REST API:
```bash
curl -X POST https://your-misp-instance/events/add \
  -H "Authorization: YOUR_MISP_API_KEY" \
  -H "Content-Type: application/json" \
  -d @signaltrace-misp-2026-04-19.json
```

Or use the MISP web interface: Events → Add Event → Import from JSON.

---

## STIX 2.1 Format

The STIX export produces a STIX 2.1 bundle containing an `identity` object for the SignalTrace instance and one `indicator` object per qualifying IP.

**Bundle:**
- `type` — `bundle`
- `id` — UUIDv4 (random per export — bundles are single-use envelopes)
- `spec_version` — `2.1`

**Identity object:**
- Represents the SignalTrace instance as the indicator producer
- Uses a stable UUIDv5 derived from `signaltrace-identity`

**Indicator objects:**
- `id` — UUIDv5 derived from the IP address, stable across exports (same IP always gets the same indicator ID)
- `pattern` — `[ipv4-addr:value = 'x.x.x.x']` or `[ipv6-addr:value = '...']`
- `pattern_type` — `stix`
- `valid_from` — RFC3339 UTC timestamp of first observation
- `valid_until` — RFC3339 UTC timestamp of `now + feed window hours` (when the indicator expires)
- `confidence` — mapped to STIX convention: 85 (bot), 50 (suspicious), 15 (uncertain)
- `indicator_types` — `["malicious-activity"]`
- `created_by_ref` — references the identity object

**Importing into OpenCTI:**

```bash
curl -X POST https://your-opencti-instance/api/taxii2/root/collections/default/objects \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/taxii+json;version=2.1" \
  -d @signaltrace-stix-2026-04-19.json
```

Or use the OpenCTI import connector for STIX 2.1 JSON bundles.

---

## Filtering

Both formats apply the same filtering as the plain text feeds:

- Same time window (`threat_feed_window_hours`)
- Same minimum hit count (`threat_feed_min_hits`)
- Same ASN exclusions (ASN rules with `exclude_from_feed = 1`)
- Same IP allow overrides (IPs with mode = `allow` are excluded)
- Same token exclusions (`exclude_from_feed = 1` on a token)
- Manual block overrides (`ip_overrides` with mode = `block`) are always included

The only difference from the plain text feeds is the confidence cap described above.

---

## Automation

To fetch the STIX export on a schedule using the API token:

```bash
curl -s -o /tmp/signaltrace-stix.json \
  -H "Authorization: Bearer YOUR_EXPORT_TOKEN" \
  https://your-signaltrace-instance/feed/stix.json
```

Add to cron to refresh on your preferred interval — daily is typical for intel sharing, hourly for internal firewall automation.
