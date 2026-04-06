Every request SignalTrace receives is scored on arrival. The score runs from 0 to 100 and represents the likelihood that the request came from a real human rather than a bot, scanner, or automated tool. It resolves to one of four classification labels.

| Score | Label |
|-------|-------|
| 75 – 100 | human |
| 60 – 74 | likely-human |
| 25 – 59 | suspicious |
| 0 – 24 | bot |

The score starts at 50 and signals are applied in order. The final value is clamped between 0 and 100. Every signal that fired is recorded by name in the `confidence_reason` field and shown in the expanded details panel in the dashboard.

---

## Reading the Reason String

The reason field is a comma-separated list of signal names, for example:

```
get_request, browser_ua, sec_fetch_missing, accept_wildcard, no_referer
```

Working through each name against the tables below tells you exactly why a request scored the way it did. This is the most useful starting point when a hit looks misclassified.

---

## Base Signals

These fire on basic request properties and apply to every request.

| Signal | Change | Triggers when |
|--------|--------|---------------|
| `get_request` | +10 | HTTP method is GET |
| `post_request` | -25 | HTTP method is POST |
| `accept_missing` | -15 | No Accept header present |
| `accept_wildcard` | -15 | Accept header is exactly `*/*` |
| `accept_language_missing` | -10 | No Accept-Language header present |
| `accept_encoding_missing` | -5 | No Accept-Encoding header present |
| `no_referer` | -5 | No Referer header present |
| `host_raw_ip` | -15 | HTTP Host header contains a raw IP address instead of a hostname |

Real browsers always send specific content type preferences in Accept (e.g. `text/html,application/xhtml+xml,...`). The wildcard-only value is the default for curl, wget, and most HTTP libraries, so it is a reliable signal that the UA string may be fabricated even if it looks like a browser.

---

## User Agent Signals

| Signal | Change | Triggers when |
|--------|--------|---------------|
| `browser_ua` | +10 | UA matches known browser patterns AND at least one of Accept-Language, Sec-Fetch-Mode, or Sec-CH-UA is present |
| `browser_ua_unsupported` | -10 | UA matches known browser patterns BUT none of those supporting headers are present |
| `known_automation_ua` | -20 | UA matches a known automation signature (see list below) |
| `bot_signal` | -25 | `detectBot()` flagged the request (UA automation signature, HEAD method with exploit query, raw IP host) |

`browser_ua` and `browser_ua_unsupported` are mutually exclusive. A request gets one or the other, never both.

The distinction between them is important. A spoofed Chrome UA sent by a scanner will typically carry none of the headers a real Chrome browser would send alongside it. The +10 bonus only goes to requests where the UA claim is corroborated by at least some supporting evidence.

**Known automation signatures** (UA substring match, case-insensitive): `bot`, `crawler`, `spider`, `preview`, `scanner`, `urlscan`, `wget`, `curl`, `python-requests`, `go-http-client`, `googleimageproxy`, `bingbot`, `slurp`, `facebookexternalhit`, `skypeuripreview`, `slackbot`, `discordbot`, `telegrambot`, `linkedinbot`, `outlook`, `microsoft office`, `safelinks`, `proofpoint`, `mimecast`, `barracuda`, `symantec`, `trend micro`, `zgrab`, `masscan`, `nmap`, `sqlmap`, `nikto`, `gobuster`, `dirbuster`, `feroxbuster`, `httpclient`, `java/`, `libwww-perl`, `aiohttp`, `httpx`, `restsharp`, `okhttp`, `apache-httpclient`, `headlesschrome`

---

## Sec-Fetch Signals

Sec-Fetch headers (`Sec-Fetch-Site`, `Sec-Fetch-Mode`, `Sec-Fetch-Dest`) are sent automatically by Chromium-based browsers and Firefox for every navigation. They cannot be forged by page content and are a reliable signal of a real browser rendering engine.

