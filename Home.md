# SignalTrace Wiki

This wiki covers operational detail that goes beyond the README — deployment guides, integration walkthroughs, tuning advice, and reference material for people running SignalTrace in production.

If you're installing for the first time, start with the [README](https://github.com/veddegre/signaltrace/blob/main/README.md) in the main repository.

---

## Core Concepts

**[Request Processing & Scoring Pipeline](https://github.com/veddegre/signaltrace/wiki/Request-Processing-and-Scoring-Pipeline)**  
Step-by-step flow of how requests are processed, scored, and classified. Explains how signals are applied and how final scores are derived.

**[Token Strategy](https://github.com/veddegre/signaltrace/wiki/Token-Strategy)**  
How to design and use tokens effectively for phishing simulations, honeypots, and tracking workflows. Covers naming conventions, feed inclusion, force-include tokens, and common mistakes.

**[Campaigns](https://github.com/veddegre/signaltrace/wiki/Campaigns)**  
Grouping tokens into a single operational context for tracking activity across a scenario. Covers campaign structure, filtering, dashboard behavior, and webhook fallback logic.

---

## Reference

**[Scoring Reference](https://github.com/veddegre/signaltrace/wiki/Scoring-Reference)**  
A complete reference for every detection signal, its point value, and what triggers it. Includes worked examples showing how scores are calculated for common hit patterns. Start here if a request scored in a way you didn't expect.

**[IP Overrides & Country Rules](https://github.com/veddegre/signaltrace/wiki/IP-Overrides-&-Country-Rules)**  
How to permanently block or allow specific IPs bypassing scoring entirely, and how to apply score penalties by country code. Covers when to use each, how they interact with the threat feed, and how overrides take priority over all other signals.

**[API Reference](https://github.com/veddegre/signaltrace/wiki/API-Reference)**  
Endpoints for automation and integration, including `/export/json`, `/export/csv`, all aggregation endpoints, and all threat feed endpoints. Covers authentication, parameters, and usage patterns.

---

## Deployment

**[Nginx](https://github.com/veddegre/signaltrace/wiki/Nginx)**  
Server block configuration, PHP-FPM setup, and HTTPS with Let's Encrypt for running SignalTrace under nginx instead of Apache.

**[Behind a Reverse Proxy](https://github.com/veddegre/signaltrace/wiki/Behind-a-Reverse-Proxy)**  
How to configure `TRUSTED_PROXY_IP` so client IPs are recorded correctly when running behind nginx, a load balancer, or Cloudflare. Covers what breaks without this setting and a specific guide for Cloudflare's `CF-Connecting-IP` header.

**[Demo Mode](https://github.com/veddegre/signaltrace/wiki/Demo-Mode)**  
Running a public demo instance with automatic hourly resets, a countdown banner, and locked settings so visitors can explore without breaking anything. Covers outbound alert blocking, SMTP credential handling, and the reset script pattern.

**[Wildcard DNS Honeypot](https://github.com/veddegre/signaltrace/wiki/Wildcard-DNS-Honeypot)**  
Using a Cloudflare wildcard DNS record to capture traffic to any subdomain of your domain. Covers enabling Wildcard DNS mode for the subdomain activity panel and host filter, wildcard TLS certificate setup, and Apache vhost configuration.

---

## Security

**[Cloudflare Access](https://github.com/veddegre/signaltrace/wiki/Cloudflare-Access)**  
Adding per-user identity and MFA in front of the admin panel using Cloudflare Zero Trust. Covers the subdomain requirement, DNS setup, application configuration, AUD token retrieval, and `config.local.php` constants.

---

## Integration

**[IP Enrichment](https://github.com/veddegre/signaltrace/wiki/IP-Enrichment)**  
Automatic enrichment of source IPs with Shodan InternetDB (open ports, CVEs, tags — no API key required) and AbuseIPDB (abuse confidence score, report history — optional free API key). Covers caching behavior, the IP Reputation panel in the event details view, configuration, daily limits, and rescanning.

**[Grafana Integration](https://github.com/veddegre/signaltrace/wiki/Grafana-Integration)**  
Setting up the Infinity datasource, importing the pre-built 16-panel dashboard, and configuring Bearer token authentication. Covers all aggregation endpoints, field reference, and Nginx header passthrough requirements.

**[Splunk Integration](https://github.com/veddegre/signaltrace/wiki/Splunk-Integration)**  
Setting up the scripted input with timestamp-based incremental fetching, props.conf EVALs for multivalue signal splitting and CIM field aliases, the two Dashboard Studio dashboards, and useful searches.

**[Threat Feed Integration](https://github.com/veddegre/signaltrace/wiki/Threat-Feed-Integration)**  
Consuming all ten feed endpoints (IPv4 and IPv6 in plain text, Nginx deny, iptables, CIDR, MISP, and STIX 2.1 formats) from firewalls, SIEMs, and threat intelligence platforms. Covers authentication, filtering, and per-token force-include and exclude flags.

**[Threat Intel Export](https://github.com/veddegre/signaltrace/wiki/Threat-Intel-Export)**  
Detailed guide for the MISP event and STIX 2.1 bundle export formats. Covers field mappings, confidence values, UUID generation, the bot/suspicious-only cap, and import examples for MISP and OpenCTI.

**[Webhook Integration](https://github.com/veddegre/signaltrace/wiki/Webhook-Integration)**  
Sending event notifications to Slack, Discord, Teams, PagerDuty, or custom endpoints. Includes platform preset templates, the inline test button, payload template syntax, deduplication behavior, and integration examples for each platform.

**[Email Alerting](https://github.com/veddegre/signaltrace/wiki/Email-Alerting)**  
Sending plain text email alerts via SMTP when threats are detected or tokens are triggered. Covers SMTP credential setup, per-token opt-in, threshold and deduplication configuration, and security considerations.

---

## Operations

**[GeoIP Setup and Maintenance](https://github.com/veddegre/signaltrace/wiki/GeoIP-Setup-and-Maintenance)**  
Initial setup with `geoipupdate`, verifying the databases are being read correctly, setting up a weekly cron job for updates, and what happens when GeoIP is missing or stale.

**[Tuning Guide](https://github.com/veddegre/signaltrace/wiki/Tuning-Guide)**  
How to approach skip patterns, ASN rules, country rules, scoring thresholds, and feed settings for different deployment scenarios. Covers phishing simulation setups, passive honeypot deployments, and performance considerations as data volume grows.

**[Troubleshooting](https://github.com/veddegre/signaltrace/wiki/Troubleshooting)**  
Common issues and how to resolve them, including proxy misconfiguration, scoring anomalies, API problems, and GeoIP issues.

---

## Quick Links

- [README](https://github.com/veddegre/signaltrace/blob/main/README.md) — installation, configuration, and feature overview  
- [CHANGELOG](https://github.com/veddegre/signaltrace/blob/main/CHANGELOG.md) — what changed between versions  
- [CONTRIBUTING](https://github.com/veddegre/signaltrace/blob/main/CONTRIBUTING.md) — how to contribute  
- [SECURITY](https://github.com/veddegre/signaltrace/blob/main/SECURITY.md) — reporting vulnerabilities  