Cloudflare Access can be used as an optional identity layer in front of the SignalTrace admin panel. When enabled, visitors must authenticate with an identity provider (Google, GitHub, email OTP, etc.) before they can even reach the username and password prompt.

This is entirely optional. When `CF_ACCESS_ENABLED` is not set or is `false`, SignalTrace behaves exactly as it does without this guide. Existing installs are unaffected.

---

## How It Works

Cloudflare Access sits in front of your admin subdomain. When a visitor navigates to `https://admin.yourdomain.example`, Cloudflare intercepts the request and redirects them to an identity provider login if they don't already have a valid Access session. Once authenticated, Cloudflare injects a signed JWT (`Cf-Access-Jwt-Assertion`) into the request header before forwarding it to your server. SignalTrace verifies this JWT against Cloudflare's published public keys before allowing the request to proceed.

**A dedicated subdomain is required.** Cloudflare's proxy operates at the subdomain level — it is not possible to proxy only `/admin` on a root domain while leaving other paths unproxied. The recommended setup is a dedicated `admin.yourdomain.example` subdomain with the Cloudflare proxy enabled (orange cloud), while the root domain remains DNS-only (grey cloud). This keeps honeypot traffic hitting your server directly with real IPs, while the admin panel benefits from CF Access protection.

All other paths on the root domain — honeypot hits, the threat feed, export endpoints, Grafana aggregation endpoints — are completely unaffected. SignalTrace also scopes CF Access verification to `/admin` paths only in PHP, so even if a request somehow reaches the server without a valid JWT, feed and export endpoints will not be blocked.

---

## Prerequisites

- A domain using Cloudflare for DNS
- A dedicated `admin.yourdomain.example` subdomain with the Cloudflare proxy **enabled** (orange cloud)
- The root domain remaining DNS-only (grey cloud) to preserve real visitor IPs for the honeypot
- A Cloudflare account with Zero Trust enabled (the free tier is sufficient)
- `firebase/php-jwt` installed via Composer (see below)

---

## DNS Setup

Before configuring Zero Trust, add the admin subdomain in Cloudflare DNS:

1. Go to your domain in the Cloudflare dashboard
2. Navigate to **DNS → Records**
3. Add an **A record** for `admin` pointing to your server IP
4. Ensure the proxy status is **Proxied** (orange cloud) — this is what allows CF Access to intercept requests
5. Leave your root domain A record as **DNS only** (grey cloud)

---

## Step 1 — Install the JWT Library

SSH into your server and run:

```bash
cd /var/www/signaltrace
composer require firebase/php-jwt
```

If you're using the Docker deployment, add `firebase/php-jwt` to `composer.json` and rebuild:

```json
"require": {
    "geoip2/geoip2": "^3.0",
    "firebase/php-jwt": "^6.0"
}
```

Then run `composer install --no-dev` and redeploy.

---

## Step 2 — Create a Zero Trust Application