**Safari exception:** Safari does not send these headers consistently across versions. All `sec_fetch_*` absence penalties are skipped when the UA identifies as Safari. Inconsistent values are still penalised.

| Signal | Change | Triggers when |
|--------|--------|---------------|
| `sec_fetch_missing` | -10 | All three Sec-Fetch headers absent (non-Safari only) |
| `sec_fetch_incomplete` | -8 | One or two of the three Sec-Fetch headers present but not all (non-Safari only) |
| `sec_fetch_inconsistent` | -10 | Headers present with `navigate`/`document` mode but an invalid Sec-Fetch-Site value |

Only one of these three signals fires per request.

---

## Sec-CH-UA Signals

`Sec-CH-UA` and `Sec-CH-UA-Platform` are Chromium-specific Client Hints headers sent automatically by Chrome, Edge, Opera, and other Chromium-based browsers. Firefox and Safari never send them.

| Signal | Change | Triggers when |
|--------|--------|---------------|
| `sec_ch_ua_missing` | -8 | UA claims to be Chromium-based but neither Sec-CH-UA nor Sec-CH-UA-Platform is present |

This only fires for UAs containing `chrome/`, `chromium/`, `edg/`, `opr/`, or `crios/`.

---

## Infrastructure Signals

| Signal | Change | Triggers when |
|--------|--------|---------------|
| `hosting_provider_ip` | -8 | ASN org name matches a known hosting provider or datacenter keyword |
| `asn_rule:<ASN>` | variable | A manually configured ASN rule is active for this IP's ASN |
| `self_referer_root` | -15 | Request is to `/` with your own domain in the Referer header (requires `SELF_REFERER_DOMAIN` to be configured) |

The hosting provider check matches against the ASN org name returned by MaxMind. Recognised providers include major clouds (Amazon, Microsoft, Google, Azure), CDNs (Cloudflare, Akamai, Fastly), and a broad list of VPS and dedicated server providers. Generic keywords like `datacenter`, `colocation`, `colo`, `dedicated server`, and `server farm` catch providers not named explicitly.

ASN rules let you add custom penalties for specific autonomous systems via the admin UI. The penalty amount is configurable per rule. The signal name in the reason string includes the ASN number, e.g. `asn_rule:16509`.

---

## Path Risk Signals

Path risk signals fire when the request URI contains a known probe pattern. Only the first matching pattern fires per request — a path matching both a high-risk and a medium-risk pattern only scores the high-risk penalty.

**High-risk paths (-40):**

| Pattern | What it probes |
|---------|---------------|
| `.env` | Laravel/generic environment files |
| `_environment` | Symfony environment files |
| `.aws/credentials` | AWS credential files |
| `.ssh/` | SSH key files |
| `config.php` | Generic config files |
| `configuration.php` | Generic config files |
| `wp-config.php` | WordPress credentials |
| `laravel.log` | Laravel log files (can contain secrets) |
| `.git` | Git repository exposure |
| `vendor/phpunit` | PHPUnit remote code execution (CVE-2017-9841) |
| `_ignition` | Laravel Ignition RCE |
| `eval-stdin.php` | PHP eval injection |
| `shell.php` | Webshell |
| `cmd.php` | Webshell |
| `webshell` | Webshell (generic) |

**Medium-risk paths (-25):**

| Pattern | What it probes |
|---------|---------------|
| `wp-admin` | WordPress admin panel |
| `wp-login` | WordPress login |
| `wp-content` | WordPress content directory |
| `wp-includes` | WordPress core files |
| `phpinfo` | PHP configuration disclosure |
| `phpmyadmin` | phpMyAdmin database panel |
| `adminer` | Adminer database panel |
| `autodiscover` | Exchange autodiscover (information disclosure) |
| `swagger` | API documentation exposure |
| `graphql` | GraphQL endpoint |
| `actuator/` | Spring Boot actuator endpoints |
| `/console` | Various admin console paths |
| `telescope` | Laravel Telescope debug panel |
| `horizon` | Laravel Horizon queue dashboard |
| `/.well-known/security` | Security.txt probing |

