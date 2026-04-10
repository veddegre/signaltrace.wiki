# Deployment: Nginx & PHP-FPM

SignalTrace is developed and tested against Apache, but it runs efficiently under Nginx. Because Nginx does not support .htaccess files, you must manually configure rewrite rules, security headers, and MIME types within your server block.

> [!CAUTION]
> **DO NOT run the setup.sh script.**
> The automated installer is designed specifically for Apache environments. Running it on an Nginx server will install conflicting packages and attempt to modify Apache configurations. Follow the manual steps below instead.

---

## 1. Manual Environment Setup

Since you are bypassing the automated installer, you need to prepare the directory structure and configuration manually.

### A. Clone and Permissions
* cd /var/www/
* sudo git clone https://github.com/veddegre/signaltrace.git
* sudo chown -R www-data:www-data /var/www/signaltrace
* sudo chmod -R 775 /var/www/signaltrace/data

### B. Configure Local Settings
* cd /var/www/signaltrace
* sudo cp config.local.php.example config.local.php

**Important:** Edit config.local.php using nano or vim and populate your APP_URL, ADMIN_PASS, and TIMEZONE. SignalTrace will not function correctly until these values are set.

---

## 2. Server Block Configuration

This configuration replicates the security, routing, and asset handling logic found in the SignalTrace .htaccess file. Place this in /etc/nginx/sites-available/signaltrace.conf.

server {
    listen 80;
    server_name yourdomain.example;

    root /var/www/signaltrace/public;
    index index.php;

    # Security: Hide version strings and block sensitive files
    server_tokens off;
    
    access_log /var/log/nginx/signaltrace_access.log;
    error_log  /var/log/nginx/signaltrace_error.log;

    # Security Headers (Matches .htaccess)
    add_header X-Content-Type-Options "nosniff";
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";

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
        
        # Ensure fastcgi supports byte-range requests for video seeking
        fastcgi_hide_header X-Powered-By;
    }

    # Static Asset Caching & MIME types (Matches .htaccess)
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
}

---

## 3. Dependencies & Installation

Install the PHP-FPM stack and the required modules for SQLite, XML, and Curl support:

* sudo apt update
* sudo apt install -y nginx php8.1-fpm php8.1-sqlite3 php8.1-mbstring php8.1-xml php8.1-curl
* sudo systemctl enable php8.1-fpm
* sudo systemctl start php8.1-fpm

---

## 4. SSL & Verification

### Enable the Site
* sudo ln -s /etc/nginx/sites-available/signaltrace.conf /etc/nginx/sites-enabled/
* sudo nginx -t
* sudo systemctl reload nginx

### HTTPS with Certbot
* sudo apt install -y certbot python3-certbot-nginx
* sudo certbot --nginx -d yourdomain.example

---

## 5. Verification

To ensure Nginx is correctly passing requests to SignalTrace's index.php rather than throwing its own 404:

* curl -I https://yourdomain.example/test-path-logic

**Success:** You receive a 302 (if redirect is enabled) or a response header indicating PHP handled the request.
**Failure:** You see 404 Not Found with nginx explicitly mentioned in the response body. This means your try_files directive is not properly routing to the PHP index.

---

## Notes
* **PHP Version:** On modern Ubuntu systems, the PHP-FPM socket path changes with the version. Run ls /run/php/ to verify if you should be using 8.1, 8.2, or 8.3.
* **Reverse Proxy:** If this Nginx instance is sitting behind another load balancer (like Cloudflare or an AWS ALB), refer to the [Reverse Proxy Guide](Deployment:-Behind-a-Reverse-Proxy) to ensure TRUSTED_PROXY_IP is configured in your config.local.php.