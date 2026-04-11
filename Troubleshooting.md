# Troubleshooting

This page covers common issues and how to resolve them.

---

## All traffic shows the same IP

**What’s happening**  
SignalTrace is behind a reverse proxy, but client IP forwarding is not configured correctly.

**How to fix**

- Set `TRUSTED_PROXY_IP` in your configuration
- Ensure your proxy forwards the correct header:
  - Cloudflare → `CF-Connecting-IP`
  - Standard → `X-Forwarded-For`

See: [Behind a Reverse Proxy](Behind-a-Reverse-Proxy)

---

## Everything is classified as bot

**What’s happening**

- Required browser headers are missing (often stripped by proxies)
- Requests are automated scanners
- Scoring is too aggressive

**How to fix**

1. Inspect headers in the event details view  
2. Look for missing values:
   - `Accept-Language`
   - `Sec-Fetch-*`
3. Adjust configuration:
   - Skip patterns
   - ASN rules
   - Scoring thresholds

---

## Export API not working

**Symptoms**

- Empty responses
- Authentication failures

**How to fix**

- Confirm `EXPORT_API_TOKEN` is set
- Ensure requests include:

```
Authorization: Bearer <token>
```

- Verify Apache is passing the header:

```
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```

---

## GeoIP not showing data

**What’s happening**  
GeoIP databases are missing or outdated.

**How to fix**

```
geoipupdate
```

Then verify:

- Database files exist
- `/etc/GeoIP.conf` is correctly configured

---

## Authorization header not detected

**What’s happening**  
Apache strips the `Authorization` header by default.

**How to fix**

Add this to your config:

```
SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1
```

---

## Requests appear as “unknown token”

**What’s happening**  
The request path does not match any defined token.

**How to fix**

- Confirm the token exists
- Check for:
  - Typos
  - Trailing slashes
- Decide whether to:
  - Create a token
  - Ignore via skip patterns

---

## High noise from scanners

**What’s happening**  
Automated scanning traffic is generating excessive events.

**How to fix**

- Add skip patterns for known noise
- Use ASN rules to suppress trusted infrastructure
- Adjust threat feed threshold

---

## Enabling error logging

If you need to debug issues, you can enable PHP error logging directly in `public/index.php`.

Update the following lines:

```
ini_set('display_errors', '0');
ini_set('display_startup_errors', '0');
ini_set('log_errors', '1');
error_reporting(E_ALL);
```

### What this does

- Disables displaying errors to the browser (recommended for security)
- Enables logging of all PHP errors
- Sets the error reporting level to include all errors

### Where logs go

- By default, PHP logs are written to your web server’s error log:
  - Apache: `/var/log/apache2/error.log`
  - Nginx + PHP-FPM: `/var/log/php*-fpm.log` or `/var/log/nginx/error.log`

Check your PHP configuration (`php.ini`) for `error_log` if logs are not appearing where expected.

### Temporary debugging

If you are troubleshooting locally and want to see errors in the browser, you can temporarily enable:

```
ini_set('display_errors', '1');
ini_set('display_startup_errors', '1');
```

Do not leave this enabled in production.

---

## Still having issues?

- Check application logs for errors
- Verify configuration values
- Review the [Scoring Reference](Scoring-Reference)