SignalTrace includes optional demo mode support for running a public instance that resets on a schedule. This is how the live demo at [trysignaltrace.com/admin](https://trysignaltrace.com/admin) is operated.

Demo mode is entirely opt-in. The banner and reset mechanism have no effect on standard installations.

---

## How It Works

Demo mode involves three components:

1. **`DEMO_MODE` constant** — set in `config.local.php` to enable the banner
2. **`includes/demo-banner.php`** — the banner rendered at the top of every admin page
3. **`demo-reset.sh`** — a cron script that drops and recreates the database on a schedule

The banner reads a timestamp file written by the reset script to display a live countdown to the next reset.

---

## Enabling Demo Mode

Set the following in `includes/config.local.php`:

```php
define('DEMO_MODE', true);
```

This is the only change required in the application itself. The banner is included in the repository at `includes/demo-banner.php` and is inert unless `DEMO_MODE` is explicitly set.

---

## The Demo Banner

When `DEMO_MODE` is true, the banner renders at the top of every admin page. It shows a live countdown to the next reset, driven by a timestamp file at `data/.last_reset`.

The banner reads `data/.last_reset`, which contains a Unix epoch timestamp written by the reset script. If the file does not exist the banner degrades gracefully and shows static text without a countdown.

The credentials shown in the banner come from `DEMO_ADMIN_USERNAME` and `DEMO_ADMIN_PASSWORD` constants, which you define in `config.local.php`:

```php
define('DEMO_MODE', true);
define('DEMO_ADMIN_USERNAME', 'demo');
define('DEMO_ADMIN_PASSWORD', 'trysignaltrace');
```

The password constant is display-only — it does not set the actual admin password. Your admin password hash is set separately via `ADMIN_PASSWORD_HASH` in `config.local.php` or via the `SIGNALTRACE_ADMIN_PASSWORD_HASH` environment variable in Docker.

---

## The Reset Script

The reset script is not included in the repository — it is specific to your demo infrastructure. At a high level, a reset script needs to:

1. **Drop and recreate the database** — remove `data/database.db`, then apply `db/schema.sql` and `db/seed.sql` using the `sqlite3` CLI
2. **Restore any settings that the seed leaves blank** — `base_url` in particular must be set after every reset, since the seed data leaves it empty and the threat feed URLs and export endpoints displayed in Settings depend on it
3. **Set file ownership and permissions correctly** — the recommended approach is a dedicated non-web-server service account (e.g. `signaltrace`) that owns all application files, with the web server user (e.g. `www-data`) in that group for read access only. Specific rules:

   - `data/database.db` — owned by the service account, group `www-data`, permissions `664` so SQLite can write
   - `data/` directory — owned by the service account, group `www-data`, permissions `775` so SQLite can create temporary WAL and journal files
   - `data/.last_reset` — owned by root or the service account, permissions `644`; the web server only reads this, the reset script writes it
   - `public/` — owned by the service account, group `www-data`, permissions `755` on directories and `644` on files; the web server needs read access but never write access
   - `includes/` — same as `public/`: `755` directories, `644` files, no web server write access
   - `config.local.php` — `640` so only the service account and group can read it; world-readable config is a significant risk on a demo instance
   - Remove files that should not be web-accessible: `setup.sh`, `Dockerfile`, `docker-compose*.yml`, `.env*`, `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `db/`, `.github/`, and any editor or temp files. These should either be outside the document root entirely or explicitly denied in your Apache or Nginx config.
   - Ensure `public/` is the only directory served by the web server. Everything else — `includes/`, `data/`, `db/`, `vendor/` — should be outside the document root or blocked at the web server level.

4. **Write the reset timestamp** — write the current Unix epoch to `data/.last_reset` so the countdown banner has an accurate starting point. Permissions and ownership as described above — the web server reads, the reset script writes.

### Cron Entry

Run the script on whatever interval matches your reset interval — the live demo uses 60 minutes:

```
0 * * * * /opt/demo/demo-reset.sh >> /var/log/signaltrace-reset.log 2>&1
```

---

## Important Notes

**The reset script bypasses the application entirely.** It operates directly on the SQLite database file using the `sqlite3` CLI. This means no PHP session state, no CSRF verification, and no application locks — it is safe to run while the app is serving traffic since SQLite handles concurrent access.

**Session data is not cleared on reset.** Admin sessions persist across resets. A visitor who was logged in before a reset will still be logged in after. This is intentional — it avoids kicking out visitors mid-session.

**The demo should not have a webhook URL configured.** There is no harm in leaving it blank — the webhook only fires when a URL is set, so an unconfigured webhook is a no-op. If you do want alerts from the demo instance, point the webhook at a separate channel from your production instance.

**The export API token should be different from your production token.** The demo token will be visible in network requests from anyone using Grafana or the Splunk integration against the demo, so treat it as public.

**Do not store real sensitive data in the demo database.** The seed data uses RFC 5737 documentation IP ranges and fictional organisations. If you customise the seed, keep the same approach.
