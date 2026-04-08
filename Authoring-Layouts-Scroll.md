# Authoring Layouts — Scroll

A **scroll** panel is a [Container](Authoring-Layouts-Container) that adds scrollbars when its content overflows. Use it whenever you have content that might be larger than its allocated area — long lists of pinned locations, very tall item grids, multi-column layouts inside a small popup.

> See [Authoring Layouts](Authoring-Layouts) for the file format and base fields. This page only covers fields specific to the `scroll` type.

## JSON schema

Parsed in `EmoTracker.Data/Layout/ScrollPanel.cs`. Inherits from `Container`. Matches the `scroll` branch in [`layouts.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"scroll"` | **yes** | — | Literal string. |
| `content` | object **or** array | no | empty | The scrollable content — same shape rules as [Container](Authoring-Layouts-Container#content-accepts-both-shapes). |
| `horizontal_scrollbar_visibility` | string | no | `"auto"` | When the horizontal scrollbar appears: `"disabled"`, `"auto"`, `"hidden"`, `"visible"`. |
| `vertical_scrollbar_visibility` | string | no | `"auto"` | When the vertical scrollbar appears: `"disabled"`, `"auto"`, `"hidden"`, `"visible"`. |

Plus the standard base fields from [Authoring Layouts → Fields every layout element shares](Authoring-Layouts#fields-every-layout-element-shares).

### Scrollbar visibility values

| Value | Behavior |
|---|---|
| `auto` | Scrollbar appears only when the content overflows in that direction (default). |
| `visible` | Scrollbar is always shown, even when not needed. |
| `hidden` | Scrollbar is never shown, but the content **can still be scrolled** (via touch/gesture/mouse wheel). |
| `disabled` | The axis is **not scrollable at all** — content is clipped if it overflows. |

## Examples

### A vertically scrollable list of pinned locations

```json
{
  "type": "scroll",
  "horizontal_scrollbar_visibility": "disabled",
  "vertical_scrollbar_visibility": "auto",
  "content": {
    "type": "recentpins",
    "orientation": "vertical",
    "compact": false
  }
}
```

Disabling the horizontal scrollbar tells the layout engine that the content's width should match the scroll panel's width — the inner `recentpins` element wraps to that width and only the vertical axis scrolls.

### A scroll inside a popup

```json
{
  "tracker_dungeon_settings_popup": {
    "type": "scroll",
    "width": 400,
    "height": 300,
    "content": {
      "type": "array",
      "orientation": "vertical",
      "content": [ ... ]
    }
  }
}
```

Useful when the popup might contain more content than the popup itself can display.

## Sizing requirements

A scroll panel needs **bounded dimensions on its scrollable axes** for scrolling to work meaningfully. If you put a scroll panel directly inside a parent that auto-sizes to its content, the scroll panel grows to fit all its content and never actually scrolls. The fix is to give the scroll panel (or one of its ancestors) an explicit `width` and/or `height` so the layout engine knows where to clip.

The opposite axis can be unbounded — for example, a vertically-scrolling panel can have an auto-sized width.

## Tips and pitfalls

- **Disable scrollbars on axes you don't want to scroll.** Setting `horizontal_scrollbar_visibility: "disabled"` is the cleanest way to make sure the scroll panel only scrolls vertically.
- **`hidden` is not the same as `disabled`.** Hidden hides the scrollbar UI but still allows mouse-wheel/touch scrolling; disabled actually clips content and prevents scrolling on that axis.
- **Set `width` and `height` explicitly** if your scroll panel is inside an auto-sizing parent — otherwise it grows to fit its content and never scrolls.
- **Scroll inherits from Container**, so it accepts both single-object and array forms of `content`.

## See also

- [Authoring Layouts](Authoring-Layouts) — top-level format and base fields
- [Authoring Layouts — Container](Authoring-Layouts-Container) — the base class
- [Authoring Layouts — Recent Pinned Locations](Authoring-Layouts-RecentPins) — common scrollable content
- [`layouts.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json) — authoritative JSON schema
