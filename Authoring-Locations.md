# Authoring Locations

This page describes the **locations JSON format** used by EmoTracker packs to declare every checkable spot in a game — chests, dungeons, NPCs, heart pieces, bosses, and so on. It's the top of a small hierarchy: read this page first for the general rules and concepts, then jump to the sub-pages for the deeper topics that don't fit cleanly here (logic, captures, hosted items, map placement).

> New to pack authoring? Read [Developer Setup](Developer-Setup) first to wire up VS Code schema validation, then [Authoring Items](Authoring-Items) — items and locations cross-reference each other extensively.

## Locations and sections — the two key concepts

EmoTracker's location model has exactly two levels:

- **Locations** are nameable groups in the world: `Eastern Palace`, `Lake Hylia Island`, `Hyrule Castle`. They live in a tree (one or more roots, each with optional `children`), have a single overall accessibility level, and can be placed on one or more maps.
- **Sections** are the *actual checkable things inside a location*: a row of treasure chests, a single boss reward, a heart container behind a side door. Each section has its own chest count, its own accessibility logic, its own visibility rules, and optionally a captured-item slot or a hosted item.

A location with **no sections** is just an organizational node (a folder for `children`). A location with sections is what users interact with — the location popup is the section list, and the user clicks chests / captures items / advances hosted items at the section level.

The split exists for two big reasons:

1. **Different parts of the same location can be reached by different paths.** Eastern Palace's normal chests need a bow but the boss reward needs the boss key — two sections, two access rules.
2. **Sections can be visible or hidden independently.** A "hard logic" check can be filtered to only show when the user enables a setting that exposes it.

## Where locations files live

Locations are loaded from Lua at pack init time, the same way items are:

```lua
-- scripts/init.lua
Tracker:AddLocations("locations/dungeons.json")
Tracker:AddLocations("locations/overworld.json")
```

- Paths are **relative to the pack root**.
- You can split your locations across any number of files. Order matters when one location's `parent` field references another location by name (the parent must already exist).
- Legacy packs may use a single root-level `locations.json`, which EmoTracker still loads automatically. New packs should use explicit `Tracker:AddLocations(...)` calls.

> Items typically need to be loaded **before** locations, so that location section fields like `gate_item` and `hosted_item` can resolve their item-code references at parse time.

## Top-level structure

A locations file is a **JSON array of location objects**, with no wrapping object:

```json
[
  {
    "name": "Eastern Palace",
    "color": "red",
    "access_rules": [ "moonpearl" ],
    "sections": [
      {
        "name": "Dungeon",
        "item_count": 5,
        "access_rules": [ "lamp,bow" ]
      },
      {
        "name": "Armos",
        "item_count": 1,
        "hosted_item": "ep_prize",
        "access_rules": [ "lamp,bow,bigkey0" ]
      }
    ],
    "map_locations": [
      { "map": "lightworld", "x": 1850, "y": 380 }
    ]
  }
]
```

Each location requires at minimum a `name`. Everything else — sections, children, map placements, access rules, color — is optional.

