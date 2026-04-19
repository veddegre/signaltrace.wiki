# SignalTrace Wiki

This wiki covers operational detail that goes beyond the README — deployment guides, integration walkthroughs, tuning advice, and reference material for people running SignalTrace in production.

If you're installing for the first time, start with the [README](https://github.com/veddegre/signaltrace/blob/main/README.md) in the main repository.

---

## Core Concepts

**[Request Processing & Scoring Pipeline](https://github.com/veddegre/signaltrace/wiki/Request-Processing-and-Scoring-Pipeline)**
Step-by-step flow of how requests are processed, scored, and classified. Explains how signals are applied and how final scores are derived.

**[Token Strategy](https://github.com/veddegre/signaltrace/wiki/Token-Strategy)**
How to design and use tokens effectively for phishing simulations, honeypots, and tracking workflows. Covers naming conventions, feed inclusion, force-include canary tokens, and common mistakes.

---

## Reference

**[Scoring Reference](https://github.com/veddegre/signaltrace/wiki/Scoring-Reference)**
A complete reference for every detection signal, its point value, and what triggers it. Includes worked examples showing how scores are calculated for common hit patterns. Start here if a request scored in a way you didn't expect.

**[IP Overrides & Country Rules](https://github.com/veddegre/signaltrace/wiki/IP-Overrides-&-Country-Rules)**
How to permanently block or allow specific IPs bypassing scoring entirely, and how to apply score penalties by country code. Covers when to use each, how they interact with the threat feed, and how overrides take priority over all other signals.

**[API Reference](https://github.com/veddegre/signaltrace/wiki/API-Reference)**
Endpoints for automation and integration, including `/export/json`, `/export/csv`, `/export/stats`, `/export/by-ip`, `/export/by-country`, and all threat feed endpoints. Covers authentication, parameters, and usage patterns.

---

## Deployment

**[Nginx](https://github.com/veddegre/signaltrace/wiki/Nginx)**
Server block configuration, PHP-FPM setup, and HTTPS with Let's Encrypt for running SignalTrace under nginx instead of Apache.

**[Behind a Reverse Proxy](https://github.com/veddegre/signaltrace/wiki/Behind-a-Reverse-Proxy)**
How to configure `TRUSTED_PROXY_IP` so client IPs are recorded correctly when running behind nginx, a load balancer, or Cloudflare. Covers what breaks without this setting and a specific guide for Cloudflare's `CF-Connecting-IP` header.

**[Demo Mode](https://github.com/veddegre/signaltrace/wiki/Demo-Mode)**
Running a public demo instance with automatic hourly resets, a countdown banner, and locked settings so visitors can explore without breaking anything. Covers outbound alert blocking, SMTP credential handling, and the reset script pattern.

**[Wildcard DNS Honeypot](https://github.com/veddegre/signaltrace/wiki/Wildcard-DNS-Honeypot)**
Using a Cloudflare wildcard DNS record to capture traffic to any subdomain of your domain. Covers why subdomain honeypots are valuable, enabling Wildcard DNS mode in SignalTrace for the subdomain activity panel and host filter, wildcard TLS certificate setup, and Apache vhost configuration.

---

## Security

**[Cloudflare Access](https://github.com/veddegre/signaltrace/wiki/Cloudflare-Access)**
Adding per-user identity and MFA in front of the admin panel using Cloudflare Zero Trust. Covers the subdomain requirement, DNS setup, application configuration, AUD token retrieval, and `config.local.php` constants.

---

## Integration

**[Grafana Integration](https://github.com/veddegre/signaltrace/wiki/Grafana-Integration)**
Setting up the Infinity datasource, importing the pre-built dashboard, and configuring Bearer token authentication. Covers all three aggregation endpoints (`/export/stats`, `/export/by-ip`, `/export/by-country`) and Nginx header passthrough requirements.

**[Splunk Integration](https://github.com/veddegre/signaltrace/wiki/Splunk-Integration)**
Setting up a scripted input or HTTP Event Collector push, recommended props.conf and inputs.conf configuration, useful searches, and how to use the threat feed as a Splunk lookup table.

**[Threat Feed Integration](https://github.com/veddegre/signaltrace/wiki/Threat-Feed-Integration)**
Consuming all ten feed endpoints (IPv4 and IPv6 in plain text, Nginx deny, iptables, CIDR, MISP, and STIX 2.1 formats) from firewalls, SIEMs, and threat intelligence platforms. Covers authentication, filtering, per-token force-include and exclude flags, and the confidence cap applied to intel formats.

**[Threat Intel Export](https://github.com/veddegre/signaltrace/wiki/Threat-Intel-Export)**
Detailed guide for the MISP event and STIX 2.1 bundle export formats. Covers field mappings, confidence values, UUID generation, the bot/suspicious-only cap, and import examples for MISP and OpenCTI.

**[Webhook Integration](https://github.com/veddegre/signaltrace/wiki/Webhook-Integration)**
Sending event notifications to external systems such as Slack, Discord, Teams, PagerDuty, or custom endpoints. Includes payload template syntax, placeholder reference, deduplication behavior, and integration examples.

**[Email Alerting](https://github.com/veddegre/signaltrace/wiki/Email-Alerting)**
Sending plain text email alerts via SMTP when threats are detected or canary tokens are hit. Covers SMTP credential setup in `config.local.php`, per-token opt-in, threshold and deduplication configuration, and security considerations.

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
