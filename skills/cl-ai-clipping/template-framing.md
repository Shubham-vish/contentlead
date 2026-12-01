# Editor-native clip templates and source framing

Use this for the editor's **Clips** templates and **Frame sources** pane, not a
separate composition tool. The existing main preview is the output; the optional
source pane edits which part of each recording fills each destination.

## Discover before editing

Follow `cl-editor` startup/targeting. Require the intended tab's live renderer
capabilities to advertise the commands below. The installed Desktop catalog and
`GET /api/skills` alone do not prove the loaded renderer supports them. If absent,
report that the matching frontend/Desktop update is needed; do not invent a
fallback, reload another session's tab, or overwrite the project.

Send these through authenticated `POST /api/execute`, with explicit `tabId` on
every envelope. All commands except `clips.listTemplates` require
`params.expectedContentId`. Timeline reads/previews require a hydrated project;
edits additionally require write readiness.

| Command | Parameters beyond `expectedContentId` | Effect |
|---|---|---|
| `clips.listTemplates` | Empty params `{}`; no content assertion | List template IDs, aspect/canvas, roles, text slots and caption preset |
| `clips.getState` | `timeMs` | Inspect active sources, instances, text slots, canvas and pending framing |
| `clips.getPanelState` | None | Read content-scoped pending template/text, category, scope, marks, source-pane width and preview mute |
| `clips.setPanelState` | Optional `templateId`, `category`, `scope`, `marks`, `slots`, `sourcePaneWidth`, `previewMuted` | Set native panel controls only; does not apply a template or save a project |
| `clips.saveMarks` | Optional `marks:{in,out}` (timeline ms; default = panel marks), `name`, `note`, `templateId`, `includeCaptions`, `requestId` | Same as pressing **C**: save In–Out as a shortlist moment via the native `shortlist` save; no timeline change, no draft |
| `clips.previewTemplate` | `templateId`, optional `range`, `slots`, `resizeCanvas` | Plan; return `previewToken`, summary and changed/deleted IDs |
| `clips.applyTemplate` | Identical preview inputs plus `previewToken`, `confirm:true` | Commit reviewed template in one undo step |
| `clips.previewTemplateRemoval` | Optional `range` | Preview decoration removal |
| `clips.removeTemplate` | Identical removal inputs plus `previewToken`, `confirm:true` | Remove decoration/tags, retain video framing and caption styling |
| `clips.beginFraming` | `itemId`, `timeMs` | Open native framing for that clip instance; refuses an existing session |
| `clips.updateFraming` | `sessionId`, `previewToken`, changes below | Update pending source/output preview, not saved timeline |
| `clips.trackFace` | `sessionId`, `previewToken`, optional `selectedSlot`, `sampleRate` (1-8/s, default 2) | Desktop only, Keyframes mode: detect faces in the scene and preview crop keyframes following that slot's face; returns a new `previewToken`, `trackItemId`, `trackedKeyframes` |
| `clips.applyFraming` | Latest `sessionId`, `previewToken`, `confirm:true` | Commit exactly reviewed framing in one undo step |
| `clips.cancelFraming` | Latest `sessionId`, `previewToken` | Discard that pending session, never roll back other timeline edits |

## Panel controls and draft template choice

Open the panel with `ui.openTab`, params
`{"expectedContentId":"<clip-project>","tab":"clips"}`. The 14 `clips.*` commands
operate on the same controls and planners as this native panel.

`clips.setPanelState` accepts `category` (`all`, `solo`, `duo`, `screen`, `story`,
`audiogram`, `square`) and `scope` (`all`, `selection`, `marks`). Selection scope
requires selected timeline items. `marks:{in,out}` uses timeline milliseconds,
replaces both marks, and requires Out after In; `{}` clears them. Marks scope
requires both boundaries. `slots` merges pending decoration text.
`sourcePaneWidth` is a percentage from 25 to 60; `previewMuted` toggles only the
existing output-preview mix, never the saved/exported clip audio. Panel receipts
use `stateScope:"editor-ui"` and `saveRequired:false`. Pending text/marks are
content-scoped UI state, not durable project data.

