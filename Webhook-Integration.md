SignalTrace supports two independent webhooks serving different use cases. Both use the same `{{placeholder}}` template syntax and auto-detect Slack and Discord format when no template is set.

---

## Threat Webhook

Fires when an unknown-path hit meets the configured classification threshold. Use this for real-time bot and threat alerting.

### Configuration

In Settings, configure:

- **Threat Webhook URL** — the endpoint to POST to
- **Threat Webhook Threshold** — minimum classification to trigger: `bot only` (default), `suspicious and above`, `uncertain and above`, or `all hits`
- **Threat Webhook Payload Template** — optional JSON template. Leave blank for auto-detection.

### Behavior

- Only fires for unknown-path hits. Known token hits are handled by the token webhook instead.
- Deduplicates per IP per 5 minutes — a single IP will not trigger more than one alert in any 5-minute window regardless of how many hits it generates.
- The threshold applies to all deduplication logic — if you set the threshold to `suspicious and above`, the dedup window tracks suspicious and above hits, not just bot.

### Default Payloads

When no template is set, the URL is inspected to auto-detect the format.

**Slack / Discord** (URLs containing `hooks.slack.com` or `discord.com/api/webhooks`):

```json
{
  "text": "🚨 *SignalTrace Alert*",
  "attachments": [{
    "color": "#e53e3e",
    "fields": [
      { "title": "IP",       "value": "1.2.3.4",     "short": true },
      { "title": "Token",    "value": "/payroll",     "short": true },
      { "title": "Label",    "value": "bot",          "short": true },
      { "title": "Score",    "value": "0",            "short": true },
      { "title": "Triggers", "value": "bot_classification", "short": false },
      { "title": "Org/ASN",  "value": "Example ISP (AS64500)", "short": true },
      { "title": "Country",  "value": "US",           "short": true },
      { "title": "UA",       "value": "curl/7.81",    "short": false },
      { "title": "Time",     "value": "2026-04-15 12:00:00 UTC", "short": true }
    ]
  }]
}
```

**Generic JSON** (all other URLs):

```json
{
  "event":    "signaltrace_alert",
  "ip":       "1.2.3.4",
  "token":    "/payroll",
  "label":    "bot",
  "score":    0,
  "triggers": ["bot_classification"],
  "org":      "Example ISP",
  "asn":      "64500",
  "country":  "US",
  "ua":       "curl/7.81",
  "time":     "2026-04-15 12:00:00 UTC"
}
```

---

## Token Webhook

Fires when a known tracked token is hit, regardless of classification. Use this for phishing simulations and campaign tracking where any interaction — including from a human — is significant.

### Configuration

In Settings, configure:

- **Token Webhook URL** — the endpoint to POST to
- **Token Webhook Payload Template** — optional JSON template. Leave blank for auto-detection.

On each token, enable the **Send token webhook on hit** checkbox. The token webhook only fires for tokens where this is explicitly enabled, regardless of the global URL being set.

### Behavior

- Only fires for known tokens (those in the Tokens tab with the opt-in checkbox enabled).
- Fires on all classifications — bot, suspicious, uncertain, and human.
- Deduplicates per visitor hash per token per 5 minutes. A visitor who clicks the same token multiple times within 5 minutes generates only one alert. The app stores the full click history — the deduplication is only for webhook noise reduction.
- Fires instead of the threat webhook when a known token is hit. The two webhooks do not both fire for the same request.

### Default Payloads

Same auto-detection logic as the threat webhook.

**Slack / Discord:**

```json
{
  "text": "🔔 *SignalTrace Token Hit*",
  "attachments": [{
    "color": "#4f78f1",
    "fields": [
      { "title": "IP",      "value": "203.0.113.10", "short": true },
      { "title": "Token",   "value": "/payroll",     "short": true },
      { "title": "Label",   "value": "human",        "short": true },
      { "title": "Score",   "value": "88",           "short": true },
      { "title": "Org/ASN", "value": "Example ISP (AS64500)", "short": true },
      { "title": "Country", "value": "US",           "short": true },
      { "title": "Signals", "value": "get_request, browser_ua, sec_fetch_navigate", "short": false },
      { "title": "UA",      "value": "Mozilla/5.0 (Windows NT 10.0...)", "short": false },
      { "title": "Time",    "value": "2026-04-15 12:00:00 UTC", "short": true }
    ]
  }]
}
```

**Generic JSON:**

```json
{
  "event":    "signaltrace_token_hit",
  "ip":       "203.0.113.10",
  "token":    "/payroll",
  "label":    "human",
  "score":    88,
  "triggers": "get_request, browser_ua, sec_fetch_navigate",
  "org":      "Example ISP",
  "asn":      "64500",
  "country":  "US",
  "ua":       "Mozilla/5.0 (Windows NT 10.0...)",
  "time":     "2026-04-15 12:00:00 UTC"
}
```

---

## Custom Templates

Both webhooks support custom JSON payload templates. When a template is set it overrides auto-detection entirely.

Templates use `{{placeholder}}` syntax:

| Placeholder | Description |
|-------------|-------------|
| `{{ip}}` | Source IP address |
| `{{token}}` | Request path / token |
| `{{label}}` | Confidence label (`bot`, `suspicious`, `uncertain`, `human`) |
| `{{score}}` | Numeric confidence score (0–100) |
| `{{org}}` | ASN organisation name |
| `{{asn}}` | ASN number |
| `{{country}}` | 2-letter ISO country code |
| `{{ua}}` | User-agent string (control characters stripped, truncated to 300 chars) |
| `{{time}}` | Timestamp in `Y-m-d H:i:s T` format |
| `{{triggers}}` | Comma-separated confidence reason signals |

Example template for a custom JSON endpoint:

```json
{
  "source": "signaltrace",
  "type": "token_hit",
  "ip": "{{ip}}",
  "path": "{{token}}",
  "classification": "{{label}}",
  "score": {{score}},
  "country": "{{country}}",
  "timestamp": "{{time}}"
}
```

Note that `{{score}}` does not need quotes — it is substituted as a bare number. All other placeholders are strings and should be quoted in the template.

Templates are validated on save by substituting dummy values and checking that the result parses as valid JSON. An invalid template is rejected with an error before saving.

---

## Security

Both webhook URLs are validated against an http/https allowlist. Requests to private IP ranges, loopback addresses, and cloud metadata endpoints are blocked to prevent SSRF. The validation occurs at fire time, not just at save time.

User-agent strings are sanitised before inclusion in payloads — control characters are stripped and the string is truncated to 300 characters to prevent payload corruption or injection in Slack message renderers.

---

## Email Alerting as an Alternative

Webhooks require a publicly reachable HTTP endpoint. For simpler setups or environments where an endpoint isn't available, email alerting is a direct alternative. Both can be enabled simultaneously — a canary token can fire both a webhook and an email on the same hit.

See the [Email Alerting wiki page](https://github.com/veddegre/signaltrace/wiki/Email-Alerting) for setup instructions.

## Demo Mode

Webhooks are completely blocked in demo mode at the function level. `maybeFireAlert()` and `maybeFireTokenAlert()` return immediately when `DEMO_MODE` is true, regardless of what webhook URLs or thresholds are configured. The webhook URL fields are also locked in the Settings UI in demo mode.
