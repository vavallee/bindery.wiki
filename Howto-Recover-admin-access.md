# How to recover admin access

Use this guide when you are locked out of Bindery's admin account — for example, if the only admin account was deleted, demoted, or you've forgotten the password.

Recovery requires direct write access to the SQLite database file.

---

## Option 1 — Reset via the API (if you have any admin session)

If any admin session or API key is still active:

```bash
# List users to find the target ID
curl http://bindery:8787/api/v1/auth/users \
  -H "X-Api-Key: <admin-api-key>"

# Promote a user to admin
curl -X PUT http://bindery:8787/api/v1/auth/users/<id>/role \
  -H "X-Api-Key: <admin-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"role": "admin"}'
```

## Option 2 — Direct database update (no admin access required)

No Bindery restart is needed. The change takes effect immediately.

### Docker / binary

```bash
sqlite3 /config/bindery.db \
  "UPDATE users SET role='admin' WHERE username='<your-username>';"
```

To promote user ID 1 (the original setup account) by ID instead of username:

```bash
sqlite3 /config/bindery.db "UPDATE users SET role='admin' WHERE id=1;"
```

### Kubernetes

The image is distroless (no shell, no `sqlite3`), so `kubectl exec` cannot run this. Scale Bindery to zero, run the `UPDATE` from a helper pod that has `sqlite3` and mounts the `bindery-config` PVC (for example `alpine`, then `apk add sqlite`; busybox has no `sqlite3`), or copy the file out and back, as in [docs/upgrade-v1.md](https://github.com/vavallee/bindery/blob/main/docs/upgrade-v1.md#kubernetes), then scale back up. The PVC is ReadWriteOnce, so Bindery must be scaled to zero first.

Refresh your browser — the admin tabs should reappear immediately.

## Option 3 — Reset a forgotten password

**You cannot hand-craft a password hash.** Bindery only accepts **argon2id** PHC hashes, and there is no shell/CLI tool to mint a valid one outside Bindery (a bcrypt `$2y$...` hash written to `password_hash` is silently rejected at login). Use one of the supported paths below instead.

### 3a — Another admin still exists

Have a working admin reset the locked-out user's password via the API:

```bash
# List users to find the target ID
curl http://bindery:8787/api/v1/auth/users \
  -H "X-Api-Key: <admin-api-key>"

# Reset that user's password
curl -X PUT http://bindery:8787/api/v1/auth/users/<id>/reset-password \
  -H "X-Api-Key: <admin-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"password": "new-password"}'
```

The user logs in with the new password, then changes it under **Settings → General → Security**.

### 3b — No admin exists (locked out entirely)

Delete the user row(s) in the SQLite DB to re-trigger the first-run setup wizard, which lets you set a fresh username + password through the UI:

```bash
# Delete a single user by username (the wizard appears only if no user is left)...
sqlite3 /config/bindery.db "DELETE FROM users WHERE username='<your-username>';"

# ...or, if you're fully locked out, clear the table to force the setup wizard
sqlite3 /config/bindery.db "DELETE FROM users;"
```

Reload the UI — with zero users, Bindery shows the initial setup wizard. API keys and stored settings are untouched.

## Option 4 — Recover an API key

There is one API key per install, stored in the `settings` table. If you need it without logging in:

```bash
sqlite3 /config/bindery.db \
  "SELECT value FROM settings WHERE key='auth.api_key';"
```

Use it as `X-Api-Key: <value>` in requests.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `sqlite3: command not found` in the Bindery container | distroless image, no shell or tools | Run `sqlite3` from the host or a helper pod that mounts the config volume (`kubectl cp` also needs `tar`, which the image lacks) |
| Role update applied but UI still shows no admin tabs | Browser cached the old session | Log out and back in, or hard-refresh (`Ctrl+Shift+R`) |
| All users have `role='user'`: how did this happen? | Possible: last admin was demoted via `PUT` or auto-provisioning reset the role | Apply Option 2 to restore admin, then check `BINDERY_OIDC_ADMIN_GROUP`: with it set, the IdP decides the role on every OIDC login |
| `sqlite3` reports database is locked | Bindery has the DB open with WAL | The `UPDATE` is safe to run concurrently — SQLite WAL supports concurrent readers and one writer. If it still blocks, wait a few seconds and retry. |

See also: [How to add a second user](Howto-Add-a-second-user) | [Troubleshooting](Troubleshooting) | [docs/troubleshooting-auth.md](https://github.com/vavallee/bindery/blob/main/docs/troubleshooting-auth.md)
