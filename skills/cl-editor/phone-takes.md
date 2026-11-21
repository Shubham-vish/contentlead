# Phone takes (ContentLead Camera → Mac / cloud → editor)

Takes recorded in the ContentLead Camera iPhone app reach the Desktop app two ways:
**over the same Wi-Fi** straight to the Mac (macOS only, fastest), and **through the
cloud** (any network; also how Windows and the website get them). The Mac saves every
take to `~/Movies/ContentLead Captures/<yyyy-MM>/<captureId>/`. Cloud copies expire
after 30 days (a daily cleanup job deletes them); files already on the Mac are never
deleted by that job. Download anything you need before then.

One iPhone pairs with one Mac per account.

## Commands (`POST /api/execute`, same bearer token as other commands)

| Command | Tab? | Use |
|---|---|---|
| `captures.list` `{state?, limit?}` | no | Newest first, with `onThisMac` / `inCloud` / downloading state |
| `captures.get` `{captureId}` | no | One take: local paths + cloud state |
| `captures.waitForNew` `{since?, timeoutMs?}` | no | Long-poll (max 60 s) for the next take; returns at once if takes arrived after `since` |
| `captures.download` `{captureId, roles?}` | no | Cloud → Mac (default `['primary','thumb']`), sha256-verified, skipped if already local |
| `captures.createContent` `{captureId, title?}` | no | Idempotently creates a draft post from the take → `{contentId}`; then use `cl-content-publishing` |
| `captures.importToEditor` `{captureId, tabId, from_ms?, trackId?, createNewTrack?}` | **yes** | Adds the take's video to that editor tab. Always uses the file on this Mac (downloads first if needed), so saved projects never point at an expiring cloud link |
| `captures.reveal` `{captureId}` | no | Show in Finder |
| `captures.receiverStatus` | no | Wi-Fi receiver (enabled, port, Bonjour, TLS fingerprint) + cloud sync state + settings |

All except `importToEditor` are tab-independent. `503 captures_unavailable` means
capture sync isn't running in this Desktop build.

Typical agent loop: `captures.waitForNew` → `captures.download` (if `onThisMac` is false)
→ `captures.importToEditor` with an explicit `tabId` → verify with `query.getEditorState`.

`receiverStatus.cloud.state`: `live` (connected, up to date), `polling` (checking
periodically), `backoff` (temporary error, retrying — `lastError` explains),
`signed_out` (sign in to the Desktop app), `not_entitled` (plan lacks cloud sync),
`stopped`. Wi-Fi transfer still works when cloud is not `live`.

## REST (used by the Desktop "Phone takes" UI)

`GET /api/bridge/captures[?state&limit]`, `/status`, `GET|PUT /settings`
(`receiveOnLan`, `autoDownload`, both default on), `GET /:id`, `GET /:id/thumb`,
`POST /:id/download {roles?}`, `POST /:id/content {title?}`, `POST /:id/reveal`.

## Where people see it

- **Mac app:** Content → Settings → **Phone takes** tab (`/content/settings?tab=phone-takes`).
  A "New take from <iPhone>" toast appears on any page; View opens the tab.
- **Website:** Content Studio sidebar → **From phone** (`/content/from-phone`). Each take
  shows an availability: `cloud` (downloadable), `on_mac` (sent over Wi-Fi only — open it
  in the Mac app), `uploading`, `stalled` (no upload progress; reopen the phone app on
  Wi-Fi) or `abandoned`.
- **Phone:** Tools ▸ **Sync…** (settings + Sync queue); take library ▸ take ▸ **Send…**.
  Tapping a take (library or Sync queue) opens the full-screen player; its **⋯** menu
  has Take details & sync (per-destination status, retry), Send to Mac or cloud…,
  Open in Photos, Share… and Enhance.
  Sync is off until the creator opts in (sheet after their first signed-in take);
  Wi-Fi and cloud on, cellular and "include original" off by default.
