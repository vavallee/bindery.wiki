# Notifications

Bindery fires a webhook when something interesting happens: a release is grabbed, a book is imported, a download fails, the service itself goes unhealthy, or a book upgrades to a preferred format. Notifications are **generic HTTP webhooks** — there are no built-in adapters for Slack/Discord/ntfy/etc. The page below shows how to wire each of those up to the generic webhook.

## Events

| Event            | Triggered when…                                                                              |
|------------------|----------------------------------------------------------------------------------------------|
| `grabbed`        | A release was sent to a download client                                                      |
| `bookImported`   | A downloaded file was successfully moved/renamed into the library                            |
| `upgrade`        | An already-imported book was replaced with a higher-ranked format                            |
| `downloadFailed` | The download client reported a terminal failure                                              |
| `health`         | A download client or indexer health check turned unhealthy                                   |
| `bookAnnounced`  | A refresh or a scheduled discovery run found new books for an author you already have        |
| `requestCreated` | A requester asked for a book or an author                                                    |

Each notification row has a flag per event (`onGrab`, `onImport`, `onUpgrade`, `onFailure`, `onHealth`, `onBookAnnounced`, `onRequestCreated`), so one webhook endpoint can be subscribed to any subset.

## Payload shape

All notifications POST a JSON body. Every payload carries `eventType`, `title` (what happened) and `message` (the subject):

```json
{ "eventType": "grabbed", "title": "Release Grabbed", "message": "…" }
```

Per-event payloads include the relevant book / release context. An automatic `grabbed` event, for example, also carries `item` (the release title), `size` and `author`; a manual grab carries `item` and `size`. The easiest way to see the exact shape for your version is to create a notification pointing at a request-bin (`https://webhook.site/`) and fire the **Test** button in the UI.

The request always uses:

- `Content-Type: application/json`
- `User-Agent: bindery/<version> (<os>; <contact>)`
- HTTP method — configurable per notification (defaults to `POST`)
- Any headers you add as the `Headers` JSON object (e.g. `{"Authorization":"Bearer xyz"}`)

Responses in the `2xx` range are treated as success. Up to v1.54.1, anything else is logged as a failed webhook and is not retried. Releases after v1.54.1 send in the background and retry a failed send over about seven hours, with a delivery log under Settings → Notifications; see [docs/API.md](https://github.com/vavallee/bindery/blob/main/docs/API.md) for the limits.

## Recipes

### ntfy

Set the URL to the ntfy server root and put the topic in the ntfy topic field. Bindery then posts to the root with the topic in the body, which ntfy renders natively. Posting the JSON straight to a topic URL makes ntfy show the raw JSON.

- **URL**: `https://ntfy.sh` (or self-hosted)
- **Method**: `POST`
- **Headers**: `{"Title":"Bindery","Priority":"default","Tags":"books"}`

For per-event titles, spin up one notification per event type so the `Title` header reflects the event.

### Slack (incoming webhook)

Slack's incoming webhooks expect `{"text": "..."}`. Bindery sends a rich JSON body instead, so Slack will fall back to a best-effort render. For a cleaner message, send to an intermediary (like Huginn, n8n, or a one-line AWS Lambda) that reshapes the payload.

- **URL**: your Slack app's incoming-webhook URL
- **Method**: `POST`
- **Headers**: `{}`

### Discord

Discord's webhook API accepts `{"content": "..."}` or `{"embeds": [...]}`. Same caveat as Slack — Bindery's payload is not Discord-shaped, so either accept the raw-JSON fallback or run it through a reshaper.

- **URL**: `https://discord.com/api/webhooks/…/…`
- **Method**: `POST`

### Home Assistant

Home Assistant's `http` integration exposes a webhook trigger that accepts any JSON — this is the cleanest target.

- **URL**: `https://homeassistant.local:8123/api/webhook/<webhook_id>`
- **Method**: `POST`
- **Headers**: `{}`
- Reference the payload inside your automation as `{{ trigger.json.eventType }}`, `{{ trigger.json.message }}`, etc.

### Apprise

Apprise runs as a tiny HTTP service and speaks to ~100 providers (Telegram, Gotify, Mattermost, Pushover…). Bindery → Apprise → provider is the easiest way to get rich, per-provider formatting.

- **URL**: `http://apprise:8000/notify/<config_key>`
- **Method**: `POST`
- **Headers**: `{}`

Apprise works directly: for a `/notify` URL Bindery adds `title` and `body` and leaves out the `format` key Apprise reserves (the format is still sent as `mediaFormat`).

## SSRF guardrails

Webhook URLs are validated against `internal/httpsec.ValidateOutboundURL` with **strict policy by default**:

- Loopback (`127.0.0.0/8`, `::1`) — blocked
- Link-local (`169.254.0.0/16`, `fe80::/10`) — blocked
- Cloud-metadata (`169.254.169.254`, `metadata.google.internal`) — blocked
- RFC1918 (`10/8`, `172.16/12`, `192.168/16`) — blocked

If your ntfy / Home Assistant / Apprise instance is on the same LAN, flip to LAN policy with:

```
BINDERY_NOTIFICATIONS_ALLOW_PRIVATE=1
```

The flag only loosens notifications. Indexer and download client URLs already allow LAN and loopback addresses, since homelabs almost always put Sonarr-adjacent services on RFC1918 space.

See [Security](Security) for the full SSRF story.

## Managing via API

```bash
# List
curl -H "X-Api-Key: $KEY" http://bindery:8787/api/v1/notification

# Create
curl -H "X-Api-Key: $KEY" -H "Content-Type: application/json" \
  -X POST http://bindery:8787/api/v1/notification \
  -d '{
    "name": "ntfy-books",
    "type": "webhook",
    "url": "https://ntfy.sh",
    "topic": "my-books-topic",
    "method": "POST",
    "headers": "{\"Title\":\"Bindery\",\"Tags\":\"books\"}",
    "onGrab": true,
    "onImport": true,
    "onFailure": true,
    "onHealth": true,
    "onUpgrade": false,
    "enabled": true
  }'
```

## See also

- [Security](Security) — full SSRF policy matrix.
