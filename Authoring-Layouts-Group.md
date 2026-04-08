# Authoring Layouts — Group

A **group** is a [Container](Authoring-Layouts-Container) with a labeled **header bar** above its children. Use it to visually section off parts of a layout — "Items", "Dungeons", "Bosses" — with a clear title and an optional area on the right side of the header for additional content (like an action button).

> See [Authoring Layouts](Authoring-Layouts) for the file format and base fields. This page only covers fields specific to the `group` type.

## JSON schema

Parsed in `EmoTracker.Data/Layout/GroupBox.cs`. Inherits from `Container`. Matches the `group` branch in [`layouts.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"group"` | **yes** | — | Literal string. |
| `header` | string | no | none | Text shown in the header bar. |
| `header_background` | string | no | `"#212121"` | Background color of the header bar in web color format. |
| `header_content` | object | no | none | An optional layout element to display at the **right edge** of the header bar (alongside the header text). |
| `content` | object **or** array | no | empty | The body of the group — same shape rules as [Container](Authoring-Layouts-Container#content-accepts-both-shapes). |

Plus the standard base fields from [Authoring Layouts → Fields every layout element shares](Authoring-Layouts#fields-every-layout-element-shares).

## Examples

### A basic group around an item grid

```json
{
  "type": "group",
  "header": "Items",
  "content": {
    "type": "itemgrid",
    "rows": [
      [ "sword", "shield", "bow", "boomerang" ],
      [ "hookshot", "lamp", "hammer", "shovel" ]
    ]
  }
}
```

### A group with a header action button

```json
{
  "type": "group",
  "header": "Dungeons",
  "header_content": {
    "type": "button_popup",
    "style": "image",
    "image": "images/icons/settings.png",
    "layout": "dungeon_settings_popup"
  },
  "content": {
    "type": "itemgrid",
    "rows": [
      [ "ep_prize", "dp_prize", "th_prize" ],
      [ "pd_prize", "sp_prize", "sw_prize" ]
    ]
  }
}
```

The button sits in the right side of the header bar. Clicking it opens the `dungeon_settings_popup` layout. See [Button Popup](Authoring-Layouts-ButtonPopup) for the popup mechanics.

### Custom header background

```json
{
  "type": "group",
  "header": "Boss Reminders",
  "header_background": "#FF553333",
  "content": { ... }
}
```

## Tips and pitfalls

- **Header content sits to the right of the header text.** Use it for icons, badges, or action buttons that should logically belong to the group as a whole. The header text always sits to the left.
- **`header_background` defaults to dark grey** (`#212121`), which matches the EmoTracker dark theme. If your pack uses a custom color scheme, override this to match.
- **`header_content` is parsed as a single layout element**, not an array. Wrap multiple things in a [Container](Authoring-Layouts-Container) or [Array](Authoring-Layouts-Array) if you need more than one element in the header.
- **Group inherits from Container**, so it accepts both the single-object and array forms of `content`.

## See also

- [Authoring Layouts](Authoring-Layouts) — top-level format and base fields
- [Authoring Layouts — Container](Authoring-Layouts-Container) — the base class; same `content` shape rules apply
- [Authoring Layouts — Button Popup](Authoring-Layouts-ButtonPopup) — typical content for `header_content`
- [`layouts.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json) — authoritative JSON schema
