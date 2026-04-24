# Authoring Locations — Map Placement

A location only shows up on a tracker map if you tell it where to go. The `map_locations` array on a location object is a list of **placements** — `(map, x, y)` triples plus optional sizing and per-placement visibility overrides — that put the location's icon on one or more map images.

> See [Authoring Locations](Authoring-Locations) for the location/section structure. Per-placement visibility filtering is documented separately on [Authoring Locations — Visibility](Authoring-Locations-Visibility).

## The two prerequisites

Before a location's `map_locations` entries do anything, two things must already exist:

1. **The map itself.** Maps are declared in their own JSON file (`maps.json` or anything you load via `Tracker:AddMaps(...)`) and registered with a `name`, an image, a default location size, and other map-wide properties. The `map_locations` entry references the map by that name.
2. **The location must have at least one section.** Locations with no sections are dropped from the visible-locations set entirely, and their `map_locations` are skipped at parse time.

## Top-level structure

`map_locations` is an array of placement objects:

```json
{
  "name": "Eastern Palace",
  "sections": [
    { "name": "Dungeon", "item_count": 5, "access_rules": [ "lamp,bow" ] }
  ],
  "map_locations": [
    { "map": "lightworld", "x": 1850, "y": 380, "size": 28 }
  ]
}
```

A location can be placed on as many maps as you want — for example, an item that exists in both the Light World and Dark World maps for the same overworld coordinate, or a dungeon entrance that should also appear on a "compass" overlay map.

## Per-placement fields

