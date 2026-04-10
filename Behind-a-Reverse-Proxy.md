When SignalTrace runs behind a reverse proxy — nginx, a load balancer, or Cloudflare — the IP address in `$_SERVER['REMOTE_ADDR']` will be the proxy's IP, not the actual client. Every hit will appear to come from the same address, which breaks scoring, rate limiting, visitor fingerprinting, and the threat feed.

The `TRUSTED_PROXY_IP` setting fixes this.

---

## How It Works

When `TRUSTED_PROXY_IP` is set to your proxy's IP address, SignalTrace will:

1. Check that the connecting IP matches the trusted proxy
2. Read the `X-Forwarded-For` header
3. Take the **rightmost** entry in that header as the real client IP

The rightmost entry is used rather than the leftmost because the leftmost value is controlled by the client and can be forged. The rightmost entry is appended by your proxy infrastructure and can be trusted when the connecting IP is verified.

---

## Configuration

In `includes/config.local.php`:

```php
define('TRUSTED_PROXY_IP', '10.0.0.1'); // replace with your proxy's actual IP
```

If your proxy is on the same host (nginx in front of Apache on the same server), this will typically be `127.0.0.1`.

---

## Verifying It's Working

After setting `TRUSTED_PROXY_IP`, generate a test hit and check the IP recorded in the dashboard. It should show the real client IP rather than the proxy's address.

You can also check by hitting the site from a known IP and confirming the activity feed shows that IP, not your server's internal address.

If the IP still shows as the proxy address, check that your proxy is actually sending the `X-Forwarded-For` header. For nginx, ensure this is present in your proxy configuration:

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

---

## Cloudflare

Cloudflare proxies traffic through its own IP ranges and sets the real client IP in the `CF-Connecting-IP` header rather than `X-Forwarded-For`. The current `TRUSTED_PROXY_IP` implementation reads `X-Forwarded-For`, so there are two approaches:

**Option 1 — Restore original visitor IPs at the Apache/nginx level.** Cloudflare publishes a list of its IP ranges and a mod_remoteip configuration that restores the original client IP in `REMOTE_ADDR` before PHP sees the request. This is the cleanest approach because SignalTrace doesn't need to know about Cloudflare at all.

For Apache, install and configure `mod_remoteip`:

```bash
sudo a2enmod remoteip
```

In your Apache vhost config:

```apache
RemoteIPHeader CF-Connecting-IP
RemoteIPTrustedProxy 103.21.244.0/22
RemoteIPTrustedProxy 103.22.200.0/22
RemoteIPTrustedProxy 103.31.4.0/22
RemoteIPTrustedProxy 104.16.0.0/13
RemoteIPTrustedProxy 104.24.0.0/14
RemoteIPTrustedProxy 108.162.192.0/18
RemoteIPTrustedProxy 131.0.72.0/22
RemoteIPTrustedProxy 141.101.64.0/18
RemoteIPTrustedProxy 162.158.0.0/15
RemoteIPTrustedProxy 172.64.0.0/13
RemoteIPTrustedProxy 173.245.48.0/20
RemoteIPTrustedProxy 188.114.96.0/20
RemoteIPTrustedProxy 190.93.240.0/20
RemoteIPTrustedProxy 197.234.240.0/22
RemoteIPTrustedProxy 198.41.128.0/17
```

Check [Cloudflare's IP ranges](https://www.cloudflare.com/ips/) for the current list — they update periodically.

After this configuration, `REMOTE_ADDR` will contain the real visitor IP and you do not need to set `TRUSTED_PROXY_IP` in SignalTrace.

**Option 2 — Set `TRUSTED_PROXY_IP` to Cloudflare's exit IP.** This works if your origin only ever receives traffic from a single Cloudflare IP, which is not reliably the case. Option 1 is more robust.

---

## Multiple Proxy Hops

If your traffic passes through more than one proxy (e.g. a CDN in front of a load balancer in front of your app server), `X-Forwarded-For` will contain multiple IPs. SignalTrace always takes the rightmost entry, which will be the IP appended by the last trusted proxy in the chain. Configure `TRUSTED_PROXY_IP` to match that last hop's IP.

---

## What Breaks Without This Setting

Without `TRUSTED_PROXY_IP` configured behind a proxy:

- Every request appears to come from the proxy's IP
- The admin login rate limiter will lock out the proxy IP after failed login attempts, potentially blocking all traffic
- Visitor hashes are all identical (same IP in the hash input)
- The threat feed outputs the proxy's IP, which is useless as a block list entry
- Behavioral scoring (rapid repeat, burst, multi-token scan) fires based on the proxy IP rather than the real client, producing false positives
- GeoIP lookups return the proxy's location rather than the client's
