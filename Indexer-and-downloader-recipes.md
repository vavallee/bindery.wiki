# Indexer and downloader recipes

Bindery speaks the Newznab + Torznab APIs for search, and the SABnzbd, NZBGet, qBittorrent, Transmission, and Deluge APIs for downloads. It does not implement direct clients for specific indexer sites — everything goes through the standard protocols, so anything that exposes a Newznab or Torznab endpoint will work.

## Indexers

### What Bindery needs

| Field           | Where to find it                                                             |
|-----------------|------------------------------------------------------------------------------|
| **URL**         | The base URL of the Newznab/Torznab instance (usually `https://<host>/api`)  |
| **API Key**     | Your per-user API key from the indexer's "My Profile" page                   |
| **Categories**  | Numeric category IDs — typically **7020** (ebook) and **3030** (audiobook)   |
| **Type**        | `newznab` for Usenet, `torznab` for torrents                                 |

### NZBGeek (Newznab)

- **URL**: `https://api.nzbgeek.info`
- **API Key**: `https://nzbgeek.info/my-account/` → API key
- **Categories**: `7020` (ebook)
- NZBGeek doesn't host audiobooks — skip `3030`.

### DrunkenSlug (Newznab)

- **URL**: `https://api.drunkenslug.com`
- **API Key**: user profile page → API key
- **Categories**: `7020` (ebook), `3030` (audiobook if enabled on your account)

### NZB.su (Newznab)

- **URL**: `https://api.nzb.su`
- **API Key**: profile → API
- **Categories**: `7020`, `3030`

### Generic pattern for any Newznab indexer

Every Newznab site exposes a capability document at `${URL}/api?t=caps&apikey=${KEY}`. If that returns XML with categories 7020 and/or 3030, Bindery can use it.

### Prowlarr

Bindery does **not** have a dedicated Prowlarr integration — Prowlarr publishes each indexer as a standalone Newznab/Torznab endpoint, so you wire them into Bindery as Newznab / Torznab indexers.

See [Prowlarr](Prowlarr) for the full walkthrough, including the per-indexer URLs that Prowlarr generates and the API-key format.

### Jackett (torrent indexers)

Jackett works identically to Prowlarr — every indexer gets a Torznab URL:

- **URL**: `http://jackett:9117/api/v2.0/indexers/<tracker-id>/results/torznab/`
- **API Key**: Jackett's global key (top-right of the Jackett UI)
- **Type**: `torznab`
- **Categories**: `7020` (ebook), `3030` (audiobook)

One Bindery indexer per Jackett-managed tracker. This gets repetitive fast; most users switch to Prowlarr for the "one config, all indexers" workflow.

## Download clients

Bindery supports SABnzbd, NZBGet, qBittorrent, Transmission, and Deluge. All five clients expose a **Use SSL** toggle (for HTTPS) and a **URL Base** field (for reverse-proxy subpaths). Both are configured under **Settings → Download Clients → Edit**.

### Reverse-proxy subpaths (URL Base)

If you run a download client behind a reverse-proxy at a subpath (e.g. `https://nas.local/qbit`), set **URL Base** to `/qbit`. Bindery prepends it between `host:port` and the client's API path, so the final URL becomes `https://nas.local:443/qbit/api/v2/...`.

Accepted formats — all of the following resolve to `/qbit`:
- `qbit`
- `/qbit`
- `/qbit/`
- `https://nas.local/qbit` (full URL pasted by mistake — only the path segment is kept)

Leave the field empty if the client is accessed directly at `host:port` with no subpath.

Bindery supports SABnzbd for Usenet and qBittorrent for torrents. Both clients run alongside Bindery in the typical homelab stack.

### SABnzbd

**Settings → Download clients → Add → SABnzbd**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `sabnzbd`  (docker service name) or `http://192.168.1.x:8080`                     |
| Port        | `8080`                                                                            |
| API Key     | SABnzbd → Config → General → API Key                                              |
| Category    | `books` (create it in SABnzbd → Config → Categories and point it at the Bindery download dir) |
| Use SSL     | Off unless you've explicitly put SABnzbd behind TLS                               |