`clips.saveMarks` (keyboard **C** in the open Clips panel) saves In–Out as a
moment in the episode shortlist. The whole range must sit inside one recording
clip on the timeline whose saved project has a source-scoped transcript; the
words fully inside the range are sent through the same `action:"save"` request
as Transcript → *Save selected moment*, so the server re-validates them. Pass a
stable `requestId` when retrying. The receipt uses `stateScope:"saved-server"`,
`timelineChanged:false`. Saved moments and the In–Out marks appear as coloured
bands under the timeline ruler (violet = moment, green = clip draft created,
amber = In–Out); clicking a band seeks there and makes it the In–Out range.
Refused in clip drafts in the UI (save moments from the episode).

Setting the panel does **not** implicitly feed a later bridge template apply.
Read the panel state and pass the reviewed `templateId`, `slots` and explicit
`range` to `clips.previewTemplate`, then repeat those inputs for apply.

For saved shortlist drafts, `production.createDraft` accepts optional
`clipTemplateId` alongside `candidateId` (accepted and selected first). Discover
the ID with `clips.listTemplates`. Omitting it preserves the candidate's choice;
`null` selects no template before creation begins. Creation freezes the choice:
same-template retries recover the draft, but changing/clearing the template
after creation starts is rejected. Open the returned draft explicitly, then use
the `clips.*` workflow for later edits. See `cl-production` for saved-server
scope, review and retry rules.

## Apply a template

`range` is `{start,end}` in **timeline milliseconds**, not original-media time.
Omitting it uses the source-video extent. Prefer an explicit reviewed range.
Template application may split source videos at the range edges; use returned
IDs and fresh state afterward, not a guessed ID.

`slots` contains optional text strings: `hook`, `title`, `speakerA`, `speakerB`,
`handle`, `cta`. These are **decoration text**, not media assignments. Omitted
`slots` preserve the editor's current slot text. Inspect `summary.missingRoles`;
automatic role suggestions are not face recognition or verified identity.

`resizeCanvas` defaults to false. If aspects differ, obtain consent and preview
with `resizeCanvas:true`: this changes the **whole project's canvas**, not just
one scene.

```json
{
  "tabId": "<target-tab>",
  "type": "clips.previewTemplate",
  "params": {
    "expectedContentId": "<clip-project>",
    "templateId": "duo-stacked-hook",
    "range": {"start": 0, "end": 10000},
    "slots": {"hook": "The key takeaway"}
  }
}
```

Review the plan, then send `clips.applyTemplate` with precisely those params
plus the returned `previewToken` and `confirm:true`. Changed inputs, locks,
supplemental animation or timeline state invalidate the token. An uncertain
timeout requires inspecting state, not blindly resubmitting.

## Assign recordings and crop regions

Call `clips.getState` at a time inside the clip. Choose a template/framed video
item as `itemId`, then `clips.beginFraming`. Its receipt includes `sessionId`,
`previewToken`, `readyToApply`, and `request` with destination slots, range and reference audio.
Use returned slot IDs; do not assume every template uses A/B.

An update may contain:

- `slots`: array of `{id, sourceId?, region?, resetCrop?}`. `sourceId` is an
  existing **timeline video item ID**, never a file path or URL; `null` clears
  the assignment. Missing destinations may be assigned over several updates;
  incomplete previews report `readyToApply:false` and cannot be applied.
  Replacing a source resets its crop unless an explicit region is supplied and
  clears alignment consent; reconfirm alignment for different recordings.
  One recording can fill several slots;
  different recordings can fill different slots. Each source must cover the
  entire scene. Import/trim/align new media on the timeline **before** beginning
  framing.
- `region`: normalized original-recording `{x,y,w,h}`, all within `[0,1]`, with
  positive width/height and no overflow. Native geometry fits the region to the
  destination aspect. Read the returned region for the actual fitted result.
  `resetCrop:true` recenters/fits that source; do not combine it with `region`.
- `selectedSlot`: destination shown in the source pane. Selection-only updates
  work with incomplete assignments and in either crop mode without a `frame`.
- `referenceId`: existing video/audio timeline item supplying the one audio
  reference; `referenceVolume`: 0-100; `audioEnabled`: true/false. This controls
  saved clip audio, not the output player's temporary preview mute.
- `synchronized:true`: explicit confirmation that **different recordings are
  already aligned** on the timeline. It does not perform synchronization: align
  first with `podcast.detectSync` (audio-based offset estimate, Desktop) →
  `podcast.previewSync` → `podcast.applySync` (see cl-production) or explicit
  timeline moves.
  Confirm actual offsets first; do not set it merely to bypass the guard.
