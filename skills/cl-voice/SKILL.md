---
name: cl-voice
description: Voice cloning and expressive text-to-speech for ContentLead. Discover models, moods and vocal reactions; direct and compare raw dialogue takes, preserve breaths and timing, verify UI history, distinguish synthesis from optional processing, and add approved measured audio to an explicitly targeted track. Uses the authenticated Desktop Voice Lab bridge.
tags: voice, tts, text-to-speech, clone, cloning, voiceover, narration, speech, audio, bridge, minimax, emotion, laughter, breath
---

# Voice Cloning & Text-to-Speech (via Desktop Bridge)

> **Connection gate:** Follow `cl-editor/infrastructure.md` for fresh private
> discovery and bounded authenticated health checks. Missing discovery is not
> proof that the app is stopped; file presence is not readiness. Launch only
> when the task authorizes it, never for a source-only audit. Do not reload,
> switch origins or contact providers merely to check these instructions.

Clone a voice, synthesize narration, and add it to the timeline — all through the
local SkillTown Desktop **voice bridge**. Every call is a single HTTP request with
one bearer token. The bridge uses the same `/api/voice-lab/*` routes as the UI:
capability checks, owned clone names/previews, and generation history all match.
Provider credentials stay server-side. **No hand-copied JWT or RPC framing.**

> Discover these endpoints through `/api/capabilities`. If options/history/rename/preview
> is missing, the desktop process needs an updated build/restart. Skill availability
> alone does not prove route availability. Never fall back to `/api/ai/*` for voice:
> that bypasses UI persistence. `voice.generate` is not an `/api/execute` command.

## 0. Setup — one-time per shell

```bash
# Read privately; no eval, shell tracing, or printing discovery JSON.
PORT=$(python3 -c 'import json,pathlib; print(json.loads((pathlib.Path.home()/".skilltown-desktop/api.json").read_text())["port"])')
TOKEN=$(python3 -c 'import json,pathlib; print(json.loads((pathlib.Path.home()/".skilltown-desktop/api.json").read_text())["token"])')
export API="http://127.0.0.1:$PORT"

# Auth uses the Bearer scheme for these bridge routes:
export AUTH="Authorization: Bearer $TOKEN"

# Sanity: voice features need a signed-in cloud session (cookie auth).
curl -s "$API/api/health" -H "$AUTH" | python3 -c "
import sys,json; d=json.load(sys.stdin)
print('cloud.authenticated =', d.get('cloud',{}).get('authenticated'))"
# Health/liveness is not proof of cloud login. Null means unknown.
# GET /api/app/auth distinguishes signed in (200) from signed out (401).
# Check status without printing account data; ask the user to sign in on 401.
```

If discovery is unavailable, follow the connection gate above. Do not infer
process state or start/restart the app automatically.

## 1. Endpoint reference

All routes require `Authorization: Bearer <token>`. Bodies are JSON.

| Method | Path | Body / Query | Returns |
|--------|------|--------------|---------|
| `GET` | `/api/bridge/voice/options` | Optional `?refresh=1` bypasses the web cache; read-only, no generation charge | `{ options_version, default_model, default_format, default_speed, models:[{id,label,emotions,tags,formats,speed,max_text_chars}] }` |
| `GET`  | `/api/bridge/voice/voices` | `?voice_type=all\|system\|voice_cloning` | `{ voices:[{voice_id, display_name?, voice_name?, preview_audio_url?, ...}], count }` |
| `POST` | `/api/bridge/voice/generate` | `{ text, voice_id, voice_name?, speed?, format?, model?, emotion? }` | `{ audio_url, format, duration_seconds?, history_id, model, emotion, speed, owner_user_id, options_version, provider_trace_id? }` |
| `POST` | `/api/bridge/voice/upload` | `{ filePath }` (absolute local audio path) | `{ url, size_bytes, mime, file_name }` |
| `POST` | `/api/bridge/voice/clone` | `{ audio_url, voice_name?, display_name?, voice_id?, demo_text? }` | `{ voice_id, cloned_voice_id, display_name, details? }` |
| `POST` | `/api/bridge/voice/upload-and-clone` | `{ filePath, voice_name?, display_name?, voice_id?, demo_text? }` | Clone result plus `{upload_url, upload}` |
| `GET` | `/api/bridge/voice/history` | `?page=1&pageSize=20` (1-100) | `{ items, pagination:{page,pageSize,total,hasMore} }` |
| `DELETE` | `/api/bridge/voice/history` | `?id=<history-id>` | `{ success:true }`; does not delete timeline items |
| `POST` | `/api/bridge/voice/voices/:voice_id/rename` | `{ display_name:string\|null }` | `{ voice_id, display_name }` |
| `POST` | `/api/bridge/voice/preview` | `{ voice_id, text?, fresh? }` | `{ audio_url, duration_seconds?, cached }`; uncached/custom previews cost credits |
| `POST` | `/api/bridge/voice/delete` | `{ voice_id, voice_type? }` | `{ status, voice_id, created_time }` |
| `DELETE` | `/api/bridge/voice/voices/:voice_id` | `?voice_type=voice_cloning` | `{ status, voice_id, created_time }` |

