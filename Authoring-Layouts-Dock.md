# Authoring Layouts — Dock

A **dock** panel positions its children by **pinning each one to an edge** — left, right, top, or bottom — with the last unpinned child filling the remaining space. It's the right tool for "sidebar + main content" arrangements, fixed headers/footers, and any layout where some children should stick to the edges while another fills the middle.

> See [Authoring Layouts](Authoring-Layouts) for the file format and base fields. This page only covers fields specific to the `dock` type.

## JSON schema

Parsed in `EmoTracker.Data/Layout/DockPanel.cs`. Matches the `dock` branch in [`layouts.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"dock"` | **yes** | — | Literal string. |
| `content` | array | no | empty | Ordered list of child elements. Each child should set `dock` to one of `"left"`, `"right"`, `"top"`, `"bottom"`. The first child without `dock` (or the last child if all have `dock` set) fills the remaining area. |

Plus the standard base fields from [Authoring Layouts → Fields every layout element shares](Authoring-Layouts#fields-every-layout-element-shares).

## How docking works

Docked children are processed **in declaration order**. Each child claims the entire edge it's pinned to *out of whatever space is left after the previous children claimed theirs*. The last (or first un-docked) child fills whatever rectangular space is left over after every docked child has been processed.

```
+--------------------------+
| Top                      |
+----+----------------+----+
|    |                |    |
|Left|     center     |Rgt |
|    |                |    |
+----+----------------+----+
| Bottom                   |
+--------------------------+
```

The order in which you list `top`, `bottom`, `left`, `right`, and the center child changes how the L-shaped corners get assigned. With `top` first and `left` second, the top spans the full width and the left bar starts below the top; reversing them makes the left bar full-height and the top starts to the right of the left bar.

## Examples

### Header bar + main content

```json
{
  "type": "dock",
  "content": [
    {
      "type": "container",
      "dock": "top",
      "height": 40,
      "background": "#FF333333",
      "content": { "type": "text", "text": "Tracker" }
    },
    {
      "type": "container",
      "content": { "type": "itemgrid", "rows": [...] }
    }
  ]
}
```

The header docks to the top with a fixed 40px height; the second child has no `dock` and fills the rest.

### Sidebar + main + status bar

```json
{
  "type": "dock",
  "content": [
    {
      "type": "container",
      "dock": "bottom",
      "height": 24,
      "content": { "type": "text", "text": "Status" }
    },
    {
      "type": "container",
      "dock": "left",
      "width": 200,
      "content": { "type": "itemgrid", "rows": [...] }
    },
    {
      "type": "map"
    }
  ]
}
```

Status bar pins to the bottom (full width), the sidebar takes the left edge of what's left, and the map fills the remaining area in the center-right.

## Interaction with Swap Left/Right

If the user has the **Swap Left/Right** EmoTracker option enabled, the runtime automatically swaps `dock: "left"` ↔ `dock: "right"` for every element it parses. You don't need to handle this case manually — see [Authoring Layouts → About swap_left_right](Authoring-Layouts#about-swap_left_right) for details.

## Tips and pitfalls

- **Order matters.** Two layouts with the same children in different order may render very differently because of the L-corner allocation. If you're trying to make a layout where the top bar spans the full width, declare `top` (and `bottom`) **before** `left` and `right`.
- **The fill child should be last.** Listing the fill child first means subsequent docked children eat into its space — usually not what you want.
- **Set `width` on left/right docked children, `height` on top/bottom docked children.** Otherwise they'll auto-size based on their content, which can produce surprising results when content changes.
- **Don't dock more than one child to the center.** Only one child can fill the remaining space. Additional unmodified children get squeezed.

## See also

- [Authoring Layouts](Authoring-Layouts) — top-level format and base fields
- [Authoring Layouts — Container](Authoring-Layouts-Container) — typically used to wrap each docked child for sizing/styling
- [Authoring Layouts — Array](Authoring-Layouts-Array) — for non-docked horizontal/vertical layouts
- [`layouts.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json) — authoritative JSON schema
