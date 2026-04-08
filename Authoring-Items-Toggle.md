# Authoring Items — Toggle

A **toggle** item is a single icon with two states: **on** (active) and **off** (inactive). This is the most common item type in a pack — every "do you have it?" ability and every single-state pickup is a toggle.

> See [Authoring Items](Authoring-Items) for the general items file format and base fields. This page only covers fields specific to the `toggle` type.

## JSON schema

Parsed in `EmoTracker.Data/Items/ToggleItem.cs`. Matches the `toggle` branch in [`items.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/items.json).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"toggle"` | **yes** | — | Literal string. |
| `img` | string | **yes** | — | Path (relative to pack root) to the active-state image. |
| `img_mods` | string | no | — | Comma-separated image filter spec applied to `img`. See [Authoring — Image Filters](Authoring-Image-Filters). |
| `disabled_img` | string | no | derived from `img` | Path to the inactive-state image. If omitted, EmoTracker derives one by applying `disabled_img_mods` (or the pack-level default filter) to `img`. |
| `disabled_img_mods` | string | no | inherited | [Image filter spec](Authoring-Image-Filters) applied when deriving / loading the inactive image. |
| `codes` | string | **yes** | — | Comma-separated list of codes this item provides while active. |
| `initial_active_state` | boolean | no | `false` | Whether the item starts in the on state. |
| `loop` | boolean | no | `false` | If `true`, both mouse buttons toggle the state instead of pinning it on (left) / off (right). |

Plus the standard base fields from [Authoring Items → Fields every item shares](Authoring-Items#fields-every-item-shares).

## Mouse behavior

| Button | Non-loop (`loop: false`) | Loop (`loop: true`) |
|---|---|---|
| Left click | Turn **on** | Toggle state |
| Right click | Turn **off** | Toggle state |

See [Item Types And Mouse Controls → Toggle](Item-Types#toggle) for the user-facing explanation.

## Examples

### Plain toggle — Hookshot

```json
{
  "name": "Hookshot",
  "type": "toggle",
  "img": "images/items/hookshot.png",
  "codes": "hookshot"
}
```

### Toggle with a separate disabled image

```json
{
  "name": "Moon Pearl",
  "type": "toggle",
  "img": "images/items/moonpearl.png",
  "disabled_img": "images/items/moonpearl_off.png",
  "codes": "moonpearl"
}
```

### Looping toggle

A looping toggle is useful when the item is something you regularly flip on and off during a run rather than something you collect once:

```json
{
  "name": "Auto-Refill Bow",
  "type": "toggle",
  "img": "images/items/bow.png",
  "codes": "auto_refill",
  "loop": true
}
```

## Tips and pitfalls

- **Most items should be plain toggles.** If you find yourself reaching for a `progressive` item but only have one or two states, a toggle is simpler and works better with item capture slots.
- **Use `disabled_img_mods` rather than a custom `disabled_img`** whenever possible — the default filter gives you a consistent look across your whole pack without maintaining two images per item.
- **Don't forget `codes`**. A toggle without `codes` is invisible to logic and useless for autotracking; it only exists as a click target. If you genuinely want that, use a [Static](Authoring-Items-Static) item instead.
- **Big keys are toggles.** In the official ALttPR pack every dungeon big key is a plain toggle with `codes: "bigkey0,bigkey1..."` or similar. Start there if you need a reference.

## See also

- [Authoring Items](Authoring-Items) — top-level items file format and base fields
- [Authoring — Image Filters](Authoring-Image-Filters) — syntax and built-in filters for `img_mods` / `disabled_img_mods`
- [Item Types And Mouse Controls → Toggle](Item-Types#toggle) — user-facing click behavior
- [`items.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/items.json) — authoritative JSON schema