**Important**: the SABnzbd `books` category's `Folder/Path` must be readable **and writable** by Bindery, and must match the "Downloads" path Bindery sees. The typical docker-compose pattern:

```yaml
volumes:
  - ./downloads:/downloads   # mounted in both bindery and sabnzbd
```

Then set the SABnzbd `books` category folder to `/downloads/books` and the Bindery root folder to `/downloads/books` (or wherever you want the renamed files to land).

### qBittorrent

**Settings → Download clients → Add → qBittorrent**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `qbittorrent`  (docker service name) or `http://192.168.1.x:8090`                 |
| Port        | `8090` (qBit's WebUI port — **not** the BitTorrent listener)                      |
| Username    | qBit WebUI user                                                                   |
| Password    | qBit WebUI password                                                               |
| Category    | `books` (qBit → Options → Downloads → "Automatically add…" auto-creates)          |

qBittorrent's category tags are how Bindery distinguishes its downloads from Radarr / Sonarr torrents sharing the same client. Make sure the category name matches exactly on both sides.

### NZBGet

**Settings → Download clients → Add → NZBGet**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `nzbget`  (docker service name) or `http://192.168.1.x:6789`                      |
| Port        | `6789`                                                                            |
| Username    | NZBGet username (default: `nzbget`)                                               |
| Password    | NZBGet password (default: `tegbzn6789`)                                           |
| Category    | `books` (create it in NZBGet → Settings → Categories)                             |
| Use SSL     | Off unless you've configured NZBGet with TLS                                      |

Bindery uses the NZBGet JSON-RPC API at `/jsonrpc`. If NZBGet is behind a reverse proxy at a subpath, set **URL Base** accordingly.

### Transmission

**Settings → Download clients → Add → Transmission**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `transmission`  (docker service name) or `http://192.168.1.x:9091`               |
| Port        | `9091`                                                                            |
| Username    | Transmission RPC username (blank if auth disabled)                                |
| Password    | Transmission RPC password (blank if auth disabled)                                |
| URL Base    | `/transmission` if behind a proxy; empty for direct access                        |
| Category    | Used as the download directory label — Bindery prefixes the download path with this value when reporting completed downloads |

Transmission's RPC endpoint is at `/transmission/rpc` by default. If you run Transmission behind a reverse proxy that strips the `/transmission` prefix, set **URL Base** to match your proxy configuration.

### Deluge

**Settings → Download clients → Add → Deluge**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `deluge`  (docker service name) or `http://192.168.1.x:8112`                      |
| Port        | `8112` (Deluge Web UI port)                                                       |
| Password    | Deluge Web UI password                                                            |
| Label       | `books` (optional — requires the **Label** plugin enabled in Deluge)              |

Deluge's Web UI uses a single password with no username, so Bindery does not ask for one. If you set a Label, make sure the Label plugin is enabled under Deluge → Preferences → Plugins, otherwise the label is silently ignored.

### rTorrent / ruTorrent

**Settings → Download clients → Add → rTorrent**.

rTorrent speaks XML-RPC over two transports, and the **URL Base** field is what picks between them.

**HTTP(S)** — the usual case, and how ruTorrent, Flood and every seedbox panel already expose rTorrent:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host / Port | The web server in front of rTorrent, often the same one serving ruTorrent          |
| URL Base    | The **full RPC path**, not a prefix. Usually `/RPC2`; many ruTorrent installs use `/plugins/rpc/rpc.php`. Blank means `/RPC2` |
| Username    | HTTP basic auth on that endpoint, if your proxy requires it                        |
| Password    | Same                                                                              |
| Label       | Written to `d.custom1`, the label ruTorrent shows in its sidebar. Nothing needs to exist up front; rTorrent applies it itself |

If **Test** says "does not look like an rTorrent XML-RPC endpoint", URL Base is pointing at the web UI rather than the RPC handler.

**SCGI** — rTorrent's own listener, for a plain rTorrent with no web server in front of it. Put one of these in URL Base:

| URL Base                            | Talks to                                                            |
|-------------------------------------|---------------------------------------------------------------------|
| `scgi://`                           | The `scgi_port` on the Host and Port you configured above            |
| `scgi://127.0.0.1:5000`             | That explicit address, ignoring Host/Port                            |
| `scgi:///var/run/rtorrent/rpc.sock` | That `scgi_local` unix socket — bind-mount it into the Bindery container |

Host and Port are still required by the form even for the two spellings that ignore them. Put anything valid there and the socket path in URL Base.

> **SCGI has no authentication and no TLS.** That is the protocol, not a Bindery limitation. Username, password and Use SSL are ignored on this transport, and the client form tells you so once you type an `scgi://` URL Base. Keep the listener on loopback or a unix socket — anything that can reach it can run arbitrary rTorrent commands.

Two limits come from the protocol rather than from Bindery:

- **Per-indexer seed ratios are ignored.** rTorrent has no per-torrent ratio limit over XML-RPC. Configure a ratio group in `.rtorrent.rc` instead.
- **Removing a download with its data** deletes the files from Bindery's side, because rTorrent's `d.erase` deliberately leaves the payload on disk. That needs a path remap that resolves, and Bindery refuses to delete anything reached through a symlink or resolving to a mount root. If it cannot see the files it removes the torrent, leaves the data, and says why in the log.

Seedbox installs almost always need a path remap. The **Test** button names the exact path it could not read.

### Pattern for path remapping

Bindery, SABnzbd, qBittorrent and rTorrent frequently run in separate containers with different mount paths. The typical problem: SABnzbd reports the download at `/data/complete/books/Dune/` but Bindery sees the same file at `/downloads/books/Dune/`.

Bindery handles this with the **Remote Path Mappings** field on each download client:

| Field              | Example                                                      |
|--------------------|--------------------------------------------------------------|
| Remote Path        | `/data/complete`  (what the download client reports)         |
| Local Path         | `/downloads`      (what Bindery sees on its own filesystem)  |

Add one mapping per differing prefix. The same pattern you're used to from Sonarr/Radarr.

## SSRF guardrails

Indexer and download-client URLs are validated with the **LAN policy** (`internal/httpsec.PolicyLAN`) — RFC1918 is allowed by default, because homelab is the default deployment shape. Loopback, link-local, and cloud-metadata endpoints are still blocked.

If you need to reach loopback (e.g. SABnzbd bound to `127.0.0.1` on the same host as Bindery), run both on the same host's network namespace (`network_mode: host` in Docker, or `hostNetwork: true` in Kubernetes) so that Bindery's "local" and SABnzbd's "local" are the same interface.

See [Security](Security) for the full SSRF policy matrix.

## Diagnosing indexer health

**Settings → Indexers → Test** on each indexer row hits the Newznab `caps` endpoint and reports capabilities. Typical failures and fixes:

| Symptom                                | Likely cause                                                 | Fix                                                           |
|----------------------------------------|--------------------------------------------------------------|---------------------------------------------------------------|
| `401 Unauthorized` on test             | API key wrong or disabled                                    | Regenerate on the indexer site, paste into Bindery            |
| `404` on test                          | URL has trailing `/api/` doubled, or path is wrong           | Drop the trailing `/api`; Bindery appends it                  |
| `category not supported`               | Indexer doesn't publish `7020`/`3030`                        | Check the `caps` XML; remove the unsupported category         |
| `url not allowed: points to metadata endpoint` | You pasted `169.254.169.254` or `metadata.google.internal` by accident | Use the real indexer URL                                      |
| `connection refused`                   | Indexer container isn't up, or the docker network is wrong   | `docker compose ps`; check `docker network inspect`           |

## See also

- [Prowlarr](Prowlarr) — Prowlarr-specific wiring.
- [Troubleshooting](Troubleshooting) — permission and path-remapping failures at import time.
- [Security](Security) — SSRF policy matrix.
