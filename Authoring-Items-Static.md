# Authoring Items — Static

A **static** item is a non-interactive icon that provides codes to the pack's logic but never changes state in response to the user. It's the right type when you need:

- A decorative icon in the layout that the user shouldn't be able to click into oblivion.
- An item whose codes are always provided (e.g. "this game mode is active", "this DLC is installed") without a toggle the user can accidentally flip.
- A slot whose state is driven entirely by script code — you set the codes in JSON and let a Lua script swap images/codes via the runtime API if needed.

> See [Authoring Items](Authoring-Items) for the general items file format and base fields. This page only covers fields specific to the `static` type.

## JSON schema

Parsed in `EmoTracker.Data/Items/StaticItem.cs`. Matches the `static` branch in [`items.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/items.json).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"static"` | **yes** | — | Literal string. |
| `img` | string | **yes** | — | Path (relative to pack root) to the icon image. |
| `img_mods` | string | no | — | Comma-separated [image filter spec](Authoring-Image-Filters) applied to `img`. |
| `codes` | string | **yes** | — | Comma-separated codes this item provides. Always active. |
| `capturable` | boolean | no | `false` | Whether this item can be picked in a section's capture slot. Unlike most types, `static` defaults to **false**. |

## Mouse behavior

| Button | Action |
|---|---|
| Left click | *(nothing)* |
| Right click | *(nothing)* |

Static items do not respond to clicks at all. See [Item Types And Mouse Controls → Static](Item-Types#static).

## Examples

### Flagging a game mode

```json
{
  "name": "Keysanity",
  "type": "static",
  "img": "images/items/keysanity_on.png",
  "codes": "keysanity"
}
```

`has("keysanity")` is always true while this item is loaded, which lets logic and layouts adjust accordingly. If you want to toggle between modes at runtime, drive it from a setting that conditionally loads a different items file from your `init.lua` instead of using a `static` item the user can't change.

### Placeholder / decoration with logic side effects

```json
{
  "name": "Boss Reminder",
  "type": "static",
  "img": "images/items/boss_decoration.png",
  "codes": ""
}
```

A purely decorative static item with no codes still serves a purpose: it occupies a grid cell that the user cannot accidentally toggle.

## Tips and pitfalls

- **Use this instead of an uninteractable toggle.** A plain `toggle` that you try to make "non-toggleable" via `ignore_user_input` technically works but is confusing to read later. `static` is clearer intent.
- **Scripts can still modify static items.** The "static" in the name refers to user input only — your Lua code can update the item's icon, codes, and visibility at runtime via the same interfaces other items expose.
- **Set `capturable: true` sparingly.** The default of `false` is almost always what you want. The only reason to flip it is if you specifically want this icon as a capture target in a location's capture slot.

## See also

- [Authoring Items](Authoring-Items) — top-level items file format and base fields
- [Authoring — Image Filters](Authoring-Image-Filters) — syntax and built-in filters for `img_mods`
- [Authoring Items — Blank](Authoring-Items-Blank) — for a purely empty placeholder with no codes
- [Item Types And Mouse Controls → Static](Item-Types#static) — user-facing behavior
- [`items.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/items.json) — authoritative JSON schema
