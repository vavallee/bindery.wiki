# Bindery Wiki

Operational docs, recipes, and guides for [Bindery](https://github.com/vavallee/bindery) — the automated book download manager for Usenet and torrents.

For installation and configuration reference, see [docs/DEPLOYMENT.md](https://github.com/vavallee/bindery/blob/main/docs/DEPLOYMENT.md) in the main repo.

---

## Getting started

| | |
|---|---|
| **[Quickstart](Quickstart)** | First author to first grabbed book in 10 minutes |
| **[Migrating from Readarr](Migrating-from-Readarr)** | Import your Readarr database — what carries over, what doesn't, and what to do after |

## Setup guides

| | |
|---|---|
| **[Indexer and downloader recipes](Indexer-and-downloader-recipes)** | NZBGeek, DrunkenSlug, Prowlarr, Jackett, SABnzbd, NZBGet, qBittorrent, Transmission, Deluge, rTorrent / ruTorrent — connection tips and category IDs |
| **[Prowlarr](Prowlarr)** | Sync every Prowlarr indexer automatically, or add single endpoints as Newznab / Torznab |
| **[Reverse proxy and SSO](Reverse-proxy-and-SSO)** | Traefik, Caddy, Nginx — with optional Authelia / Authentik authentication |
| **[Calibre integration](Calibre-integration)** | Post-import sync via `calibredb`, drop-folder mode, and library import |
| **[OPDS](OPDS)** | Browse and download your library from KOReader, Moon+ Reader, or any OPDS app |

## How-to guides

Step-by-step walkthroughs for common tasks.

**Authentication — proxy auth (v1.0.0)**

| | |
|---|---|
| **[Set up Authelia forward-auth](Howto-Authelia-proxy-auth)** | Connect Authelia's forward-auth middleware so users sign in via Authelia and land in Bindery without a second login prompt |
| **[Set up Authentik forward-auth](Howto-Authentik-proxy-auth)** | Connect Authentik's embedded outpost so users sign in via Authentik and land in Bindery automatically |
| **[Troubleshoot a stuck proxy login](Howto-Troubleshoot-proxy-login)** | Systematic step-by-step diagnosis for `401`, redirect loops, missing headers, and OPDS/script breakage |

**Authentication — OIDC (v1.0.0)**

| | |
|---|---|
| **[Set up Google Sign-In](Howto-Google-OIDC)** | Register a Google OAuth 2.0 client and add it as a Bindery OIDC provider |
| **[Set up GitHub OAuth](Howto-GitHub-OIDC)** | Wire GitHub → Dex → Bindery for GitHub-authenticated logins with stable user identity |
| **[Set up Authelia as OIDC provider](Howto-Authelia-OIDC)** | Use Authelia's native OIDC endpoint (vs Phase 1 forward-auth); includes group-based role mapping |
| **[Set up Authentik](Howto-Authentik-OIDC)** | Create an Authentik OAuth2/OIDC provider + application, navigate the per-app issuer URL gotcha, wire group claims |
| **[Set up Keycloak](Howto-Keycloak-OIDC)** | Create a confidential Keycloak client, configure group mapper, connect to Bindery |
| **[Rotate OIDC client secrets](Howto-Rotate-OIDC-secrets)** | Safely rotate secrets at the IdP and update Bindery without disrupting existing sessions |
| **[Recover from broken OIDC config](Howto-Recover-broken-OIDC)** | Regain access, diagnose the failure, fix or remove the broken provider |

**Multi-user — v1.0.0**

| | |
|---|---|
| **[Migrate to multi-user mode](Howto-Migrate-to-multi-user)** | Backup, dry-run, and upgrade steps for migration 025, a one-way door on SQLite |
| **[Add a second user](Howto-Add-a-second-user)** | Create local, OIDC, and proxy-auth users; manage roles; delete users safely |
| **[Recover admin access](Howto-Recover-admin-access)** | Regain admin when the last admin account is locked out, deleted, or forgotten |
| **[Use CSRF tokens in scripts](Howto-CSRF-tokens)** | Add the CSRF preflight to session-cookie scripts, or migrate to API-key auth |

## Reference

| | |
|---|---|
| **[Troubleshooting](Troubleshooting)** | Permission denied, path remapping, import failures, missing books |
| **[Quality profiles](Quality-profiles)** | Format preference order (EPUB / MOBI / AZW3 / PDF) and cutoff rules |
| **[Delay profiles](Delay-profiles)** | Hold off grabbing for N minutes to let better releases appear |
| **[Custom formats](Custom-formats)** | Release title rules for RETAIL and edition tags (stored, not yet applied to ranking) |
| **[Naming tokens](Naming-Tokens)** | Template tokens (`{Author}`, `{Title}`, `{ASIN}`, `{ext}`, …) and sanitisation rules |
| **[Notifications](Notifications)** | Send grab/import/failure events to ntfy, Slack, Discord, Home Assistant |

## Contributing

| | |
|---|---|
| **[Contributing — onboarding & FAQ](Contributing)** | Dev setup, where to start, why a CI check is red, migrations, changelog fragments, and scope questions |
