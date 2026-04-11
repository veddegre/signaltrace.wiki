SignalTrace can send webhook notifications when certain events occur.

---

## When webhooks fire

- Triggered on classification events (typically `bot`)
- Deduplicated per IP within a 5-minute window

---

## Example Payload

```json
{
  "ip": "1.2.3.4",
  "score": 12,
  "classification": "bot",
  "path": "/admin",
  "user_agent": "...",
  "timestamp": "2026-04-10T12:34:56Z"
}
```

---

## Slack Example

```json
{
  "text": "SignalTrace detected a bot: 1.2.3.4 hitting /admin"
}
```

---

## Discord Example

```json
{
  "content": "Bot detected: 1.2.3.4 (/admin)"
}
```

---

## Custom Webhooks

- Accepts any HTTP endpoint
- Sends JSON payload
- Must be publicly reachable

---

## Security Notes

- Private and loopback IPs are blocked
- Prevents SSRF attacks

---

## Best Practices

- Only alert on high-confidence bots
- Avoid alert fatigue
- Use downstream filtering if needed