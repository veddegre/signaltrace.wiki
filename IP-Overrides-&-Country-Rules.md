Two mechanisms let you manually override SignalTrace's automatic scoring for specific IPs or entire countries.

---

## IP Overrides

IP overrides bypass the scoring pipeline entirely. When an active override exists for an IP, `calculateConfidence()` is never called — the classification is applied directly.

### Modes

**Block** — The IP is always classified as `bot` with a score of 0. The reason recorded is `ip_override:block`. The IP always appears in all threat feed endpoints regardless of the configured confidence threshold, time window, or minimum hit count.

**Allow** — The IP is always classified as `human` with a score of 100. The reason recorded is `ip_override:allow`. The IP is excluded from all threat feed endpoints regardless of its click history.

### When to use overrides

Use **Block** for IPs you have identified as malicious through other means — threat intel feeds, manual investigation, or repeated confirmed bad behaviour — and want permanently in your feed and scored as bot regardless of how their headers look.

Use **Allow** for your own monitoring infrastructure, synthetic probes, or known-good services that would otherwise score poorly due to missing browser headers or automation UA signatures.

### Adding overrides

**From the activity feed:** Expand any row with the Details button. The Actions section shows **Block IP** and **Allow IP** buttons for any IP that does not already have an override. If an override exists, the current mode is shown with a link to the Overrides tab.

**From the IP Overrides tab:** Use the Add IP Override form. Enter a valid IPv4 or IPv6 address, select the mode, and optionally add a note explaining why the override was created.

### Important notes

Overrides apply to **future requests only**. Existing click records are not modified. If you add a block override for an IP that has prior `likely-human` or `human` hits, those historical records retain their original labels.

A deactivated override has no effect — the IP is scored normally until the override is reactivated or deleted.

---

## Country Rules

Country rules apply a configurable score penalty to all requests from a specified country. Unlike ASN rules, country rules do not affect the threat feed — they only influence the score, which may cause an IP to cross a classification threshold.

### Configuration

Each rule requires a 2-letter ISO 3166-1 alpha-2 country code (e.g. `CN`, `RU`, `KP`, `IR`). Codes are stored and matched case-insensitively but displayed in uppercase.

The penalty value (1–100) is subtracted from the score after all other signals are applied and before the final label is assigned. The reason field records `country_penalty:XX` so the effect is visible in the event details panel.

An optional label field lets you annotate why the rule exists (e.g. "High-noise region", "No legitimate traffic expected").

### When to use country rules

Country rules are appropriate when you see consistent noise from a region that you have no legitimate users in, and you want to push borderline requests over the classification threshold without permanently blocking every IP from that country.

For example: if requests from a country are typically scoring 35–45 (suspicious range) but not quite reaching the bot threshold, a penalty of 15–20 will push them to bot classification, making them eligible for the threat feed.

### Interaction with IP overrides

Country rules and IP overrides interact in a predictable order. IP overrides are checked first in `collectRequestData()` — if an active override exists, scoring is skipped entirely and country rules are never consulted. Country rules only apply when no override is active.

### Limits

Country rules penalize score but do not prevent an IP from appearing in the threat feed if it meets the feed criteria independently. If you want to completely suppress an IP from the feed, use an Allow override instead.

Country rules also do not affect the export endpoints — exports filter by confidence label and score, not by country. A country penalty that pushes a request to `bot` classification will cause it to appear in exports configured to include bot hits.