Notes:
- `voice_type` defaults: list → `all`; delete → `voice_cloning`.
- Read supported output `formats`, speed range and text limit from `/options`. Initial output formats are MP3/WAV/FLAC, not AAC; `audio_format` is a bridge alias and must agree with `format` if both are sent.
- Invalid speed/format/model/emotion is rejected, not clamped, substituted or silently dropped.
- Initial text limit is **5000 characters** per generate call; obey the selected model's advertised `max_text_chars`.
- Cloning input accepts `.wav .mp3 .m4a .flac .aac .ogg/.opus` (mime auto-inferred).
- Local upload uses `/api/upload-blob`, whose server limit is **10 MiB** per file. Desktop `/upload` and `/upload-and-clone` reject larger files before reading/uploading bytes (`400 file_too_large`). Trim/compress the approved reference first.
- Only clone the user's own voice or a voice they have permission to reproduce. Uploading sends the recording to hosted storage and cloning sends it to the provider; get approval before that disclosure, not just before deletion.
- `audio_url` for clone must be **publicly reachable** — upload local files first.
- Supply `voice_name` when cloning so the UI shows a meaningful name rather than a raw provider ID.
- Writes notify open same-origin Voice Lab panels; history/voice lists also refresh on focus. No timeline insertion happens automatically.
- Check `history_id` / `cloned_voice_id` to confirm persistence. `persistence_error` explicitly identifies provider success with a failed library save. Preserve the successful output/voice ID and report the persistence failure; never blindly re-generate/re-clone.

## 1a. Expressive dialogue: discover, author, validate, generate

**Read [expressive-dialogue.md](expressive-dialogue.md)** for delivery choices,
bounded A/B auditions, raw-audio assembly, review gates and the processing map.
Default to **raw audio first**. Section 3b is optional cleanup, not a step to run
on every generated line. A quiet breath or hesitation can be the performance.

1. Read `/api/capabilities` and `GET /api/bridge/voice/options` before authoring
   expressive requests. Missing/failed options means stop and report that the
   services need updating; do not strip the mood or use a generic AI proxy.
   Skill delivery through `/api/skills` does not install updated handlers.
2. Select an advertised model, normally `default_model`. Use only that entry's
   `emotions`, `tags`, `formats` and limits. The backend owns this reviewed registry;
   it does not automatically discover future provider features.
3. Keep spoken dialogue, delivery choices and visual directions separate.
   Choose a supported mood for each line. Insert exact supported reaction tokens
   such as `(sighs)` where the reaction belongs. Never send prose such as
   `[looks away sadly]` as if it were a supported synthesis instruction.
4. Generate explicitly through `/api/bridge/voice/generate`. One emotion per
   request; split turns if the mood changes. Auto means omit `emotion` or send
   `null`, **not** the strings `"auto"` or `"neutral"`.
5. Check the returned `model`, `emotion`, `speed`, `format`, `history_id` and any
   persistence warning. These are resolved settings **sent by the backend**,
   not an independent provider attestation of perceptual quality. Read the history
   back, download the audio, measure its duration and audition it.
6. Place the measured audio before building timing/captions. A sigh/exhale must
   exist in the recording; padded silence and a visual acting note do not create
   it. Keep natural breaths when tightening. ASR may transcribe laughter as
   words; review caption content/timing against the actual audio.

Example request, **only after the current options advertise these choices**:

```json
{
  "text": "(sighs) One more trade. I'll win it back.",
  "voice_id": "<authorized-voice-id>",
  "model": "speech-2.8-hd",
  "emotion": "sad",
  "speed": 1,
  "format": "wav"
}
```

