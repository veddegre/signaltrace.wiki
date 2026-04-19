SignalTrace can send real-time event notifications to external systems via webhooks. Two webhook types are supported: a threat webhook that fires when unknown-path hits meet a configured classification threshold, and a token webhook that fires when a known tracked token is hit.

---

## Webhook Types

### Threat Webhook

Fires when an unknown-path hit meets or exceeds the configured classification threshold. Does not fire for known token hits — those use the token webhook.

Deduplicates per IP per 5 minutes. If the same IP triggers multiple alerts within the window, only the first is sent.

Configure in **Settings > Threat Webhook URL**.

### Token Webhook

Fires when any known tracked token is hit, regardless of classification. Per-token opt-in — enable the **Token webhook** checkbox on a per-token basis in the Tokens tab.

Deduplicates per visitor per token per 5 minutes.

Configure in **Settings > Token Webhook URL**.

---

## Platform Presets

Both webhook fields include a platform preset dropdown that populates the payload template textarea with a correctly formatted template for the selected platform. Available presets:

- **Slack** — uses the Slack attachment format with color-coded fields
- **Discord** — uses the same attachment format as Slack (Discord accepts the Slack webhook format)
- **Microsoft Teams** — uses the Adaptive Card format required by the Teams webhook API
- **PagerDuty** — uses the PagerDuty Events API v2 format with a `routing_key` placeholder you must replace with your integration key
- **Custom (generic JSON)** — flat JSON object with all available placeholders as a starting point

Selecting a preset overwrites the template textarea. Save settings to apply.

---

## Testing Webhooks

Both webhook URL fields include an inline **Test** button. Clicking it sends a clearly labelled dummy payload to the configured URL using RFC5737 IP `203.0.113.42`. The result is shown inline in green (success) or red (failure) with the HTTP response code.

The test uses the stored template if one is set. If no template is configured it sends the auto-detected format for the URL (Slack/Discord format for hooks.slack.com and discord.com URLs, generic JSON for everything else).

Testing is blocked in demo mode.

---

## Payload Templates

Both webhooks support a custom JSON payload template. When a template is set it takes priority over auto-detection. Leave blank to use auto-detection.

### Placeholders

| Placeholder | Description |
|---|---|
| `{{ip}}` | Source IP address |
| `{{token}}` | Request token or path |
| `{{label}}` | Confidence label (bot, suspicious, uncertain, human) |
| `{{score}}` | Numeric confidence score (0–100) |
| `{{org}}` | ASN organisation name |
| `{{asn}}` | ASN number |
| `{{country}}` | 2-letter ISO country code |
| `{{ua}}` | User-Agent string (truncated to 300 characters, control characters stripped) |
| `{{time}}` | Timestamp of the hit |
| `{{triggers}}` | Comma-separated confidence reason signals |

### Template Validation

Templates are validated on save by substituting dummy values and checking that the result is valid JSON. Saving is blocked if the template produces invalid JSON.

### Example — Generic JSON

```json
{
  "event": "signaltrace_alert",
  "ip": "{{ip}}",
  "label": "{{label}}",
  "score": {{score}},
  "org": "{{org}}",
  "country": "{{country}}",
  "triggers": "{{triggers}}",
  "time": "{{time}}"
}
```

### Example — Microsoft Teams Adaptive Card

```json
{
  "type": "message",
  "attachments": [{
    "contentType": "application/vnd.microsoft.card.adaptive",
    "content": {
      "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
      "type": "AdaptiveCard",
      "version": "1.4",
      "body": [
        {"type": "TextBlock", "size": "Medium", "weight": "Bolder", "text": "🚨 SignalTrace Threat Alert"},
        {"type": "FactSet", "facts": [
          {"title": "IP", "value": "{{ip}}"},
          {"title": "Label", "value": "{{label}}"},
          {"title": "Score", "value": "{{score}}"},
          {"title": "Org", "value": "{{org}}"},
          {"title": "Country", "value": "{{country}}"},
          {"title": "Signals", "value": "{{triggers}}"}
        ]}
      ]
    }
  }]
}
```

### Example — PagerDuty Events API v2

```json
{
  "routing_key": "YOUR_PAGERDUTY_INTEGRATION_KEY",
  "event_action": "trigger",
  "payload": {
    "summary": "SignalTrace Threat Alert — {{label}} from {{ip}}",
    "severity": "error",
    "source": "{{ip}}",
    "timestamp": "{{time}}",
    "custom_details": {
      "score": "{{score}}",
      "org": "{{org}}",
      "country": "{{country}}",
      "triggers": "{{triggers}}"
    }
  }
}
```

Replace `YOUR_PAGERDUTY_INTEGRATION_KEY` with the integration key from your PagerDuty Events API v2 integration.

---

## Threat Webhook Threshold

The **Threat Webhook Threshold** setting controls which classifications trigger the threat webhook:

| Setting | Fires for |
|---|---|
| bot only | bot |
| suspicious and above | bot, suspicious |
| uncertain and above | bot, suspicious, uncertain |
| all hits | bot, suspicious, uncertain, human |

This threshold does not apply to the token webhook, which always fires regardless of classification when a known token is hit.

---

## Security

Webhook URLs are validated against an http/https allowlist. Private and loopback IP ranges are blocked to prevent SSRF — the webhook cannot be pointed at internal infrastructure, cloud metadata endpoints, or localhost.

CSRF protection applies to the settings form. Webhook URLs and templates are stored in the settings database table.
