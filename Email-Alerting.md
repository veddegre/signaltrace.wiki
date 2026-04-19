SignalTrace can send plain text email alerts via SMTP when threats are detected or canary tokens are hit. Alerting is optional and disabled by default.

---

## How It Works

Two alert types are supported:

**Threat alerts** fire when an unknown-path hit meets the configured classification threshold. They are deduplicated per source IP within a configurable window so repeat hits from the same scanner don't flood your inbox.

**Token alerts** fire when a known token with email alerting enabled is hit, regardless of the hit's classification. Useful for canary tokens where any access is significant. They are deduplicated per IP per token using the same window.

Both types are completely blocked in demo mode — no outbound email is ever sent from a demo instance regardless of configuration.

---

## Setup

### 1. Configure SMTP credentials in `config.local.php`

SMTP credentials are stored exclusively in `config.local.php` as PHP constants. They are never written to the database and are not visible or editable through the admin UI. This keeps credentials out of the database even if an attacker gains read access to it.

Add the following to `includes/config.local.php`:

```php
define('EMAIL_SMTP_HOST',       'smtp.yourdomain.example');
define('EMAIL_SMTP_PORT',       587);
define('EMAIL_SMTP_ENCRYPTION', 'tls');   // tls | ssl | none
define('EMAIL_SMTP_USER',       'signaltrace@yourdomain.example');
define('EMAIL_SMTP_PASS',       'your-smtp-password');
define('EMAIL_SMTP_FROM',       'signaltrace@yourdomain.example');
```

`EMAIL_SMTP_FROM` defaults to `EMAIL_SMTP_USER` if not set separately. Encryption options: `tls` (STARTTLS, recommended, port 587), `ssl` (port 465), `none` (port 25, not recommended).

If using `setup.sh` for a manual install, the script will prompt for these values and write them to `config.local.php` automatically.

### 2. Install PHPMailer

Email alerting requires PHPMailer. If you haven't already run `composer update` after adding it:

```bash
cd /var/www/signaltrace
composer update --no-dev
```

### 3. Enable and configure in Settings

Once SMTP credentials are in `config.local.php`, the Settings tab will show a read-only SMTP status panel confirming the configuration. You can then configure the following in the Settings tab under **Email Alerting**:

- **Email alerting enabled** — master on/off switch
- **Recipient address** — where alerts are sent
- **Alert threshold** — minimum classification to trigger a threat alert: bot only, suspicious and above, uncertain and above, or all hits
- **Deduplication window** — suppresses repeat alerts for the same IP within this window (default 60 minutes)

---

## Per-Token Email Alerts

Individual tokens can opt in to email alerting independently of the threat alert threshold. When a token has **Send email alert on hit** enabled, an alert fires every time that token is hit by a new IP (deduped per IP per the configured window).

Enable this in the Create or Edit token form. The token summary table shows an Email Alert column indicating which tokens have it enabled.

This is most useful for high-value canary tokens — paths that should never be accessed by legitimate users. Any hit is worth an immediate alert regardless of confidence score.

---

## Security Considerations

**Credentials never in the database.** If an attacker reads your SQLite database they will not find SMTP credentials. The only email-related values in the database are `email_enabled`, `email_to`, `email_threshold`, and `email_dedup_minutes` — none of which are sensitive.

**No relay risk from the demo.** The demo instance has no SMTP constants defined and email alerting is blocked at the function level regardless of settings.

**Deduplication prevents flooding.** The deduplication window ensures a single persistent scanner can't generate more than one alert per IP per window, even if it hits thousands of paths.

---

## Removing SMTP Credentials

To disable email alerting completely, either:

- Uncheck **Email alerting enabled** in Settings — stops alerts without removing the config
- Remove the `EMAIL_SMTP_*` constants from `config.local.php` — SignalTrace will show "Not configured" in the Settings panel and `fireEmailAlert()` will exit early with no SMTP host

If you previously had SMTP settings stored in the database (before v2.6.0), clean them up with:

```bash
sqlite3 /var/www/signaltrace/data/database.db \
  "DELETE FROM settings WHERE key IN ('email_from', 'email_smtp_host', 'email_smtp_port', 'email_smtp_user', 'email_smtp_pass', 'email_smtp_encryption');"
```
