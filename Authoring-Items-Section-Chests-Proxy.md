# Authoring Items — Section Chests Proxy

A **section chests proxy** is a specialized item that mirrors the **unchecked chest count of a specific location section** into the items grid. It's how ALttPR-style dungeon prize + chest count displays work: the player clicks the chest icon next to a dungeon entry in the items area, and the underlying location's chest count updates as if they'd clicked the chests in the section directly.

> See [Authoring Items](Authoring-Items) for the general items file format and base fields. This page only covers fields specific to the `sectionchests` type.

## JSON schema

Parsed in `EmoTracker.Data/Items/SectionChestsProxyItem.cs`. Matches the `sectionchests` branch in [`items.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/schema/items.json).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"sectionchests"` | **yes** | — | Literal string. |
| `section` | string | **yes** | — | A location-section reference in **code format** — e.g. `"@Eastern Palace/Dungeon"`. See below. |
| `codes` | string | **yes** | — | Comma-separated codes the proxy exposes. The item's **count** (via `ProvidesCode`) matches the section's current unchecked chest count. |
| `capturable` | boolean | no | `false` | Forced to `false` internally; this item cannot be captured. |

## Section references

The `section` field uses EmoTracker's **code-style path syntax** for locating a location section:

```
@<Location Name>/<Section Name>
```

- The `@` prefix tells the resolver this is a location/section reference rather than an item code.
- `<Location Name>` is the `name` field of the location in your locations JSON.
- `<Section Name>` is the `name` field of the target section inside that location.
- The reference is resolved at **item load time**, and the target location must already exist when the item is loaded.

## Mouse behavior

| Button | Action |
|---|---|
| Left click | Decrement the section's **available** chest count by one (mark one chest checked) |
| Right click | Increment the section's **available** chest count by one (un-check one) |

Both actions require the section's chests to be "manipulable" — either because the section has `always_allow_chest_manipulation: true`, or because the section's current accessibility is high enough (unlockable or better), or because the global **"Always allow clearing"** setting is on.

See [Item Types And Mouse Controls → Section Chests Proxy](Item-Types#section-chests-proxy) for the user-facing explanation.

## Load order matters

Because the `section` reference is resolved at load time, **your locations must be loaded before any section chest proxy items**. In a typical pack `init.lua`, that means:

```lua
-- Load locations first
Tracker:AddLocations("locations/dungeons.json")
Tracker:AddLocations("locations/overworld.json")

-- Then items that reference them
Tracker:AddItems("items/dungeon_prizes.json")
```

If a proxy item loads before its section exists, the lookup returns `null` and the item silently does nothing when clicked.

## Examples

### Eastern Palace chest count proxy

Assumes a location with `"name": "Eastern Palace"` and a section named `"Dungeon"` is already loaded:

```json
{
  "name": "Eastern Palace Chests",
  "type": "sectionchests",
  "section": "@Eastern Palace/Dungeon",
  "codes": "ep_chests"
}
```

Placed in the items grid next to the dungeon's prize icon, this lets the player left-click to decrement the dungeon's unchecked chest count as they clear it.

## Tips and pitfalls

- **Don't use this as a general-purpose counter.** If you want an item that just counts something in the items grid, use a [Consumable](Authoring-Items-Consumable) — it's simpler and doesn't couple you to a specific location's state.
- **Layout vs grid.** Section chest proxies also appear *inside* location popups automatically (as the row of chest icons). You only need to declare a `sectionchests` item explicitly when you want to surface the same state in a different place — typically the items grid.
- **Reference strings are case-sensitive** when matching location and section names, so copy the names verbatim from your locations JSON.
- **Capturable is always false.** The schema allows you to set `capturable: true`, but the implementation forces it back to `false` because capture slots don't make sense for a proxy.

## See also

- [Authoring Items](Authoring-Items) — top-level items file format and base fields
- [Authoring Items — Consumable](Authoring-Items-Consumable) — for a plain numeric counter that isn't tied to a location
- [Item Types And Mouse Controls → Section Chests Proxy](Item-Types#section-chests-proxy) — user-facing click behavior
- [`items.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/schema/items.json) — authoritative JSON schema
- [`locations.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/schema/locations.json) — location + section format this proxy references
