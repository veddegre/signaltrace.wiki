
SignalTrace is developed and tested against Apache, but it runs efficiently under Nginx. Because Nginx does not support .htaccess files, you must manually configure rewrite rules, security headers, and MIME types within your server block.

> [!CAUTION]
> **DO NOT run the setup.sh script.**
> The automated installer is designed specifically for Apache environments. Running it on an Nginx server will install conflicting packages and attempt to modify Apache configurations. Follow the manual steps below instead.

-----

## 1. Manual Environment Setup

Since you are bypassing the automated installer, you need to prepare the directory structure and configuration manually.

### A. Clone and Install Dependencies

```bash
cd /var/www/
sudo git clone https://github.com/veddegre/signaltrace.git
cd signaltrace
sudo composer update --no-dev --no-interaction
```

### B. Set File Permissions

SignalTrace uses a hardened `root:www-data` ownership model. The web server needs read access to application files and read/write access to the database only.

```bash
# Application files — root owns, web server reads
sudo chown -R root:www-data /var/www/signaltrace/includes/
sudo chmod 750 /var/www/signaltrace/includes/
sudo chmod 640 /var/www/signaltrace/includes/*.php

sudo chown -R root:www-data /var/www/signaltrace/public/
sudo chmod 750 /var/www/signaltrace/public/
sudo find /var/www/signaltrace/public/ -type f -exec chmod 640 {} \;

sudo chown -R root:www-data /var/www/signaltrace/db/
sudo chmod 750 /var/www/signaltrace/db/
sudo chmod 640 /var/www/signaltrace/db/*

sudo chown -R root:www-data /var/www/signaltrace/vendor/
sudo find /var/www/signaltrace/vendor/ -type d -exec chmod 750 {} \;
sudo find /var/www/signaltrace/vendor/ -type f -exec chmod 640 {} \;

# Data directory — web server needs write for SQLite
sudo mkdir -p /var/www/signaltrace/data
sudo chown root:www-data /var/www/signaltrace/data
sudo chmod 770 /var/www/signaltrace/data
```

### C. Initialise the Database

```bash
sudo sqlite3 /var/www/signaltrace/data/database.db < /var/www/signaltrace/db/schema.sql
sudo chown root:www-data /var/www/signaltrace/data/database.db
sudo chmod 660 /var/www/signaltrace/data/database.db
```

### D. Configure Local Settings

```bash
sudo cp /var/www/signaltrace/includes/config.local.php.example /var/www/signaltrace/includes/config.local.php
sudo nano /var/www/signaltrace/includes/config.local.php
```

At minimum, set `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH`, and `VISITOR_HASH_SALT`. Generate a bcrypt hash for your password:

```bash
php -r "echo password_hash('yourpassword', PASSWORD_DEFAULT) . PHP_EOL;"
```

Generate a random salt:

```bash
openssl rand -hex 64
```

After editing, lock the config file:

```bash
sudo chown root:www-data /var/www/signaltrace/includes/config.local.php
sudo chmod 640 /var/www/signaltrace/includes/config.local.php
```

-----

## 2. Server Block Configuration

This configuration replicates the security, routing, and asset handling logic found in the SignalTrace `.htaccess` file. Place this in `/etc/nginx/sites-available/signaltrace.conf`.

