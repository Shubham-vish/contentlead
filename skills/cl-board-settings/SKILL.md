---
name: cl-board-settings
description: "Customize ContentLead Board appearance, rotation handle/icon size and colors, light/dark palettes, tray and header colors, buttons, inputs, borders, typography, spacing, Touch Pen pressure, toolbar pins, snapping and workspace preferences through board.settings commands. Inspect account cloud-sync receipts and preview/reset settings safely. Not drawing-object styles, canvas background/grid, video editor settings or device window positions."
tags: boards, settings, appearance, themes, touch-pen, pressure, firebase, preferences, customization
---

# ContentLead Board settings

Owns the Board interface's look and input preferences. Use **cl-board** for
objects, drawing styles, canvas backgrounds, camera and saving board content.
Use **cl-editor** for the video editor.

In the Appearance panel, **Search all settings** filters every category and
shows a match count on each tab. Search `layers` for the tray background under
Surfaces and the collapsed Layers button's colors under Buttons. Search is
temporary UI state; it does not change or save preferences.
Search `rotation` for the rotation control palette under Buttons and its handle
and icon sizes under Sizes. This changes the interface, not any object's angle.

## Connect and discover first

1. Follow `cl-board` startup and targeting: read Desktop discovery privately,
   confirm bounded authenticated loopback health, find the intended Board tab,
   then successfully call `board.query.info`.
2. Require these names in **both** the installed Desktop command catalog and
   the loaded renderer's `board.query.commands`. This guide does not prove an
   older app supports them. Do not silently substitute UI clicks or guessed
   commands if support is missing.
3. Include explicit `tabId` and `params.expectedBoardId` on every request.
4. Read `board.settings.schema` and `board.settings.get` before changing values.
   Use the returned field names, ranges and defaults, not guessed CSS variables.

Commands use the same `POST /api/execute` transport as `cl-board`:

```json
{
  "tabId": "<target-tab>",
  "type": "board.settings.get",
  "params": { "expectedBoardId": "<board-id>" }
}
```

## Commands

| Command | Parameters / result |
|---|---|
| `board.settings.schema` | No additional parameters. Returns appearance ranges, color groups/defaults, pressure limits, workspace fields, allowed pin IDs and excluded settings. |
| `board.settings.get` | No additional parameters. Returns current `settings` and `sync` status. |
| `board.settings.update` | Required `settings` patch with `appearance`, `pressure` and/or `workspace`; optional `dryRun:true` previews without writing. Unknown keys and invalid values fail before any changes. |
| `board.settings.reset` | Required `section`: `appearance`, `pressure`, `workspace` or `all`; optional `dryRun:true`. Only reset what the user requested. |
| `board.settings.sync` | No additional parameters. Flush/retry queued settings; inspect `persisted`, `status`, `scope`. Does not save drawing content. |

These are not `board.batch` object actions, and they do not add canvas undo
entries. Read current settings to prepare a targeted reversal when needed.

## What can be customized

- **Appearance / Surfaces:** separate light/dark top bar, tool tray, properties,
  layers, options, settings-panel and color-bar backgrounds; shared tray border.
- **Text:** tray labels/icons, property labels, secondary text, tray titles,
  Board title and tool labels.
- **Buttons:** normal/hover/focus colors, Layers button background/text/border
  and hover/focus, Saved, Saving/Unsaved, lock and delete. Layers button palette
  keys use `layers-button-*`; discover the exact keys through the schema.
  Rotation uses `rotation-icon` (icon and angle text), `rotation-background`,
  `rotation-border`, `rotation-hover`, `rotation-hover-icon`, `rotation-focus`
  and `rotation-stem`, independently in each theme.
- **Inputs:** input/dropdown fill, text, border, hover, open menu, highlighted
  option and focus. Keep contrast readable and avoid transparent text.
- **Sections:** headings/chevrons, hover fill/text/stripe, Collapse/Expand and
  draggable-title hover.
