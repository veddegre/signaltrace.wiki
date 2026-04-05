SignalTrace uses MaxMind's GeoLite2 databases to enrich requests with ASN number, organisation name, and country code. These are used in scoring (hosting provider detection, ASN rules) and displayed in the dashboard and exports.

GeoIP enrichment is optional — SignalTrace works without it — but the hosting provider scoring signal and ASN rules both depend on it, so most deployments benefit from having it set up.

---

## Initial Setup

### 1. Create a MaxMind account

Sign up for a free account at [maxmind.com](https://www.maxmind.com). The GeoLite2 databases are free with registration. You'll need your Account ID and a license key.

### 2. Install geoipupdate

```bash
sudo apt install -y geoipupdate
```

### 3. Configure geoipupdate

Edit `/etc/GeoIP.conf`:

```
AccountID 123456
LicenseKey your_license_key_here
EditionIDs GeoLite2-ASN GeoLite2-Country
```

SignalTrace uses the ASN and Country databases. The City database is not required.

### 4. Download the databases

```bash
sudo geoipupdate
```

This places the databases at:

```
/var/lib/GeoIP/GeoLite2-ASN.mmdb
/var/lib/GeoIP/GeoLite2-Country.mmdb
```

These are the default paths SignalTrace looks for. If your system places them elsewhere, set the paths with environment variables:

```bash
export MAXMIND_ASN_DB=/path/to/GeoLite2-ASN.mmdb
export MAXMIND_COUNTRY_DB=/path/to/GeoLite2-Country.mmdb
```

Or set them in your Apache vhost config so they're always present:

```apache
SetEnv MAXMIND_ASN_DB /path/to/GeoLite2-ASN.mmdb
SetEnv MAXMIND_COUNTRY_DB /path/to/GeoLite2-Country.mmdb
```

---

## Verifying It's Working

Generate a test hit and check the expanded detail panel in the dashboard. The Org, ASN, and Country fields should be populated. If they're blank, GeoIP is either not configured or not reading correctly.

You can also check the PHP error log for messages from SignalTrace about missing or unreadable database files:

```bash
sudo tail -f /var/log/apache2/signaltrace_error.log
```

If the databases are present but the fields are still blank, confirm the web server process has read access to the database files:

```bash
sudo -u www-data test -r /var/lib/GeoIP/GeoLite2-ASN.mmdb && echo "readable" || echo "not readable"
```

---

## Keeping Databases Current

MaxMind updates the GeoLite2 databases roughly twice a week. They don't expire on a hard schedule but stale data means less accurate ASN and country lookups. A weekly update is a reasonable cadence for most deployments.

Set up a cron job to update automatically. Edit the root crontab:

```bash
sudo crontab -e
```

Add:

```
0 3 * * 1 /usr/bin/geoipupdate >> /var/log/geoipupdate.log 2>&1
```

This runs every Monday at 3am and logs the output. Check the log occasionally to confirm it's running cleanly:

```bash
sudo tail /var/log/geoipupdate.log
```

A successful run looks like:

```
2026-01-06 03:00:01: geoipupdate version 6.x.x
2026-01-06 03:00:02: Fetching GeoLite2-ASN
2026-01-06 03:00:03: Fetching GeoLite2-Country
```

---

## What Happens Without GeoIP

If the database files are missing or unreadable, SignalTrace silently continues without enrichment. Requests are still logged and scored, but:

- The Org, ASN, and Country fields in the dashboard will be blank
- The `hosting_provider_ip` scoring signal never fires
- ASN rules have no effect (the ASN field is blank so no rule can match)
- The threat feed and exports will have no country or org data

Everything else — logging, redirect, CSRF protection, rate limiting, behavioral scoring — works normally.

---

## Composer Dependency

GeoIP lookups use the `geoip2/geoip2` Composer package. This is included in `composer.json` and installed with `composer install`. If GeoIP lookups are failing unexpectedly, confirm the package is installed:

```bash
ls vendor/geoip2/
```

If the directory is missing, run `composer install` again from the project root.