1. Log in to the [Cloudflare dashboard](https://dash.cloudflare.com) and select your account
2. Go to **Zero Trust** in the left sidebar
3. Navigate to **Access controls → Applications**
4. Click **Create new application**
5. Select **Self-hosted and private** then click **Continue with Self-hosted and private**

Fill in the application details:

| Field | Value |
|---|---|
| Application name | `SignalTrace Admin` (or anything descriptive) |
| Session duration | Your preference — `24 hours` is reasonable |
| Application domain | `yourdomain.example` |
| Path | `/admin` |

Setting the path to `/admin` ensures only that path is protected. All other paths on your domain are unaffected.

---

## Step 3 — Configure an Identity Provider

On the **Add policies** screen, you will be prompted to configure an identity provider if you haven't already.

Go to **Access controls → Access → Authentication** in Zero Trust and add one or more providers:

- **Google** — requires a Google Cloud OAuth app (free, takes about 5 minutes)
- **GitHub** — requires a GitHub OAuth app (free, straightforward)
- **One-time PIN** — sends an email OTP, no external app required, simplest to set up

For a small team or personal deployment, One-time PIN is the easiest starting point. For a team using Google Workspace or GitHub, those providers give a better experience.

---

## Step 4 — Create an Access Policy

Back in the application wizard, create a policy that controls who can access the admin panel:

| Field | Value |
|---|---|
| Policy name | `Admin access` |
| Action | `Allow` |
| Include | Choose a rule — see below |

Common rule options:

- **Emails** — allow specific email addresses
- **Email domain** — allow anyone with a `@yourcompany.com` address
- **GitHub organization** — allow members of a specific GitHub org
- **Everyone** — allow any authenticated user (not recommended for production)

Add as many rules as needed. Click **Next** then **Add application**.

---

## Step 5 — Find Your Application Credentials

After saving the application, find it in **Access controls → Applications** and click the three-dot menu → **Edit**.

You need two values:

**Application Audience (AUD) tag** — navigate to **Additional settings** within the application, then look for the **Token** section. The AUD value is a long hex string that looks like:

```
470bb09748376e045b2dcb26c33d96e1a9184abed5fb8359d813e5b04c85316f
```

Note: the **Application ID** shown on the main application details page is a UUID-formatted value (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`) and is **not** the correct value to use. You must use the hex string from **Additional settings → Token**.

**Team domain** — found under **Settings** in the Zero Trust dashboard, on the **Teams** tab. It looks like:

```
yourteam.cloudflareaccess.com
```

---

## Step 6 — Configure SignalTrace

Add the following to `includes/config.local.php`:

```php
define('CF_ACCESS_ENABLED',     true);
define('CF_ACCESS_AUD',         'your-application-audience-tag');
define('CF_ACCESS_TEAM_DOMAIN', 'yourteam.cloudflareaccess.com');
```

Replace the values with your actual AUD tag and team domain from Step 5.

Restart Apache to pick up the changes:

```bash
sudo systemctl restart apache2
```

---

## Step 7 — Test the Integration

Open a private/incognito browser window and navigate to `https://yourdomain.example/admin`.

You should be redirected to the Cloudflare Access login page. After authenticating with your identity provider, you will be redirected back to `/admin` and prompted for the SignalTrace username and password as normal.

If you see a 403 error with "Cloudflare Access authentication required", the JWT header is missing — check that the Cloudflare Access application is correctly configured for your domain and path.

---

## How Authentication Works After Setup

The full authentication flow once CF Access is enabled:

1. Visitor navigates to `/admin`
2. Cloudflare Access checks for a valid Access session cookie
3. If no session: redirect to identity provider login, then back to `/admin`
4. Cloudflare injects `Cf-Access-Jwt-Assertion` header and forwards the request
5. SignalTrace verifies the JWT signature against Cloudflare's public keys
6. SignalTrace verifies the audience claim matches your application
7. If valid: proceed to Basic Auth username/password prompt
8. If invalid: 403 — access denied

Steps 1–6 happen before the username and password prompt. An attacker without a valid Cloudflare Access session can never reach the Basic Auth prompt.

---

## Security Notes

**The Basic Auth check remains active.** Even with CF Access enabled, SignalTrace still requires the admin username and password. CF Access is a first gate, not a replacement. If Cloudflare Access is misconfigured or a valid JWT is somehow obtained, the password is still required.

**Rate limiting still applies.** Failed Basic Auth attempts are still tracked and locked out per the `AUTH_MAX_FAILURES` and `AUTH_LOCKOUT_SECS` settings.

**JWT keys are fetched at runtime.** SignalTrace fetches Cloudflare's public keys from `https://yourteam.cloudflareaccess.com/cdn-cgi/access/certs` on each admin session verification. This is cached within the request but re-fetched on subsequent requests. If your server cannot reach Cloudflare's API, admin access will fail with a 503. Ensure outbound HTTPS from your server is not blocked.

**DNS-only deployments.** If your domain uses Cloudflare for DNS only (not proxied), CF Access still works correctly. Cloudflare intercepts requests to your domain at the DNS level for the Access flow, then forwards authenticated requests directly to your server with the JWT header intact. Your honeypot traffic is completely unaffected.

**Demo mode.** When `DEMO_MODE` is `true`, CF Access verification is skipped entirely so public visitors can access the demo without being part of your Access policy.

---

## Disabling CF Access

To disable CF Access without removing the configuration:

```php
define('CF_ACCESS_ENABLED', false);
```

Or remove the three constants from `config.local.php` entirely. SignalTrace will fall back to Basic Auth only.
