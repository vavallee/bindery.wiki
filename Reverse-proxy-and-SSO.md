# Reverse proxy and SSO

Bindery is a plain HTTP service on a single port. Put it behind Traefik / Caddy / Nginx to add TLS, and optionally behind Authelia / Authentik to replace the built-in login form with SSO.

## What Bindery needs from the proxy

Bindery inspects these headers at runtime:

| Header                 | Used for                                                                       |
|------------------------|--------------------------------------------------------------------------------|
| `X-Forwarded-Proto`    | Auto-flip session cookies to `Secure` and emit `Strict-Transport-Security`     |
| `X-Forwarded-For`      | Per-IP login rate limiter; local-IP auth bypass                                |
| `X-Real-IP`, `True-Client-IP` | Since v1.53.2, used for the client address when a trusted proxy sends no `X-Forwarded-For` |
| `Host`                 | Host name check in `local-only` and `disabled` mode (`BINDERY_ALLOWED_HOSTS`)  |

Bindery only believes `X-Forwarded-*` from a peer listed in `BINDERY_TRUSTED_PROXY` and strips them from anyone else, so set it to your proxy's IP or CIDR. If you terminate TLS but don't forward `X-Forwarded-Proto`, set `BINDERY_COOKIE_SECURE=always` so the cookie doesn't travel in the clear.

## Recipes

### Traefik (v2 / v3, Docker labels)

```yaml
services:
  bindery:
    image: ghcr.io/vavallee/bindery:latest
    labels:
      - traefik.enable=true
      - traefik.http.routers.bindery.rule=Host(`bindery.example.com`)
      - traefik.http.routers.bindery.entrypoints=websecure
      - traefik.http.routers.bindery.tls.certresolver=le
      - traefik.http.services.bindery.loadbalancer.server.port=8787
```

Traefik sets `X-Forwarded-Proto` and `X-Forwarded-For` by default — no extra config.

### Caddy (Caddyfile)

```caddy
bindery.example.com {
    reverse_proxy bindery:8787
}
```

Caddy auto-provisions certs via Let's Encrypt and forwards the right headers by default.

### Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name bindery.example.com;

    ssl_certificate     /etc/letsencrypt/live/bindery.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bindery.example.com/privkey.pem;

    location / {
        proxy_pass http://bindery:8787;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # OPDS clients and streaming downloads benefit from a generous read timeout.
        proxy_read_timeout 300s;
        proxy_request_buffering off;
    }
}
```

## CSP and `<iframe>`

By default Bindery emits `Content-Security-Policy: … frame-ancestors 'none'` and `X-Frame-Options: DENY`, so it refuses to be embedded in an iframe. To embed it in a dashboard such as Organizr, set `BINDERY_FRAME_ANCESTORS` to the dashboard's origin. Otherwise, **link out to Bindery rather than embed it**. Opening Bindery in a new tab is one line of Homarr config; trying to loosen the CSP to allow the embed is a whole-class security downgrade.

## SSO: Authelia / Authentik (ForwardAuth)

Bindery v1.0.0+ supports a first-class `proxy` auth mode that trusts an upstream identity header and auto-provisions Bindery users from the IdP, no separate Bindery password needed. See [docs/auth-proxy.md](../blob/main/docs/auth-proxy.md) for full setup instructions and security requirements.

**Short version:**
1. Set `BINDERY_TRUSTED_PROXY` to your proxy's IP/CIDR.
2. Set `BINDERY_PROXY_AUTH_HEADER` to match your proxy's identity header (`Remote-User` for Authelia, `X-Authentik-Username` for Authentik).
3. Set auth mode to `proxy` with `PUT /api/v1/auth/mode {"mode":"proxy"}` (the Settings select has no Proxy option).

The login page hides the password form and shows "Sign in via your SSO provider" in proxy mode.

**If you're on v0.22.x or earlier** and cannot use proxy mode yet, the previous pattern still works:

- **Proxy** — Authelia/Authentik in front, doing the heavy lifting.
- **Bindery**: flip `auth.mode` to `disabled` from Settings → General → Security, or via `PUT /api/v1/auth/mode {"mode":"disabled"}`. Since the network path is already authenticated by the proxy, Bindery's login form is redundant.
- **API access from scripts** — still works via `X-Api-Key` even in `disabled` mode.

### Traefik + Authelia example

```yaml
labels:
  - traefik.enable=true
  - traefik.http.routers.bindery.rule=Host(`bindery.example.com`)
  - traefik.http.routers.bindery.middlewares=authelia@docker
  - traefik.http.services.bindery.loadbalancer.server.port=8787
```

Then in the Authelia access-control rules:

```yaml
access_control:
  rules:
    - domain: bindery.example.com
      policy: two_factor
      subject: group:books
```

### Caddy + Authelia example

```caddy
bindery.example.com {
    forward_auth authelia:9091 {
        uri /api/verify?rd=https://auth.example.com
        copy_headers Remote-User Remote-Groups Remote-Name Remote-Email
    }
    reverse_proxy bindery:8787
}
```

## Skipping SSO for API-only clients

OPDS clients (KOReader, Moon+ Reader) and automation scripts can't do browser-based SSO. Two options:

1. **Exempt `/opds/*` and `/api/*` from ForwardAuth** in the proxy, and rely on Bindery's own API-key / Basic auth. This is usually the right answer.
2. **Authelia "bypass" rule** scoped to the OPDS subpath and your homelab IP range:

   ```yaml
   access_control:
     rules:
       - domain: bindery.example.com
         resources: ['^/opds(/.*)?$', '^/api/v1/(.*)$']
         policy: bypass
         networks: [internal]
   ```

Bindery still enforces its own auth on those routes, so the effective posture is "local network bypasses Authelia but still needs a Bindery API key / session".

## See also

- [OPDS](OPDS) — reader-app setup details.
- [Security](Security) — full header + cookie story.
