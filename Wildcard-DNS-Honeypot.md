By default, SignalTrace only captures traffic that reaches your server's configured domain. Adding a wildcard DNS record turns every subdomain of your domain into a honeypot — any scanner, credential stuffer, or infrastructure prober that guesses subdomains like `vpn.yourdomain.example`, `login.yourdomain.example`, or `api.yourdomain.example` will hit your server, get logged, and scored automatically.

This is entirely passive. No changes are needed to SignalTrace itself — it already captures and displays the `Host` header on every request.

---

## Why This Is Useful

Attackers and automated scanners frequently target subdomains that commonly exist on corporate infrastructure. Common targets include:

- `vpn.`, `remote.`, `citrix.`, `rdweb.` — remote access portals
- `login.`, `sso.`, `auth.`, `id.` — identity and authentication systems
- `admin.`, `portal.`, `manage.`, `cp.` — administrative interfaces
- `api.`, `dev.`, `staging.`, `test.` — development and API endpoints
- `mail.`, `owa.`, `autodiscover.` — email infrastructure
- `ftp.`, `sftp.`, `backup.` — file transfer and backup systems

When a scanner hits `vpn.yourdomain.example` on your wildcard honeypot, SignalTrace logs the full request including the `Host` header, the path attempted, the IP, the user-agent, and all scoring signals. You can see exactly what subdomains attackers are probing and what paths they try once they get there.

This gives you threat intelligence that goes beyond what a single-domain honeypot can provide — you can see which subdomain names are being targeted most heavily, whether scanners are doing broad subdomain enumeration or targeted attacks against specific services, and correlate that activity with the IPs hitting your other tokens.

---

## Enabling Wildcard Mode in SignalTrace

Once your wildcard DNS and vhosts are in place, enable **Wildcard DNS mode** in Settings. This unlocks subdomain-specific visibility features across the dashboard:

**Subdomain column** — the activity table gains a Subdomain column showing the prefix extracted from the Host header relative to your base URL (e.g. `vpn`, `login`, `mail`). Clicking a subdomain filters the dashboard to all hits from that host. Hidden on mobile.

**Host filter** — the filter bar gains a host input field so you can search by subdomain or full host value directly.

**Subdomain Activity panel** — a summary panel appears above the activity feed showing hit counts, bot hits, and first/last seen per subdomain. Supports the same hide/show toggle and date range filtering as the Behavioral Flags panel. Hidden when an IP filter is active (the IP summary takes priority).

**Behavioral Flags settings** — three settings control the behavioral panel: window in hours (default 24), max rows (default 25), and whether the panel starts collapsed. These work independently of wildcard mode but are most useful when subdomain traffic volume increases panel noise.

---

## How It Appears in SignalTrace

When a request comes in via a wildcard subdomain, the activity feed shows it like any other hit. With Wildcard mode enabled the subdomain is visible in three places:

**Subdomain column** — shows the prefix (e.g. `vpn`) extracted from the Host header. Clicking links to a host-filtered view.

**In the activity table** — the Token / Path column shows the path that was requested (e.g. `/admin`, `/.env`, `/login`).

**In the request details panel** — expanding a row shows the full `Host` header under Request → Host (e.g. `vpn.yourdomain.example`). This is how you distinguish between a hit on `vpn.yourdomain.example/admin` and `login.yourdomain.example/admin` when both log the same token.

**Subdomain Activity panel** — shows aggregate counts per subdomain so you can see at a glance which fake services are attracting the most attention.

---

## Prerequisites

- A domain using Cloudflare for DNS
- Your server already running SignalTrace with a working vhost
- A wildcard TLS certificate for `*.yourdomain.example` (see below)
- The `certbot-dns-cloudflare` plugin installed

---

## Step 1 — Issue a Wildcard Certificate

Let's Encrypt wildcard certificates require DNS challenge validation. The Cloudflare DNS plugin handles this automatically.

**Install the plugin:**

```bash
sudo apt install python3-certbot-dns-cloudflare
```

**Create a Cloudflare API token** with `Zone:DNS:Edit` permission scoped to your domain. Find this in Cloudflare → My Profile → API Tokens → Create Token. Use the "Edit zone DNS" template and scope it to your specific zone.

**Save the token:**

```bash
mkdir -p ~/.secrets
nano ~/.secrets/cloudflare.ini
```

```ini
dns_cloudflare_api_token = YOUR_API_TOKEN_HERE
```

```bash
chmod 600 ~/.secrets/cloudflare.ini
```

**Issue the certificate:**

```bash
sudo certbot certonly --dns-cloudflare \
  --dns-cloudflare-credentials ~/.secrets/cloudflare.ini \
  -d "*.yourdomain.example"
```

