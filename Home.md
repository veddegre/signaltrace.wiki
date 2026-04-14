This wiki covers operational detail that goes beyond the README — deployment guides, integration walkthroughs, tuning advice, and reference material for people running SignalTrace in production.

If you're installing for the first time, start with the [[README](https://github.com/veddegre/signaltrace/wiki/blob/main/README.md)](../blob/main/README.md) in the main repository.

---

## Core Concepts

**[[Request Processing & Scoring Pipeline](https://github.com/veddegre/signaltrace/wiki/Home/Request-Processing-and-Scoring-Pipeline)](Request-Processing-and-Scoring-Pipeline)**
Step-by-step flow of how requests are processed, scored, and classified. Explains how signals are applied and how final scores are derived.

**[[Token Strategy](https://github.com/veddegre/signaltrace/wiki/Home/Token-Strategy)](Token-Strategy)**
How to design and use tokens effectively for phishing simulations, honeypots, and tracking workflows. Covers naming conventions, feed inclusion, and common mistakes.

---

## Reference

**[[Scoring Reference](https://github.com/veddegre/signaltrace/wiki/Home/Scoring-Reference)](Scoring-Reference)**
A complete reference for every detection signal, its point value, and what triggers it. Includes worked examples showing how scores are calculated for common hit patterns. Start here if a request scored in a way you didn't expect.

**[[IP Overrides & Country Rules](https://github.com/veddegre/signaltrace/wiki/Home/IP-Overrides-&-Country-Rules)](IP-Overrides-&-Country-Rules)**
How to permanently block or allow specific IPs bypassing scoring entirely, and how to apply score penalties by country code. Covers when to use each, how they interact with the threat feed, and how overrides take priority over all other signals.

**[[API Reference](https://github.com/veddegre/signaltrace/wiki/Home/API-Reference)](API-Reference)**
Endpoints for automation and integration, including `/export/json`, `/export/csv`, and the threat feed endpoints. Covers authentication, parameters, and usage patterns.

---

## Deployment

**[[Nginx](https://github.com/veddegre/signaltrace/wiki/Home/Nginx)](Nginx)**
Server block configuration, PHP-FPM setup, and HTTPS with Let's Encrypt for running SignalTrace under nginx instead of Apache.

**[[Behind a Reverse Proxy](https://github.com/veddegre/signaltrace/wiki/Home/Behind-a-Reverse-Proxy)](Behind-a-Reverse-Proxy)**
How to configure `TRUSTED_PROXY_IP` so client IPs are recorded correctly when running behind nginx, a load balancer, or Cloudflare. Covers what breaks without this setting and a specific guide for Cloudflare's `CF-Connecting-IP` header.

---

## Integration

**[[Splunk Integration](https://github.com/veddegre/signaltrace/wiki/Home/Splunk-Integration)](Splunk-Integration)**
Setting up a scripted input or HTTP Event Collector push, recommended props.conf and inputs.conf configuration, useful searches, and how to use the threat feed as a Splunk lookup table.

**[[Threat Feed Integration](https://github.com/veddegre/signaltrace/wiki/Home/Threat-Feed-Integration)](Threat-Feed-Integration)**
Consuming the eight feed endpoints (IPv4 and IPv6 in plain text, Nginx deny, iptables-restore, and CIDR formats) from fail2ban, iptables via cron, pfSense URL table aliases, and a generic file-based approach for any tool that accepts an IP list.

**[[Webhook Integration](https://github.com/veddegre/signaltrace/wiki/Home/Webhook-Integration)](Webhook-Integration)**
Sending event notifications to external systems such as Slack, Discord, Teams, PagerDuty, or custom endpoints. Includes payload template syntax, placeholder reference, deduplication behavior, and integration examples.

---

## Operations

**[[GeoIP Setup and Maintenance](https://github.com/veddegre/signaltrace/wiki/Home/GeoIP-Setup-and-Maintenance)](GeoIP-Setup-and-Maintenance)**
Initial setup with `geoipupdate`, verifying the databases are being read correctly, setting up a weekly cron job for updates, and what happens when GeoIP is missing or stale.

**[[Tuning Guide](https://github.com/veddegre/signaltrace/wiki/Home/Tuning-Guide)](Tuning-Guide)**
How to approach skip patterns, ASN rules, country rules, scoring thresholds, and feed settings for different deployment scenarios. Covers phishing simulation setups, passive honeypot deployments, and performance considerations as data volume grows.

**[[Troubleshooting](https://github.com/veddegre/signaltrace/wiki/Home/Troubleshooting)](Troubleshooting)**
Common issues and how to resolve them, including proxy misconfiguration, scoring anomalies, API problems, and GeoIP issues.

---

## Quick Links

- [[README](https://github.com/veddegre/signaltrace/wiki/blob/main/README.md)](../blob/main/README.md) — installation, configuration, and feature overview
- [[CHANGELOG](https://github.com/veddegre/signaltrace/wiki/blob/main/CHANGELOG.md)](../blob/main/CHANGELOG.md) — what changed between versions
- [[CONTRIBUTING](https://github.com/veddegre/signaltrace/wiki/blob/main/CONTRIBUTING.md)](../blob/main/CONTRIBUTING.md) — how to contribute
- [[SECURITY](https://github.com/veddegre/signaltrace/wiki/blob/main/SECURITY.md)](../blob/main/SECURITY.md) — reporting vulnerabilities