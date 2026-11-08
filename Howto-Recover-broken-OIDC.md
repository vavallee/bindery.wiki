# How to recover from a broken OIDC config

Use this guide when OIDC login is completely broken and you need to restore access — either to fix the OIDC config or to fall back to local password login while you diagnose the problem.

---

## Step 1 — Regain admin access via API key

The API key bypasses OIDC entirely. If you have it, you can manage providers without logging in through the UI.

```bash
# Test that API key access still works
curl -s http://bindery:8787/api/v1/auth/status \
  -H "X-Api-Key: <your-api-key>" | jq .

# List current OIDC providers
curl -s http://bindery:8787/api/v1/auth/oidc/providers \
  -H "X-Api-Key: <your-api-key>" | jq .
```

If the API key works, skip to step 3.

**API key lost?** Retrieve it from the database directly:

```bash
# From the host (the image has no shell or sqlite3, so docker exec and
# kubectl exec cannot run this; on Kubernetes use a helper pod that mounts
# the config PVC)
sqlite3 /config/bindery.db \
  "SELECT value FROM settings WHERE key='auth.api_key';"
```

---

## Step 2 — Fall back to local password login (if locked out)

If you need UI access, switch auth mode away from `proxy`, and if you run SSO only, set `BINDERY_LOCAL_AUTH_ENABLED=true` (or remove it) and restart so the password form comes back:

```bash
# Switch to standard enabled mode (local password + OIDC both work)
curl -X PUT http://bindery:8787/api/v1/auth/mode \
  -H "X-Api-Key: <your-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"mode": "enabled"}'
```

If you've forgotten the local admin password, recover it via the database:

If another admin exists, have them reset your password instead (see [Recover admin access](Howto-Recover-admin-access)). Otherwise, with Bindery stopped, delete the users from the host or a helper pod (the image has no `sqlite3`):

```bash
sqlite3 /config/bindery.db "DELETE FROM users;"
```

Start Bindery and open it in the browser: you'll see the setup wizard. Create a new admin account. This deletes OIDC accounts too, since they live in the same table, and leaves their library rows pointing at a missing user; `bindery db-check` lists them.

---

## Step 3 — Diagnose the broken provider

Enable debug logging to see exactly what's failing:

```bash
curl -X PUT http://bindery:8787/api/v1/system/loglevel \
  -H "X-Api-Key: <your-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"level": "debug"}'
```

Then attempt an OIDC login and watch the logs:

```bash
# Docker
docker logs -f bindery 2>&1 | grep -i "oidc\|token\|issuer\|callback\|state"

# Kubernetes
kubectl logs -f deployment/bindery | grep -i "oidc\|token\|issuer\|callback\|state"
```

**Common log signatures and their fixes:**

| Log message | Cause | Fix |
|---|---|---|
| `oidc: failed to initialise provider` | Discovery failed: Bindery can't reach the IdP, or the issuer does not match what the IdP publishes | Check network and firewall, then use the provider's **Test** button in Settings, which shows the issuer the IdP reports |
| `oidc: token exchange failed` with `invalid_client` | Client ID or secret wrong | Rotate and re-enter the secret (see [Howto-Rotate-OIDC-secrets](Howto-Rotate-OIDC-secrets)) |
| `oidc callback: flow state rejected` or `oidc callback: no flow cookie under the expected name` | Cookie lost in transit | Check proxy isn't stripping `Set-Cookie` headers; confirm login and callback are on the same domain |
| `oidc: token exchange failed` with `id_token verification failed` | Token rejected, for example expired because of clock skew | Sync clocks (`chronyc` / NTP) between Bindery and the IdP |
| `oidc: login rejected by AllowedGroups policy` | The user is in none of the provider's `allowed_groups` | Add the user to the group, or check that `groups` is in the scopes |

Reset log level when done:

```bash
curl -X PUT http://bindery:8787/api/v1/system/loglevel \
  -H "X-Api-Key: <your-api-key>" \
  -H "Content-Type: application/json" \
  -d '{"level": "info"}'
```

---

## Step 4 — Fix or remove the broken provider

There is no per-provider route: `GET /api/v1/auth/oidc/providers` returns the whole list and `PUT` replaces it. Leaving `client_secret` out of an existing entry keeps the stored secret.

### Fix in place

```bash
curl -s http://bindery:8787/api/v1/auth/oidc/providers \
  -H "X-Api-Key: <your-api-key>" > providers.json
# edit the broken entry (issuer, client_id, ...) in providers.json, then
curl -X PUT http://bindery:8787/api/v1/auth/oidc/providers \
  -H "X-Api-Key: <your-api-key>" \
  -H "Content-Type: application/json" \
  --data @providers.json
```

### Remove the broken provider

Delete its entry from `providers.json` and `PUT` the rest back as above. Only use **Remove** under **Settings → General → Security → SSO / OIDC Providers** when it is your only provider: the form currently sends every other provider back with its issuer, client ID, scopes and `allowed_groups` blank.

Removing a provider does not delete the user accounts that were provisioned through it. Those accounts remain in the database — users can still log in via local password if they have one set, or via a different OIDC provider if one is configured.

---

## Step 5 — Re-enable and verify

After fixing:

1. Attempt a fresh OIDC login in a private window.
2. Confirm the full callback flow completes.
3. Check the **Users** page: the user account appears or was re-authenticated.

---

## When this goes wrong

| Symptom | Cause | Fix |
|---------|-------|-----|
| API key doesn't work | API key was regenerated and you have the old one | Retrieve from DB (step 1) |
| Can't exec into container | No shell in distroless image | Scale Bindery to zero and use a helper pod that mounts the config PVC |
| Deleting users table broke something else | Library tables reference `users` through `owner_user_id`, so their rows now point at a missing user | Run `bindery db-check` to list them. Reassign them to the new admin, for example `UPDATE authors SET owner_user_id=<new id> WHERE owner_user_id NOT IN (SELECT id FROM users);` and the same for `books`, `downloads`, `quality_profiles`, `metadata_profiles`, `root_folders`, `import_lists` and `history`. |
| OIDC users get a new empty account after the users table was cleared | Their rows were deleted with the table | With auto-provisioning on they get a fresh account at next login; reassign their old library rows to it as above |

See also: [Troubleshooting: OIDC](Troubleshooting#oidc-v100) | [docs/troubleshooting-auth.md](https://github.com/vavallee/bindery/blob/main/docs/troubleshooting-auth.md) | [Howto-Rotate-OIDC-secrets](Howto-Rotate-OIDC-secrets)
