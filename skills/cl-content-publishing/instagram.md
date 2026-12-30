# Instagram — Publishing, CTA Automation & Account Management

Use the SkillTown Desktop local HTTP API. Read `~/.skilltown-desktop/api.json` fresh before each call and use `Authorization: Bearer $TOKEN`.

## Publishing Flow (Async, 2-Step)

Instagram publishing is asynchronous — you cannot publish in a single call.

```
Step 1: POST /api/bridge/instagram/publish
        → Creates a container on Instagram's servers
Step 2: GET /api/bridge/instagram/publish/status?contentId=...&publish=true
        → Poll every 10-30 seconds:
          IN_PROGRESS  → keep polling
          FINISHED     → if publish=true, publishes automatically
          PUBLISHED    → done! mediaId and permalink available
          ERROR        → publishing failed
```

**Typical processing time:** 30–120 seconds.

---

## Accounts and posts

### `GET /api/bridge/instagram/accounts` — List connected accounts

No parameters. Returns all connected Instagram accounts.

```bash
curl "http://127.0.0.1:$PORT/api/bridge/instagram/accounts"   -H "Authorization: Bearer $TOKEN"
```

Example response:

```json
{
  "accounts": [
    {
      "id": "abc123",
      "username": "myhandle",
      "profilePic": "https://...",
      "pageName": "My Business Page",
      "status": "active",
      "automationEnabled": true,
      "tokenExpiry": "2025-12-31"
    }
  ]
}
```

Always call this first to get valid account IDs.

### `GET /api/bridge/instagram/posts` — Get posts with metrics

| Query | Required | Default | Description |
|-------|----------|---------|-------------|
| `account` | ✅ | — | Account ID from the accounts endpoint |
| `limit` | | `10` | Max posts |
| `mediaId` | | — | Fetch specific post by media ID |
| `includeCta` | | `false` | Include CTA config per post |
| `includeInsights` | | `false` | Add full performance stats per post (`insights`) |

Returns posts with `id`, `caption`, `media_url`, `permalink`, `timestamp`, `like_count`, `comments_count`, `media_type`, `media_product_type`, and optionally `cta`.

With `includeInsights=true`, each post also gets `insights`. It contains views, reach, saves, shares, total interactions and, for reels, average watch time / skip rate. The data is the same as the website's per-reel insights strip.
- A post may come back with `permissionError: true`. That means the account token lacks `instagram_business_manage_insights`, and the user must reconnect Instagram in ContentLead.
- Up to 50 posts per call; keep `limit` small (10-20), because each post is a separate Graph call.

```bash
curl "http://127.0.0.1:$PORT/api/bridge/instagram/posts?account=ig_abc123&limit=10&includeInsights=true"   -H "Authorization: Bearer $TOKEN"
# one reel
curl "http://127.0.0.1:$PORT/api/bridge/instagram/posts?account=ig_abc123&mediaId=1789...&includeInsights=true"   -H "Authorization: Bearer $TOKEN"
```

### `GET /api/bridge/instagram/validate` — Check account health

| Query | Required | Description |
|-------|----------|-------------|
| `account` | ✅ | Account ID |

Returns `{ "healthy": true }` or `{ "healthy": false, "error": "token_expired" }`.

Possible errors: `token_invalid`, `token_expired`, `permissions_revoked`. If unhealthy, user must reconnect in ContentLead UI.

---

## Publishing

### `POST /api/bridge/instagram/publish` — Start tracked Instagram publish

