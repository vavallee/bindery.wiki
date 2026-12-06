# Calibre integration

Bindery does not replace Calibre — it feeds it. After Bindery renames and moves a downloaded file into your root folder, it can optionally tell Calibre to add the new book to its library so that Calibre Content Server, Calibre-Web, or a reader app pulling from Calibre's DB sees it immediately.

There are three modes, set per-install under **Settings → Calibre**:

| Mode          | What Bindery does after import                                                              | When to pick it                                                                 |
|---------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| `off`         | Nothing — the book sits in the Bindery root folder only.                                    | You don't use Calibre. (Default for new installs.)                              |
| `calibredb`   | Shells out to `calibredb add --with-library <path>` on the imported file.                   | `calibredb` is on the Bindery container's `PATH` and the library dir is writable. |
| `plugin`      | POSTs the book path to the [Bindery Bridge plugin](https://github.com/vavallee/bindery-plugins) running inside a Calibre container. | Calibre runs in a **separate pod/container** with no shared binary. |

---

## `calibredb` mode

### Requirements

- The `calibredb` binary must be reachable inside the Bindery process, on `$PATH` or at the **Binary path** setting. In the distroless container this means mounting a sidecar image or switching to a Calibre-bundled Bindery image (none published; build your own with a multi-stage Dockerfile, or run Bindery on bare metal alongside Calibre).
- The Calibre library directory (the one containing `metadata.db`) must be writable by the Bindery UID (65532 in the default image).

### Settings

| Setting                | Meaning                                                                            |
|------------------------|------------------------------------------------------------------------------------|
| `calibre.mode`         | `calibredb`                                                                        |
| `calibre.library_path` | Path to the Calibre library root (the dir with `metadata.db`)                      |
| `calibre.binary_path`  | Optional path to `calibredb`. Blank looks it up on `PATH`                          |

### Failure behaviour

If `calibredb add` returns non-zero, Bindery logs the failure and **does not** back out the rename. The book is in the Bindery root folder; you can re-run the add manually.

---

## Plugin mode (cross-container / Kubernetes)

The `plugin` mode is the recommended approach for Kubernetes deployments where Bindery and Calibre run in separate pods with no shared binary or sidecar.

```
┌────────────────┐   POST /v1/books   ┌──────────────────────────────┐
│    Bindery     │ ─────────────────► │  Calibre + Bindery Bridge    │
│  (Go process)  │                    │  plugin (HTTP on :8099)       │
└────────────────┘                    └──────────────────────────────┘
        │                                        │
        │  shared NFS / PVC                      │ db.new_api.add_books()
        ▼                                        ▼
   /media/BOOKS/                         Calibre metadata.db
```

In push mode Calibre must see the library, at the same path or through **Push path remap**. Pull mode (Bridge 0.8.0 or later) needs no shared volume: the plugin downloads books from Bindery. Bindery moves the file first, then tells Calibre where it landed via HTTP. A Calibre failure cannot orphan a downloaded book.

### Step 1 — Install the Bindery Bridge plugin

#### Option A: manual (desktop Calibre)

1. Download `calibre-bridge-vX.Y.Z.zip` from [bindery-plugins releases](https://github.com/vavallee/bindery-plugins/releases).
2. In Calibre: **Preferences → Plugins → Load plugin from file** → select the `.zip`.
3. Restart Calibre.

#### Option B: kubectl exec (container / PVC)

The Calibre GUI file picker only sees paths inside the container — you can't browse to a zip on your laptop. Install directly into the running pod instead:

```bash
# Download into the container
kubectl exec -n <namespace> deployment/<calibre-deployment> -- \
  wget -q -O /tmp/calibre-bridge.zip \
  https://github.com/vavallee/bindery-plugins/releases/download/v-calibre-bridge-X.Y.Z/calibre-bridge-vX.Y.Z.zip

# Install (calibre-customize is part of the linuxserver/calibre image)
kubectl exec -n <namespace> deployment/<calibre-deployment> -- \
  calibre-customize -a /tmp/calibre-bridge.zip

# Restart the pod to activate
kubectl rollout restart deployment/<calibre-deployment> -n <namespace>
```

After restart the plugin HTTP server starts automatically.

#### Option C: Kubernetes init-container (GitOps)

The `charts/calibre-plugin-installer` Helm chart in [bindery-plugins](https://github.com/vavallee/bindery-plugins) injects an init-container that downloads and installs the plugin before Calibre starts. See [`docs/installation.md`](https://github.com/vavallee/bindery-plugins/blob/main/docs/installation.md) in that repo for full setup.

### Step 2 — Configure the plugin

Open **Calibre → Preferences → Plugins → User plugins → Bindery Bridge → Customize**:

| Setting | Recommended value | Notes |
|---------|-------------------|-------|
| **Listen port** | `8099` | Any free port works |
| **Bind host** | `0.0.0.0` | Required for cross-pod access; `127.0.0.1` only works on bare-metal |
| **API key** | (generate one) | Run `openssl rand -hex 32` and paste the same value here and in Bindery |

After saving, the dialog restarts the HTTP server in-place — no Calibre restart needed.

Verify the plugin is listening:

```bash
kubectl exec -n <namespace> deployment/<calibre-deployment> -- \
  ss -tlnp | grep 8099
# Expected: LISTEN 0 5 0.0.0.0:8099
```

### Step 3 — Expose port 8099 in Kubernetes

```yaml
# Add to your Calibre Service spec.ports
- name: plugin
  port: 8099
  targetPort: 8099
  protocol: TCP
```

### Step 4 — Configure Bindery

In Bindery: **Settings → Calibre**:

| Field | Value |
|-------|-------|
| **Mode** | `plugin` |
| **Library path** | Path to the Calibre library root inside Bindery's container (e.g. `/media/BOOKS`) |
| **Plugin URL** | `http://calibre.<namespace>.svc.cluster.local:8099` |
| **Plugin API key** | The key you set in Step 2, pasted here |

Since v1.54.0, Plugin URL, API key and Push path remap share one **Save** button. Saving a new URL removes the stored key, so enter the key again.

Click **Test connection** — it calls `GET /v1/health` and returns the plugin version and Calibre version on success.

### Plugin mode failure behaviour

| Scenario | Bindery behaviour |
|----------|------------------|
| Plugin returns `201` | Calibre book id stored on the Bindery book row |
| Plugin returns `409` (duplicate) | Existing Calibre id recorded; no error |
| Plugin returns `503` (library swap) | Retried with backoff for about 30 s; failure logged if still 503 |
| Plugin unreachable / timeout | Import is **not** rolled back: the book is in the library. Failure logged. The book waits in the delivery queue and goes out once Calibre answers; use **Retry failed** for errored deliveries |

See [docs/Calibre-Integration-Wiki.md](https://github.com/vavallee/bindery/blob/main/docs/Calibre-Integration-Wiki.md) for the complete plugin setup reference.

---

## Library import

If you already have a Calibre library and want Bindery to adopt it, set **Library path** under **Settings → Calibre**, switch on **Library import**, then click **Import library**. Bindery will:

1. Read Calibre's `metadata.db`.
2. Match each author and book against what is already in Bindery, using Calibre's own metadata.
3. Create the missing author, book and edition rows, linking to the original file path.
4. Record the Calibre book id so future updates stay in sync.

This is a **one-way** import. Changes to metadata in Calibre after the import are not synced back to Bindery.

---

## Calibre-Web-Automated (CWA) ingest

If you run [Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated), Bindery can drop a copy of each imported ebook into CWA's watch folder so CWA ingests it automatically.

Set the ingest folder under **Settings → Calibre → Calibre-Web-Automated (CWA)**, in the **Ingest folder path** field. CWA's docs use `/cwa-book-ingest` — mount the **same** path into both the Bindery and CWA containers.

What Bindery does:

- On every successful **ebook** import, it **copies** the file into the ingest folder (audiobooks are not handled — CWA is ebook-only). Bindery keeps its own copy in its library; the ingest copy is what CWA consumes (CWA deletes it after processing).
- Leave the field blank to disable.

### Avoiding duplicate book rows

If CWA, Calibre, or Audiobookshelf also write into a library that Bindery scans, you can end up with **duplicate book rows**: one from Bindery's own import and one the external tool created, both later picked up by Bindery's scanner.

Current workaround:

1. Set **Import Mode** to **External** under **Settings → File Naming**. In External mode Bindery grabs the download but does **not** place the file — your external tool (CWA/Calibre/ABS) files it, and Bindery reconciles it on the next library scan instead of creating its own copy.
2. Point the ingest destination at the **CWA watch folder**, not Bindery's own scan root, so the imported file lands where the external tool manages it rather than where Bindery re-scans it.

> [!NOTE]
> The canonical dedup key ([#940](https://github.com/vavallee/bindery/issues/940)) and the post-import drop folder ([#941](https://github.com/vavallee/bindery/issues/941)) shipped in v1.17.0.

---

## Choosing a mode — quick decision tree

```
Do you run Calibre?
├── no   → mode: off
└── yes
    └── Can Bindery exec calibredb against the library dir?
        ├── yes  → mode: calibredb   (simpler, single step)
        └── no   → mode: plugin      (HTTP bridge, cross-container)
```

---

## Known limitations

- **No metadata sync-back** — if you edit cover/title/author in Calibre, Bindery doesn't notice. Re-run the library import to refresh.
- **No format conversion** — Bindery doesn't invoke `ebook-convert`. Whatever format the indexer served is what ends up in both libraries.
- **Shared volume for push mode**: in push mode the path Bindery POSTs must resolve inside the Calibre container (directly or through Push path remap). Pull mode needs no shared volume.

## See also

- [docs/Calibre-Integration-Wiki.md](https://github.com/vavallee/bindery/blob/main/docs/Calibre-Integration-Wiki.md): full plugin reference
- [bindery-plugins repo](https://github.com/vavallee/bindery-plugins) — plugin source, releases, and protocol docs
- [Troubleshooting](Troubleshooting) — permission issues when Bindery and Calibre run under different UIDs
