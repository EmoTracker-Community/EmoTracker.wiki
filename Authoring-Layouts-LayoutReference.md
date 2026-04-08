# Authoring Layouts — Layout Reference

A **layout reference** embeds an entire other layout (looked up by name) inside the current layout. Use it to factor reusable subtrees into their own named layouts and pull them in wherever you need them — for example, an "items panel" layout that's referenced from both the main tracker view and a popup.

> See [Authoring Layouts](Authoring-Layouts) for the file format and base fields. This page only covers fields specific to the `layout` type.

## JSON schema

Parsed in `EmoTracker.Data/Layout/LayoutReference.cs`. Matches the `layout_reference` branch in [`layouts.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json) (the `type` value in JSON is `"layout"`).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"layout"` | **yes** | — | Literal string. |
| `key` | string | **yes** | — | The **name** of a previously-defined layout to embed at this position. |

Plus the standard base fields from [Authoring Layouts → Fields every layout element shares](Authoring-Layouts#fields-every-layout-element-shares).

## Behavior

When the layout containing the reference is rendered, the runtime resolves `key` against `LayoutManager` and inserts the named layout's root element at this position. The referenced layout is **shared** — multiple references to the same layout point at the same instance, so changes to one are reflected in the others.

## Examples

### Embedding a shared items panel

`layouts/items_panel.json`:

```json
{
  "items_panel": {
    "type": "itemgrid",
    "rows": [
      [ "sword", "shield", "bow" ],
      [ "hookshot", "lamp", "hammer" ]
    ]
  }
}
```

`layouts/tracker.json`:

```json
{
  "tracker_default": {
    "type": "dock",
    "content": [
      {
        "type": "layout",
        "key": "items_panel",
        "dock": "left",
        "width": 220
      },
      {
        "type": "map"
      }
    ]
  }
}
```

`scripts/init.lua`:

```lua
Tracker:AddLayouts("layouts/items_panel.json")  -- Load definitions first
Tracker:AddLayouts("layouts/tracker.json")      -- Then layouts that reference them
```

### Sharing a panel between views

```json
{
  "shared_dungeon_grid": {
    "type": "itemgrid",
    "rows": [ [ "ep_prize", "dp_prize", "th_prize" ] ]
  },

  "tracker_default": {
    "type": "container",
    "content": { "type": "layout", "key": "shared_dungeon_grid" }
  },

  "tracker_broadcast": {
    "type": "container",
    "content": { "type": "layout", "key": "shared_dungeon_grid" }
  }
}
```

Both the main view and the broadcast view embed the same dungeon grid; updates to one display in real time on the other.

## Loading order matters

The reference is resolved at **parse time** via `LayoutManager.FindLayout(key)`. The named layout has to already be loaded when the referencing layout is parsed, otherwise the lookup returns null and the reference becomes a no-op.

The standard pattern is to load reusable layouts (popups, panels, shared subtrees) **before** the layouts that reference them — typically by loading a `panels.json` / `popups.json` file first and then the main `tracker.json`.

## Tips and pitfalls

- **The named layout must already exist.** If you reference a layout that hasn't been loaded yet, the element silently disappears. Watch the load order in your `init.lua`.
- **References are shared, not copies.** Multiple `layout` elements pointing at the same key share one instance — they will all reflect any state changes (e.g., scroll position, selected tab in a tabbed child).
- **Layout names are case-sensitive lookups.** Match the key's case exactly to the name used when the referenced layout was defined.
- **Use this for visual reuse, not for runtime variants.** If you need different layouts in different conditions, define multiple layouts and have your script call `Tracker:AddLayouts(...)` to swap them in/out — don't try to do conditional logic in JSON.

## See also

- [Authoring Layouts](Authoring-Layouts) — top-level format and base fields
- [Authoring Layouts — Tabbed](Authoring-Layouts-Tabbed) — common consumer of layout references for tab content
- [Authoring Layouts — Button Popup](Authoring-Layouts-ButtonPopup) — uses the same name-based lookup for popup content
- [`layouts.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json) — authoritative JSON schema
