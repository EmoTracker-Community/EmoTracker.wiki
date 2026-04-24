# Authoring Locations — Captured Items

A **captured item slot** is a small dashed-outline box on a section that lets the player record *which item turned up there*. This is one of EmoTracker's most useful features for randomizers — it gives players a way to track open-shuffle results section-by-section without polluting the items grid.

> See [Authoring Locations](Authoring-Locations) for the section structure this attaches to. The user-facing view is documented at [Map Locations → Capturable item slots](Map-Locations#capturable-item-slots).

## Enabling it on a section

Set `capture_item: true` on any section in your locations JSON:

```json
{
  "name": "Island",
  "item_count": 1,
  "capture_item": true,
  "access_rules": [ "moonpearl, flippers" ]
}
```

That's all that's strictly required. The section now renders a dashed-outline empty slot next to its chest icons, and clicking it opens a picker populated with every item in the pack that's marked `capturable: true` (which is the default for most item types — see [Authoring Items → Fields every item shares](Authoring-Items#fields-every-item-shares)).

## Customising the picker layout

By default, the capture picker uses a generic layout. If you want a tailored picker — for instance, to group items by category or to expose only a subset of items — set `capture_item_layout` to the **name of a layout** that's already loaded in your pack:

```json
{
  "name": "Island",
  "item_count": 1,
  "capture_item": true,
  "capture_item_layout": "tracker_capture_item_overworld",
  "access_rules": [ "moonpearl, flippers" ]
}
```

The named layout must already exist when the locations file is parsed, so load any pack-specific capture layouts from `Tracker:AddLayouts(...)` before you load the locations file from your `init.lua`.

The default capture layout EmoTracker falls back to internally is `tracker_capture_item` — so if you want to override it pack-wide, define a layout with that exact name and EmoTracker will pick it up automatically.

## What "capturable" means on the item side

For an item to be selectable in a capture picker, **the item itself** needs to allow it. This is set on the item via the `capturable` field:

```json
{
  "name": "Hookshot",
  "type": "toggle",
  "img": "items/hookshot.png",
  "codes": "hookshot",
  "capturable": true
}
```

The default value depends on the item type:

| Item type | Default `capturable` |
|---|---|
| `toggle`, `progressive`, `consumable`, `progressive_toggle`, `toggle_badged` | `true` |
| `static`, `composite_toggle`, `sectionchests`, `blank` | `false` (forced) |

Most items in a randomizer pack are toggles or progressives, so by default everything is selectable. Use `capturable: false` on a per-item basis to hide an item from capture pickers (useful for utility/setting items).

## What happens when an item is captured

Captured items affect three things at runtime:

### 1. The slot displays the captured item's icon

The dashed outline disappears and the item's icon (specifically its `PotentialIcon`, so any current stage / state shows correctly) appears in its place. See [Map Locations → Captured Items](Map-Locations#capturable-item-slots) for the user-facing view.

### 2. Inspect-level rules are excluded from the section's accessibility calculation

`Section.RefreshAccessibility()` switches to a different accessibility calculation when a capture is present:

```csharp
if (CapturedItem != null)
    mCachedAccessibility = Min(mOwner.BaseAccessibilityLevel, AccessibilityRules.AccessibilityWithoutModifiers);
else
    mCachedAccessibility = Min(mOwner.BaseAccessibilityLevel, AccessibilityRules.Accessibility);
```

The difference between the two paths is `AccessibilityWithoutModifiers`, which is identical to the normal calculation except that **rules whose result is `Inspect` are skipped entirely**.

What that means in practice:

- **A section that was already at SequenceBreak or Normal stays exactly where it was.** If a non-inspect rule was already producing the section's color, capturing changes nothing about the displayed accessibility.
- **A section whose only path was an inspect rule loses its inspect color.** It re-evaluates against the *remaining* non-inspect rules — and if there are none (or none of them pass), the section drops back to whatever those rules produce, which is often `None` (red).
- **Capturing does not make an unreachable section reachable.** It removes the inspect-level "you can peek at this" signal but doesn't add any new accessibility. A section the player can't actually retrieve right now will display as red after capture, not green.

The reasoning: capturing is a *commitment* that the player has identified what's in the section. The inspect modifier exists to say "we can see what's here but can't grab it"; once the player has marked what's there, that signal is no longer useful. Whether they can actually go get it is a separate question that the non-inspect rules answer on their own.

### 3. Auto-pin (optional)

If the user has the **"Pin locations on item capture"** setting enabled in EmoTracker's preferences, capturing an item automatically pins the location to the [Pinned Locations](Map-Locations#the-pinned-locations-panel) panel. This is a runtime user preference, not something you control from JSON — but you should be aware it can happen, so don't be surprised when test users report locations sticking around after they capture into them.

## Auto-clearing the section on capture (`clear_on_capture`)

Set `clear_on_capture: true` on a section to automatically set its chest count to zero the moment an item is captured into it:

```json
{
  "name": "Entrance",
  "item_count": 1,
  "capture_item": true,
  "clear_on_capture": true
}
```

When `clear_on_capture` is set, the capture slot is **not** cleared — the item you just captured remains in the slot. This is intentional: `clear_on_capture` means "capturing this item is equivalent to having collected this check but we want to remember it later", so the capture record persists.

## Adding a badge to the map (`capture_badge_offset`)

Set `capture_badge_offset` on a section to automatically show the captured item's icon as a badge on the parent location's map pin. This is a way to display "what was at this spot" directly on the map:

```json
{
  "name": "Entrance",
  "item_count": 1,
  "capture_item": true,
  "capture_badge_offset": "0, 0",
  "clear_on_capture": true
}
```

The value is an `"x, y"` pixel offset nudging the badge from its map-placement anchor. Badge position, size, and alignment are further controlled by the `badge_alignment`, `badge_offset`, and `badge_size` fields on the `map_locations` entry. For the full reference, see [Authoring-Locations-Capture-Badges].

## What happens when a section is cleared with a capture

When the player clears the last chest in a captured section (via right-click on the location's map icon, or by manipulating the chest count down to zero), the runtime calls:

```csharp
if (value == 0 && CapturedItem != null)
{
    CapturedItem.AdvanceToCode();
    CapturedItem = null;
}
```

That `AdvanceToCode()` call asks the captured item itself to advance one step — for a [Toggle](Authoring-Items-Toggle) it activates, for a [Progressive](Authoring-Items-Progressive) it goes to the next stage, etc. The intent: capturing an item then clearing the section means "I went here and got this item", so the item's tracker state should reflect that automatically.

After the advance, the slot is cleared back to empty. The section is now cleared, the captured information has been "committed" to the actual item state, and the slot is ready to be reused if the player un-clears the section later.

This default behavior has two exemptions:

- **`clear_on_capture: true`** — when `clear_on_capture` triggers the section clear, the capture is preserved (it was just set). The section clears; the slot does not.
- **`capture_persist: true`** — opt into preserving the capture and its badge even when the section is cleared by any means (user interaction, autotracker, etc.):

```json
{
  "name": "Ledge",
  "item_count": 1,
  "capture_item": true,
  "capture_persist": true
}
```

With `capture_persist: true`, clearing the section does **not** call `AdvanceToCode()` on the captured item and does not clear the slot. The player can still manually clear the capture from the UI. Use this when you want the map (or section UI) to continue showing what was there after the section is marked done.

## Examples

### A simple overworld check with capture

```json
{
  "name": "Library",
  "sections": [
    {
      "name": "Library",
      "item_count": 1,
      "capture_item": true,
      "access_rules": [ "pegasusboots" ]
    }
  ]
}
```

### A check that's only inspectable until captured

```json
{
  "name": "Mire Shed",
  "sections": [
    {
      "name": "Left Chest",
      "item_count": 1,
      "capture_item": true,
      "access_rules": [
        "moonpearl, glove:2, flute",
        "{ telepathic_tile_mire }"
      ]
    }
  ]
}
```

The second rule (wrapped in `{...}`) makes this section show as **inspect** (blue) when the player has the telepathic tile reading but is missing moon pearl, titan's mitt, or the flute. Once they capture the item that's in there, the inspect rule is dropped from the calculation and only the first rule contributes — so the section displays whatever level that rule produces on its own: **green** if they have all three items, **red** if they don't. Capturing doesn't make the section reachable; it just removes the "you can peek at this" signal.

### A custom capture picker layout

```lua
-- scripts/init.lua
Tracker:AddLayouts("layouts/capture_picker_overworld.json")
Tracker:AddLocations("locations/overworld.json")
```

```json
// locations/overworld.json
{
  "name": "Lake Hylia Island",
  "sections": [
    {
      "name": "Island",
      "item_count": 1,
      "capture_item": true,
      "capture_item_layout": "tracker_capture_item_overworld"
    }
  ]
}
```

## Tips and pitfalls

- **Capture pickers can be empty.** If every `capturable` item in your pack is filtered out (or you set them all to `capturable: false`), the picker will open with no items in it. Always test the picker after authoring.
- **`capture_item_layout` is a name, not a path.** It refers to a layout you've already loaded — typing the wrong name silently falls back to the default layout, which is hard to debug.
- **Captured items persist across saves.** They're written into the save file and restored on load — see [Saving and Loading → What can invalidate a save file](Saving-and-Loading#what-can-invalidate-a-save-file) for the user-facing version.
- **Don't use captures as a logic mechanism.** Captured items don't add codes to the global pool — they only affect the section they're captured in. If you need a "the player has marked this section as containing X" code, drive it from a script that watches `Section.CapturedItem` and updates an item's state accordingly.

## See also

- [Authoring Locations](Authoring-Locations) — top-level format and per-section fields
- [Authoring Locations — Accessibility Logic → Inspect](Authoring-Locations-Accessibility-Logic#inspect--rule-) — the modifier captures interact with
- [Authoring Items](Authoring-Items) — the items system that captured items reference
- [Map Locations → Capturable item slots](Map-Locations#capturable-item-slots) — user-facing view
- [Authoring-Locations-Capture-Badges] — showing captured items as badge icons on map
- [`locations.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/locations.json) — authoritative JSON schema
