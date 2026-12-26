# Hardened Nginx SPA & Next.js Blueprints

Battle-tested production Nginx configurations engineered for React/Vite SPAs and Next.js reverse-proxy deployments with Let's Encrypt SSL, strict security headers, artifact blocking, and smart asset caching.

## Included Configurations

- **`configs/spa-production.conf`** — React/Vite SPA setup featuring:
  - `try_files $uri $uri/ /index.html` client-side routing fallback
  - Immutable 1-year caching for hashed `/assets/` paired with ETag `must-revalidate` on `/images/` so brand refreshes never stick on stale CDN/browser cache
  - Immediate `404` blocking for `/.env`, `/.git`, `.sql`, `.bak`, `.php`, and dotfiles (preserving `/.well-known/acme-challenge/` for automated Certbot renewal)
- **`configs/nextjs-reverse-proxy.conf`** — Node / Next.js reverse proxy with WebSocket support, isolated `auth_limit` (`6r/m`) vs `api_limit` (`60r/m`) rate limiting, and hardened TLS headers.

## Automated Certbot Provisioning

```bash
apt-get install -y certbot python3-certbot-nginx
certbot --nginx -d example.com -d www.example.com --non-interactive --agree-tos -m you@example.com --redirect
```

---

Maintained by [**Amirhossein Shirmohammadi**](https://amirhosseinshirmohammadi.ir)
