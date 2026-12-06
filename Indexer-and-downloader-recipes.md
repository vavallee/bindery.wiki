# Indexer and downloader recipes

Bindery speaks the Newznab + Torznab APIs for search, and the SABnzbd, NZBGet, qBittorrent, Transmission, Deluge and rTorrent APIs for downloads. It does not implement direct clients for specific indexer sites: everything goes through the standard protocols, so anything that exposes a Newznab or Torznab endpoint will work.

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

Bindery can sync every Prowlarr indexer automatically: add your Prowlarr instance under **Settings → Indexers → Prowlarr**. You can still add a single Prowlarr endpoint as a plain Newznab or Torznab indexer.

See [Prowlarr](Prowlarr) for the full walkthrough, including the per-indexer URLs that Prowlarr generates and the API-key format.

### Jackett (torrent indexers)

Jackett works identically to Prowlarr — every indexer gets a Torznab URL:

- **URL**: `http://jackett:9117/api/v2.0/indexers/<tracker-id>/results/torznab/`
- **API Key**: Jackett's global key (top-right of the Jackett UI)
- **Type**: `torznab`
- **Categories**: `7020` (ebook), `3030` (audiobook)

One Bindery indexer per Jackett-managed tracker. This gets repetitive fast; most users switch to Prowlarr for the "one config, all indexers" workflow.

## Download clients

