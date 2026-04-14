# Scoring Reference

Every request receives a score from 0 (definitely a bot) to 100 (definitely human). The score is calculated by `calculateConfidence()` in `helpers.php` and is applied to every tracked request before it is stored.

---

## Classification Bands

| Label | Score Range |
|---|---|
| `human` | ≥ 75 |
| `likely-human` | 60–74 |
| `suspicious` | 25–59 |
| `bot` | < 25 |

---

## Starting Score

All requests start at **50**.

---

## Signal Reference

### Request Method

| Signal | Points | Reason |
|---|---|---|
| GET request | +10 | `get_request` |
| POST request | -25 | `post_request` |

### Headers

| Signal | Points | Reason |
|---|---|---|
| `Accept` header missing | -15 | `accept_missing` |
| `Accept-Language` header missing | -10 | `accept_language_missing` |
| `Accept: */*` (wildcard only) | -15 | `accept_wildcard` |

### User Agent

| Signal | Points | Reason |
|---|---|---|
| Browser UA with supporting browser headers | +10 | `browser_ua` |
| Browser UA with no supporting browser headers | -10 | `browser_ua_unsupported` |
| Known automation UA signature | -20 | `known_automation_ua` |

Supporting browser headers: `Accept-Language`, `Sec-Fetch-Mode`, or `Sec-CH-UA`. A browser-looking UA with none of these is treated as a spoofed UA.

### Sec-Fetch Headers

These checks are skipped for Safari UAs, which do not send Sec-Fetch headers consistently.

| Signal | Points | Reason |
|---|---|---|
| All three Sec-Fetch headers missing | -10 | `sec_fetch_missing` |
| One or two Sec-Fetch headers missing | -8 | `sec_fetch_incomplete` |
| `Sec-Fetch-Mode: navigate` with correct `site` and `dest` | +5 | `sec_fetch_navigate` |

### Client Hints

Only applied when the UA claims to be Chromium-based.

| Signal | Points | Reason |
|---|---|---|
| `Sec-CH-UA` missing on Chromium UA | -10 | `sec_ch_ua_missing` |

### Referer

| Signal | Points | Reason |
|---|---|---|
| No referer header | -5 | `no_referer` |
| Own domain in referer on root path | -15 | `self_referer_root` |

### Host Header

| Signal | Points | Reason |
|---|---|---|
| Raw IP address in Host header | -15 | `host_raw_ip` |

### Query String

| Signal | Points | Reason |
|---|---|---|
| Exploit-like patterns in query string | -40 | `exploit_like_query` |

### ASN / Organisation

| Signal | Points | Reason |
|---|---|---|
| Hosting or datacenter provider detected | -20 | `hosting_provider` |
| Backbone or transit network detected | -10 | `backbone_network` |
| Active ASN rule match | configurable | `asn_rule` |

### Path Risk

| Signal | Points | Reason |
|---|---|---|
| High-risk path (`.env`, webshells, credentials) | -40 | `path:<value>` |
| Medium-risk path (wp-admin, phpmyadmin, actuators) | -25 | `path:<value>` |

### Behavioral Signals

| Signal | Points | Reason |
|---|---|---|
| Repeat request within 1 second | -40 | `rapid_repeat` |
| Repeat request within 3 seconds | -20 | `fast_repeat` |
| 5+ events in the last 10 seconds | -30 | `burst_activity` |
| 3+ distinct tokens in the last 30 seconds | -35 | `multi_token_scan` |

### Country Rules

| Signal | Points | Reason |
|---|---|---|
| Active country rule for request's country | configurable (1–100) | `country_penalty:XX` |

Country rules are applied after all other signals. The penalty is subtracted from the running score before the final label is assigned.

---

## IP Overrides

IP overrides bypass all scoring. When an active override exists:

| Override Mode | Score | Label | Reason |
|---|---|---|---|
| Block | 0 | `bot` | `ip_override:block` |
| Allow | 100 | `human` | `ip_override:allow` |

No signals are evaluated. The override is applied in `collectRequestData()` before `calculateConfidence()` is called.

---

## Score Clamping

The final score is clamped to the range 0–100 after all signals are applied.

---

## Worked Example

A request arrives with:
- GET method (+10)
- `Accept: */*` (-15)
- No `Accept-Language` (-10)
- Browser-looking UA but no supporting headers (-10, treated as spoofed)
- Sec-Fetch headers missing (-10)
- No referer (-5)
- Hosted on a datacenter ASN (-20)

Starting score: 50  
After signals: 50 + 10 − 15 − 10 − 10 − 10 − 5 − 20 = **−10** → clamped to **0** → label: **bot**