# Troubleshooting

Common problems and how to fix them.

---

## Diagnosing problems with the log viewer

Before diving into specific sections below, check **Settings → Logs** for recent errors. The log viewer shows the last 200 entries from the in-process buffer (capacity: 1 000 entries) with colour-coded severity and auto-refresh.

If you need more detail:

1. Open **Settings → Logs**.
2. Change the **Level** selector to **DEBUG**. This takes effect immediately — no restart required. DEBUG output includes every indexer query, metadata fetch, file-move decision, and scheduler tick.
3. Reproduce the problem. The new entries appear within 5 seconds (auto-refresh) or immediately after clicking **Refresh**.
4. Use the **WARN** / **ERROR** filters to isolate the failure.
5. Set Level back to **INFO** when done to avoid buffer overflow from high-volume DEBUG output.

If the log buffer doesn't contain enough history (entries were evicted before you looked), restart Bindery with `BINDERY_LOG_LEVEL=debug` in the environment to also write DEBUG output to the container's stdout from the beginning.

---

## Covers

### Book covers are missing

Bindery pulls covers from OpenLibrary first. OpenLibrary attaches cover images to individual *editions*, not to the *work* record, so many works arrive without a cover even when editions exist.

As of v0.9.2, Bindery automatically falls back to Google Books and Hardcover when OpenLibrary has no cover for a work. Books added before that update won't have covers until the author is refreshed (Author detail page → **Refresh** button).

If covers are still missing after a refresh:
- The book may be obscure enough that none of the three providers have a cover image.
- The Google Books enricher requires no API key; the optional `google_books_api_key` setting in Settings → General increases the per-day quota but is not required for covers.

### Covers are in the wrong language (Spanish, French, etc.)

OpenLibrary's cover API returns the cover attached to whichever edition it considers canonical for that work. For authors who sell heavily in a particular country — Yuval Noah Harari is a well-known example — the canonical edition in OpenLibrary is often the foreign-language one, so the cover it returns is, say, the Spanish edition.

As of v0.9.2, Bindery now also checks Google Books and Hardcover when a cover is missing. These providers consistently return the dominant-language (usually English) edition cover. **If the book already has an OL cover** but it's in the wrong language, trigger a refresh:

1. Open the book detail page.
2. Bindery will re-run enrichment on load if the cover is present but appears wrong — however, it won't automatically replace a cover it already has. To force it: open the author detail page and click **Refresh**. This re-fetches the catalogue from OpenLibrary. Because the OL work record may have been updated in the interim, the cover sometimes changes.

For books where the OL cover is persistently wrong and no refresh fixes it: the most reliable workaround is to wait for the underlying OpenLibrary data to be corrected by the community (openlibrary.org lets anyone edit editions).

---

## Downloads

### "No download client available"

Bindery found a result on an indexer but has nowhere to send it.

- Go to **Settings → Download Clients** and confirm at least one client is enabled.
- Check that the client's host/port are reachable from the Bindery container. Common issue: using `localhost` when the download client runs in a separate Docker container — use the container name or a host-accessible IP instead.
- For NZB grabs, the client must accept the `nzb` protocol. For torrent grabs, `torrent`.

### Books stay in "Downloading" forever

The download client accepted the file but Bindery's status poll isn't seeing completion.

- Bindery polls for completed downloads every 15 seconds. Allow time for the download client to finish post-processing (unrar, par-check).
- Confirm the download client's category matches what Bindery sends (Settings → Download Clients → Category).
- Check that Bindery has read access to the download client's completed-downloads directory (path remapping may be needed — see below).

### Import fails: "path does not exist" / permission denied

Bindery can see the completed download in the client but can't read the files.

The download client and Bindery likely map paths differently. Example: SABnzbd writes to `/downloads/complete` inside its container; Bindery may see the same share as `/data/usenet/complete`.

Fix: set **Remote Path Mapping** in Settings → Download Clients so Bindery translates the client's reported path to its own view.

---

## Library scan

### Existing books not being detected

The library scanner matches files to books using a fuzzy title + author heuristic. It won't match if:

- The filename diverges significantly from the title (subtitles stripped, edition markers, etc.).
- The file is in a directory not under any configured root folder.
- The author's root folder path hasn't been set.

After fixing any of the above, go to **Settings → Import** and click **Scan Now**.

### Scanner matched a file to the wrong book

The scanner uses a similarity threshold; near-duplicate titles can occasionally collide. If a file is assigned to the wrong book:

1. Go to the incorrectly matched book's detail page and click the **Delete file** button (this removes the path association, not the file on disk).
2. Go to **Settings → Import → Scan Now** and let the scanner re-examine the file with the corrected state.

---

## Author search returns no results / error

The **Add Author** search goes directly to OpenLibrary. If OpenLibrary is experiencing an outage or rate-limiting, the modal will show an error banner. Wait a few minutes and try again — OL outages are typically brief.

---

## Authentication

### Locked out / forgot password

Bindery stores passwords as argon2id PHC strings (OWASP 2024 parameters). There is no reset-by-email flow, and no "master password" or backdoor — an unrecoverable hash means the user row must be re-created.

Recovery: delete the users row and let the setup wizard re-run on the next page load.

- Bare metal / shell access:
  ```
  sqlite3 /config/bindery.db "DELETE FROM users;"
  ```
- Docker:
  ```
  docker exec -it <container> sqlite3 /config/bindery.db "DELETE FROM users;"
  ```
- Kubernetes:
  ```
  kubectl exec -it deploy/bindery -- sqlite3 /config/bindery.db "DELETE FROM users;"
  ```

Reload the UI — Bindery detects zero users and shows the initial setup wizard so you can set a new username + password. API keys and stored settings are untouched.