| Body field | Required | Description |
|------------|----------|-------------|
| `contentId` | ✅ | Reads account and configured Instagram channel data from Content doc. Tracks in dashboard. |
| `accountId` | | Optional account override |
| `videoUrl` | | Optional video URL override (falls back to content's video URLs) |
| `caption` | | Optional caption override |
| `trial_reel` | | **Boolean.** If `true`, publishes as a Meta **Trial Reel** — served only to non-followers, not shown on the profile grid, comment/like counts only visible to you. Use for A/B testing content. See "🛑 MANDATORY: Trial Reels — always confirm" below. |
| `trial_graduation_strategy` | | Only meaningful when `trial_reel: true`. **Default `"manual"`** — you decide later whether to graduate the reel to a regular post. Do NOT auto-graduate without user consent. |
| `metadata.coverUrl` | | Reel cover image (public/SAS JPG) → Graph `cover_url`. **Direct publish does not read `Content.thumbnail`**; without this the cover is frame 0 (or `metadata.thumbOffset` ms). Cannot be changed after publish via API. Design rules: `cl-editor/rendering.md` → "Designing a cover". |

> **⚠️ Always use `contentId`.** Direct account/video workflows can publish but are not dashboard-tracked, so they are intentionally not documented for agent use.
>
> **Note:** `POST /api/bridge/instagram/publish` publishes whatever `channels.instagram.post_type` is set to (`reel`, `image`, `story`, `carousel`).

> ### 🛑 MANDATORY: Trial Reels — always confirm, never guess
> The word **"trial"** is heavily overloaded. Before publishing, you MUST disambiguate:
>
> - **Meta Trial Reels feature** (`trial_reel: true`) — Instagram's real product feature. The reel is served only to non-followers, does NOT appear on the profile grid, and metrics are private to the creator until they "graduate" it. Use for testing content before showing it to your audience.
> - **Trial/dev handle** — a separate throwaway Instagram account (e.g. `shubh.v2026`) that a user posts to for dry-runs. This is just an account choice, not a Meta feature.
>
> **If the user says "trial reel" / "trial post" / "trial mode" without more context, STOP and ask which they mean.** Do not silently pick one interpretation. Losing a real reel out to real followers when the user asked for a trial is a hard failure — this exact mistake has been made in the past.
>
> **When `trial_reel: true` is used:**
> - Always set `trial_graduation_strategy: "manual"` unless the user explicitly asks for something else. Never auto-graduate.
> - You cannot convert an already-published regular reel into a trial reel. To fix a wrong-mode publish, the user must delete the live reel manually in the IG app, then republish with `trial_reel: true` — the CTA draft (keyed by `contentId`) auto-syncs to the new `media_id`, so no CTA rework is needed.
> - Confirm `trial_reel: true` in the pre-publish preview (see next callout), alongside account/timing/post-type.

> ### 🛑 MANDATORY: Confirm before publishing or scheduling
> Publishing/scheduling touches real followers. **Before calling `POST /api/bridge/instagram/publish` OR `POST /api/bridge/instagram/publish/schedule`**, get explicit user approval on all four, unless the user has stated each verbatim in this session:
>
> 1. **Timing** — Post now, or schedule? If schedule, get the exact `wallTime` + timezone.
> 2. **Target account** — Which handle (real vs trial/dev), and the specific `accountId`. Do not default silently to the "main" account.
> 3. **Post type** — `reel` vs `feed` vs `image` vs `story` vs `carousel`.
> 4. **Trial reel or regular reel?** — Set `trial_reel: true/false` explicitly. If unclear, STOP and ask. See the Trial Reels callout above.
>
> Present a single grouped preview of the resolved values (account, post type, timing, caption preview) and get one-line approval before firing. `just post it` / `schedule it` is not enough — always echo back the resolved target so the user can catch a wrong-account or wrong-slot mistake before it lands.
>
> The CTA (`update_cta`) has its own separate confirmation rule; see the "🛑 MANDATORY: Confirm CTA content with the user" callout in this file.

Prerequisites:
- For `post_type:"reel"`: Content has video (`videoUrl`, `videoSasUrl`, or `downloadableSasUrl` set through content update/render upload)
- For `post_type:"image"`, `"story"`, or `"carousel"`: `channels.instagram.media_items` is set to public HTTPS media URLs
- `channels.instagram.selected_account` is set through channel configuration, unless `accountId` is provided
- Not already published (`channels.instagram.published !== true`)
- Not currently publishing (`publish_progress.stage !== "processing"`)
- Instagram platform limit: about 50 published posts per account per 24 hours

```bash
curl -X POST "http://127.0.0.1:$PORT/api/bridge/instagram/publish"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{"contentId":"content_xxx","accountId":"ig_account_id"}'
```

Response:

```json
{
  "success": true,
  "containerId": "17889xxx",
  "contentId": "content_xxx",
  "message": "Reel container created. Poll status to track progress."
}
```

Idempotency: returns 409 if already published or currently publishing.

### `GET /api/bridge/instagram/publish/status` — Poll publish progress

| Query | Required | Default | Description |
|-------|----------|---------|-------------|
| `contentId` | ✅ | — | Resolves container/account from Content doc and writes result back |
| `publish` | | `false` | If `true` and container is `FINISHED`, publish immediately |

Status progression:

```
IN_PROGRESS → FINISHED → (publish=true) → PUBLISHED
                       ↘ ERROR / EXPIRED
```

```bash
curl "http://127.0.0.1:$PORT/api/bridge/instagram/publish/status?contentId=content_xxx&publish=true"   -H "Authorization: Bearer $TOKEN"
```

Response — in progress:

```json
{
  "containerId": "17889xxx",
  "contentId": "content_xxx",
  "status": "IN_PROGRESS",
  "statusMessage": "Media is being processed",
  "shouldPoll": true
}
```

Response — published:

```json
{
  "status": "PUBLISHED",
  "mediaId": "17889xxx",
  "permalink": "https://www.instagram.com/reel/ABC123/",
  "contentId": "content_xxx",
  "shouldPoll": false
}
```

Content doc updates: when published with `contentId`, the endpoint writes `published`, `published_at`, `media_id`, `published_url`, and `publish_progress` to `Content.channels.instagram`.

CTA auto-sync: when a real Instagram `media_id` lands, the status endpoint copies any draft CTA from `ContentLeadCTA` keyed by `media_${contentId}` to `ConfigurationData` keyed by `media_${media_id}`. No manual CTA copy is needed after publishing.

Polling strategy: call every 10–30 seconds until `shouldPoll` is false.

---

## Image, Story, and Carousel examples

Configure the channel first with `POST /api/bridge/content/configure-publish` (set `post_type` + `media_items`), then publish with `POST /api/bridge/instagram/publish`. The publish route posts whatever `post_type` is configured.

### Image post

Requirements: one public HTTPS image URL; captions are supported.

```bash
curl -X POST "http://127.0.0.1:$PORT/api/bridge/content/configure-publish"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{
    "contentId": "content_xxx",
    "platform": "instagram",
    "config": {
      "enabled": true,
      "to_publish": true,
      "selected_account": "ig_account_id",
      "post_type": "image",
      "caption": "New launch is live 🚀",
      "hashtags": ["launch", "contentlead"],
      "media_items": [
        { "type": "image", "url": "https://cdn.example.com/launch-image.jpg" }
      ]
    }
  }'

curl -X POST "http://127.0.0.1:$PORT/api/bridge/instagram/publish"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{"contentId":"content_xxx"}'
```

### Story post

Requirements: one public HTTPS image or video URL; stories have no caption.

```bash
curl -X POST "http://127.0.0.1:$PORT/api/bridge/content/configure-publish"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{
    "contentId": "content_xxx",
    "platform": "instagram",
    "config": {
      "enabled": true,
      "to_publish": true,
      "selected_account": "ig_account_id",
      "post_type": "story",
      "media_items": [
        { "type": "image", "url": "https://cdn.example.com/story-frame.jpg" }
      ]
    }
  }'

curl -X POST "http://127.0.0.1:$PORT/api/bridge/instagram/publish"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{"contentId":"content_xxx"}'
```

### Carousel post

Requirements: 2–10 public HTTPS image/video items; captions are supported.

```bash
curl -X POST "http://127.0.0.1:$PORT/api/bridge/content/configure-publish"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{
    "contentId": "content_xxx",
    "platform": "instagram",
    "config": {
      "enabled": true,
      "to_publish": true,
      "selected_account": "ig_account_id",
      "post_type": "carousel",
      "caption": "Swipe through the full breakdown →",
      "media_items": [
        { "type": "image", "url": "https://cdn.example.com/slide-1.jpg" },
        { "type": "video", "url": "https://cdn.example.com/slide-2.mp4" }
      ]
    }
  }'

curl -X POST "http://127.0.0.1:$PORT/api/bridge/instagram/publish"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{"contentId":"content_xxx"}'
```

---

## Sound / music, and story limitations (important)

**Sound on image / story / carousel — there is no API for music on a photo.** Instagram's Content Publishing API cannot attach a music track to a still image, story, or carousel photo. A photo published as a photo is always silent. To get sound you must publish **video**:

- Provide a `media_item` with `"type": "video"` whose file already contains the audio. That video slide/story/reel will play with sound.
- To turn a still image into a "photo with music", you must first **render image + audio into a short MP4** and then publish that MP4 as a `video` item (reel, video story, or a video slide in a carousel).
  - In the web UI this render happens automatically in the browser (the "Add music" button on an image slide → produces an MP4 → the item becomes `{ "type": "video", ... }`).
  - **From the bridge, the AI must supply an already-rendered MP4 URL** (there is no server-side image+audio render exposed through the API). Point a `media_item` of `"type": "video"` at that MP4 URL.
- In a **photo carousel, music plays only on the individual video slide(s)** — Instagram cannot lay one track across the whole carousel via the API.

```bash
# Carousel where slide 2 has music: supply a pre-rendered MP4 for that slide.
curl -X POST "http://127.0.0.1:$PORT/api/bridge/content/configure-publish"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{
    "contentId": "content_xxx",
    "platform": "instagram",
    "config": {
      "post_type": "carousel",
      "caption": "…",
      "media_items": [
        { "type": "image", "url": "https://cdn.example.com/slide-1.jpg" },
        { "type": "video", "url": "https://cdn.example.com/slide-2-with-music.mp4" }
      ]
    }
  }'
```

**Stories cannot have link stickers or interactive stickers via the API.** Meta's Content Publishing API publishes only plain image/video stories. It **cannot** add link stickers (clickable URLs), polls, quizzes, countdowns, question stickers, or music stickers. Those must be added manually in the Instagram app. (@mention tagging in stories became available July 2025, but link stickers remain unavailable to all API clients.) To drive traffic from stories, use the bio link, the comment→DM CTA automation on feed posts/reels, or a manual reminder workflow.

---

## Scheduling

> **This scheduling endpoint is Instagram-reels only.** YouTube instead accepts native scheduling fields on its publish endpoint (see `youtube.md`); LinkedIn has no scheduler (see `linkedin.md`). A scheduled Instagram reel is published automatically by a background worker that polls on a fixed dispatch interval, so the actual post can land up to a few minutes after the requested slot.

### `POST /api/bridge/instagram/publish/schedule` — Schedule reel

| Body field | Required | Description |
|------------|----------|-------------|
| `contentId` | ✅ | Content ID |
| `selectedAccount` | ✅ | Instagram account ID |
| `wallTime` | ✅ | Local wall time in `YYYY-MM-DDTHH:mm` |
| `timeZone` | | Defaults to `Asia/Kolkata` |
| `caption` | | Optional caption override |
| `hashtags` | | Optional hashtag list |
| `trial_reel` | | **Boolean.** Same semantics as immediate publish — served only to non-followers, hidden from grid. See "🛑 MANDATORY: Trial Reels" callout in the Publish section above. If user says "trial", ALWAYS ask which meaning before scheduling. |
| `trial_graduation_strategy` | | Only meaningful with `trial_reel: true`. **Default `"manual"`.** Never auto-graduate without explicit user consent. |

**Slot constraints (enforced server-side):** `wallTime` must be a minimum lead time in the future AND snapped to a fixed slot boundary. Both are server-configured minute values that **can change**, so do not hard-code them — if your time violates either rule, the request is rejected with a message that states the exact required lead time and slot size. Read that message, round your time up to the next slot boundary, add the minimum lead, and retry.

> ### ⚠️ Set the CTA BEFORE you schedule — otherwise the published reel has NO comment automation
> Scheduling does **not** create CTA/DM automation. When the slot fires, the background worker only *promotes* a **pre-existing draft CTA** — the one keyed by `contentId` in the `ContentLeadCTA` container — onto the live Instagram `media_id`. **If no draft exists at publish time, the reel goes live with no automation, and this flow cannot attach it retroactively** (you would have to configure it manually on the live post using its real `media_id`).
>
> **Therefore, before calling `publish/schedule`, first call `POST /api/bridge/instagram/automation` with `action:"update_cta"`, `contentId`, and `containerName:"ContentLeadCTA"`** (see the CTA & DM Automation section below, and Workflow 3 in `workflows.md`). This is the single most common reason a scheduled reel ends up with "No automation set up."
>
> **🛑 Do not invent the CTA copy or links.** If the user hasn't given you the DM text, destination URLs, button labels, and public reply lines verbatim, present a grouped preview and get explicit confirmation before firing `update_cta`. Fabricated URLs (e.g. guessing a `/guide` landing page that doesn't exist) will send real followers to broken pages. See the "🛑 MANDATORY: Confirm CTA content with the user" callout under `update_cta` below.