---

## Query String Signals

| Signal | Change | Triggers when |
|--------|--------|---------------|
| `exploit_like_query` | -40 | Query string contains known exploit patterns |

Matched patterns include: `allow_url_include`, `auto_prepend_file`, `php://input`, `php://filter`, `base64_encode`, `base64_decode`, `cmd=`, `exec=`, `shell=`, `wget `, `curl `, `/bin/sh`, `/bin/bash`, `powershell`, `../`, `..%2f`, `%2e%2e%2f`, and several encoded variants.

---

## Behavioral Signals

Behavioral signals are based on activity history for the requesting IP. They require prior events in the database to fire and apply on top of all other signals.

| Signal | Change | Triggers when |
|--------|--------|---------------|
| `rapid_repeat` | -40 | Less than 1 second since this IP's last recorded event |
| `fast_repeat` | -20 | Between 1 and 3 seconds since this IP's last recorded event |
| `burst_activity` | -30 | 5 or more events from this IP in the last 10 seconds |
| `multi_token_scan` | -35 | 3 or more distinct tokens hit by this IP in the last 30 seconds |

`rapid_repeat` and `fast_repeat` are mutually exclusive — only one fires per request. `burst_activity` and `multi_token_scan` are independent and can both fire on the same request.

These signals are particularly effective at catching automated scanners that work through lists of paths quickly. A single slow-moving request that hits a high-risk path will score poorly on path signals alone. A scanner that hits 10 paths in 5 seconds will accumulate behavioral penalties on top of everything else.

---

## Worked Examples

### Spoofed Chrome UA from a scanner

A common scanner pattern: plausible-looking Chrome UA, no Accept-Language, no Sec-Fetch headers, `Accept: */*`, coming from a cloud provider IP.

| Signal | Change | Running total |
|--------|--------|---------------|
| Starting score | | 50 |
| `get_request` | +10 | 60 |
| `accept_wildcard` | -15 | 45 |
| `browser_ua_unsupported` | -10 | 35 |
| `sec_fetch_missing` | -10 | 25 |
| `sec_ch_ua_missing` | -8 | 17 |
| `no_referer` | -5 | 12 |
| `hosting_provider_ip` | -8 | 4 |

**Result: 4 → bot**

### Legitimate human click from a phishing simulation

A real user clicking a link from an email. Arrives with a full browser header set.

| Signal | Change | Running total |
|--------|--------|---------------|
| Starting score | | 50 |
| `get_request` | +10 | 60 |
| `browser_ua` | +10 | 70 |
| `no_referer` | -5 | 65 |

**Result: 65 → likely-human**

The no-referer penalty applies because email clients typically strip the Referer header. This is expected and the score still lands in likely-human territory. If the user had clicked from a web page rather than an email client, a Referer would be present and the result would be human (75+).

### Credential file probe

A GET request for `/.env` with no browser headers.

| Signal | Change | Running total |
|--------|--------|---------------|
| Starting score | | 50 |
| `get_request` | +10 | 60 |
| `accept_missing` | -15 | 45 |
| `accept_language_missing` | -10 | 35 |
| `accept_encoding_missing` | -5 | 30 |
| `no_referer` | -5 | 25 |
| `sec_fetch_missing` | -10 | 15 |
| `path:.env` | -40 | 0 (clamped) |

**Result: 0 → bot**

---

## Notes on Score Interpretation

The score is a signal, not a verdict. A score of 60 (likely-human) from an AWS IP with `Accept: */*` should be treated differently from a 60 from a residential ISP with a full browser header set, even though they produce the same label. The reason string gives you the context to make that distinction.

For phishing simulations specifically, expect legitimate clicks to land in the 60–85 range depending on the email client. Many corporate email security tools follow links automatically before delivery — these typically score 0–20 and will have `known_automation_ua` or `sec_fetch_missing` in the reason string. They are real hits worth knowing about, but they are not your target user clicking.
