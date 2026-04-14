# Webhook Integration

SignalTrace fires a webhook when a new IP is classified as bot. The webhook deduplicates per IP per 5 minutes — if the same IP triggers another bot classification within 5 minutes of the first, the webhook does not fire again.

---

## Configuration

Set the webhook URL in **Settings → Webhook URL**. The URL must be a valid `http://` or `https://` address. Private and loopback IP ranges are blocked to prevent SSRF.

---

## Payload Formats

### Auto-detection (no template set)

If the webhook URL contains `hooks.slack.com` or `discord.com/api/webhooks`, SignalTrace sends a Slack-compatible attachment payload:

```json
{
  "text": "🚨 *SignalTrace Alert*",
  "attachments": [{
    "color": "#e53e3e",
    "fields": [
      {"title": "IP",       "value": "1.2.3.4",              "short": true},
      {"title": "Token",    "value": "/suspicious-path",      "short": true},
      {"title": "Label",    "value": "bot",                   "short": true},
      {"title": "Score",    "value": "0",                     "short": true},
      {"title": "Triggers", "value": "bot_classification",    "short": false},
      {"title": "Org/ASN",  "value": "Example ISP (AS12345)", "short": true},
      {"title": "Country",  "value": "CN",                    "short": true},
      {"title": "UA",       "value": "python-requests/2.0",   "short": false},
      {"title": "Time",     "value": "2026-04-14 12:00:00 EDT","short": true}
    ]
  }]
}
```

For all other URLs, SignalTrace sends a generic JSON payload:

```json
{
  "event":    "signaltrace_alert",
  "ip":       "1.2.3.4",
  "token":    "/suspicious-path",
  "label":    "bot",
  "score":    0,
  "triggers": ["bot_classification"],
  "org":      "Example ISP",
  "asn":      "12345",
  "country":  "CN",
  "ua":       "python-requests/2.0",
  "time":     "2026-04-14 12:00:00 EDT"
}
```

### Custom template

Set a **Webhook Payload Template** in Settings to override auto-detection entirely. Templates use `{{placeholder}}` syntax and must produce valid JSON. The template is validated on save.

Available placeholders:

| Placeholder | Value |
|---|---|
| `{{ip}}` | Client IP address |
| `{{token}}` | Request URI |
| `{{label}}` | Confidence label (`bot`, `suspicious`, etc.) |
| `{{score}}` | Numeric score (0–100) |
| `{{org}}` | ASN organisation name |
| `{{asn}}` | ASN number |
| `{{country}}` | 2-letter ISO country code |
| `{{ua}}` | User agent string (sanitized, max 300 chars) |
| `{{time}}` | Timestamp with timezone |
| `{{triggers}}` | Comma-separated trigger reasons |

Example template for Microsoft Teams:

```json
{
  "@type": "MessageCard",
  "@context": "https://schema.org/extensions",
  "summary": "SignalTrace bot alert",
  "themeColor": "e53e3e",
  "title": "🚨 Bot detected: {{ip}}",
  "text": "**Label:** {{label}} | **Score:** {{score}} | **Country:** {{country}} | **Org:** {{org}} (AS{{asn}}) | **UA:** {{ua}} | **Time:** {{time}}"
}
```

Example template for PagerDuty Events API v2:

```json
{
  "routing_key": "your-integration-key",
  "event_action": "trigger",
  "payload": {
    "summary": "SignalTrace: bot from {{ip}} ({{country}})",
    "severity": "warning",
    "source": "signaltrace",
    "custom_details": {
      "ip": "{{ip}}",
      "label": "{{label}}",
      "score": {{score}},
      "org": "{{org}}",
      "asn": "{{asn}}",
      "ua": "{{ua}}"
    }
  }
}
```

---

## Deduplication

The webhook fires only once per IP per 5 minutes. If the same IP generates multiple bot classifications within 5 minutes, only the first triggers a webhook. This prevents alert storms when a scanner rapidly hits multiple paths.

The 5-minute window resets after 5 minutes — the next bot hit from that IP after the window expires will fire the webhook again.

---

## Testing

Use [webhook.site](https://webhook.site) to get a temporary capture URL. Paste it into Settings, then trigger a bot hit:

```bash
curl -A "python-requests/2.0" https://yourdomain.example/any-path
```

The hit should appear on webhook.site within a second or two. If it doesn't fire, check `/var/log/apache2/signaltrace_error.log` inside the container for any PHP errors.