> The canonical schema is published in [`EmoTracker-Service/schema/locations.json`](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/schema/locations.json). Wire it up in VS Code via [Developer Setup → Configuring JSON schema validation](Developer-Setup#configuring-json-schema-validation-in-vs-code) so you get autocomplete and inline validation while authoring.

## Per-location fields

Parsed in `EmoTracker.Data/LocationDatabase.cs:LoadLocation`. The location object accepts:

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | **yes** | — | Display name. Must be unique across the pack — it's the lookup key for `parent` references and for `Location/Section` code references from logic. |
| `short_name` | string | no | inherited from `name` | Used in compact UI like the Pinned Locations panel. |
| `parent` | string | no | tree position | Override the location's parent — takes a previously-loaded location's `name`. Lets you stitch locations across files. |
| `color` | string | no | inherited from parent | The color of the strip on the location's popup card. **This is a pack-author display grouping**, not an accessibility indicator. Inherits from the parent location if not set, so set it once on a top-level node and the whole subtree picks it up. See the user-facing [Map Locations](Map-Locations) page for what this looks like in the UI. |
| `access_rules` | array of string | no | always accessible | The location's own accessibility logic. See [Authoring Locations — Accessibility Logic](Authoring-Locations-Accessibility-Logic). |
| `sections` | array | no | empty | The actual checkable things inside this location. See [Per-section fields](#per-section-fields). |
| `children` | array | no | empty | Nested locations whose accessibility is gated by this location's. |
| `map_locations` | array | no | none | Where on which maps this location appears. See [Authoring Locations — Map Placement](Authoring-Locations-Map-Placement). |
| `chest_opened_img` / `chest_unopened_img` | string | no | inherited / pack default | Override the chest icons used on this location's section UI (and inherited by sections). |
| `always_allow_chest_manipulation` | boolean | no | `false` | If `true`, the user can click chests in this location's sections even when accessibility is below `Unlockable`. Useful for "always-fixed" locations. Inherits to sections. |
| `auto_unpin_on_clear` | boolean | no | `false` | If `true`, the location automatically unpins itself once it's fully cleared. Inherits to sections. |

### Hierarchy and inheritance

A location can be placed in the tree in two ways:

1. **Nested via `children`** — declare child locations inside the parent's `children` array. The child's accessibility is automatically the **minimum** of its own logic and the parent's logic.
2. **Late-bound via `parent`** — declare the location at the file's top level with a `"parent": "Some Other Location"` field. EmoTracker resolves the reference at load time.

Use `children` when the parent–child relationship is structural and lives in one file. Use `parent` when you want to reorganize across files (for example, declare every dungeon at the top level, then assemble them under a "Dungeons" wrapper from a different file).

A few things inherit down the tree automatically:

- `color` (the popup color strip) inherits from parent → child if the child doesn't set its own.
- `access_rules` are **AND-ed** with the parent's by the runtime — a child can never be more accessible than its parent.

## Per-section fields

Each entry inside a location's `sections` array is its own object. Parsed in the same `LoadLocation` method.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | **yes** | — | Section display name. Combined with the parent location's `name` it forms the section's lookup code: `Eastern Palace/Dungeon`. |
| `short_name` | string | no | `name` | Compact display name (used in pinned locations). |
| `item_count` | integer | no | `0` | Number of chests / checks in this section. A section with `item_count: 0` and no `hosted_item` is dropped from the location at load time. |
| `clear_as_group` | boolean | no | `true` | If `true`, clicking any chest in the section clears all of them at once; right click resets all. If `false`, each click toggles one chest. |
| `capture_item` | boolean | no | `false` | If `true`, the section gets a [capturable item slot](Authoring-Locations-Captured-Items) next to its chests. |
| `capture_item_layout` | string | no | the pack default | Which already-loaded layout to use for the section's capture-item picker popup. See [Captured Items](Authoring-Locations-Captured-Items). |
| `hosted_item` | string | no | none | A code identifying an item that this section "hosts" — typically a dungeon prize or boss reward. See [Hosted Items](Authoring-Locations-Hosted-Items). |
| `gate_item` | string | no | none | A code for the item the section is **gated** by (like a small key). When the user has enough of the gate item, the section becomes accessible. Used together with `gate_access_rules`. See [Accessibility Logic → Gates](Authoring-Locations-Accessibility-Logic#gates). |
| `gate_access_rules` | array of string | no | none | Logic that runs *with* the gate item taken into account (e.g. logic for "after you've used the small key"). See [Accessibility Logic → Gates](Authoring-Locations-Accessibility-Logic#gates). |
| `gate_bypass_rules` | array of string | no | none | Logic that lets the player bypass a gate without consuming the gate item. See [Accessibility Logic → Gates](Authoring-Locations-Accessibility-Logic#gates). |
| `show_gate_item` | boolean | no | `true` | Whether to render the gate item icon next to the section. |
| `access_rules` | array of string | no | always accessible | Logic for whether this section is reachable. See [Authoring Locations — Accessibility Logic](Authoring-Locations-Accessibility-Logic). |
| `visibility_rules` | array of string | no | always visible | Logic for whether this section even appears in the UI. Same syntax as `access_rules` but applied to visibility. See [Authoring Locations — Visibility](Authoring-Locations-Visibility). |
| `thumbnail` | string | no | none | Pack-relative image to show next to the section name. |
| `chest_opened_img` / `chest_unopened_img` | string | no | inherited | Override the chest icons for just this section. |
| `always_allow_chest_manipulation` | boolean | no | inherited | Section-level override of the location's setting. |

### Sections drop themselves on load

Sections that have `item_count: 0` *and* no `hosted_item` are silently dropped from the location at load time, even if everything else parses fine. This is the most common reason a section "isn't appearing" in your popup — the loader deduplicates empty placeholder sections away.

## Visual properties (chest icons)

Locations and sections share a base `LocationVisualProperties` parser that handles the chest icon overrides:

- `chest_opened_img` — pack-relative image used for cleared chest slots in the section UI.
- `chest_unopened_img` — pack-relative image used for unchecked chest slots.
- `always_allow_chest_manipulation` — see above.

These cascade from the pack defaults → location → section, so you only need to override at the level where you actually need a different icon set (typically pack root for a uniform style, or a specific dungeon for themed art).

## Cross-referencing locations and sections from logic

Anywhere a code is accepted (item codes, access rules, etc.), you can reference a location or section by name using the **`@` prefix**:

- `@Eastern Palace` — references the *location*. Resolves to `1` (truthy) if the location's overall accessibility is at least `Unlockable`.
- `@Eastern Palace/Dungeon` — references the *section*. Resolves to `1` if that section's accessibility is at least `Unlockable`.

The `@` is mandatory — without it the runtime treats the string as an item code. Names are matched case-insensitively. This is how a section can require "another section is reachable" rather than directly listing the items needed.

Lua-implemented custom rules use a `$` prefix instead. See [Authoring Locations — Accessibility Logic → Custom logic in Lua](Authoring-Locations-Accessibility-Logic#custom-logic-in-lua--the--prefix).

## Putting it together — a small example

```json
[
  {
    "name": "Eastern Palace",
    "color": "red",
    "access_rules": [ "moonpearl" ],
    "sections": [
      {
        "name": "Dungeon",
        "item_count": 5,
        "access_rules": [ "lamp,bow" ],
        "clear_as_group": false
      },
      {
        "name": "Armos",
        "item_count": 1,
        "hosted_item": "ep_prize",
        "access_rules": [ "lamp,bow,bigkey0" ]
      }
    ],
    "map_locations": [
      { "map": "lightworld", "x": 1850, "y": 380, "size": 28 }
    ]
  },
  {
    "name": "Lake Hylia Island",
    "color": "green",
    "sections": [
      {
        "name": "Island",
        "item_count": 1,
        "capture_item": true,
        "access_rules": [
          "moonpearl,flippers",
          "moonpearl,mirror,glove:1"
        ]
      }
    ],
    "map_locations": [
      { "map": "lightworld", "x": 2370, "y": 1810 }
    ]
  }
]
```

This declares two locations on the light world map. Eastern Palace has two sections with different item requirements; Lake Hylia Island has one section with two alternative access paths and a capturable item slot.

## Sub-pages

The deeper topics each get their own page so this one stays scannable:

| Topic | Sub-page |
|---|---|
| Access and visibility logic syntax — codes, counts, sequence-break and glitch modifiers, inspect, gates | [Accessibility Logic](Authoring-Locations-Accessibility-Logic) |
| Filtering when a section or map location appears in the UI | [Visibility Rules](Authoring-Locations-Visibility) |
| Capturable item slots — letting the user mark which item was found at a section | [Captured Items](Authoring-Locations-Captured-Items) |
| Hosted items — sections that grant an item when cleared (dungeon prizes, bosses) | [Hosted Items](Authoring-Locations-Hosted-Items) |
| Placing locations on map images, sizing, badge handling, per-map visibility overrides | [Map Placement](Authoring-Locations-Map-Placement) |

## See also

- [Developer Setup](Developer-Setup) — tooling, schema validation, Lua/JSON learning resources
- [Authoring Items](Authoring-Items) — the items system that locations cross-reference
- [Map Locations](Map-Locations) — the user-facing view of what authored locations look like
- [Map Location Colors](Map-Location-Colors) — what the map square colors mean to players
- [`locations.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/schema/locations.json) — the authoritative JSON schema