The initial expressive default is `speech-2.8-hd`. Its mood options include
happy/sad/angry/fearful/disgusted/surprised/calm and its advertised tags include
laughter and breathing. **Whisper is not supported on this model.** Do not infer
support for another model from these examples, or substitute one without approval.
The shared Voice Lab/editor form provides **Mood** and **Insert reaction** controls;
voice cloning remains separate and existing authorized voice IDs can be reused.
Built in Nov 2026 (session `a910c799-dcea-49f1-9f8d-2d581cc6c87d`): the panel remembers the
selected voice and tab, **Insert reaction** inserts at the text caret, and session history is
searchable with the latest take kept visible. Check the running build before you promise any of these.

**Hinglish numbers:** Hinglish speakers say numbers in English. Hindi voices and
Hindi clones read digits in Hindi (`75` → "पचहत्तर", `91%` → "इक्यानवे"), so in the
`text` write numbers as English words in Latin script (`seventy-five rupees`,
`ninety-one percent`). Never use Hindi number words. Captions can still show digits.

Unsupported combinations return HTTP 400 with `code`, `field` and relevant
`allowed` values. Refetch `/options?refresh=1`, explain the mismatch and revise the request;
do not automatically spend credits on a replacement take. An uncertain transport
failure or `speech_settings_unverified` may include already-generated
`audio_url`/`history_id`: retain them and reconcile, never blindly retry.
Older history with missing model settings is **unrecorded**, not proof of a match.
`owner_user_id` is assigned by the authenticated server, never a request parameter.
The UI can retain unsaved audio locally for that account, but this is not a saved
library entry. Download it: signed URLs expire, and unavailable/full browser
storage must show an explicit recovery warning rather than promising persistence.

## 2. List voices

```bash
# Preset (system) voices — no cloning needed, use immediately
curl -s "$API/api/bridge/voice/voices?voice_type=system" -H "$AUTH" \
  | python3 -c "import sys,json;[print(v['voice_id'],'—',(v.get('description') or [''])[0][:60]) for v in json.load(sys.stdin)['voices']]"

# Your cloned voices
curl -s "$API/api/bridge/voice/voices?voice_type=voice_cloning" -H "$AUTH" \
  | python3 -c "import sys,json;d=json.load(sys.stdin);print('cloned voices:',d['count']);[print(' ',v['voice_id']) for v in d['voices']]"
```

Well-known preset voices: `English_expressive_narrator` (British male, audiobook),
`English_radiant_girl` (American female). Always list first to get current ids.

## 3. Generate speech (voiceover) → add to timeline

```bash
# 1. Synthesize
OUT=$(curl -sX POST "$API/api/bridge/voice/generate" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"text":"Welcome to ContentLead — your AI video editor.",
       "voice_id":"English_expressive_narrator","voice_name":"Narrator","speed":1.0,"format":"mp3"}')
URL=$(echo "$OUT" | python3 -c "import sys,json;print(json.load(sys.stdin)['audio_url'])")

# 2. Download into an allowed media dir (SAS URL — grab it now)
OUTFILE=~/Downloads/voiceover.mp3
curl -sfL "$URL" -o "$OUTFILE"

# 3. Inspect actual duration (fallback when duration_seconds is absent/invalid).
# Load cl-editor startup + audio-gain-eq before timeline editing.
DURATION_MS=$(ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 "$OUTFILE" \
  | python3 -c 'import sys,math; s=float(sys.stdin.read()); assert math.isfinite(s) and s>0; print(round(s*1000))')
# Set TAB_ID from GET /api/tabs; pick an existing audio track or create one explicitly.
curl -sX POST "$API/api/execute" -H "$AUTH" -H "Content-Type: application/json" \
  -d "$(python3 -c "import json;print(json.dumps({'type':'editor.addAudio','tabId':'$TAB_ID','params':{'src':'$OUTFILE','name':'Voiceover','trackName':'Narration','from':0,'duration':int('$DURATION_MS'),'volume':90}}))")"
# Verify item/timing from the response, then editor.save with the same tabId.
```

> Media server allowed dirs include `~/Downloads`, `~/Movies`, `~/Documents`,
> `~/Music`, `~/Codes`, etc. Save the mp3 there so the timeline can play it.
> Voiceover/narration volume guideline: **80–100** (see `remotion/rules/sfx-and-audio`).