Certbot will create a DNS TXT record, wait for propagation, verify it, then clean it up. The certificate will be stored at `/etc/letsencrypt/live/yourdomain.example-0001/` (the `-0001` suffix is added when a cert for the base domain already exists).

Verify the cert was issued:

```bash
sudo certbot certificates
```

Look for a certificate whose Domains field shows `*.yourdomain.example`.

---

## Step 2 — Add the Wildcard DNS Record in Cloudflare

1. Go to your domain in the Cloudflare dashboard
2. Navigate to **DNS → Records**
3. Add an **A record**:
   - **Name:** `*`
   - **IPv4 address:** your server's public IP
   - **Proxy status:** DNS only (grey cloud) — this is important. Proxying the wildcard through Cloudflare would mask real visitor IPs, which defeats the purpose of a honeypot
4. Click Save

The wildcard record is a fallback — Cloudflare will only use it for subdomains that don't have their own explicit A record. Your existing `admin` and root domain records are unaffected.

---

## Step 3 — Add the Apache Vhosts

You need two vhost files — one for HTTP (to redirect to HTTPS) and one for HTTPS (to serve SignalTrace).

**`/etc/apache2/sites-available/honeypot-wildcard.conf`:**

```apache
<VirtualHost *:80>
    ServerName wildcard.yourdomain.example
    ServerAlias *.yourdomain.example
    DocumentRoot /var/www/signaltrace/public

    RewriteEngine On
    RewriteCond %{REQUEST_URI} !^/\.well-known/acme-challenge/
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [END,NE,R=permanent]

    ErrorLog ${APACHE_LOG_DIR}/honeypot_wildcard_error.log
    CustomLog ${APACHE_LOG_DIR}/honeypot_wildcard_access.log combined
</VirtualHost>
```

**`/etc/apache2/sites-available/honeypot-wildcard-le-ssl.conf`:**

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName wildcard.yourdomain.example
    ServerAlias *.yourdomain.example
    DocumentRoot /var/www/signaltrace/public

    SetEnvIf Authorization "^(.*)$" HTTP_AUTHORIZATION=$1

    RewriteEngine On

    <Directory /var/www/signaltrace/public>
        AllowOverride All
        Require all granted
        DirectoryIndex index.php index.html
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/honeypot_wildcard_error.log
    CustomLog ${APACHE_LOG_DIR}/honeypot_wildcard_access.log combined

    SSLCertificateFile /etc/letsencrypt/live/yourdomain.example-0001/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/yourdomain.example-0001/privkey.pem
    Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>
```

Replace `yourdomain.example` and the certificate path with your actual values. Check the exact certificate path with `sudo certbot certificates`.

**Enable the vhosts and reload:**

```bash
sudo a2ensite honeypot-wildcard.conf honeypot-wildcard-le-ssl.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

---

## Step 4 — Verify

Test from another machine or using curl:

```bash
curl -I https://vpn.yourdomain.example
curl -I https://login.yourdomain.example/.env
```

Both should return a response from your server. Check the SignalTrace activity feed — you should see the hits logged with the correct `Host` header in the request details.

---

## Apache Vhost Priority

Apache matches vhosts in order of specificity. An exact `ServerName` match always wins over a wildcard `ServerAlias`. This means:

- Requests to `admin.yourdomain.example` → handled by your existing admin vhost (CF Access protected)
- Requests to `yourdomain.example` → handled by your existing root domain vhost
- Requests to anything else (`vpn.`, `login.`, `api.`, etc.) → caught by the wildcard vhost and logged by SignalTrace

No changes to your existing vhosts are needed.

---

## Certificate Auto-Renewal

The DNS challenge plugin renews the certificate automatically via certbot's renewal timer. The Cloudflare API token is used at renewal time to create and clean up the TXT record. Verify renewal works with:

```bash
sudo certbot renew --dry-run
```

---

## Important Notes

**Keep the wildcard DNS record grey cloud (DNS only).** If you proxy the wildcard through Cloudflare, all requests will appear to come from Cloudflare's IP ranges rather than the real attacker IPs. This makes the scoring and threat feed useless for wildcard traffic.

**The wildcard does not protect subdomains with CF Access.** CF Access is configured per application on a specific hostname. The wildcard vhost has no CF Access protection by design — it is a honeypot, not an admin interface. Anyone who hits a wildcard subdomain should be able to reach it.

**Expect significantly more traffic.** Subdomain scanners are extremely common. Once your wildcard is live you will likely see a noticeable increase in logged hits, predominantly bot-classified. Consider tuning your display minimum score setting or enabling the noise filter to keep the dashboard readable.

**The wildcard cert covers subdomains only, not the root domain.** The certificate `*.yourdomain.example` does not cover `yourdomain.example` itself. Your existing root domain certificate handles that separately.