### `PATCH /api/bridge/instagram/publish/schedule` — Reschedule

Body: `contentId`, `wallTime`, optional `timeZone`, optional `selectedAccount`. Rejects if publishing has started. The same slot constraints as the POST above apply.

### `DELETE /api/bridge/instagram/publish/schedule` — Cancel schedule

Body: `contentId`, optional `cancelled_reason`. Cancels a scheduled reel and releases the slot. Rejects if publishing has started.

### `GET /api/bridge/instagram/publish/scheduled-status` — One content schedule state

Query: `contentId=<id>`. Returns the reel's scheduler fields, including `status`, `publish_state`, `media_id`, `published_url`, `error_message`, and `publish_progress`.

**`publish_state` lifecycle** — a scheduled reel advances through these values as the worker processes it (poll this endpoint to track progress):

| `publish_state` | Meaning |
|-----------------|---------|
| `scheduled` | Waiting for its slot |
| `claimed` | Worker has picked it up |
| `creating_container` / `container_created` | Building the Instagram media container |
| `container_processing` / `container_ready` | Instagram is transcoding the media |
| `publishing` | Container is being published to the feed |
| `published` | ✅ Live — `media_id` and `published_url` are set |
| `failed` / `quarantined` / `publish_outcome_unknown` | Needs attention — check `error_message` |

