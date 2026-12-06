# How to migrate to multi-user mode

Bindery v1.0 runs migration `025_multiuser.sql` on first startup. This adds `owner_user_id` to every user-owned table and assigns all existing rows to user 1 (your original account). The migration runs in a transaction: if it fails, the database is untouched and Bindery exits with a repair hint in the logs.

**This migration is a one-way door on SQLite.** There is no automated rollback. Take a verified backup before you start.

---

## Before you start

Single-user installs are unaffected in practice. After migration all data is still yours, still visible, and the UI works identically. You only gain the ability to create additional users.

## Step 1 — Take a verified backup

### Docker / binary

```bash
# Trigger a backup via API (writes a timestamped copy to <BINDERY_DATA_DIR>/backups)
curl -X POST -H "X-Api-Key: <key>" http://bindery:8787/api/v1/backup

# Confirm the file was written
ls -lh /config/backups/bindery_*.db
```

Or via the UI: **Settings → Logs → Backup & Restore → Create Backup**.

### Kubernetes

The image is distroless (no shell, no `tar`), so `kubectl exec` and `kubectl cp` cannot reach files inside the Bindery pod. Scale Bindery to zero and copy the database out through a busybox helper pod that mounts the PVC (named after the release: `bindery-config` for a release called `bindery`); [docs/upgrade-v1.md](https://github.com/vavallee/bindery/blob/main/docs/upgrade-v1.md#kubernetes) has the exact commands. Then confirm the copy:

```bash
sqlite3 ./bindery-pre-v1.db "SELECT count(*) FROM books;"  # confirm non-zero
```

Store `bindery-pre-v1.db` somewhere safe outside the cluster.

## Step 2 — Dry-run the migration on a copy

Run the new binary against a copy of your database before touching the real one.

### Docker dry-run

```bash
cp /config/bindery.db /tmp/bindery-dryrun.db

# Schema migrations run at startup, so booting the new image against the
# copy is the rehearsal. `bindery migrate` is the CSV and Readarr importer.
docker run --rm \
  -e BINDERY_DB_PATH=/tmp/bindery-dryrun.db \
  -e BINDERY_PORT=18787 \
  -v /tmp:/tmp \
  ghcr.io/vavallee/bindery:1.0.0
```

Look for `applied migration version=25 file=025_multiuser.sql` in the output, then stop the container.

### Verify integrity after dry-run

```bash
DB=/tmp/bindery-dryrun.db
sqlite3 $DB "SELECT count(*) FROM authors WHERE owner_user_id IS NULL;"   # expect 0
sqlite3 $DB "SELECT count(*) FROM books   WHERE owner_user_id IS NULL;"   # expect 0
sqlite3 $DB "SELECT count(*) FROM downloads WHERE owner_user_id IS NULL;" # expect 0
```

## Step 3 — Upgrade

### Docker / binary

```bash
docker stop bindery
docker pull ghcr.io/vavallee/bindery:1.0.0
# docker start would reuse the old image: recreate the container
docker rm bindery && docker run ... ghcr.io/vavallee/bindery:1.0.0   # or: docker compose up -d
docker logs -f bindery | grep -E "migration|error"
# Expect: applied migration version=25 file=025_multiuser.sql
```

### Kubernetes (Helm)

```bash
helm upgrade bindery charts/bindery \
  --set image.tag=v1.0.0 \
  --reuse-values

kubectl rollout status deployment/bindery
kubectl logs deployment/bindery | grep -E "migration|error"
```

## Step 4 — Verify

```bash
# Check row counts match pre-upgrade
curl -s -H "X-Api-Key: <key>" http://bindery:8787/api/v1/author | jq 'length'
curl -s -H "X-Api-Key: <key>" http://bindery:8787/api/v1/book   | jq 'length'
```

Open the **Users** page from the header: your original account should appear with role `admin`.

## Rollback

Restore from the backup taken in Step 1 and run the previous image:

```bash
# Docker
docker stop bindery
cp /config/backups/bindery_<timestamp>.db /config/bindery.db
# WAL mode: drop the newer write-ahead files so they are not replayed
rm -f /config/bindery.db-wal /config/bindery.db-shm
docker run ... ghcr.io/vavallee/bindery:0.22.0

# Kubernetes: scale to zero, copy the backup back into the PVC through
# a helper pod (see docs/upgrade-v1.md), then
helm rollback bindery
```

Any data written between the upgrade and the rollback is lost — it was scoped to the new schema.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Startup fails: `025_multiuser.sql pre-flight: table "authors" has N row(s) but users table is empty` | The database holds library data but no user account, so there is no user 1 to own it | Boot the previous version, complete first-run setup, then upgrade. |
| All data appears under the wrong user post-migration | Migration ran against a different DB file | Confirm `BINDERY_DB_PATH` points to the correct file. |
| Admin account missing after migration | Role column was not set on the user row | `sqlite3 /config/bindery.db "UPDATE users SET role='admin' WHERE id=1;"` — safe to run on a live instance. |

See also: [Troubleshooting](Troubleshooting) | [docs/upgrade-v1.md](https://github.com/vavallee/bindery/blob/main/docs/upgrade-v1.md)