**UI verification:** `GET /api/bridge/voice/history` must contain the returned
`history_id` with its text, voice name, URL and duration. The same record appears
under AI Generate → Voice → **History**, directly below **Latest generation** (both stay visible, no history tabs). `GET /api/bridge/voice/voices?voice_type=voice_cloning`
must contain the cloned ID/name shown under Clone voice. Listing and history are
read-only; generation, cloning and uncached preview consume credits. Do not use
paid operations as speculative health checks.

## 3a. Replace a video's voice in the editor sidebar

Video context menu **Replace voice...**, **Properties > Audio > Replace Voice**,
and a generated video's Replace voice action all open **AI > Voice** in the
right sidebar. This reuses Voice Lab's voice picker, generation controls and
history; it is not a separate modal or a second voice library.

- **Generate:** reuse the original transcript, choose a voice and explicitly
  generate WAV. This consumes generation allowance and saves to normal history.
- **Saved speech:** browse/search the paginated history and choose **Use this audio**.
- **Upload:** choose a local audio/video recording or a timeline audio/video clip.

**Use this audio** collapses the picker and focuses the chosen recording;
**Change audio** reopens it. Selection does not generate or apply anything.
The normal Voice generator's unfinished script and speed survive opening and
backing out of replacement.

Saved/uploaded speech must contain the same words and language. **Get transcript
text...** opens the original script; **Copy text** contains no timestamps.
**Transcribe selected speech** runs only on explicit request. It extracts just
the pinned source trim (0.1–60s) at original speed as 16kHz mono PCM WAV, uploads
that audio, and fills the replacement script synchronously. Remote recordings
may need downloading locally first. **Speech language** defaults to Hindi;
choose Auto-detect for other languages. Hindi avoids Urdu-script misdetection
on short Hindi phrases. Translation is off; review spelling before generating.
The cloud call is `POST /api/ai/transcribe_short_video` (Azure OpenAI Whisper),
not the full-source `/analyze_audio` flow. It creates no captions and does not
overwrite full-source transcripts. Progress and cancellation are available;
stale trim/draft results are discarded. Failed extraction never uploads the
whole recording. An old desktop extractor requires updating/restarting.
Saved transcript reuse excludes cut-through words and warns to trim at a pause.
The local extraction IPC uses `outputFormat:"wav"`; this is not a new
`/api/execute` command. Agents can call the existing
`/api/bridge/ai/transcribe/short` on an already-hosted selected audio file.

**Simple word matching (Hindi):** new drafts default to **Match words & preview**.
Use **Set up word matching** once to download the local engine/model (several GB).
It matches original and replacement words and adjusts pauses at native voice
speed, rather than stretching dialogue into a video tail. No paid regeneration
or audio upload. Other languages are not supported by this first word matcher.
An optional transcript must be Devanagari; otherwise the original is recognized
locally. Uncertain/missing words or words that cannot fit naturally fail visibly.
The final WAV's recognized starts must be within 80ms of their target; this is
not a visual lip-sync score. Duration/spelling warnings still require listening.

In **Fix a phrase**, click the first and last word, then **Resync selected words**.
Use **A little earlier / A little later** for 40ms nudges, or **Undo last
correction**. Resync resets selected timing; every retry uses raw speech, not
another stretch of the current preview. Other phrases remain unchanged.
If a correction touches a neighbour, include that word too. Repeated resets
are idempotent; nudges accumulate only position (bounded to +/-400ms).

API: discover `alignmentModes` containing `words`, `supportsWordRepair:true`,
and `wordSync.status`. If needed, explicitly `POST /api/timing-align/word-setup`
and poll capabilities until `wordSync.status:"ready"`. Full preview uses normal
reference/new sources and ranges, `alignmentMode:"words"`, optional
`wordTranscript`, `outputVideo:true`. To retry, keep the **same raw sources,
ranges and transcript**, adding
`wordRepair:{"baseJobId":"<current successful jobId>","firstWord":9,"lastWord":13,"nudgeMs":0}`.
Indices are zero-based/inclusive; nudge is 0 (reset), -40, or 40. Do not send
the processed preview as `newPath`. The server chooses the trusted base WAV;
result must include `wordRepair` and `unchangedOutsideRepair:true`. Job history
expires after 30 minutes/restart (100 retained jobs maximum); create a new full
preview after expiry, not new paid speech. Output word coordinates are relative
to the selected reference window. Audio and picture outside the normal selected
source range follow the existing full-source-video contract.