The pipeline is resumable and idempotent: a crashed/stalled reel is re-picked-up automatically on the next dispatch and continues from its last state, so you will not get a double-post.

### `GET /api/bridge/instagram/publish/list` — List scheduled/in-flight reels

Query: `states?`, `accounts?`, `sort?`, `limit?`. Each item includes `publishState` (same values as the table above) so you can render live progress.

---

## CTA & DM Automation

> **Multi-tab note:** CTA settings are contentId-scoped/mediaId-scoped, not tab-scoped. Do not pass `tabId` to automation endpoints. `tabId` is only for editor `/api/execute` commands; see `../contentlead/multi-tab.md`.

### CTA storage model

CTA automation uses two Cosmos containers:

- **`ContentLeadCTA`** — draft container used by the Content editor UI before publish. Pre-publish CTA is keyed by `media_${contentId}`.
- **`ConfigurationData`** — production container used by the Instagram webhook when live comments arrive. Post-publish CTA is keyed by `media_${realIGMediaId}`.

Set CTA before publishing with `contentId` and the default `containerName: "ContentLeadCTA"`. The draft is auto-promoted to the production `ConfigurationData` container (keyed by the real Instagram `media_id`) at publish time, so agents never copy it manually. **This auto-sync happens on BOTH publish paths:** the immediate `publish/status` flow syncs when it receives the media ID, and the **scheduled** flow syncs inside the background worker when the slot fires. In both cases the draft must already exist — see the ⚠️ callout in the Scheduling section.

