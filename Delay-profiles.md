# Delay profiles

Delay profiles are a hold-off timer: when a release matches your search criteria, Bindery can wait N minutes before grabbing it. The idea — borrowed from Sonarr — is to give the preferred protocol (usually Usenet) a head start, or to let a better-scoring release show up on a slower indexer before committing to the first one that matches.

## Status in v1.49

> Automatic searches honour the delay: a release still inside its delay is parked under Pending on the Queue page and grabbed on a later sweep. Interactive search ignores it. Only the profile with the lowest `order` applies, and `preferredProtocol` is stored but not used yet. There is no settings screen; manage profiles through the API below.

## Schema

Each profile is stored as a single row:

| Field                 | Type   | Meaning                                                                 |
|-----------------------|--------|-------------------------------------------------------------------------|
| `usenetDelay`         | int    | Minutes to wait after a Usenet match appears before grabbing it         |
| `torrentDelay`        | int    | Minutes to wait after a torrent match appears before grabbing it        |
| `preferredProtocol`   | string | `usenet` or `torrent`. Stored, not used by the decision code yet |
| `enableUsenet`        | bool   | Allow Usenet grabs at all                                               |
| `enableTorrent`       | bool   | Allow torrent grabs at all                                              |
| `order`               | int    | Only the profile with the lowest `order` is applied |

## Recommended shape

The Sonarr convention that most homelabs end up copying:

- `usenetDelay`: 0
- `torrentDelay`: 30
- `preferredProtocol`: usenet

Translation: grab Usenet the instant something qualifies, but if only a torrent shows up, give Usenet 30 more minutes before falling back. Most posts land on both sides within that window, so the torrent is only used when no Usenet equivalent exists.

## Managing via API

```bash
# List
curl -H "X-Api-Key: $KEY" http://bindery:8787/api/v1/delayprofile

# Create
curl -H "X-Api-Key: $KEY" -H "Content-Type: application/json" \
  -X POST http://bindery:8787/api/v1/delayprofile \
  -d '{"usenetDelay":0,"torrentDelay":30,"preferredProtocol":"usenet","enableUsenet":true,"enableTorrent":true,"order":1}'
```

## See also

- [Quality profiles](Quality-profiles) — format preference order (EPUB / MOBI / AZW3 / PDF) and cutoff rules. This is the piece that IS enforced today.
- [Custom formats](Custom-formats): release-title scoring (RETAIL tags). Still stored only, not applied to ranking.
