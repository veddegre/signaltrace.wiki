# Threat Feed Integration

SignalTrace generates eight threat feed endpoints covering IPv4 and IPv6 in four formats each. All endpoints require admin authentication (HTTP Basic Auth or Bearer token via the export API token).

---

## Endpoints

### IPv4

| Endpoint | Format |
|---|---|
| `/feed/ips.txt` | One IP per line |
| `/feed/ips.nginx` | `deny 1.2.3.4;` blocks |
| `/feed/ips.iptables` | iptables-restore compatible filter block |
| `/feed/ips.cidr` | One CIDR per line (`1.2.3.4/32`) |

### IPv6

| Endpoint | Format |
|---|---|
| `/feed/ipv6.txt` | One IP per line (normalized) |
| `/feed/ipv6.nginx` | `deny 2001:db8::1;` blocks |
| `/feed/ipv6.iptables` | ip6tables-restore compatible filter block |
| `/feed/ipv6.cidr` | One CIDR per line (`2001:db8::1/128`) |

IPv4 and IPv6 are intentionally separate so downstream tools that only handle one address family don't need to pre-process the feed.

---

## Feed Behaviour

An IP appears in the feed when all of the following are true:

1. The threat feed is enabled in Settings
2. The click occurred within the configured time window
3. The confidence label meets or exceeds the configured minimum
4. The IP has been seen at least as many times as the minimum hits threshold
5. No active Allow override exists for the IP
6. The IP's ASN does not have `exclude_from_feed` set
7. All of the IP's clicks within the window are not exclusively on tokens with `exclude_from_feed` set

An IP appears in the feed regardless of the above when an active Block override exists for it.

---

## fail2ban

Create a filter in `/etc/fail2ban/filter.d/signaltrace.conf`:

```ini
[Definition]
failregex =
ignoreregex =
```

Create an action in `/etc/fail2ban/action.d/signaltrace-feed.conf` that fetches the feed URL and applies the IPs. A simpler approach is to use a cron job directly (see below).

---

## iptables via cron

```bash
#!/bin/bash
FEED_URL="https://yourdomain.example/feed/ips.txt"
FEED_URL6="https://yourdomain.example/feed/ipv6.txt"
API_TOKEN="your-export-api-token"
CHAIN="SIGNALTRACE"

# IPv4
iptables -F $CHAIN 2>/dev/null || iptables -N $CHAIN
curl -sf -H "Authorization: Bearer $API_TOKEN" "$FEED_URL" | while read ip; do
    iptables -A $CHAIN -s "$ip" -j DROP
done
iptables -C INPUT -j $CHAIN 2>/dev/null || iptables -I INPUT -j $CHAIN

# IPv6
ip6tables -F $CHAIN 2>/dev/null || ip6tables -N $CHAIN
curl -sf -H "Authorization: Bearer $API_TOKEN" "$FEED_URL6" | while read ip; do
    ip6tables -A $CHAIN -s "$ip" -j DROP
done
ip6tables -C INPUT -j $CHAIN 2>/dev/null || ip6tables -I INPUT -j $CHAIN
```

Or use the iptables-restore format directly:

```bash
curl -sf -H "Authorization: Bearer $API_TOKEN" \
    "https://yourdomain.example/feed/ips.iptables" | iptables-restore --noflush
curl -sf -H "Authorization: Bearer $API_TOKEN" \
    "https://yourdomain.example/feed/ipv6.iptables" | ip6tables-restore --noflush
```

Add to cron to refresh hourly:

```cron
0 * * * * /opt/scripts/signaltrace-block.sh
```

---

## Nginx

Use the nginx deny format feed. Create a file that gets included in your server block:

```bash
curl -sf -H "Authorization: Bearer $API_TOKEN" \
    "https://yourdomain.example/feed/ips.nginx" > /etc/nginx/conf.d/signaltrace-deny.conf
curl -sf -H "Authorization: Bearer $API_TOKEN" \
    "https://yourdomain.example/feed/ipv6.nginx" >> /etc/nginx/conf.d/signaltrace-deny.conf
nginx -s reload
```

In your server block:

```nginx
include /etc/nginx/conf.d/signaltrace-deny.conf;
```

---

## pfSense URL Table Alias

1. Go to **Firewall → Aliases → Add**
2. Type: **URL Table (IPs)**
3. URL: `https://yourdomain.example/feed/ips.txt`
4. For authentication, use `?api_key=your-token` appended to the URL
5. Set the update frequency
6. Create a firewall rule referencing the alias

Repeat for IPv6 using `/feed/ipv6.txt`.

---

## Generic file-based approach

Any tool that accepts a file of IPs can consume the plain text feed:

```bash
curl -sf -H "Authorization: Bearer $API_TOKEN" \
    "https://yourdomain.example/feed/ips.txt" -o /var/lib/signaltrace/blocklist.txt
```

---

## Authentication

All feed endpoints require authentication. Use a Bearer token (recommended — does not appear in Apache access logs):

```bash
curl -H "Authorization: Bearer your-export-api-token" https://yourdomain.example/feed/ips.txt
```

Or HTTP Basic Auth if your tool doesn't support custom headers:

```bash
curl -u admin:password https://yourdomain.example/feed/ips.txt
```