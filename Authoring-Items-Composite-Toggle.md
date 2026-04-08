# Authoring Items — Composite Toggle

A **composite toggle** is a single icon backed by **two existing toggle items** at once. The icon shown is picked from a lookup table based on the `(leftActive, rightActive)` state of the two underlying items. Clicking the composite toggles one of the underlying items directly.

The canonical example is the ALttPR Boomerangs slot — one icon that shows the Blue Boomerang, Red Boomerang, or both based on which you've found.

> See [Authoring Items](Authoring-Items) for the general items file format and base fields. This page only covers fields specific to the `composite_toggle` type.

## JSON schema

Parsed in `EmoTracker.Data/Items/CompositeToggleItem.cs`. Matches the `composite_toggle` branch in [`items.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/items.json).

### Top-level fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"composite_toggle"` | **yes** | — | Literal string. |
| `codes` | string | **yes** | — | Extra codes provided by this composite. Usually left empty because the underlying items already provide their own. |
| `item_left` | string | **yes** | — | A code identifying the **first** underlying [Toggle](Authoring-Items-Toggle) item. Must resolve to an item already loaded earlier in the items file. |
| `item_right` | string | **yes** | — | A code identifying the **second** underlying [Toggle](Authoring-Items-Toggle) item. Same requirement. |
| `images` | array | **yes** | — | Table mapping `(left, right)` state pairs to an image. See below. |

Note: the schema also lists `initial_stage_idx`, `initial_active_state`, and `swap_actions` for historical reasons — the current implementation ignores these on composite toggles. The composite is always driven by the two underlying items and has no standalone active state of its own. `capturable` is also forced to `false` internally.

### Per-image entry fields

Each entry in `images`:

| Field | Type | Required | Description |
|---|---|---|---|
| `left` | boolean | **yes** | The active state of `item_left` this entry maps to. |
| `right` | boolean | **yes** | The active state of `item_right` this entry maps to. |
| `img` | string | **yes** | Path (relative to pack root) to the image to show when both states match. |
| `img_mods` | string | no | [Image filter spec](Authoring-Image-Filters) applied to `img`. |

You need an entry for every `(left, right)` combination you care about — typically all four of `(false,false)`, `(true,false)`, `(false,true)`, `(true,true)`.

## Mouse behavior

| Button | Action |
|---|---|
| Left click | Toggles `item_left`'s active state |
| Right click | Toggles `item_right`'s active state |

See [Item Types And Mouse Controls → Composite Toggle](Item-Types#composite-toggle) for the user-facing explanation.

Because clicking the composite actually flips the underlying toggle items, any locations or logic that care about those items update immediately just as if the user clicked the underlying item directly.

## Examples

### Boomerangs — blue + red

```jsonc
// Earlier in the file (or a previously-loaded file):
[
  {
    "name": "Blue Boomerang",
    "type": "toggle",
    "img": "images/items/blueboomerang.png",
    "codes": "blueboomerang"
  },
  {
    "name": "Red Boomerang",
    "type": "toggle",
    "img": "images/items/redboomerang.png",
    "codes": "redboomerang"
  },

  // And then the composite:
  {
    "name": "Boomerangs",
    "type": "composite_toggle",
    "codes": "",
    "item_left":  "blueboomerang",
    "item_right": "redboomerang",
    "images": [
      { "left": false, "right": false, "img": "images/items/boomerang_none.png" },
      { "left": true,  "right": false, "img": "images/items/boomerang_blue.png" },
      { "left": false, "right": true,  "img": "images/items/boomerang_red.png"  },
      { "left": true,  "right": true,  "img": "images/items/boomerang_both.png" }
    ]
  }
]
```

After loading, players see a single Boomerangs slot; the icon reflects whichever combination of blue/red they currently have. Logic can still query `has("blueboomerang")` or `has("redboomerang")` directly because the underlying items are the ones with those codes.

## Tips and pitfalls

- **The underlying items must exist first.** `item_left` and `item_right` look up items **by code** at load time, so both toggles must appear earlier in the same items file or in a file loaded before the composite. If either lookup fails, the composite silently becomes useless — define the simple toggles first, then the composite.
- **Underlying items must be plain `toggle` items.** Other item types (progressive, consumable, etc.) won't work — the implementation specifically casts to `ToggleItem`.
- **Don't duplicate codes on the composite.** Leave `codes` empty (or use `""`) unless you have a reason to expose additional codes specifically tied to "the composite exists" — the underlying toggles already cover the logic side.
- **You don't need all 4 image entries**, but it's usually what you want. If you omit an entry for a particular `(left, right)` combination, the icon simply doesn't change when that state is reached, which looks broken.
- **Hiding the underlying toggles.** If you want the composite to be the *only* visible control for these items, put the underlying toggles in a non-rendered area of the layout — you can keep them present for codes without showing them to the user.

## See also

- [Authoring Items](Authoring-Items) — top-level items file format and base fields
- [Authoring — Image Filters](Authoring-Image-Filters) — syntax and built-in filters for `img_mods`
- [Authoring Items — Toggle](Authoring-Items-Toggle) — the simple toggle type used as the building block
- [Item Types And Mouse Controls → Composite Toggle](Item-Types#composite-toggle) — user-facing click behavior
- [`items.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/items.json) — authoritative JSON schema