Under **Advanced timing**, change the maximum stretch or add manual sync points
for drift around a word (for example after 4–5s). Match that word's onset in
the original and unaligned replacement, using seconds relative to each selected
window. Adding points switches from automatic acoustic matching to uniform
speed between point pairs. Start/end are implicit. Review with **Original /
Replaced**, **Loop from/to**, or **Last 3 seconds**, then explicitly Apply.
Changing timing settings needs only another local preview, not paid generation.
**Back to Voice** / **Resume voice replacement** preserves the session draft.

API: first `GET /api/timing-align/capabilities`. Manual points require
`supportsSyncPoints:true` and
`syncPointCoordinates:"selection-relative-milliseconds"`; otherwise update and
restart desktop. `POST /api/timing-align/run` accepts normal reference/new
sources and source-ms ranges, `outputVideo:true`, `verify:true`, `maxStretch`
(1–4), and optional `syncPoints`, e.g.
`[{"referenceTimeMs":4500,"newTimeMs":3500}]`. Maximum twelve strictly increasing
interior pairs. Poll `/api/timing-align/progress/:jobId`; use
`result.outputVideoUrl` only after a successful video result and explicit user
review. The picture is stream-copied; selected audio is replaced, not isolated
from music. Both selected speech windows must be 0.1–60s.

**Limits:** manual points are not automatic phonetic alignment. Extreme segment
ratios fail rather than silently moving points. Neither acoustic scores nor
lower stretch limits guarantee lip-sync or artifact-free audio. The previously
approved native-speed word-placement approach is now available through the
separate Hindi `words` mode, not through the acoustic/manual algorithms.

**Advanced sync choices and local retries:** the sidebar offers Rhythm match,
Even pace, Speech-span fit, and Manual word points. Choose a mode, explicitly
create a preview, then compare; **Restore previous preview** recovers the prior
version. `alignmentMode` accepts `words|acoustic|uniform|speech-span|manual`; gate on
the desktop's `alignmentModes` capability. Speech-span uses audible energy
bounds, not recognized words; music/noise can affect it.

Comparison defaults to **side-by-side**, with a **Single view** toggle and
themed play/pause, seek and mute controls. Under **Advanced phrase timing**,
**Select ending** selects the last three seconds at unchanged speed (it does not
automatically fix anything). **Retry selected part** changes only the loop selection;
use **Finish sooner** for a delayed ending (below 1x would make it slower).
**Starts late / Starts early** shift earlier/later, adjustable in 50ms steps.
No paid speech is generated. **Undo last correction** restores the prior WAV.
It can be repeated to step through the session's successful preview history.
The history shows corrected ranges, pace and shift; the comparison can use the
previous preview instead of the original recording. Only the played side moves
and sounds. Undo before comparing another correction to the same baseline.
For different phrases, retry each range in sequence using the latest preview;
earlier non-overlapping repairs are retained. Overlapping advanced speed retries
compound processing; word retries do not. Do not rerun the whole-preview alignment to preserve local fixes.
History is session-only and clears on changing source/target or reloading.
Finish corrections before Apply; another pass after Apply requires Restore.

**Cuts:** normal split clips are processed individually using their own source
windows, not as a multi-clip batch. Timeline audio selection respects the cut
even without explicit trim metadata. The pinned summary shows source and
timeline scope; repair times are relative to the source selection. Reopening
a changed target offers an explicit draft refresh rather than applying an old
snapshot. Nested/discontinuous edited excerpts remain unsupported.

Section API: require `supportsSectionRepair:true` and
`repairCoordinates:"selection-relative-milliseconds"`. Send the previous
preview's `outputPath` as `newPath`, the original reference/range, and e.g.
`repair:{"fromMs":5000,"toMs":8000,"speed":1.15,"offsetMs":0}`. Do not send
`newRangeMs`, sync points, or `alignmentMode` for this operation. Base:
duration-matching mono 48kHz PCM16 preview WAV. Speed 0.8–1.5; offset ±1000ms.
Outside-selection PCM is preserved; joins occur inside the selection.
Speech that would be shifted/cut outside the selection causes a visible error,
not silent truncation. Result must confirm `unchangedOutsideRepair:true`.
Gross audible-to-silent loss after tempo processing raises
`REPAIR_AUDIO_DEGRADED` if a boundary-padding retry cannot recover it. This
energy heuristic does not guarantee phoneme preservation. Fractional source
boundaries use a canonical 48kHz sample count for preview/repair compatibility.
MP4 audio remains AAC-reencoded. Older running desktop services need a full
desktop restart; refreshing the web page is not sufficient.
Use **Check again** in the sidebar after updating/restarting to re-read service
capabilities without discarding the draft. A healthy bridge alone does not prove
that these timing features are available.