- `linkTimeline`: opt into coordinated timeline moves/cuts, or turn managed
  linking off. Do not assume every clip should be linked.
- `preservePlacement`: true keeps current destination placement; false resets
  it to the template placement. Cropping and layout placement are separate.

```json
{
  "tabId": "<target-tab>",
  "type": "clips.updateFraming",
  "params": {
    "expectedContentId": "<clip-project>",
    "sessionId": "<returned-session>",
    "previewToken": "<latest-token>",
    "selectedSlot": "speakerB",
    "slots": [
      {"id": "speakerA", "sourceId": "<wide-recording-item>",
       "region": {"x": 0.05, "y": 0.1, "w": 0.4, "h": 0.7}},
      {"id": "speakerB", "sourceId": "<wide-recording-item>",
       "region": {"x": 0.55, "y": 0.1, "w": 0.4, "h": 0.7}}
    ],
    "referenceId": "<wide-recording-item>",
    "audioEnabled": true,
    "referenceVolume": 100,
    "linkTimeline": false,
    "preservePlacement": true
  }
}
```

Every successful update returns a **new token**. Use the latest receipt for
subsequent update/apply/cancel. Invalid updates preserve the previous session.
UI edits also invalidate older tokens. `clips.getState` returns the latest
session receipt; if the underlying timeline changed, cancel and reopen rather
than treating a fresh token as permission to apply an obsolete origin.

## Optional crop motion and export boundary

`mode:"keyframes"` requires an integer global timeline `frame` for crop edits
and edits **only the selected crop**. Selecting a destination or entering
keyframe mode alone does not require a frame. Assign sources/audio/links in Static mode
and apply first. Then reopen, select the destination and add crop regions at
reviewed frames. Switching modes while dirty is rejected: Apply or Cancel first.

**Source-framing motion keyframes export through the Desktop renderer only.**
Receipts report `exportable:true` plus `exportTargets`: `["desktop"]` in keyframe
mode, all targets in Static mode. Preflight blocks motion for cloud/browser-fast
and for Desktop builds whose render contract lacks
`constraints.sourceFramingMotion`. These fields concern framing motion only, not a
certification that every other project effect/media will export; check that with
`render.validate` `{target:"cloud"}` (or `"desktop"`), which reports
`source-framing-motion` and other blockers in `checklist.exportIssues`. For non-Desktop
export use Static framing; reopening motion and applying an explicit Static update
removes the managed crop-motion keyframes while preserving unrelated animation.
The conversion uses the visible crop at the supplied global `frame`, or the
current player frame if available; the frame must lie inside the scene.

**All scenes (`allScenes:true`, UI: Edit options → Use these crops in all scenes):**
Static only. Apply also re-crops the clip instance's other scenes where the same
slot shows the same recording; each keeps its own frame placement, timing and
transform. Keyframed scenes are skipped; locked ones, or ones with crop/size
keyframes or camera effects, refuse the whole Apply. Receipts list
`copiedSceneIds`. An unlinked cut keeps one clip instance; a linked cut makes two
clips, so their scenes are not shared.

**Face tracking (`clips.trackFace`, UI: Keyframes → Track face):** after static
sources are applied, reopen framing, switch to `mode:"keyframes"`, set the slot's
zoom with a crop, then track. The Desktop `/api/media/face-detect` samples the
recording over the scene; the planner follows the face nearest the slot's current
crop centre (then the previously followed face), keeps the slot zoom, holds inside
a 4% dead zone, waits at least 0.6 s between moves and eases each move over 0.4 s.
It replaces only that slot's `width/height/crop.x/crop.y` framing tracks, never
other animation. Nothing commits until `clips.applyFraming`; export targets stay
`["desktop"]`. No faces in the scene fails with nothing changed. The bridge
timeout is 180 s. The older right-click Face Track (`face-track-store`, splits
and camera effects) is a separate feature; do not mix it with source framing.

After Apply, items remain normal timeline media: cuts, trims, moves, animation
and optional links use existing editor commands. Apply/Cancel pending framing
before those edits, save or export. Inspect the final main preview with
`query.previewFrameAt` and require stabilization; to see the hook bar/captions
too, use `GET /api/screenshot?mode=preview&tabId=<id>&timeMs=<ms>`
(`includesOverlays:true`). `saveRequired:true` means the
timeline changed, **not** that cloud save happened: use `editor.save` and inspect
its complete receipt, then the normal export preflight/render flow.
