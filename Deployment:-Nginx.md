SignalTrace is developed and tested against Apache, but runs fine under nginx. The main difference is that nginx doesn't use `.htaccess` files — the rewrite rules need to live in the server block configuration instead.

---

## Server Block Configuration

```nginx
server {
    listen 80;
    server_name yourdomain.example;

    root /var/www/signaltrace/public;
    index index.php;

    access_log /var/log/nginx/signaltrace_access.log;
    error_log  /var/log/nginx/signaltrace_error.log;

    # Let's Encrypt validation passes through unchanged
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/signaltrace/public;
    }

    # Route everything else through index.php
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include        fastcgi_params;
        fastcgi_pass   unix:/run/php/php8.1-fpm.sock;
        fastcgi_index  index.php;
        fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    # Block direct access to everything outside public/
    location ~ /\. {
        deny all;
    }
}
```

Adjust the `fastcgi_pass` path to match your PHP-FPM socket. On Ubuntu this is typically `/run/php/php8.X-fpm.sock` where X matches your installed PHP version. Check with:

```bash
ls /run/php/
```

---

## PHP-FPM

Install PHP-FPM if it isn't already present:

```bash
sudo apt install -y php8.1-fpm php8.1-sqlite3 php8.1-mbstring php8.1-xml php8.1-curl
sudo systemctl enable php8.1-fpm
sudo systemctl start php8.1-fpm
```

---

## Enable the Site

```bash
sudo ln -s /etc/nginx/sites-available/signaltrace.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## HTTPS with Let's Encrypt

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.example
sudo certbot renew --dry-run
```

Certbot will modify your server block to add the SSL configuration automatically.

---

## Verify the Rewrite Rules are Working

After starting the site, confirm that arbitrary paths are routed through `index.php` and not returning 404 directly from nginx:

```bash
curl -I https://yourdomain.example/test-path-that-does-not-exist
```

You should get a `302` redirect (if your default behaviour is set to redirect) or a `404` from PHP (not from nginx). If nginx itself returns the 404, the `try_files` directive isn't routing correctly.

---

## Notes

The `.htaccess` file in `public/` has no effect under nginx and can be left in place or removed — nginx ignores it entirely.

If you're running nginx as a reverse proxy in front of Apache (a common setup), see the [Deployment: Behind a Reverse Proxy](Deployment:-Behind-a-Reverse-Proxy) page for the additional configuration needed to ensure client IPs are recorded correctly.