- **Sizes:** borders/corners, tool buttons/icons/labels, property tray width,
  text/icons, section spacing and indentation, input/button roundness.
  `rotationHandleSize` defaults to 6px (6–40); `rotationIconSize` defaults to
  4px (3–28), with icon padding of one third of the handle, capped at 6px. Sizes stay constant
  across canvas zoom; the invisible pointer target remains at least 32px.
- **Touch Pen:** `enabled`, `sensitivity`, `minWidth` (fraction, not percent),
  `smoothing` (fraction). Applies to future strokes; existing ink is unchanged.
  Mouse/finger input stays fixed-width; hardware/driver pressure is not configured.
- **Workspace:** theme, header auto-hide, pointer size, toolbar pins, connector
  links/auto-route, single draw, extra anchors, branch numbers/plus-button color,
  grid/object snapping, minimap and ruler visibility.

Light and dark palettes are independent. Editing one does not switch the
displayed theme. Set `workspace.theme` to preview it. Color keys inside
`appearance.colors.dark` / `.light` are partial overrides; use `null` for one
color key to restore its derived/default value.

## Example: calmer dark UI with larger labels

First request this with `dryRun:true`, inspect the returned complete settings,
then repeat without `dryRun` if it matches the user's requested customization:

```json
{
  "tabId": "<target-tab>",
  "type": "board.settings.update",
  "params": {
    "expectedBoardId": "<board-id>",
    "dryRun": true,
    "settings": {
      "workspace": { "theme": "dark" },
      "appearance": {
        "propertyText": 12,
        "propertiesWidth": 220,
        "darkTopBarBackground": "#1a1d2e",
        "colors": {
          "dark": {
            "field-background": "#1c1c2a",
            "field-text": "#d6dae6",
            "field-border": "#806c99"
          }
        }
      }
    }
  }
}
```

For a lighter pen touch, a patch can be
`{"pressure":{"enabled":true,"sensitivity":1.6,"minWidth":0.2,"smoothing":0.3}}`.
Do not change the user's brush size or recolor existing objects for this request.

## Example: smaller rotation control with darker purple

Discover the schema first. Preview with `dryRun:true`, then apply this targeted
`settings` patch through `board.settings.update`:

```json
{
  "appearance": {
    "rotationHandleSize": 20,
    "rotationIconSize": 12,
    "colors": {
      "light": { "rotation-icon": "#5b21b6", "rotation-border": "#6d28d9" },
      "dark": { "rotation-icon": "#b89bea", "rotation-border": "#8760b5" }
    }
  }
}
```

Inspect `persisted` and re-read `board.settings.get`. Use
`board.settings.sync` for pending writes. Do not report account persistence
from local preview alone, or overwrite unrelated appearance preferences.

## Persistence and verification

Signed-in users sync a Firebase **account preference profile** across browsers
and devices. Guest settings are device-only. Local edits preview immediately
and remain locally cached while syncing; a visible change is not cloud success.

- `applied:true` means the local UI changed.
- Only `persisted:true` establishes an acknowledged cloud write for the active
  account. `scope:"device"`, `loading`, `saving`, `error` or `account-changed`
  must not be reported as cross-device persistence.
- On pending/error: read status, use `board.settings.sync` for retry/flush, and
  inspect the result. Do not blindly repeat the whole patch after a timeout.
- Re-read `board.settings.get`, inspect the actual Appearance/Touch Pen panel,
  and compare normal/hover/focus states in the requested theme. Check narrow
  widths when changing sizes.
- Preference edits on different fields merge; simultaneous edits to the same
  field are last-write-wins. Reset is an intentional write of defaults.

Board drawings, grid/background, viewport, transient dialogs, per-device panel
positions and browser zoom are separate. `board.save` does not flush account
settings; `board.settings.sync` does not save drawings. Existing board snapshots
may include older tool preferences; the signed-in account profile wins for the
supported preference fields.

Screenshot panel hiding and `board.togglePanels` are temporary. Use
`board.settings.update` with `workspace.minimap` / `workspace.ruler` to persist
those visibility preferences across devices.
