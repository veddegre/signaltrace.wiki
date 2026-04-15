SignalTrace's default configuration is conservative — it logs broadly and lets you decide what to act on. This page covers how to tune skip patterns, ASN rules, country rules, IP overrides, scoring thresholds, and feed settings for different deployment scenarios.

---

## Understanding Your Noise Floor

Before tuning anything, let SignalTrace run for a few days and look at what's coming in. The patterns you want to suppress are usually obvious: hundreds of hits on `wp-admin`, `.env`, `phpinfo` from rotating IPs, all scoring 0. These are background internet noise and not interesting unless you're specifically studying that traffic.

The patterns worth keeping are hits on paths you didn't expect, IPs that hit multiple tokens, and anything that scores in the suspicious range rather than the bot floor — those might be real activity worth investigating.

---

## Skip Patterns

Skip patterns suppress noise at the logging stage. A matched request is redirected or 404'd normally but never written to the database. Use them for paths you're confident are pure noise and have no investigative value.

Good candidates for skip patterns:

- Paths that match exactly: `favicon.ico`, `robots.txt`, `sitemap.xml`, `ads.txt`
- WordPress probes if you're not running WordPress and don't care about them: prefix `wp-`
- Known scanner fingerprints specific to your environment

The default installation includes several skip patterns already. You can add more directly from the activity feed — find a hit you want to suppress, expand it, and use the "Add to Skip Patterns" button. This pre-fills the pattern from the actual path, so you don't have to type it manually.

**What not to skip:** high-risk paths like `.env` and `_environment` are worth logging even if they're noisy. The scoring already penalises them heavily, and the data is useful for the threat feed and ASN rule tuning.

---

## ASN Rules

ASN rules add a configurable score penalty for traffic from specific autonomous systems. They're most useful for:

**Known scanner networks.** If you see repeated bot-classified traffic from the same ASN, add a rule for it. A penalty of 15–25 on top of the existing scoring signals will push borderline suspicious classifications firmly into bot.

**Cloud providers you don't expect real users from.** If your deployment is a targeted phishing simulation sent to employees, you probably don't expect legitimate clicks from Amazon AWS or Google Cloud. An ASN rule with a moderate penalty (10–15) on major cloud providers nudges cloud-originating traffic toward the bot threshold without definitively classifying it.

**Your own infrastructure.** If you're running tests or generating known traffic from a specific ASN you own, add it with the Exclude from Feed flag checked. The scoring still applies, but your own IPs won't pollute the threat feed.

The penalty is added after all other scoring signals. A rule of 25 on an ASN means a request that would otherwise score 30 (suspicious) ends up at 5 (bot). Start conservative — a 10-point penalty is meaningful without being heavy-handed.

---

## Country Rules

Country rules apply a score penalty to all traffic originating from a specific country code. They work the same way as ASN rules but are broader — every hit from that country takes the penalty regardless of ASN.

Use country rules when you're seeing consistent bot traffic concentrated in specific countries that you have no legitimate reason to expect real users from. For a targeted phishing simulation sent to a specific organisation, you might add moderate penalties (10–15) on countries outside your expected geography to push borderline classifications toward bot without hard-blocking them.

**Avoid using country rules as a substitute for ASN rules.** Country-level penalties affect all traffic from that country, including legitimate traffic you might not have anticipated. ASN rules are more surgical — prefer them when you can identify the specific network generating noise.

**Country rules and the threat feed.** Country penalties affect scoring, which in turn affects threat feed eligibility. An IP that scores just above the feed threshold without a country penalty may fall below it once the penalty is applied. This is intentional — the feed is meant to reflect your actual threat assessment, not just raw signal counts.

---

## IP Overrides

IP overrides let you permanently block or allow a specific IP, bypassing scoring entirely.

**Block overrides** force an IP into the threat feed regardless of its confidence score. Use this for IPs you've confirmed are malicious through out-of-band means — threat intelligence, incident response findings, or manual review. A blocked IP appears in `/feed/ips.txt` even if it has never hit your honeypot.

**Allow overrides** exclude an IP from the threat feed and suppress its feed eligibility permanently. Use this for your own infrastructure, known security scanners you've authorised, or partner IPs that legitimately interact with your tracked paths. The IP is still logged and scored — it just never appears in the feed output.

IP overrides take priority over all other rules. An allowed IP will never appear in the feed even if it scores 0 and hits dozens of tokens. A blocked IP will always appear in the feed even if every request it makes looks like a real browser.

