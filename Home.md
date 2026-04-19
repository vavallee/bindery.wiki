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
| **[Indexer and downloader recipes](Indexer-and-downloader-recipes)** | NZBGeek, DrunkenSlug, Prowlarr, Jackett, SABnzbd, NZBGet, qBittorrent, Transmission, Deluge — connection tips and category IDs |
| **[Prowlarr](Prowlarr)** | Wire Prowlarr-managed indexers into Bindery via Newznab / Torznab — no dedicated Prowlarr type needed |
| **[Reverse proxy and SSO](Reverse-proxy-and-SSO)** | Traefik, Caddy, Nginx — with optional Authelia / Authentik authentication |
| **[Calibre integration](Calibre-integration)** | Post-import sync via `calibredb`, drop-folder mode, and library import |
| **[OPDS](OPDS)** | Browse and download your library from KOReader, Moon+ Reader, or any OPDS app |

## Reference

| | |
|---|---|
| **[Troubleshooting](Troubleshooting)** | Permission denied, path remapping, import failures, missing books |
| **[Quality profiles](Quality-profiles)** | Format preference order (EPUB / MOBI / AZW3 / PDF) and cutoff rules |
| **[Delay profiles](Delay-profiles)** | Hold off grabbing for N hours to let better releases appear |
| **[Custom formats](Custom-formats)** | Regex-based scoring for RETAIL, freeleech, edition tags |
| **[Naming tokens](Naming-Tokens)** | Template tokens (`{Author}`, `{Title}`, `{ASIN}`, `{ext}`, …) and sanitisation rules |
| **[Notifications](Notifications)** | Send grab/import/failure events to ntfy, Slack, Discord, Home Assistant |
