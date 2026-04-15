# Calibre integration

Bindery does not replace Calibre — it feeds it. After Bindery renames and moves a downloaded file into your root folder, it can optionally tell Calibre to add the new book to its library so that Calibre-content-server, calibre-web, or a reader app pulling from Calibre's DB sees it immediately.

There are three modes, set per-install under **Settings → Calibre**:

| Mode          | What Bindery does after import                                                              | When to pick it                                                                 |
|---------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| `off`         | Nothing — the book sits in the Bindery root folder only.                                    | You don't use Calibre. (Default for new installs.)                              |
| `calibredb`   | Shells out to `calibredb add --with-library <path>` on the imported file.                   | `calibredb` is on the Bindery container's `PATH` and the library dir is writable. |
| `drop_folder` | Copies the file into a Calibre-watched folder, then polls `metadata.db` for the new book id.| Calibre runs in a **separate** container / host; Bindery can't exec `calibredb`. |

## `calibredb` mode

### Requirements

- The `calibredb` binary must be reachable in `$PATH` inside the Bindery process. In the distroless container this means mounting a sidecar image or switching to a Calibre-bundled Bindery image (none published; build your own with a multi-stage Dockerfile, or run Bindery on bare metal alongside Calibre).
- The Calibre library directory (the one containing `metadata.db`) must be writable by the Bindery UID (65532 in the default image).

### Settings

| Setting                | Meaning                                                                            |
|------------------------|------------------------------------------------------------------------------------|
| `calibre.mode`         | `calibredb`                                                                        |
| `calibre.library_path` | Path to the Calibre library root (the dir with `metadata.db`)                      |

### Failure behaviour

If `calibredb add` returns non-zero, Bindery logs the failure and **does not** back out the rename. The book is in the Bindery root folder; you can re-run the add manually. This is deliberate — a Calibre glitch should not orphan the download.

## Drop-folder mode

### How it works

1. Bindery copies (not moves — the original stays in its root folder) the imported file into `calibre.drop_folder`.
2. Calibre's "Add books from folder" job (configured in Calibre itself) picks it up and imports it into the library.
3. Bindery polls `metadata.db` for up to `calibre.drop_folder_timeout` seconds waiting for the new book id.
4. On success, Bindery records the Calibre book id on the book row.
5. On timeout, Bindery logs a warning and leaves the book without a Calibre id — you can re-link by triggering another import.

### Settings

| Setting                          | Meaning                                                                 |
|----------------------------------|-------------------------------------------------------------------------|
| `calibre.mode`                   | `drop_folder`                                                           |
| `calibre.library_path`           | Path to the Calibre library root (needed to read `metadata.db`)         |
| `calibre.drop_folder`            | Watched folder Calibre is configured to auto-import from                |
| `calibre.drop_folder_timeout`    | Seconds Bindery waits for Calibre to pick up the file (default 120)     |

### When to use this mode

- Calibre runs in a separate container. Sharing `calibredb` across container boundaries is messy; sharing a folder is trivial.
- You already have a Calibre setup with "Add books from folder" working — Bindery just becomes another producer.
- The Calibre host UID is different from the Bindery UID, so `calibredb` wouldn't be able to write the library directly.

## Library import

If you already have a Calibre library and want Bindery to adopt it (treat existing Calibre books as if they had been downloaded by Bindery), point Bindery at the library via **Settings → Library → Import from Calibre**. Bindery will:

1. Read Calibre's `metadata.db`.
2. For each book, resolve the author + title against Bindery's metadata providers (OpenLibrary / Google Books / Hardcover).
3. Create matching author and book rows, linking to the original file path.
4. Record the Calibre book id so future updates stay in sync.

This is a **one-way** import. Changes to metadata in Calibre after the import are not synced back to Bindery; changes in Bindery are not pushed to Calibre. The relationship is "Bindery knows which books came from Calibre" — nothing more.

## Choosing a mode — quick decision tree

```
Do you run Calibre?
├── no   → mode: off
└── yes
    └── Can Bindery exec calibredb against the library dir?
        ├── yes  → mode: calibredb      (simpler, single step)
        └── no   → mode: drop_folder   (polls metadata.db)
```

## Known limitations

- **No Calibre-server sync** — Bindery talks to the library files on disk, not Calibre's content server HTTP API. Remote Calibre installs need a shared filesystem (NFS, SMB, rclone, etc.).
- **No metadata sync-back** — if you edit cover/title/author in Calibre, Bindery doesn't notice. Re-run the library import to refresh.
- **No format conversion** — Bindery doesn't invoke `ebook-convert`. Whatever format the indexer served is what ends up in both libraries.

## See also

- [Troubleshooting](Troubleshooting) — permission issues when Bindery and Calibre run under different UIDs.
