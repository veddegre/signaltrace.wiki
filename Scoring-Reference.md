Every request receives a score from 0 (definitely a bot) to 100 (definitely human). The score is calculated by `calculateConfidence()` in `helpers.php` and is applied to every tracked request before it is stored.
 
---
 
## Classification Bands
 
| Label | Score Range |
|---|---|
| `human` | ≥ 75 |
| `uncertain` | 60–74 |
| `suspicious` | 25–59 |
| `bot` | < 25 |
 
---
 
## Starting Score
 
All requests start at **50**.
 
---
 
## Signal Reference
 
Signals appear in the **Reason** field of the details panel as color-coded pill tags with friendly descriptions. Hovering over a tag shows the raw signal name, which matches the values in exports, the API, and the Splunk/Grafana dashboards.
 
### Request Method
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| GET request | `get_request` | +10 |
| POST request | `post_request` | −25 |
 
### Headers
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Missing Accept header | `accept_missing` | −15 |
| Missing Accept-Language header | `accept_language_missing` | −10 |
| Missing Accept-Encoding header | `accept_encoding_missing` | −5 |
| Accept: */* (no content preference) | `accept_wildcard` | −15 |
 
### User Agent
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Browser-like user-agent | `browser_ua` | +10 |
| Browser UA with no supporting headers (likely spoofed) | `browser_ua_unsupported` | −10 |
| Known automation user-agent | `known_automation_ua` | −20 |
 
Supporting browser headers are `Accept-Language`, `Sec-Fetch-Mode`, or `Sec-CH-UA`. A browser-looking UA with none of these present is treated as a spoofed UA and penalised instead of rewarded.
 
### Sec-Fetch Headers
 
These checks are skipped entirely for Safari UAs, which do not send Sec-Fetch headers consistently. For Safari, only contradictory headers (present but inconsistent) are penalised.
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Missing Sec-Fetch headers | `sec_fetch_missing` | −10 |
| Incomplete Sec-Fetch headers | `sec_fetch_incomplete` | −8 |
| Contradictory Sec-Fetch headers | `sec_fetch_inconsistent` | −10 |
| Sec-Fetch navigation headers present | `sec_fetch_navigate` | +5 |
 
`sec_fetch_missing` fires when all three Sec-Fetch headers are absent. `sec_fetch_incomplete` fires when one or two are missing. `sec_fetch_inconsistent` fires when headers are present but the combination is contradictory (e.g. `Sec-Fetch-Mode: navigate` with an unexpected site or destination value).
 
### Client Hints
 
Only applied when the UA claims to be Chromium-based. Safari and Firefox never send Client Hints headers, so their absence is not penalised for non-Chromium UAs.
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Missing Sec-CH-UA (Client Hints) | `sec_ch_ua_missing` | −8 |
 
### Referer
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| No Referer header | `no_referer` | −5 |
| Request from own domain (self-referrer) | `self_referer_root` | −15 |
 
`self_referer_root` only fires on the root path (`/`) when the configured `SELF_REFERER_DOMAIN` is present in the Referer header.
 
### Host Header
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Raw IP address in Host header | `host_raw_ip` | −15 |
 
### Request Pattern
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Exploit-like query string | `exploit_like_query` | −40 |
| Bot-like request pattern | `bot_signal` | −25 |
 
`bot_signal` fires when `detectBot()` detects early bot indicators: a HEAD request, a known automation UA, an exploit-like query string on a POST, or a raw IP in the Host header. It is evaluated before `calculateConfidence()` runs and represents the pre-scoring detection pass.
 
### ASN / Organisation
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Hosting / datacenter IP range | `hosting_provider_ip` | −8 |
| ASN rule match | `asn_rule:<asn>` | configurable |
 
`hosting_provider_ip` is triggered by matching the ASN organisation name against a list of known cloud, CDN, VPS, and datacenter providers, as well as generic keywords like `datacenter`, `colocation`, and `dedicated server`.
 
ASN rules are configured in the ASN Rules tab. The penalty is the value set on the rule. The reason includes the matched ASN number, e.g. `asn_rule:8075`.
 
### Path Risk
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| High-risk path (`<value>`) | `path:<value>` | −40 |
| High-risk path (`<value>`) | `path:<value>` | −25 |
 
High-risk paths (−40) include `.env`, credential and config file probes, webshells, `.git`, and framework debug endpoints. Medium-risk paths (−25) include WordPress admin and login paths, phpMyAdmin, Swagger, GraphQL, Spring Boot actuators, and similar admin panel probes.
 
Only the first matching path signal fires per request.
 
### Behavioral Signals
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Rapid repeat requests | `rapid_repeat` | −40 |
| Fast repeat requests | `fast_repeat` | −20 |
| Burst activity (many requests in short window) | `burst_activity` | −30 |
| Multi-token scan (hit multiple paths) | `multi_token_scan` | −35 |
 
| Signal | Condition |
|---|---|
| `rapid_repeat` | Same IP seen again within 1 second |
| `fast_repeat` | Same IP seen again within 3 seconds |
| `burst_activity` | 5 or more events from the same IP in the last 10 seconds |
| `multi_token_scan` | 3 or more distinct tokens hit by the same IP in the last 30 seconds |
 
### Country Rules
 
| Friendly Label | Raw Signal | Points |
|---|---|---|
| Country penalty (`<code>`) | `country_penalty:<XX>` | configurable (1–100) |
 
Country rules are configured in the Country Rules tab. The penalty is subtracted from the running score after all other signals have been applied. The reason includes the matched country code, e.g. `country_penalty:CN`.
 
---
 
## IP Overrides
 
IP overrides bypass all scoring entirely. When an active override exists for the requesting IP, no signals are evaluated and the classification is pinned:
 
| Override Mode | Score | Label | Raw Reason |
|---|---|---|---|
| Block | 0 | `bot` | `ip_override:block` |
| Allow | 100 | `human` | `ip_override:allow` |
 
Overrides are applied in `collectRequestData()` before `calculateConfidence()` is called.
 
---
 
## Score Clamping
 
The final score is clamped to the range 0–100 after all signals are applied. A request that accumulates enough penalties to go negative is stored as 0.
 
---
 
## Worked Example
 
A request arrives with:
- GET method (+10)
- `Accept: */*` (−15)
- No `Accept-Language` (−10)
- No `Accept-Encoding` (−5)
- Browser-looking UA but no supporting headers (−10, treated as spoofed)
- All Sec-Fetch headers missing (−10)
- No Referer (−5)
- Hosted on a datacenter ASN (−8)
Starting score: 50  
After signals: 50 + 10 − 15 − 10 − 5 − 10 − 10 − 5 − 8 = **−3** → clamped to **0** → label: **bot**
 
The Reason field in the details panel would display these signals as color-coded tags: red for the negative signals (missing headers, spoofed UA, datacenter IP), green for the GET request bonus. Hovering any tag shows the raw signal name for cross-referencing with exports.