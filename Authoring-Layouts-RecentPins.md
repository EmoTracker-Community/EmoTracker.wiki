# Authoring Layouts — Recent Pinned Locations

A **recent pinned locations** element displays the user's recently-pinned [locations](Authoring-Locations) as a horizontal or vertical list — the same data the player sees in the main window's pinned-locations panel. Use it to surface the pinned list inside a tab, popup, or alternate view.

> See [Authoring Layouts](Authoring-Layouts) for the file format and base fields. This page only covers fields specific to the `recentpins` type.

## JSON schema

Parsed in `EmoTracker.Data/Layout/RecentPinnedLocations.cs`. Inherits from `ArrayPanel`. Matches the `recentpins` branch in [`layouts.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json). The legacy alias `recent_pins` is also accepted.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"recentpins"` / `"recent_pins"` | **yes** | — | Literal string. |
| `compact` | boolean | no | `true` | Whether locations are displayed in compact form (single icon + count) or full form (the same expanded card you'd see in the location popup). |
| `num_items` | integer | no | `0` | Number of pins to display. `0` (the default) means "all pins". Older pins beyond the limit are dropped from the visible list. |
| `orientation` | string | no | `"vertical"` | Direction the pin list flows: `"horizontal"` or `"vertical"`. |
| `style` | string | no | `"stack"` | How the pins are packed: `"stack"` (single line) or `"wrap"` (wraps to new lines on the cross axis). |

Plus the standard base fields from [Authoring Layouts → Fields every layout element shares](Authoring-Layouts#fields-every-layout-element-shares).

## Behavior

The element subscribes to the location database's pinned-locations collection and refreshes itself whenever the user pins or unpins a location, so it stays in sync without any author intervention. The order is "most recently pinned first".

Pins beyond `num_items` are clipped from the *display*, not removed from the underlying pinned-locations list — they're still tracked, they just don't render in this particular element.

## Examples

### A vertical compact list of pinned locations (the typical sidebar use case)

```json
{
  "type": "recentpins",
  "orientation": "vertical",
  "compact": true,
  "num_items": 0
}
```

### A horizontal strip of the 5 most recent pins

```json
{
  "type": "recentpins",
  "orientation": "horizontal",
  "compact": true,
  "num_items": 5
}
```

### Full-card pins inside a scrollable popup

```json
{
  "type": "scroll",
  "horizontal_scrollbar_visibility": "disabled",
  "content": {
    "type": "recentpins",
    "orientation": "vertical",
    "compact": false
  }
}
```

Pair with a [Scroll](Authoring-Layouts-Scroll) parent when the pinned-list display might overflow vertically.

## Tips and pitfalls

- **`compact: true` is the right default for sidebars.** It uses the small numeric chest counters and tight section labels — see the user-facing [Map Locations → The Pinned Locations panel](Map-Locations#the-pinned-locations-panel) for what this looks like.
- **`compact: false` is closer to the location popup** — full chest icons, full section names. Useful in spacious layouts but easily takes up too much room in tight ones.
- **`num_items: 0` displays all pins.** A finite limit is mostly useful for "Top 3 most recent" displays at the corner of a layout — for a normal sidebar, leave it at `0` and let the user manage their own pin count.
- **The element drives its own refresh.** You don't need to wire anything in script.
- **Pair with [Scroll](Authoring-Layouts-Scroll) for unbounded lists.** Without a scroll wrapper, a tall pin list will overflow the parent.

## See also

- [Authoring Layouts](Authoring-Layouts) — top-level format and base fields
- [Authoring Layouts — Array](Authoring-Layouts-Array) — the base class; this type inherits its `orientation` and `style` semantics
- [Authoring Layouts — Last Cleared Location](Authoring-Layouts-LastClearedLocation) — for showing the most recently cleared location instead of pinned ones
- [Authoring Locations](Authoring-Locations) — the location data this element displays
- [Map Locations](Map-Locations) — user-facing description of pinned locations
- [`layouts.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json) — authoritative JSON schema
