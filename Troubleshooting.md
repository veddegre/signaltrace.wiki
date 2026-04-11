This page covers common issues and how to resolve them.

---

## All traffic shows the same IP

**Cause:** SignalTrace is behind a reverse proxy and not configured correctly.

**Fix:**
- Set `TRUSTED_PROXY_IP` in your configuration
- Ensure your proxy forwards the correct header:
  - Cloudflare: `CF-Connecting-IP`
  - Standard: `X-Forwarded-For`

See: *Behind a Reverse Proxy*

---

## Everything is classified as bot

**Possible causes:**
- Missing browser headers (proxy stripping headers)
- Requests are actually automated scanners
- Overly aggressive tuning (ASN rules, thresholds)

**Fix:**
- Inspect request headers in the event details view
- Verify headers like:
  - `Accept-Language`
  - `Sec-Fetch-*`
- Adjust:
  - skip patterns
  - ASN rules
  - scoring thresholds

---

## Export API not working

**Symptoms:**
- Empty results
- Authentication failures

**Fix:**
- Verify `EXPORT_API_TOKEN` is set
- Ensure request includes:

```
Authorization: Bearer <token>
```

- Confirm Apache is passing the header:

```
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```

---

## GeoIP not showing data

**Cause:**
- GeoIP databases missing or outdated

**Fix:**

```
geoipupdate
```

Verify:
- Database files exist
- Config file `/etc/GeoIP.conf` is correct

---

## Authorization header not detected

**Cause:**
- Apache strips `Authorization` by default

**Fix:**

```
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```

---

## Requests appear as “unknown token”

**Cause:**
- Path does not match a defined token

**Fix:**
- Confirm token exists
- Check for trailing slashes or typos
- Decide whether to:
  - create a token
  - ignore via skip patterns

---

## High noise from scanners

**Fix:**
- Add skip patterns for known noise
- Use ASN rules to suppress infrastructure you trust
- Adjust feed threshold

---

## Still having issues?

- Check logs for errors
- Verify configuration values
- Review the Scoring Reference page