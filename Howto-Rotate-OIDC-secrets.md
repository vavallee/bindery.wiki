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

You only need to send the new secret — you do not need to fetch and repost all other fields. The `PUT` endpoint uses **secret-preservation semantics**:

- Pass the new secret explicitly → stored.
- Pass an empty string `""` → existing secret is preserved unchanged.
- New providers with an empty `client_secret` → rejected with `400`.

This means you can rotate just the secret field without touching issuer, scopes, or groups:

```bash
curl -X PUT http://bindery:8787/api/v1/settings/auth/oidc/providers/<provider-id> \
  -H "X-Api-Key: <admin-key>" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "<provider-id>",
    "client_secret": "<new-secret>"
  }'
```

All other fields not included in the body are left unchanged. To confirm the non-secret fields were preserved:

```bash
curl -s http://bindery:8787/api/v1/settings/auth/oidc/providers/<provider-id> \
  -H "X-Api-Key: <admin-key>"
# client_secret is omitted from the response — it is write-only
```

**Expected result:** `200 OK`. No restart required.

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

## API scripting notes

### Secret-preservation contract

The `PUT /api/v1/settings/auth/oidc/providers/<id>` endpoint has write-only secret semantics — `client_secret` is never returned in GET responses. The contract for the PUT body:

| `client_secret` value | Effect |
|---|---|
| Non-empty string | Secret is updated to the new value |
| Empty string `""` | Existing secret is preserved unchanged |
| Field absent from body | Same as empty string — secret preserved |
| Empty string on a **new** provider | Rejected with `400 Bad Request` |

This design means the Settings UI can safely fetch public provider config (issuer, scopes, groups) and repost it on save without blanking secrets it never had access to. It also means you can rotate one provider's secret in a single targeted request without reading or reposting anything else.

### Minimal secret-rotation curl

```bash
# Rotate the secret for provider "google" — no other fields touched
curl -X PUT http://bindery:8787/api/v1/settings/auth/oidc/providers/google \
  -H "X-Api-Key: <admin-key>" \
  -H "Content-Type: application/json" \
  -d '{"id": "google", "client_secret": "<new-secret>"}'
```

### Updating non-secret fields without disturbing the secret

```bash
# Update scopes — secret preserved because client_secret is omitted
curl -X PUT http://bindery:8787/api/v1/settings/auth/oidc/providers/google \
  -H "X-Api-Key: <admin-key>" \
  -H "Content-Type: application/json" \
  -d '{"id": "google", "scopes": "openid email profile groups"}'
```

### Creating a new provider (secret required)

```bash
# New providers must include a non-empty client_secret — 400 otherwise
curl -X POST http://bindery:8787/api/v1/settings/auth/oidc/providers \
  -H "X-Api-Key: <admin-key>" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "keycloak",
    "name": "Keycloak",
    "issuer": "https://keycloak.example.com/realms/myrealm",
    "client_id": "bindery",
    "client_secret": "<required-non-empty>",
    "scopes": "openid email profile"
  }'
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
| Want to rotate secret without knowing other field values | `client_secret` is not returned by GET, but you don't need other fields for rotation | Send only `{"id": "<id>", "client_secret": "<new>"}` — all other fields are preserved (see API scripting notes above) |
| PUT with empty `client_secret` silently leaves old secret active | Secret-preservation semantics — empty string means "keep existing" | Pass the new secret value explicitly; don't pass `""` thinking it clears the field |
| `400 Bad Request` when creating a new provider | New providers require a non-empty `client_secret` | Include `"client_secret": "<value>"` in the POST body |

See also: [Troubleshooting — OIDC](Troubleshooting#oidc-v0240) | [docs/auth-oidc.md](https://github.com/vavallee/bindery/blob/main/docs/auth-oidc.md#client-secret-storage)