## 3b. Optional silence removal / tightening — only after listening approval

Generated clips may contain intentional breathing, hesitations and emotional
pauses, not just dead air. Do not trim, normalize, boost or collapse gaps for the
first audition. Preserve the downloaded original. If the user requests tightening,
review the proposed removals and create a separate processed version.

> **Timing order when cleanup is authorized:**
> **Already on the timeline:** dry-run `editor.removeSilence`, review the cuts,
> then apply with the correct explicit ripple scope. Preserve linked captions/visuals.
>
> **Offline path:** PROCESS A COPY → PLACE PROCESSED AUDIO → *THEN* CAPTION.
>
> Caption word timings are stored as **absolute timeline times**. If you use the
> Python script, **NEVER caption first and trim later** — every word after the first
> shifts earlier and the karaoke desyncs. If the audio is already on the timeline
> with captions/images, use `editor.removeSilence` instead; it splices the audio and
> automatically shifts linked tracks to stay in sync.

### 3b-1. Preferred: `editor.removeSilence` for audio already on the timeline

Use this when the audio/video item is already in the editor. It runs the app's
native silence detector and cut engine: detects internal silence in the item's
audio, then splices it out on the timeline. With `cascadeLinkedTracks:true`
(default), linked tracks — captions, character images, b-roll grouped with the
audio — are shifted automatically so everything stays synced.

| Param | Type | Default | Notes |
|-------|------|---------|-------|
| `itemId` | `string` | required | Audio or video timeline item to de-silence |
| `thresholdDbfs` | `number` | `-50` | Energy threshold, not a speech/reaction classifier. Even quiet intentional breaths can fall below it; review cuts by ear |
| `minSilenceMs` | `number` | `800` | Minimum silence length to cut. Lower = tighter; keep ≥ `120` |
| `mergeGapMs` | `number` | `200` | Merge nearby silent ranges before cutting |
| `mode` | `'remove'\|'split-only'` | `'remove'` | `remove` = splice out silence AND ripple-close the holes; `split-only` = just cut, leave pieces in place |
| `rippleScope` | `'all'\|'linked'\|'source'` | `'all'` | Which tracks shift left to stay in sync after a cut. `all` = every later item; `linked` = the clip's track + its link group; `source` = only the clip's own track. `cascadeLinkedTracks:false` is accepted as an alias for `source` |
| `apply` | `boolean` | `true` | `false` = dry run, no timeline mutation |
| `cuts` | `{sourceStart,sourceEnd}[]` | — | Two-step: apply these exact cuts and skip detection (e.g. cuts returned from a prior dry run, optionally reviewed) |

**How it works (two phases):** (1) it cuts the silent source spans out of the clip,
then (2) ripple-closes the resulting display holes and shifts every later item left by
the same cumulative delta. The **first clip is anchored** and **intentional gaps between
clips are preserved** — trimming one speaker's internal pauses slides the next speaker
left but keeps the turn-taking gap.

```bash
# Step 1 — dry run: returns the cut ranges WITHOUT touching the timeline
curl -sX POST "$API/api/execute" -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"type":"editor.removeSilence","tabId":"<target-tab-id>","params":{"itemId":"audio_abc","apply":false,"thresholdDbfs":-50,"minSilenceMs":800}}'

# Step 2a — only after approval; detection + ripple affects every later item
curl -sX POST "$API/api/execute" -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"type":"editor.removeSilence","tabId":"<target-tab-id>","params":{"itemId":"audio_abc","apply":true,"thresholdDbfs":-50,"minSilenceMs":800,"rippleScope":"all"}}'

# Step 2b — OR apply exact reviewed cuts from the dry run (skips re-detection)
curl -sX POST "$API/api/execute" -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"type":"editor.removeSilence","tabId":"<target-tab-id>","params":{"itemId":"audio_abc","apply":true,"rippleScope":"linked","cuts":[{"sourceStart":640,"sourceEnd":880}]}}'
```

