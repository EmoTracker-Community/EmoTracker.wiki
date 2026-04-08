# Authoring Layouts — Container

A **container** is the simplest layout element type — a wrapper that holds one or more children. Multiple children stack on top of each other in z-order, so it's the right type when you want to overlay one element on another (e.g., a chest count badge on top of a chest icon) or when you just need a "wrap a child in something" layer for sizing or hit-testing purposes.

The same parser handles three closely related types: `container`, the legacy `grid` alias, and `viewbox` (which behaves identically at parse time but is rendered differently — see [ViewBox](#viewbox) below).

> See [Authoring Layouts](Authoring-Layouts) for the file format and base fields. This page only covers fields specific to the `container` type.

## JSON schema

Parsed in `EmoTracker.Data/Layout/Container.cs`. Matches the `container` branch in [`layouts.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"container"` / `"grid"` / `"viewbox"` | **yes** | — | Literal string. `grid` is a legacy alias for `container`. |
| `content` | object **or** array | no | empty | Either a single layout element, or an array of layout elements. Multiple elements all share the container's bounds. |

Plus the standard base fields from [Authoring Layouts → Fields every layout element shares](Authoring-Layouts#fields-every-layout-element-shares).

### `content` accepts both shapes

The container parser is intentionally flexible:

- **Single child** (an object): `"content": { ... }` — one element fills the container.
- **Multiple children** (an array): `"content": [ {...}, {...} ]` — every element shares the container's bounds and stacks in declaration order.

Both shapes parse fine; pick whichever reads better. If you only have one child you can use the object form to skip an array layer.

## Examples

### Wrapping a single element to apply sizing

```json
{
  "type": "container",
  "width": 300,
  "height": 200,
  "background": "#FF222222",
  "content": {
    "type": "itemgrid",
    "rows": [
      [ "sword", "shield", "bow" ]
    ]
  }
}
```

### Stacking a badge over an icon

```json
{
  "type": "container",
  "content": [
    { "type": "image", "image": "images/chest.png" },
    {
      "type": "image",
      "image": "images/badge.png",
      "h_alignment": "right",
      "v_alignment": "bottom"
    }
  ]
}
```

The two children both occupy the same area; alignment hints determine which corner each one sits in.

## ViewBox

The `viewbox` type is a Container subclass with identical parsing — same `content` field, same base fields. The visual difference appears at render time: the runtime wraps the ViewBox's child in a control that **scales the child to fit** the available bounds, preserving its aspect ratio.

Use it when you want a layout subtree to grow or shrink with the window without authoring explicit `width` and `height` everywhere:

```json
{
  "type": "viewbox",
  "content": {
    "type": "itemgrid",
    "rows": [
      [ "sword", "shield", "bow" ],
      [ "hookshot", "lamp", "hammer" ]
    ]
  }
}
```

When the parent area resizes, the inner item grid scales up or down to fill it instead of using the items' fixed pixel sizes.

> The schema enum for layout types currently doesn't list `viewbox`, so you may see a validator warning. The parser supports it.

## Tips and pitfalls

- **Don't reach for `container` reflexively.** A lot of "wrap this in something" cases can be handled by setting fields directly on the child element. Use `container` when you genuinely need stacking, hit-test isolation, or a sizing wrapper.
- **Stacked children all hit-test.** If you stack two elements and don't want clicks on the top one to fall through, set `hit_test_visible: true` (the default). To deliberately let clicks pass through, set `hit_test_visible: false` on the overlay.
- **`grid` is legacy.** New packs should use `container`. The `grid` alias exists only for backwards compatibility with older packs and does not provide any actual grid layout — it's just a Container.
- **ViewBox preserves aspect ratio.** If the child's natural aspect doesn't match the available area, the ViewBox letterboxes the child rather than stretching it. Pair it with a parent that bounds both dimensions for predictable behavior.

## See also

- [Authoring Layouts](Authoring-Layouts) — top-level format and base fields
- [Authoring Layouts — Array](Authoring-Layouts-Array) — for a stacking-but-not-overlapping list
- [Authoring Layouts — Canvas](Authoring-Layouts-Canvas) — for free-form positioning of overlapping children
- [`layouts.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json) — authoritative JSON schema
