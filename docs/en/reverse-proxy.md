# Setting up a Reverse Proxy for Coneshare

For production environments, using a reverse proxy is strongly recommended. It allows you to terminate SSL/TLS and forward client IP addresses to the application, providing a more secure and robust setup.

### Install Letsencrypt

Refer to this guide on how to install Let's Encrypt:
[https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04)

### Enabling HTTPS

Here is an example Nginx configuration for enabling HTTPS. This configuration assumes you are using Certbot for SSL certificates.

```nginx
upstream coneshare_web {
  # fail_timeout=0 means we always retry an upstream even if it failed
  # to return a good HTTP response

  # for a TCP configuration
  server localhost:8999 fail_timeout=0;
}

server {
    root /var/www/html;

    index index.html index.htm index.nginx-debian.html;
    server_name coneshare.example.com; # managed by Certbot
    client_max_body_size 1G;
    location / {
        try_files $uri @proxy_to_app;

    }

    location @proxy_to_app {
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-Proto $scheme;
      proxy_set_header Host $http_host;
      # we don't want nginx trying to do something clever with
      # redirects, we set the Host: header above already.
      proxy_redirect off;
      proxy_pass http://coneshare_web;
    }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/coneshare.example.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/coneshare.example.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
    if ($host = coneshare.example.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80 ;
    listen [::]:80 ;
    server_name coneshare.example.com;
    return 404; # managed by Certbot
}
```

### Blocking Direct IP Access & Unknown Hosts (Recommended)

By default, if Nginx has only one `server` block listening on port `443`, it acts as the implicit default server for HTTPS. Automated scanners hitting your server's public IP directly (for example, `https://<your-server-ip>/api/mcp`) will be proxied to Django and trigger `Invalid HTTP_HOST header` / `DisallowedHost` errors in backend logs.

To drop direct-IP and unknown-`Host` traffic at the Nginx layer, add a catch-all `default_server` block:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;

    # Nginx 1.19.4+: reject TLS handshakes for unmatched hosts without a certificate
    ssl_reject_handshake on;

    return 444;
}
```

!!! note
    - If `/etc/nginx/sites-enabled/default` already defines `listen 80 default_server`, remove or replace it to avoid duplicate `default_server` errors.
    - If your Nginx version is older than `1.19.4` (and does not support `ssl_reject_handshake on;`), configure a self-signed certificate on the `443 ssl default_server` block instead.
    - Run `sudo nginx -t && sudo systemctl reload nginx` after updating your configuration.

### Maintenance Page During Restarts & Upgrades (Recommended)

When the `coneshare-web` container is stopped or restarting (for example during `./install.sh`, `./stop.sh`, or `./start.sh`), the host Nginx reverse proxy cannot reach `localhost:8999` and returns a default `502 Bad Gateway`, `503 Service Unavailable`, or `504 Gateway Timeout` error page.

You can configure host Nginx to serve a lightweight, self-contained Coneshare-styled upgrade page (`503 Service Unavailable`) instead. The page preserves the visitor's current URL and automatically polls `/api/v1/_health/` to refresh once Coneshare is back online.

#### 1. Save the static `maintenance.html` file on the host

Store the page in a dedicated directory outside `/var/www/html` so it never interferes with Certbot or `try_files`:

```bash
sudo mkdir -p /var/www/coneshare-maintenance
sudo curl -fsSL https://docs.coneshare.com/assets/maintenance.html -o /var/www/coneshare-maintenance/maintenance.html
```

#### 2. Update your HTTPS `server { ... }` block

Add the following directives inside your Coneshare HTTPS `server` block (alongside `location /` and `location @proxy_to_app`):

```nginx
    # Serve a Coneshare-styled maintenance page when the upstream container is restarting/upgrading
    error_page 502 503 504 =503 /maintenance.html;

    location = /maintenance.html {
        root /var/www/coneshare-maintenance;
        internal;
        add_header Retry-After 30 always;
        add_header Cache-Control "no-store, no-cache, must-revalidate" always;
    }

    # Return JSON 503 for API calls (avoids 405 Not Allowed on POST and keeps API clients happy)
    location /api/ {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_pass http://coneshare_web;
        error_page 502 503 504 =503 @maintenance_json;
    }

    location @maintenance_json {
        default_type application/json;
        add_header Retry-After 30 always;
        add_header Cache-Control "no-store, no-cache, must-revalidate" always;
        return 503 '{"status":"upgrading","detail":"Coneshare is currently upgrading. Please try again shortly."}';
    }
```

!!! note
    - **Why `502 503 504` (and not `400` or `500`)?** When the Coneshare container is down or restarting, host Nginx returns `502`/`503`/`504`. Do **not** map `400 Bad Request` to the maintenance page, as `400` indicates an invalid client request or `Host` header rather than a service restart. Keep Nginx's default `proxy_intercept_errors off;` so real application/API errors from Django pass through untouched.
    - **Why `=503` and `always`?** Returning HTTP `503 Service Unavailable` with `Retry-After` and `Cache-Control: no-store` prevents browsers, CDNs, and search engines from caching the upgrade page as `200 OK`. In Nginx, `add_header` requires the `always` parameter to apply to `503` responses.
    - **Apply & test:** Run `sudo nginx -t && sudo systemctl reload nginx`. You can verify the maintenance page by temporarily stopping the containers with `./stop.sh` and visiting your domain, then starting them again with `./start.sh` to watch the page auto-refresh.

!!! info "AI Agent & Remote MCP Server Setup"
    If you wish to expose the optional Remote MCP Server for AI agents (Claude, Codex, Antigravity), see the full Nginx configuration in the [Remote MCP Server Configuration](mcp-server.md) guide.

!!! tip "Bot & Vulnerability Scanner Protection (Fail2ban)"
    Public-facing web instances are frequently scanned by automated bots probing for `.env` files, PHP scripts, and sensitive paths. We strongly recommend setting up **Fail2ban** on your reverse proxy host to automatically ban scanner IPs. See the [Bot & Scanner Protection (Fail2ban)](fail2ban.md) guide.

### Final Step

Finally, update `SITE_DOMAIN` in `app.env` and restart the Coneshare service.