```nginx
server {
    listen 80;
    server_name yourdomain.example;

    root /var/www/signaltrace/public;
    index index.php;

    server_tokens off;

    access_log /var/log/nginx/signaltrace_access.log;
    error_log  /var/log/nginx/signaltrace_error.log;

    # Security headers
    add_header X-Content-Type-Options "nosniff";
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header Referrer-Policy "strict-origin-when-cross-origin";

    # Pass Authorization header through to PHP
    fastcgi_param HTTP_AUTHORIZATION $http_authorization;

    # Route everything through index.php
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # Handle PHP execution
    location ~ \.php$ {
        include         fastcgi_params;
        fastcgi_pass    unix:/run/php/php8.1-fpm.sock;
        fastcgi_index   index.php;
        fastcgi_param   SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param   HTTP_AUTHORIZATION $http_authorization;
    }

    # Static asset caching
    location ~* \.(png|jpg|jpeg|gif|ico|svg|css|js|woff2?|mp4|webp)$ {
        expires 7d;
        add_header Cache-Control "public, no-transform";
        log_not_found off;
    }

    # Deny access to SQLite databases and hidden files
    location ~ /\.(?!well-known).* {
        deny all;
    }

    location ~ \.sqlite$ {
        deny all;
    }

    # Block direct access to includes, db, and vendor
    location ~* ^/(includes|db|vendor)/ {
        deny all;
    }
}
```

> **Note on `HTTP_AUTHORIZATION`:** The export API token and Basic Auth credentials are passed via the `Authorization` header. The `fastcgi_param HTTP_AUTHORIZATION` lines ensure PHP receives this header, which Nginx strips by default.

-----

## 3. Dependencies & Installation

Install the PHP-FPM stack and required modules:

```bash
sudo apt update
sudo apt install -y nginx php8.1-fpm php8.1-sqlite3 php8.1-mbstring php8.1-xml php8.1-curl composer sqlite3
sudo systemctl enable php8.1-fpm
sudo systemctl start php8.1-fpm
```

> **PHP version:** On modern Ubuntu systems the PHP-FPM socket path changes with the version. Run `ls /run/php/` to verify whether you should be using `8.1`, `8.2`, or `8.3` and update the `fastcgi_pass` path accordingly.

-----

## 4. SSL & Verification

### Enable the Site

```bash
sudo ln -s /etc/nginx/sites-available/signaltrace.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### HTTPS with Certbot

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.example
```

-----

## 5. GeoIP

Install `geoipupdate` and configure MaxMind credentials — see [GeoIP Setup and Maintenance](https://github.com/veddegre/signaltrace/wiki/GeoIP-Setup-and-Maintenance) for full instructions.

```bash
sudo add-apt-repository ppa:maxmind/ppa
sudo apt-get update
sudo apt-get install geoipupdate
```

Configure `/etc/GeoIP.conf`:

```
AccountID YOUR_ACCOUNT_ID
LicenseKey YOUR_LICENSE_KEY
EditionIDs GeoLite2-ASN GeoLite2-Country
DatabaseDirectory /var/lib/GeoIP
```

```bash
sudo geoipupdate
```

-----

## 6. Verification

To ensure Nginx is correctly routing requests to SignalTrace’s `index.php`:

```bash
curl -I https://yourdomain.example/test-path-logic
```

**Success:** You receive a `302` redirect (if redirect behavior is configured) or a PHP-generated response.

**Failure:** You see `404 Not Found` with Nginx explicitly mentioned in the response body — the `try_files` directive is not routing to the PHP index correctly.

-----

## Notes

- **Reverse proxy:** If this Nginx instance sits behind another load balancer (Cloudflare, AWS ALB, etc.), refer to the [Reverse Proxy Guide](https://github.com/veddegre/signaltrace/wiki/Behind-a-Reverse-Proxy) and set `TRUSTED_PROXY_IP` in `config.local.php` so client IPs are recorded correctly.
- **Cloudflare Access:** If you want to protect the admin panel with Cloudflare Zero Trust, see the [Cloudflare Access](https://github.com/veddegre/signaltrace/wiki/Cloudflare-Access) guide. The subdomain requirement and proxy/non-proxy DNS split described there applies equally to Nginx installs.
- **Wildcard DNS:** To capture traffic to all subdomains of your domain, see the [Wildcard DNS Honeypot](https://github.com/veddegre/signaltrace/wiki/Wildcard-DNS-Honeypot) guide. The Nginx equivalent of the Apache wildcard vhost is a `server_name *.yourdomain.example` block using the same wildcard certificate.