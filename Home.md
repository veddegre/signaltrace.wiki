# SignalTrace Wiki

Welcome to the SignalTrace documentation. Use the pages below to configure, tune, and integrate SignalTrace for your deployment.

---

## Getting Started

- [[Installation](https://github.com/veddegre/signaltrace/wiki/Installation)](https://github.com/veddegre/signaltrace/wiki/Installation) — Docker and manual install options
- [[Behind a Reverse Proxy](https://github.com/veddegre/signaltrace/wiki/Behind-a-Reverse-Proxy)](https://github.com/veddegre/signaltrace/wiki/Behind-a-Reverse-Proxy) — trusted proxy configuration for correct IP logging
- [[Demo Mode](https://github.com/veddegre/signaltrace/wiki/Demo-Mode)](https://github.com/veddegre/signaltrace/wiki/Demo-Mode) — running a public demo instance with the reset banner

---

## Reference

- [[Scoring Reference](https://github.com/veddegre/signaltrace/wiki/Scoring-Reference)](https://github.com/veddegre/signaltrace/wiki/Scoring-Reference) — all detection signals, point values, and scoring bands
- [[IP Overrides & Country Rules](https://github.com/veddegre/signaltrace/wiki/IP-Overrides-&-Country-Rules)](https://github.com/veddegre/signaltrace/wiki/IP-Overrides-&-Country-Rules) — bypassing scoring for specific IPs and applying country penalties
- [[API Reference](https://github.com/veddegre/signaltrace/wiki/API-Reference)](https://github.com/veddegre/signaltrace/wiki/API-Reference) — all export, aggregation, and feed endpoints with parameters and response formats

---

## Integration

- [[Splunk Integration](https://github.com/veddegre/signaltrace/wiki/Splunk-Integration)](https://github.com/veddegre/signaltrace/wiki/Splunk-Integration) — scripted input setup, Overview and Event Investigation dashboards
- [[Grafana Integration](https://github.com/veddegre/signaltrace/wiki/Grafana-Integration)](https://github.com/veddegre/signaltrace/wiki/Grafana-Integration) — Infinity datasource setup, dashboard import, all aggregation endpoints
- [[Threat Feed Integration](https://github.com/veddegre/signaltrace/wiki/Threat-Feed-Integration)](https://github.com/veddegre/signaltrace/wiki/Threat-Feed-Integration) — consuming feed formats with iptables, Nginx, pfSense, and fail2ban
- [[Webhook Integration](https://github.com/veddegre/signaltrace/wiki/Webhook-Integration)](https://github.com/veddegre/signaltrace/wiki/Webhook-Integration) — threat webhook and token webhook configuration, payload templates, Slack/Discord auto-detection

---

## Operations

- [[Tuning Guide](https://github.com/veddegre/signaltrace/wiki/Tuning-Guide)](https://github.com/veddegre/signaltrace/wiki/Tuning-Guide) — skip patterns, ASN rules, country rules, feed thresholds, and deployment scenario advice