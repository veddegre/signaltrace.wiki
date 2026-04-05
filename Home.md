This wiki covers operational detail that goes beyond the README — deployment guides, integration walkthroughs, tuning advice, and reference material for people running SignalTrace in production.

If you're installing for the first time, start with the [README](../blob/main/README.md) in the main repository.

---

## Reference

**[Scoring Reference](Scoring-Reference)**
A complete reference for every detection signal, its point value, and what triggers it. Includes worked examples showing how scores are calculated for common hit patterns. Start here if a request scored in a way you didn't expect.

---

## Deployment

**[Deployment: Nginx](Deployment:-Nginx)**
Server block configuration, PHP-FPM setup, and HTTPS with Let's Encrypt for running SignalTrace under nginx instead of Apache.

**[Deployment: Behind a Reverse Proxy](Deployment:-Behind-a-Reverse-Proxy)**
How to configure `TRUSTED_PROXY_IP` so client IPs are recorded correctly when running behind nginx, a load balancer, or Cloudflare. Covers what breaks without this setting and a specific guide for Cloudflare's `CF-Connecting-IP` header.

---

## Integration

**[Splunk Integration](Splunk-Integration)**
Setting up a scripted input or HTTP Event Collector push, recommended props.conf and inputs.conf configuration, useful searches, and how to use the threat feed as a Splunk lookup table.

**[Threat Feed Integration](Threat-Feed-Integration)**
Consuming `/feed/ips.txt` from fail2ban, iptables via cron, pfSense URL table aliases, and a generic file-based approach for any tool that accepts an IP list.

---

## Operations

**[GeoIP Setup and Maintenance](GeoIP-Setup-and-Maintenance)**
Initial setup with `geoipupdate`, verifying the databases are being read correctly, setting up a weekly cron job for updates, and what happens when GeoIP is missing or stale.

**[Tuning Guide](Tuning-Guide)**
How to approach skip patterns, ASN rules, scoring thresholds, and feed settings for different deployment scenarios. Covers phishing simulation setups, passive honeypot deployments, and performance considerations as data volume grows.

---

## Quick Links

- [README](../blob/main/README.md) — installation, configuration, and feature overview
- [CHANGELOG](../blob/main/CHANGELOG.md) — what changed between versions
- [CONTRIBUTING](../blob/main/CONTRIBUTING.md) — how to contribute
- [SECURITY](../blob/main/SECURITY.md) — reporting vulnerabilities
