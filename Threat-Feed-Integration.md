The threat feed at `/feed/ips.txt` outputs a deduplicated list of IPs classified at or above your configured confidence threshold. It requires admin authentication and is designed to be consumed on a schedule by firewalls, block lists, and security tools.

The feed respects per-token and per-ASN exclusion flags, so you have control over which IPs are eligible for output regardless of their classification.

---

## Feed Format

The feed is plain text, one IP per line, no headers:

```
203.0.113.10
198.51.100.25
192.0.2.50
```

This format is intentionally simple and compatible with most tools that consume IP block lists.

---

## Authentication

The feed requires admin HTTP Basic Auth credentials. Most tools that consume threat feeds support Basic Auth natively. Set the username and password in whatever configuration method your tool provides, and point it at:

```
https://yourdomain.example/feed/ips.txt
```

---

## fail2ban

fail2ban can consume an external IP list and add those IPs to a jail. Create a custom action that fetches the feed and populates a set.

Create `/etc/fail2ban/action.d/signaltrace.conf`:

```ini
[Definition]
actionstart = ipset create signaltrace-blocklist hash:ip
              curl -s -u admin:yourpassword https://yourdomain.example/feed/ips.txt \
                | while read ip; do ipset add signaltrace-blocklist "$ip" 2>/dev/null; done
              iptables -I INPUT -m set --match-set signaltrace-blocklist src -j DROP

actionstop  = iptables -D INPUT -m set --match-set signaltrace-blocklist src -j DROP
              ipset destroy signaltrace-blocklist

actioncheck =

actionban   = ipset add signaltrace-blocklist <ip> 2>/dev/null

actionunban = ipset del signaltrace-blocklist <ip> 2>/dev/null
```

Add a jail in `/etc/fail2ban/jail.local`:

```ini
[signaltrace]
enabled  = true
action   = signaltrace
```

Then create a filter at `/etc/fail2ban/filter.d/signaltrace.conf`:

```ini
[Definition]
failregex =
ignoreregex =
```

Restart fail2ban:

```bash
sudo systemctl restart fail2ban
```

---

## iptables via cron

A straightforward approach using ipset and a cron job:

```bash
#!/bin/bash
# /usr/local/bin/signaltrace-block.sh

FEED_URL="https://yourdomain.example/feed/ips.txt"
CREDS="admin:yourpassword"
SET_NAME="signaltrace-blocklist"

# Create the set if it doesn't exist
ipset create $SET_NAME hash:ip 2>/dev/null

# Flush and repopulate
ipset flush $SET_NAME

curl -s -u "$CREDS" "$FEED_URL" | while read ip; do
    [ -n "$ip" ] && ipset add $SET_NAME "$ip" 2>/dev/null
done

# Ensure the iptables rule exists
iptables -C INPUT -m set --match-set $SET_NAME src -j DROP 2>/dev/null \
    || iptables -I INPUT -m set --match-set $SET_NAME src -j DROP
```

Make it executable and schedule it:

```bash
chmod +x /usr/local/bin/signaltrace-block.sh
```

Add to root crontab:

```
*/15 * * * * /usr/local/bin/signaltrace-block.sh >> /var/log/signaltrace-block.log 2>&1
```

This refreshes the block list every 15 minutes. The feed window in SignalTrace Settings controls how far back events are included in the output — a 24-hour window with a 15-minute poll cadence gives you a rolling block list that ages out stale entries daily.

---

## pfSense

pfSense can consume external block lists via the Firewall Aliases feature.

1. Go to **Firewall > Aliases**
2. Click **Add**
3. Set Type to **URL Table (IPs)**
4. Enter the feed URL: `https://yourdomain.example/feed/ips.txt`
5. Set the update frequency as needed (daily is usually sufficient)

pfSense doesn't support Basic Auth in URL table aliases natively. The simplest workaround is to use the export API token instead, which can be passed as a query parameter:

```
https://yourdomain.example/feed/ips.txt?api_key=your-token
```

Note that query parameters appear in your server's access log, so rotate the token periodically if that's a concern.

Once the alias is created, reference it in a firewall rule to block traffic from those IPs.

---

## Generic cron approach

For any tool that accepts a file-based IP list, a simple fetch-and-save script works:

```bash
#!/bin/bash
curl -s \
  -u admin:yourpassword \
  https://yourdomain.example/feed/ips.txt \
  -o /etc/your-tool/signaltrace-blocklist.txt
```

Schedule with cron at whatever frequency makes sense for your environment. Most tools watch for file changes or can be triggered to reload after the fetch.

---

## Feed Tuning

A few settings that affect what ends up in the feed:

**Confidence threshold** — set in Settings under Threat Feed. The default is `suspicious`, which includes both suspicious and bot classifications. For active blocking, consider restricting this to `bot` to reduce false positives. For enrichment purposes (feeding a SIEM rather than a firewall), `suspicious` or even `likely-human` gives you more data to work with.

**Time window** — controls how far back events are included. A shorter window (24–48 hours) produces a tighter, more current feed with fewer stale entries. A longer window (7 days default) is more appropriate for less-frequent polling.

**Token exclusions** — any token flagged with "Exclude from Feed" suppresses hits on that token from feed output entirely, regardless of classification. Use this for tokens associated with internal testing or known-safe activity.

**ASN exclusions** — any ASN rule flagged with "Exclude from Feed" suppresses all matched IPs from feed output, even if they score poorly on other signals. Use this for your own infrastructure or for ASNs you want to score down but not block.