Parsed in `EmoTracker.Data/LocationDatabase.cs:LoadLocation` (the `map_locations` block).

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `map` | string | **yes** | — | The `name` of an already-registered map. Case-insensitive. Unknown map names cause the placement to be silently skipped. |
| `x` | number | **yes** | — | Horizontal coordinate of the location's center on the map image, in the map's coordinate system. |
| `y` | number | **yes** | — | Vertical coordinate. |
| `size` | number | no | the map's `LocationSize` | Diameter (in map pixels) of the location square. Set per placement when you want one icon larger/smaller than the rest. `< 0` falls back to the map default. |
| `border_thickness` | number | no | the map's `LocationBorderThickness` | Outline thickness for the location square. `< 0` falls back to the map default. |
| `badge_size` | number | no | 75% of `size` | Size of any badges drawn on the location (typically the icons of captured items / hosted items). Set explicitly to override the auto-sizing. |
| `badge_alignment` | enum | no | `bottomright` | Anchor point on the location square where badges attach. One of: `topleft`, `top`, `topright`, `left`, `center`, `right`, `bottomleft`, `bottom`, `bottomright`. See [Authoring-Locations-Capture-Badges]. |
| `badge_offset` | string | no | `"0, 0"` | Additional pixel offset applied to badges after alignment. Format: `"x, y"`. Additive with the section-level `capture_badge_offset`. See [Authoring-Locations-Capture-Badges]. |
| `enable_badge_hit_test` | boolean | no | `false` | If `true`, badges drawn on this placement intercept mouse events instead of letting them pass through to the underlying location square. Useful when the badge has its own click target; usually safe to leave at the default. |
| `always_visible` | boolean | no | `false` | If `true`, this placement is always visible on the map regardless of accessibility. Equivalent to a "force-visible" rule that always passes. |
| `restrict_visibility_rules` | array of string | no | none | Logic that *restricts* when this placement is allowed to appear. See [Visibility → Visibility on map locations](Authoring-Locations-Visibility#visibility-on-map-locations). |
| `force_visibility_rules` | array of string | no | none | Logic that forces the placement to be shown. |
| `force_invisibility_rules` | array of string | no | none | Logic that forces the placement to be hidden. |
| `visibility_rules` | array of string | no | none | **Deprecated.** Same as `restrict_visibility_rules`. Use `restrict_visibility_rules` for new packs. |

## Coordinate systems

The `x` and `y` you supply are in **the map image's own pixel coordinate system** — i.e., the coordinates you'd see in an image editor opening the map PNG, with `(0, 0)` at the top-left.

- The runtime scales the map image to fit the available area in the EmoTracker window, but it scales coordinates along with it. You always author in the source-image space.
- `size` is in the same units, so a `size: 32` location is 32 source-image pixels wide regardless of how the map is currently displayed.

The most reliable way to author coordinates is to open the map image in a paint program (or use any pixel-coordinate display tool) and read off the pixel position of each location.

## Sizing

You typically set `size` once on your map definition and let every placement inherit it, but per-placement overrides are useful when:

- A particular location is much larger or smaller than the rest (boss arenas vs single-chest spots).
- Two locations sit on top of each other and one needs to be smaller so the other is clickable.
- A "decoration" placement should be visually subdued.

`badge_size` defaults to 75% of `size`, which is the right ratio for almost every case. Override it when the badges (typically captured-item icons) need to be larger or smaller than the location square itself — for example, if the location square is intentionally tiny but you still want the badge to be readable.

## Multiple placements per location

You can list as many placements as you like in one `map_locations` array — useful for:

- **Cross-map locations.** A dungeon entrance that should appear on both an overworld and a "dungeons-only" overlay map.
- **Grouping locations.** A single logical location that should be visible at several spots on the same map (e.g. a "fountain" that appears at every fountain location).

Each placement is independent: per-placement visibility rules apply only to that placement, not the others.

## Per-placement visibility

The four visibility-related fields (`force_invisibility_rules`, `force_visibility_rules`, `restrict_visibility_rules`, `always_visible`) let you decide *per map* when a placement is visible without affecting the section visibility or any other placements of the same location.

The full evaluation order and field reference lives on [Authoring Locations — Visibility → Visibility on map locations](Authoring-Locations-Visibility#visibility-on-map-locations). The short version:

- **`always_visible: true`** is the simplest "always show this dot" affordance.
- **`force_invisibility_rules`** wins over everything else.
- **`force_visibility_rules`** wins over `restrict_visibility_rules` and the underlying location accessibility.
- **`restrict_visibility_rules`** acts as a gate when set, allowing the placement to appear only if at least one rule passes.

When in doubt, use `restrict_visibility_rules` for "show only when this setting is enabled", and reach for the force-* variants only when you genuinely need to override accessibility-based filtering.

## A worked example

```json
[
  {
    "name": "Eastern Palace",
    "color": "red",
    "access_rules": [ "moonpearl" ],
    "sections": [
      { "name": "Dungeon", "item_count": 5, "access_rules": [ "lamp,bow" ] },
      { "name": "Armos",   "item_count": 1, "access_rules": [ "lamp,bow,bigkey0" ], "hosted_item": "ep_prize" }
    ],
    "map_locations": [
      { "map": "lightworld", "x": 1850, "y": 380, "size": 28 },
      { "map": "dungeons",   "x":  120, "y": 200, "size": 40, "always_visible": true }
    ]
  }
]
```

This places Eastern Palace at `(1850, 380)` on the `lightworld` map at the default-ish size, **and** at `(120, 200)` on a dedicated `dungeons` overlay map at 40 pixels (always visible regardless of whether the player can actually reach it yet).

## Tips and pitfalls

- **Map name typos are silent.** A `"map": "lightwordl"` placement just disappears with no error. Always verify a placement appears after authoring.
- **Use a paint program for coordinates.** Eyeballing `(x, y)` always produces drift; reading the value from an image editor's pixel cursor is fast and accurate.
- **Don't `restrict_visibility_rules` your entire map.** It's tempting to use restrict-visibility for "the player hasn't enabled this feature yet" filtering on every location. A cleaner alternative is often to load a different map entirely from a script when the feature toggles, leaving each location's placements independent.
- **`size` and `border_thickness` at `< 0` fall back to the map default**, which is the typical "use the same value as everything else" idiom. Don't write `size: 0` thinking it means "use the default" — that gets you a zero-pixel location.
- **Locations with no sections never get placed.** If a location's icon isn't appearing on a map, the most common cause is that all of its sections were dropped at load time (typically because they had `item_count: 0` and no `hosted_item`).

## See also

- [Authoring Locations](Authoring-Locations) — top-level format and per-location/section fields
- [Authoring Locations — Visibility → Visibility on map locations](Authoring-Locations-Visibility#visibility-on-map-locations) — full description of the per-placement visibility rule fields
- [Authoring Locations — Hosted Items](Authoring-Locations-Hosted-Items) — hosted items show as badges on map placements
- [Map Locations](Map-Locations) — user-facing view of how players interact with map placements
- [`locations.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/locations.json) — authoritative JSON schema
