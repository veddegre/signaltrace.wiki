SignalTrace automatically enriches IP addresses with external threat intelligence data from two sources: Shodan InternetDB (no API key required) and AbuseIPDB (optional, requires a free API key). Enrichment data is cached permanently on first sight so external APIs are called as infrequently as possible.

---

## How It Works

Enrichment is triggered two ways:

**Background** — when a tracked request is logged, SignalTrace checks whether the source IP has been enriched. If not, it fetches Shodan and AbuseIPDB data after the response is sent to the visitor. Under PHP-FPM, `fastcgi_finish_request()` is used so the visitor never waits for the external API calls.

**On demand** — when you open an event's Details panel in the admin UI, SignalTrace fetches enrichment for that IP if it isn't already cached, then displays the result inline. The panel shows a loading state while the fetch is in progress.

Enrichment data is stored in the `ip_enrichment` table in SQLite. Once an IP is cached, subsequent lookups return immediately from the database without any external API call.

---

## IP Reputation Panel

Enrichment data appears in the **IP Reputation** box in the event details panel, located between the Request and Headers sections. The box contains two labeled sections:

### Shodan InternetDB

Shodan InternetDB is a free service that returns known open ports, CVEs, tags, and hostnames for an IP address. No API key is required.

- **Hostnames** — reverse DNS names Shodan has observed for the IP
- **Open ports** — displayed as pill badges
- **CVEs** — known vulnerabilities linked directly to the NVD entry
- **Tags** — Shodan classification tags (e.g. `honeypot`, `cloud`, `tor`)
- **Fetched** — timestamp and whether the result is from cache or a fresh fetch

IPs that return a 404 from Shodan (not in the database) are cached with a `not_found` flag and never retried. Private and reserved IPs are skipped entirely.

### AbuseIPDB

AbuseIPDB provides a crowd-sourced abuse confidence score and report history for an IP address. Requires a free API key configured in Settings.

- **Abuse confidence** — percentage likelihood of malicious activity, color-coded green (< 25%), yellow (25–74%), red (≥ 75%)
- **Total reports** — number of abuse reports submitted by the community
- **Last reported** — timestamp of the most recent report
- **ISP** — internet service provider
- **Usage type** — classification such as Data Center, ISP, or Business
- **Domain** — associated domain name
- **View on AbuseIPDB** — direct link to the full report page

---

## Configuration

### Shodan InternetDB

No configuration required. Shodan enrichment is always active for public IPs.

### AbuseIPDB

Configure in **Settings > IP Enrichment**:

**API Key** — your AbuseIPDB v2 API key. Get a free key at [abuseipdb.com/register](https://www.abuseipdb.com/register). The free tier allows 1,000 checks per day. The key is masked after saving — only the last four characters are displayed. Use the Change Key button to update it.

**Daily Lookup Limit** — maximum number of AbuseIPDB checks per day. Once reached, new IPs will show Shodan data only until UTC midnight when the counter resets. Set to 0 to disable AbuseIPDB enrichment entirely. The Settings page shows today's usage count against the configured limit.

The daily counter tracks how many unique IPs have been checked today. It resets automatically at UTC midnight. Explicit rescans (see below) bypass the daily limit regardless of the counter.

---

## Rescanning

The IP Reputation box includes a **Rescan** button that clears the cached data for that IP and re-fetches fresh data from both Shodan and AbuseIPDB. Rescans always bypass the AbuseIPDB daily limit so you can refresh data for a specific IP even after the daily cap is reached.

Use rescan when:
- An IP's threat posture has changed since it was first seen
- You want to check whether new CVEs have been published for open ports
- AbuseIPDB reports have been updated since the initial fetch

---

## Caching Behaviour

| Condition | Result |
|---|---|
| IP already in cache | Returns immediately, no API call |
| Private or reserved IP | Skipped, never fetched |
| Shodan returns 404 | Cached as not_found, never retried |
| Shodan API error | Not cached, will retry on next request |
| AbuseIPDB limit reached | Shodan data shown, AbuseIPDB skipped until midnight |
| Rescan | Cache cleared, both sources re-fetched |

---

## Privacy and Data

Enrichment lookups send the source IP address to external APIs. If your deployment handles sensitive traffic where IP lookups should not be made to third-party services, disable AbuseIPDB enrichment by setting the daily limit to 0 and note that Shodan InternetDB lookups cannot be disabled without modifying the source code.

Neither Shodan nor AbuseIPDB enrichment data is included in the JSON or CSV export endpoints — it is available in the admin UI only.
