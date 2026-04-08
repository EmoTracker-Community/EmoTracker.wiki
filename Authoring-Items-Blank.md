# Authoring Items — Blank

A **blank** item is an empty, non-interactive grid slot. It takes up space in the items area, contributes nothing to logic, and does nothing when clicked. Its only purpose is **layout padding** — forcing items to line up in specific rows and columns in the items grid.

> See [Authoring Items](Authoring-Items) for the general items file format and base fields. This page only covers fields specific to the `blank` type.

## JSON schema

Parsed in `EmoTracker.Data/Items/BlankItem.cs`. Matches the `blank` branch in [`items.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/items.json).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"blank"` | **yes** | — | Literal string. |
| `name` | string | **yes** | — | Still required by `ItemBase`, even though the blank has no visible name. Use something descriptive like `"spacer_row_1"` so you can reference it from a layout if needed. |

That's it. The blank item **does not accept** `img`, `codes`, `capturable`, or any other content fields — it's intentionally empty. `capturable` is forced to `false` internally.

## Mouse behavior

| Button | Action |
|---|---|
| Left click | *(nothing)* |
| Right click | *(nothing)* |

See [Item Types And Mouse Controls](Item-Types) for the full item-type overview.

## Examples

### A pair of spacers in an items file

```json
[
  {
    "name": "spacer_row_1_a",
    "type": "blank"
  },
  {
    "name": "spacer_row_1_b",
    "type": "blank"
  }
]
```

These two items can then be referenced by name in your layout JSON to leave two empty cells in a row.

## Tips and pitfalls

- **Prefer layout-based spacing when possible.** The layout system supports explicit gaps and sizing — adding empty grid cells with `blank` items is only necessary when the layout type you're using requires a cell-per-cell item list.
- **Use unique `name` values.** Even though blanks don't appear anywhere by name to the user, EmoTracker requires item names to be unique across the pack. Use a suffix or row number when you have multiple blanks.
- **Don't try to make blanks do things.** If you find yourself wanting codes or a click action on a blank, you actually want a [Static](Authoring-Items-Static) item.

## See also

- [Authoring Items](Authoring-Items) — top-level items file format and base fields
- [Authoring Items — Static](Authoring-Items-Static) — a non-interactive item that *does* provide codes
- [`items.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/items.json) — authoritative JSON schema
