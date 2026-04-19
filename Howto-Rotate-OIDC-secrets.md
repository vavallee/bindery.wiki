# How to rotate OIDC client secrets

Rotate OIDC client secrets when a secret is compromised, when your security policy requires periodic rotation, or when you're decommissioning a client registration.

**Scope:** this covers the Bindery-side client secret (what Bindery uses to authenticate with your IdP). It does not cover rotating the IdP's own signing keys (JWKS rotation) — that is handled automatically by Bindery's JWKS cache.

---

## Steps

### 1. Generate the new secret at the IdP

The procedure varies by IdP:

**Authelia:** Edit the `clients` entry in `configuration.yml`. Replace the `secret` value with a new one generated via `openssl rand -hex 32`. Restart Authelia.

**Authentik:** Go to **Applications → Providers → [your Bindery provider] → Edit**. Regenerate the client secret. Copy the new value.

**Keycloak:** Go to **Clients → bindery → Credentials → Regenerate**. Copy the new client secret.

**Google:** Go to [Google Cloud Console → Credentials → [your OAuth client] → Edit](https://console.cloud.google.com/apis/credentials). Click **Reset secret**. Copy the new secret.

At this point the old secret is **immediately invalid** at the IdP — existing Bindery sessions are still valid (they use the HMAC session cookie, not the OIDC client secret), but new logins will fail until step 2 is complete.

### 2. Update the secret in Bindery

```bash
curl -X PUT http://bindery:8787/api/v1/settings/auth/oidc/providers/<provider-id> \
  -H "X-Api-Key: <admin-key>" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "<provider-id>",
    "name": "<provider-name>",
    "issuer": "<issuer-url>",
    "client_id": "<client-id>",
    "client_secret": "<new-secret>",
    "scopes": "openid email profile"
  }'
```

Replace the entire provider object — the API accepts a full replacement. Retrieve the current values first if needed:

```bash
curl -s http://bindery:8787/api/v1/settings/auth/oidc/providers/<provider-id> \
  -H "X-Api-Key: <admin-key>"
```

Note: the response omits `client_secret` for security — you only need to update that field.

**Expected result:** `200 OK` with the updated provider object. No restart required.

### 3. Verify new logins work

Open a private/incognito window and complete a login via the provider. If the login succeeds, the rotation is complete.

**Expected result:** successful login, existing sessions unaffected.

### 4. Verify existing sessions are unaffected

Users already logged in should not be logged out. Their HMAC session cookies are independent of the OIDC client secret. Ask a logged-in user to confirm they can still access Bindery — or check via API:

```bash
# This should return 200 if the session cookie is still valid
curl -s -b "bindery_session=<existing-cookie>" \
  http://bindery:8787/api/v1/auth/status | jq .authenticated
```

---

## Rotating the session signing secret (forces global logout)

The **session signing secret** is separate from OIDC client secrets. Rotating it invalidates every active Bindery session immediately for all users — use this only for security incidents, not routine rotation.

**Settings → General → Security → Rotate session secret**, or:

```bash
curl -X POST http://bindery:8787/api/v1/auth/rotate-secret \
  -H "X-Api-Key: <admin-key>"
```

**Expected result:** all users are logged out and must re-authenticate. OIDC users are redirected to their IdP login page; local-password users see the Bindery login form.

---

## When this goes wrong

| Symptom | Cause | Fix |
|---------|-------|-----|
| New logins fail with `invalid_client` after updating Bindery | Old secret still cached somewhere, or PUT body was malformed | Verify the update: `GET /api/v1/settings/auth/oidc/providers/<id>` — check `client_id`. Re-PUT with the correct body. |
| `invalid_client` immediately after IdP rotation | Bindery hasn't been updated yet (step 1 completed but not step 2) | Complete step 2 — update the secret in Bindery |
| Session secret rotation logged everyone out | Expected — that's what it does | Warn users before rotating the session secret. It is not the same as rotating the OIDC client secret. |
| Can't retrieve current provider config to do the PUT | `client_secret` is not returned by the API | Keep a record of your provider configs (id, name, issuer, client_id, scopes, groups) separately. Only the secret needs to change. |

See also: [Troubleshooting — OIDC](Troubleshooting#oidc-v0240) | [docs/auth-oidc.md](https://github.com/vavallee/bindery/blob/main/docs/auth-oidc.md#client-secret-storage)