Bindery supports SABnzbd, NZBGet, qBittorrent, Transmission, Deluge and rTorrent, plus slskd for Soulseek since v1.53.0 (opt in, see [docs/DEPLOYMENT.md](https://github.com/vavallee/bindery/blob/main/docs/DEPLOYMENT.md)). The six Usenet and torrent clients expose a **Use SSL** toggle (for HTTPS) and a **URL Base** field (for reverse-proxy subpaths). Both are configured under **Settings → Download Clients → Edit**.

### Reverse-proxy subpaths (URL Base)

If you run a download client behind a reverse-proxy at a subpath (e.g. `https://nas.local/qbit`), set **URL Base** to `/qbit`. Bindery prepends it between `host:port` and the client's API path, so the final URL becomes `https://nas.local:443/qbit/api/v2/...`.

Accepted formats — all of the following resolve to `/qbit`:
- `qbit`
- `/qbit`
- `/qbit/`
- `https://nas.local/qbit` (full URL pasted by mistake — only the path segment is kept)

Leave the field empty if the client is accessed directly at `host:port` with no subpath.

The **Host** field takes a host name or IP only. Put the port in **Port**; a Host such as `192.168.1.x:8080` is rejected.

### SABnzbd

**Settings → Download clients → Add → SABnzbd**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `sabnzbd`  (docker service name) or `192.168.1.x`                                 |
| Port        | `8080`                                                                            |
| API Key     | SABnzbd → Config → General → API Key                                              |
| Category    | `books` (create it in SABnzbd → Config → Categories and point it at the Bindery download dir) |
| Use SSL     | Off unless you've explicitly put SABnzbd behind TLS                               |

**Important**: the SABnzbd `books` category's `Folder/Path` must be readable **and writable** by Bindery, and must match the "Downloads" path Bindery sees. The typical docker-compose pattern:

```yaml
volumes:
  - ./downloads:/downloads   # mounted in both bindery and sabnzbd
```

Then set the SABnzbd `books` category folder to `/downloads/books` and the Bindery root folder to where you want the renamed files to land, such as `/books`, outside the download folder.

### qBittorrent

**Settings → Download clients → Add → qBittorrent**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `qbittorrent`  (docker service name) or `192.168.1.x`                             |
| Port        | `8090` (qBit's WebUI port — **not** the BitTorrent listener)                      |
| Username    | qBit WebUI user                                                                   |
| Password    | qBit WebUI password                                                               |
| Category    | `books` (qBit → Options → Downloads → "Automatically add…" auto-creates)          |

qBittorrent's category tags are how Bindery distinguishes its downloads from Radarr / Sonarr torrents sharing the same client. Make sure the category name matches exactly on both sides.

If qBittorrent sits behind a reverse proxy that asks for HTTP basic auth first (common on seedboxes), expand **Proxy login (optional)** on the client form and fill in the proxy username and password. They are sent on every request to the scheme and host you configured, separately from the qBittorrent login.

### NZBGet

**Settings → Download clients → Add → NZBGet**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `nzbget`  (docker service name) or `192.168.1.x`                                  |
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
| Host        | `transmission`  (docker service name) or `192.168.1.x`                           |
| Port        | `9091`                                                                            |
| Username    | Transmission RPC username (blank if auth disabled)                                |
| Password    | Transmission RPC password (blank if auth disabled)                                |
| URL Base    | Only a reverse proxy prefix in front of Transmission (e.g. `/seedbox`); empty for direct access |
| Download Directory | Optional absolute path, e.g. `/downloads/books`. Sent as the download directory of each grab and used to pick out Bindery's torrents. Leave blank for Transmission's default folder |

Bindery always appends `/transmission/rpc` to Host, Port and URL Base, so do not put `/transmission` in URL Base. The audiobook directory works the same way for audiobook grabs when it is an absolute path; otherwise audiobooks go to the ebook directory.

### Deluge

**Settings → Download clients → Add → Deluge**:

| Field       | Value                                                                             |
|-------------|-----------------------------------------------------------------------------------|
| Host        | `deluge`  (docker service name) or `192.168.1.x`                                  |
| Port        | `8112` (Deluge Web UI port)                                                       |
| Password    | Deluge Web UI password                                                            |
| Label       | `books` (optional — requires the **Label** plugin enabled in Deluge)              |

Deluge's Web UI uses a single password with no username, so Bindery does not ask for one. If you set a Label, it must already exist in Deluge and the Label plugin must be enabled under Deluge → Preferences → Plugins. If the label cannot be applied the torrent is still added and Bindery logs a warning.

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

Bindery handles this with the **Download client path remap** field on each download client: the client's path, a colon, then Bindery's, for example `/data/complete:/downloads`. Separate several pairs with commas. `BINDERY_DOWNLOAD_PATH_REMAP` takes the same syntax for every client at once, and **Diagnose** on the client checks the mapping end to end.

## SSRF guardrails

Indexer, Prowlarr and download client URLs you type in are validated with the **service policy** (`internal/httpsec.PolicyService`): RFC1918 and loopback are allowed, because homelab is the default deployment shape. Link-local (unless `BINDERY_ALLOW_LINK_LOCAL_SERVICES=1`) and cloud-metadata endpoints are blocked.

Inside a container, `127.0.0.1` is the container itself. To reach a client bound to the host's loopback, use host networking (`network_mode: host` in Docker, or `hostNetwork: true` in Kubernetes) or the service name.

See [Security](Security) for the full SSRF policy matrix.

## Diagnosing indexer health

**Settings → Indexers → Test** on each indexer row hits the Newznab `caps` endpoint and reports capabilities. Typical failures and fixes:

| Symptom                                | Likely cause                                                 | Fix                                                           |
|----------------------------------------|--------------------------------------------------------------|---------------------------------------------------------------|
| `401 Unauthorized` on test             | API key wrong or disabled                                    | Regenerate on the indexer site, paste into Bindery            |
| `404` on test                          | The path is wrong                                            | Bindery adds `/api` when it is missing, so a URL with or without it works; check the rest of the path |
| `category not supported`               | Indexer doesn't publish `7020`/`3030`                        | Check the `caps` XML; remove the unsupported category         |
| `url not allowed: points to cloud metadata endpoint` | You pasted `169.254.169.254` or `metadata.google.internal` by accident | Use the real indexer URL                                      |
| `connection refused`                   | Indexer container isn't up, or the docker network is wrong   | `docker compose ps`; check `docker network inspect`           |

## See also

- [Prowlarr](Prowlarr) — Prowlarr-specific wiring.
- [Troubleshooting](Troubleshooting) — permission and path-remapping failures at import time.
- [Security](Security) — SSRF policy matrix.