### `GET /api/bridge/instagram/automation` — Get CTA config

| Query | Description |
|-------|-------------|
| none | Summary of all accounts |
| `account=<accountId>` | Rules for that account |
| `mediaId=<id>` | CTA keywords/DM template for that post |

### `POST /api/bridge/instagram/automation` — Update CTA & automation

Three actions are supported.

#### Action: `toggle`

| Body field | Required | Description |
|------------|----------|-------------|
| `action` | ✅ | `toggle` |
| `accountId` | ✅ | Account to toggle |
| `enabled` | ✅ | `true`/`false` |

#### Action: `update_rules`

| Body field | Required | Description |
|------------|----------|-------------|
| `action` | ✅ | `update_rules` |
| `accountId` | ✅ | Account to update |
| `automationRules` | ✅ | Array of rule objects |

Each rule: `{ "triggerKeywords": ["free", "link"], "dmTemplate": "Here's your link: ...", "commentReplyTemplate": "Check DMs!", "enabled": true }`.

#### Action: `update_cta` (most common)

> ### 🛑 MANDATORY: Confirm CTA content with the user before writing it
> The CTA is what real followers see and click on. **The AI must NOT invent the DM copy, destination URLs, or button labels on its own** unless the user explicitly provided all of them. If ANY of the following are not supplied verbatim by the user, STOP and ask before calling `update_cta`:
>
> - **Trigger keywords** (`contains`) — words followers must comment to activate the DM
> - **DM message text** (`messageBody`) — the exact text the user will read in their DM
> - **Every button** (`buttons[]`) — both `label` (max 20 chars, shown as CTA text) and `url` (real destination)
> - **Comment auto-replies** (`commentReplies`) — public replies visible on the post
> - **Follow-gate copy** (`followReply` + `followButtonText`) if `enableFollowGate: true`
>
> **How to confirm** — present a single grouped preview and ask the user to approve or edit each field before you send the API call. Example:
>
> ```
> I'm about to set this comment-DM automation. Please confirm or edit:
>
>   • Trigger keywords: ["sfx", "guide"]
>   • DM message: "Here's your SFX pack: https://…"
>   • Button 1: "Get the SFX Guide" → https://…
>   • Button 2: "Follow @ailead.ai"   → https://instagram.com/ailead.ai
>   • Public replies: "Sent! Check DMs 📩" · "…"
>   • Follow-gate: ON → "Follow @ailead.ai first, then comment again"
>
> Approve, or tell me what to change?
> ```
>
> **Do not use `ask_user` for each field individually** — one grouped confirmation is enough. **Never guess URLs** (e.g., a "guide" landing page) — if the user hasn't said the URL exists, ask; do not fabricate `contentlead.in/whatever-guide` or similar. If the user says "just use my usual CTA", still show the resolved values and ask them to confirm before firing.
>
> This rule applies to both the immediate publish path (`POST /api/bridge/instagram/publish`) AND the scheduled path (`POST /api/bridge/instagram/publish/schedule`).