Response `result` includes `{ applied, cutsApplied, rippledItemCount, rippleScope,
ranges:[{startMs,endMs,peakDbfs}], cuts:[{sourceStart,sourceEnd}], totalRemovedMs }`.
`apply:false` sets `applied:false` and mutates nothing. Every call is undoable
(`editor.undo`; a real remove = 2 history steps: cut + ripple-close).

### 3b-1a. ⏱️ Timing rules — don't over-trim, keep a light inter-speaker pause

**Don't over-trim (protect natural speech):**

- Flat/quiet stretches in a waveform are usually **soft real audio** — breaths, word
  tails, trailing vowels at roughly −40 to −45 dBFS — **not silence**. The waveform
  renderer scales to peak, so soft audio *looks* like empty gaps.
- Presets, gentlest → tightest:
  - `-50 dBFS / 800 ms` (**default**) — a conservative detection starting point,
    not a guarantee that proposed removals are unwanted.
  - `-45 dBFS / 150 ms / mergeGap 120` — historical aggressive punchy-reel
    setting; can remove the very breaths and hesitations expressive dialogue needs.
    Never apply it as an automatic expressive-voice preset.
  - **Do NOT** raise the threshold above `-45 dBFS` or drop `minSilenceMs` below
    ~`120 ms` — you start clipping consonant/word tails and breaths → choppy, robotic
    speech. Leave ≥ ~120 ms of any real pause.
- An already-tightened clip may report **0 removable**. That is not proof that
  all dead air is gone; don't crank the threshold just to "see something cut."

**Light pause between speakers (turn-taking):**

- Decide the turn gap from the exchange, including silence already inside the
  raw files. For quick exchanges, 120–200 ms of added space can be a starting
  point, not a rule. A vulnerable admission or reaction may need 300–450 ms or
  longer; don't shorten it solely because it exceeds a numeric target.
- `editor.removeSilence` **preserves** this gap: it anchors the first clip and only
  closes the silence windows it detected, so trimming speaker A's internal pauses
  ripples speaker B left **but keeps the turn-taking gap** (verified — an 80 ms
  Modi→Rahul gap survived a trim pass).
- If a changed gap is approved, set it explicitly with `editor.moveItem`
  (`from = prevEnd + approvedGapMs`) and recheck linked visuals and later turns.

### 3b-2. Offline/pre-import option: `process_dialogue_audio.py`

Use this legacy Python path only for explicitly approved processing **before**
import. It is not part of speech generation. It is not a transparent passthrough,
even with all processing flags disabled: loading/exporting can re-encode.

This is a faithful port of the TlEditingSolution pipeline
(`AudioTrimmer.trim_silence` + `boost_audio.py`).

Script: [`scripts/process_dialogue_audio.py`](scripts/process_dialogue_audio.py)

What it does, in order: **trim** leading/trailing silence (thresh −40 dBFS,
min-silence 100 ms) → optionally **collapse** long internal pauses → **boost**
(+dB gain and/or peak normalize). Defaults mirror TlEditing: −40 dBFS / 100 ms,
**+13 dB**, normalize **on**.

**Warning:** positive gain can clip PCM before peak normalization; normalizing
afterwards cannot recover it. Edge trimming at -40 dBFS can remove soft reactions.
Do not use defaults for raw auditions. The in-place `.backup` is re-exported
audio, not a byte-identical original; retain the original download separately.

```bash
# Only if edge trimming was approved; distinct new output, no boost.
# Requires pydub + ffmpeg; install only if the selected command reports them missing.
python3 "$HOME/.copilot/skills/cl-voice/scripts/process_dialogue_audio.py" \
  ~/Downloads/voiceover.wav -o ~/Downloads/voiceover-trimmed-review.wav \
  --boost-db 0 --no-normalize --silence-thresh -50 --min-silence-len 800
```

Then `editor.addAudio` the **processed** file and caption from that processed
file. In-place runs write a one-time `.backup` next to the original. Run
`--help` for all flags.

> **Rule of thumb:** preserve performance first. Quiet vulnerability need not be
> as loud as confident speech. Measure a separate final master with `cl-audio`;
> never mistake equal peak levels for equal perceived loudness or good acting.