**When to use overrides vs ASN rules:** if a single IP is causing problems, use an override. If an entire network range is generating noise, use an ASN rule. Overrides are precise; ASN rules are scalable.

---

## Confidence Thresholds

### Display minimum score

The Settings tab has a "minimum display score" that hides low-scoring events from the dashboard. This doesn't delete anything — hits are still logged and included in exports and the threat feed — it just keeps the dashboard readable when you're getting hundreds of zero-scored bot hits an hour.

Setting this to 20 (the bot/suspicious boundary) shows only suspicious and above in the dashboard. Setting it to 45 shows only likely-human and above. Adjust based on what you actually want to review manually.

### Threat feed threshold

The threat feed confidence threshold controls which classifications appear in `/feed/ips.txt`. The default is `suspicious`, which includes both suspicious and bot classifications.

If your feed is being consumed by a firewall or block list, consider setting this to `bot` to avoid blocking IPs that might be real users misclassified. The `suspicious` threshold is better for enrichment (feeding a SIEM to add context) than for active blocking.

### Export threshold

The export threshold works the same way but applies to the CSV and JSON export endpoints when no dashboard filters are active. If you're ingesting into Splunk and want everything, set this to `likely-human` or remove it entirely by setting the minimum score to 0. If you only want high-confidence bot classifications for an automated workflow, set it to `bot`.

---

## Phishing Simulation Deployments

The goal in a phishing simulation is to distinguish real user clicks from security tool pre-fetch and scanner traffic.

**Token setup:** create one token per campaign or per message variant, not one per recipient. Use the visitor hash to differentiate individual recipients — the hash is derived from IP and user agent, which is usually stable enough to identify individuals within a campaign window.

**Expected scoring patterns:**
- Real user clicks typically land 55–80 (likely-human to human). They'll usually have Accept-Language and a browser UA, but may lack a Referer if clicking from an email client.
- Email security tools (Proofpoint, Mimecast, Safelinks, Barracuda) score 0–15. They'll have automation UA signatures or arrive with no browser headers within seconds of delivery. These are real hits worth knowing about but are not your target users.
- Corporate proxies sometimes follow links before the user does. These typically score 20–40 (suspicious) and arrive from a datacenter IP range.

**Feed exclusions:** if you're running phishing simulations alongside a passive honeypot on the same SignalTrace instance, use the per-token feed exclusion flag on your simulation tokens. You don't want simulation targets appearing in your threat feed.

**Noise filtering:** disable noise filtering for simulation tokens if you want to capture every hit including path probes, since the zero-scored bot traffic is still evidence of scanner activity against your infrastructure.

---

## Passive Honeypot Deployments

A passive internet-facing honeypot wants to capture as much as possible and suppress only what's definitively uninteresting.

**Token setup:** create a handful of tokens that simulate common enterprise paths (`/payroll`, `/vpn`, `/remote`, `/benefits`) and leave the catch-all logging enabled for unknown paths. The unknown-path hits are often more interesting than the known-token hits — they show you what scanners are probing for.

**Skip patterns:** keep them minimal. The path scoring already penalises known probes — there's usually no benefit to suppressing them from the log entirely unless volume is causing a performance problem.

**ASN rules:** add rules for ASNs you see generating high volumes of clearly automated traffic. Check the ASN org name in the activity feed — scanner networks often have descriptive names. A penalty of 20–30 on known scanner ASNs keeps the scoring accurate without manual review of every hit.

**Retention:** honeypots accumulate data quickly. Set a retention window that matches how far back you're likely to query. 30 days is a reasonable default. The probabilistic auto-cleanup means you don't need a cron job, but for high-traffic deployments you may want to run the manual cleanup periodically to keep the database size manageable.

---

## Data Retention and Performance

SQLite performs well at small to moderate data volumes. On a low-traffic deployment (a few hundred hits per day) you'll never notice any performance issues. On a high-traffic deployment (tens of thousands of hits per day from scanner traffic), the database will grow quickly and query performance on the activity feed can degrade.

Signs that the database is getting large: the dashboard loads slowly, exports time out, or the SQLite file is several gigabytes. At that point:

1. Set a retention window in Settings (30 days is a reasonable starting point)
2. Run the manual cleanup from the Settings tab to immediately prune old data
3. After the cleanup, run `VACUUM` on the database to reclaim disk space:

```bash
sqlite3 /var/www/signaltrace/data/database.db "VACUUM;"
```

`VACUUM` rewrites the database file and can take a few minutes on large databases. Run it during a low-traffic window.