| Body field | Required | Description |
|------------|----------|-------------|
| `action` | ✅ | `update_cta` |
| `contentId` or `mediaId` | ✅ | Content ID before publish, real media ID after publish |
| `contains` | ✅ | Array of trigger keywords |
| `messageBody` | ✅ | DM text; converted to Messenger button-template payload when `buttons` are present |
| `buttons` | | Array of `{label, url}` pairs |
| `commentReplies` | | Array of public auto-replies |
| `enableCommentReply` | | Enable auto-reply to comments |
| `enableFollowGate` | | Require follow before DM |
| `followReply` | | Message if user has not followed |
| `followButtonText` | | Button text, e.g. `Follow @myhandle` |
| `containerName` | | Default `ContentLeadCTA` |
| `syncToProduction` | | Copy to production immediately when `mediaId` is a real Instagram media ID |

```bash
curl -X POST "http://127.0.0.1:$PORT/api/bridge/instagram/automation"   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{"action":"update_cta","contentId":"content_xxx","contains":["free","link","send","guide"],"messageBody":"Here is your free guide: https://mysite.com/guide","buttons":[{"label":"Download Guide","url":"https://mysite.com/guide"}],"commentReplies":["Thanks! Check your DMs 🎁","Sent! Look in your inbox 📩"],"enableCommentReply":true,"enableFollowGate":true,"followReply":"Follow us first, then comment again to get the guide!","followButtonText":"Follow @myhandle","containerName":"ContentLeadCTA","syncToProduction":false}'
```

> **⚠️ Set CTA before publishing.** Call `POST /api/bridge/instagram/automation` before `POST /api/bridge/instagram/publish`.

---

## Error Handling

| Error | When | Fix |
|-------|------|-----|
| 409 `already published` | Content already published | Check `GET /api/bridge/content/:id` first |
| 409 `publish in progress` | Container still processing | Wait and poll status |
| `token_expired` | IG token expired | User must reconnect in ContentLead UI |
| `missing_params` | Required fields missing | Check endpoint tables above |
| Video URL unreachable | SAS URL expired | Check `sasExpiresAt`, get new URLs |

## Tips

- Always set CTA before publishing; status polling auto-syncs draft CTA to production when the real Instagram media ID lands.
- Poll every 15s; faster polling does not speed up processing.
- Check token health with `GET /api/bridge/instagram/validate?account=...` if publish fails with auth errors.
- Always publish with `contentId` for dashboard tracking.