## 4. Clone a voice

### 4a. From a local recording (one call)

```bash
curl -sX POST "$API/api/bridge/voice/upload-and-clone" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"filePath":"/Users/you/Downloads/sample.wav",
       "demo_text":"This is the text spoken in my reference recording."}' \
  | python3 -c "import sys,json;d=json.load(sys.stdin);print('new voice_id:',d.get('voice_id'));print('upload_url:',d.get('upload_url'))"
# Save the returned voice_id → use it in /generate.
```

- `voice_id` is optional; omit it and the backend auto-generates one (returned on success).
- If cloning fails, `upload_url` is still returned so you can retry `/clone` with a different id.
- Give **10–30s of clean, single-speaker audio** for best results; `demo_text` should match what's spoken.

### 4b. From an already-hosted URL

```bash
curl -sX POST "$API/api/bridge/voice/clone" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"audio_url":"https://.../reference.mp3",
       "demo_text":"Text spoken in the reference audio."}' \
  | python3 -c "import sys,json;print('voice_id:',json.load(sys.stdin).get('voice_id'))"
```

### 4c. Upload only (get a public URL, clone later)

```bash
curl -sX POST "$API/api/bridge/voice/upload" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"filePath":"/Users/you/Downloads/sample.wav"}'
# → { url, size_bytes, mime, file_name }  — feed url into /clone
```

Then generate with the new voice:

```bash
curl -sX POST "$API/api/bridge/voice/generate" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"text":"Narration in my own cloned voice.","voice_id":"<cloned_voice_id>","format":"mp3"}'
```

## 5. Delete a cloned voice (frees a quota slot)

> ⚠️ **Irreversible + confirm first.** Cloned voices use a limited slot quota
> (e.g. 10 slots on the Starter Audio plan). Deleting retires the `voice_id`
> permanently — the provider will not accept it again. The bridge adds **no**
> extra confirmation. Always get explicit user go-ahead before calling this.

```bash
# RPC form
curl -sX POST "$API/api/bridge/voice/delete" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"voice_id":"moss_audio_xxxxxxxx","voice_type":"voice_cloning"}'

# REST form
curl -sX DELETE "$API/api/bridge/voice/voices/moss_audio_xxxxxxxx?voice_type=voice_cloning" -H "$AUTH"
```

## 6. Typical workflows

**Narrated video from a script**
1. `GET /voices?voice_type=system` → pick a preset (or use a cloned id).
2. Split the script into ≤5000-char chunks; `POST /generate` per chunk.
3. Download each mp3 to `~/Downloads`; `editor.addAudio` sequentially (`from` = running offset).
4. `editor.reorderTracks` (audio below text, above video) → `editor.save`.

**Clone the creator's voice, then narrate**
1. `POST /upload-and-clone` with their recording → capture `voice_id`.
2. `POST /generate` with that `voice_id` for every line.
3. Add to timeline as above.

## 7. Errors & pitfalls

- **`unauthorized`** → use `Authorization: Bearer <token>` (plain token is rejected on these routes) and re-read `api.json` after any app restart.
- **Voice calls fail even with a token** → `cloud.authenticated` is false; the user must be signed into the ContentLead app (cookie auth).
- **`missing_audio_url` on clone** → the sample isn't public; run `/upload` (or `/upload-and-clone`) first.
- **`file_not_found` / `not_a_file`** → `filePath` must be an absolute path to an existing audio file.
- **`text_too_long`** → keep each `/generate` call ≤ 5000 chars; chunk longer scripts.
- **SAS URLs expire** → download the `audio_url` immediately; don't persist it in the design.
- **Voice bridge ≠ editor commands** → `/api/bridge/voice/*` for voice; `/api/execute` (`editor.addAudio`) to place audio on the timeline.

## 8. Cross-references

- `remotion/rules/sfx-and-audio` — voiceover volume levels, SFX, audio mixing.
- `contentlead/audio-gain-eq` — gain/EQ/ducking once the voiceover is on the timeline.
- `cl-ai-media/SKILL` — other AI media (image/text/transcription) via the desktop AI bridge.
- [expressive-dialogue.md](expressive-dialogue.md) — delivery, raw A/B review and processing boundaries.
- `cl-audio` — read-only loudness/peak QA; measurements do not certify emotion.
