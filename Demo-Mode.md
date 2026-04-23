SignalTrace includes optional demo mode support for running a public instance that resets on a schedule. This is how the live demo at [trysignaltrace.com/admin](https://trysignaltrace.com/admin) is operated.

Demo mode is entirely opt-in. The banner and reset mechanism have no effect on standard installations.

---

## How It Works

Demo mode involves three components:

1. **`DEMO_MODE` constant** — set in `config.local.php` to enable the banner and all restrictions
2. **`includes/demo-banner.php`** — the banner rendered at the top of every admin page
3. **`demo-reset.sh`** — a cron script that drops and recreates the database on a schedule

The banner reads a timestamp file written by the reset script to display a live countdown to the next reset.

---

## Enabling Demo Mode

Set the following in `includes/config.local.php`:

```php
define('DEMO_MODE',           true);
define('DEMO_ADMIN_USERNAME', 'demo');
define('DEMO_ADMIN_PASSWORD', 'yourpassword');
```

`DEMO_ADMIN_USERNAME` and `DEMO_ADMIN_PASSWORD` are display-only — they appear in the banner so visitors know how to log in. They do not set the actual admin credentials. Your real password hash is set separately via `ADMIN_PASSWORD_HASH`.

---

## Locked Settings

When `DEMO_MODE` is true, the following settings are locked in the UI and protected at the action layer. Even a crafted POST request cannot change them — the server ignores submitted values and reads from the database instead.

**Locked fields in Settings:**
- App Name
- Base URL
- Default Redirect URL
- Threat Webhook URL and Template
- Token Webhook URL and Template
- Email alerting enabled (hardcoded to off)
- Email recipient, threshold, and dedup window
- Redirect Rate Limit count and window
- Wildcard DNS

**Locked actions:**
- Data Retention settings
- Manual Cleanup

**Blocked at the function level (not just the UI):**
- All four alert functions — `maybeFireAlert()`, `maybeFireTokenAlert()`, `maybeFireEmailAlert()`, and `maybeFireTokenEmailAlert()` — return immediately when `DEMO_MODE` is true. No outbound webhooks or emails can be sent from a demo instance regardless of what is configured in the database or what POST requests are submitted.

These restrictions exist to prevent visitors from redirecting the honeypot at third-party targets, exfiltrating data via webhooks, sending email through the SMTP configuration, or wiping the database. All other settings — display preferences, export thresholds, scoring rules, country rules, IP overrides, skip patterns, and ASN rules — remain fully functional so visitors can explore how the tool works.

Note: SMTP credentials are stored in `config.local.php` as constants, not in the database. The demo instance should not have any `EMAIL_SMTP_*` constants defined — there is nothing to lock down on the SMTP side since the credentials simply don't exist.

---

## The Reset Script

The reset script is not included in the repository — it is specific to your demo infrastructure. At a high level, a reset script needs to:

1. **Drop and recreate the database** — build a fresh database in a temp file by applying `db/schema.sql` and `db/seed.sql` using the `sqlite3` CLI, then atomically swap it into place
2. **Restore settings that the seed leaves blank** — `base_url`, `app_name`, `default_redirect_url`, and the rate limit settings must be set after every reset since the seed data leaves them at defaults. Use `INSERT OR REPLACE INTO settings` directly against the temp database before swapping it in
3. **Fix file ownership and permissions** — the database file should be owned by a dedicated non-web-server user with the web server user in the group. The database needs group write permission (`660`) so SQLite can function. The data directory needs group write and execute (`770`) so SQLite can create temporary WAL and journal files
4. **Write the reset timestamp** — write the current Unix epoch to `data/.last_reset` so the countdown banner has an accurate starting point. This file only needs to be readable by the web server — `640` with the service account or root as owner is sufficient since only the reset script writes it

### Cron Entry

Run the script on whatever interval matches your reset interval — the live demo uses 60 minutes:

```
0 * * * * /opt/demo/demo-reset.sh >> /var/log/signaltrace-reset.log 2>&1
```

---

## Cloudflare Access and Demo Mode

When `DEMO_MODE` is true, Cloudflare Access JWT verification is skipped entirely. This is intentional — the demo is a public instance and visitors should not need to be members of your Cloudflare Access policy to use it.

If you run both a demo instance and a protected production instance, configure Cloudflare Access only on the production domain/subdomain and leave the demo instance without it.

---

## Important Notes

**The reset script bypasses the application entirely.** It operates directly on the SQLite database file using the `sqlite3` CLI. This means no PHP session state, no CSRF verification, and no application locks — it is safe to run while the app is serving traffic since SQLite handles concurrent access via WAL mode.

**Session data is not cleared on reset.** Admin sessions persist across resets. A visitor who was logged in before a reset will still be logged in after. This is intentional — it avoids kicking out visitors mid-session.

**The demo should not have a webhook URL configured.** There is no harm in leaving it blank — the webhook only fires when a URL is set, so an unconfigured webhook is a no-op. The webhook URL fields are locked in demo mode so visitors cannot configure them.

**The export API token should be different from your production token.** The demo token will be visible in network requests from anyone using Grafana or the Splunk integration against the demo, so treat it as public.

**Do not store real sensitive data in the demo database.** The seed data uses RFC 5737 documentation IP ranges and fictional organisations. If you customise the seed, keep the same approach.
