# Authoring Locations — Hosted Items

A **hosted item** is an item that "lives on" a section instead of (or in addition to) chests. The classic use case is a dungeon prize: a section with a single icon next to it (a pendant, a crystal, a boss reward) that automatically advances when the player clears the section.

This is what makes Eastern Palace's **Armos** section show a green check next to the boss icon as soon as you mark the boss defeated.

> See [Authoring Locations](Authoring-Locations) for the section structure this attaches to. The user-facing view appears in [Map Locations → Multiple sections in one location](Map-Locations#multiple-sections-in-one-location).

## Declaring a hosted item

A section hosts an item by referencing its **code**:

```json
{
  "name": "Armos",
  "item_count": 1,
  "hosted_item": "ep_prize",
  "access_rules": [ "lamp, bow, bigkey0" ]
}
```

The string `ep_prize` is a code provided by an item declared in your items JSON. The section's hosted item slot displays whichever icon that code currently resolves to — typically a [Progressive Toggle](Authoring-Items-Progressive-Toggle) item that cycles through the possible prizes for the dungeon.

The reference is resolved at **load time** via `ItemDatabase.FindProvidingItemForCode()`, which means:

- The item providing this code must already be loaded by the time the locations file loads. Load items before locations from your `init.lua`.
- If no item provides the code, the section silently has no hosted item — there's no error, the field just becomes a no-op.
- The lookup uses the **first** item that provides the code.

## How it interacts with the section's chest count

A section can have **chests, a hosted item, or both**:

- A section with `item_count: 1` and `hosted_item: "ep_prize"` shows up with one chest icon **and** the hosted item icon.
- A section with `item_count: 0` and `hosted_item: "ep_prize"` shows just the hosted item icon. (Sections with `item_count: 0` and no hosted item are silently dropped at load time.)
- A section with `item_count: 5` and no hosted item shows just the row of five chests.

For an Armos-style "boss reward only" section, set `item_count: 1` and `hosted_item` to the prize code — the chest represents "did you defeat the boss" and the hosted item represents "what prize did this dungeon end up with".

## What "providing the hosted code" means

The section's view of its hosted item is driven by `HostedItem.ProvidesCode(HostedItemCode)`:

- **Returns `0`** when the hosted item doesn't currently advertise the code — the prize is still "open" and the chest is still unchecked from the location's POV.
- **Returns `> 0`** when the hosted item *does* advertise the code — the prize is "satisfied" and the section behaves as if its single chest is already checked.

This is what lets the runtime keep the location-level "any sections still open?" calculation honest even when the only check in a section is a hosted item.

## What happens when the section is cleared

When the player clears the section — by clicking it down to zero chests, or by right-clicking the location on the map (which calls `FullClearAllPossible()`) — the runtime calls:

```csharp
if (s.HostedItem != null)
    s.HostedItem.AdvanceToCode(s.HostedItemCode);

s.AvailableChestCount = 0;
```

`AdvanceToCode(code)` asks the hosted item to advance itself until it provides the given code. For a [Progressive](Authoring-Items-Progressive) or [Progressive Toggle](Authoring-Items-Progressive-Toggle) prize item, that means "move to the stage that advertises this code"; for a [Toggle](Authoring-Items-Toggle), it means "turn yourself on".

The result: clearing a dungeon's section automatically commits the prize the player has currently selected, without an extra click.

## A typical "dungeon prize" pattern

Most randomizer packs use this pattern: one prize-tracking item per dungeon, declared as a progressive that cycles through every possible prize, plus a hosted reference from the dungeon's reward section.

### The prize item (in items JSON)

```json
{
  "name": "Eastern Palace Prize",
  "type": "progressive_toggle",
  "stages": [
    { "img": "items/prize_unknown.png", "codes": "ep_prize"            },
    { "img": "items/prize_pendant.png", "codes": "ep_prize,pendant_courage" },
    { "img": "items/prize_crystal.png", "codes": "ep_prize,crystal:1"      }
  ]
}
```

This item lets the player **right-click to cycle prizes** (right click advances stage on a [Progressive Toggle](Authoring-Items-Progressive-Toggle)), and **left-click to toggle "I've claimed this prize"** (left click toggles active state).

Logic elsewhere in the pack can check `pendant_courage` or `crystal:1` to see whether this dungeon contributed a particular prize.

### The hosted reference (in locations JSON)

```json
{
  "name": "Eastern Palace",
  "sections": [
    { "name": "Dungeon", "item_count": 5, "access_rules": [ "lamp,bow" ] },
    {
      "name": "Armos",
      "item_count": 1,
      "hosted_item": "ep_prize",
      "access_rules": [ "lamp, bow, bigkey0" ]
    }
  ]
}
```

When the player clicks the chest in the Armos row to mark Eastern Palace's boss defeated, the prize item gets `AdvanceToCode("ep_prize")` — which is a no-op if it's already on a stage providing that code, or moves it to the next prize stage otherwise. Either way, the prize is now "committed" to the dungeon.

## Showing or hiding the hosted item icon

By default the hosted item is rendered next to the section's chest list. If you want to suppress that — for example because the prize is already shown elsewhere on screen and you don't want the duplicate — there's no per-section flag for it; the related `show_gate_item` flag controls **gate** items, not hosted items.

If you need to truly hide the hosted item from the section UI, the cleanest approach is to use a [`sectionchests`](Authoring-Items-Section-Chests-Proxy) item somewhere else and reference the section by code instead of marking it as the section's hosted item.

## Tips and pitfalls

- **Items must load before locations.** `hosted_item` codes are resolved at parse time. If your `init.lua` loads locations before items, the lookup silently fails and your prize never appears.
- **The hosted item is typically a progressive or progressive toggle.** Plain toggles work too but only for "binary" prizes ("did you reach this boss?" with no notion of "what does this dungeon give"). Use a progressive when there are multiple possible prizes.
- **The same item can be hosted by multiple sections.** This is rarely useful — `AdvanceToCode` from one section will affect the visible state of the other — but it's not prevented by the loader.
- **Don't use a [Static](Authoring-Items-Static) item as a hosted item.** Static items don't respond to `AdvanceToCode` so clearing the section won't update them.
- **If the prize cycles through several stages**, make sure each stage advertises the prize's "container" code (like `ep_prize` in the example above) — otherwise the runtime can't tell that the item is "providing" the hosted code at any stage.

## See also

- [Authoring Locations](Authoring-Locations) — top-level format and per-section fields
- [Authoring Items — Progressive Toggle](Authoring-Items-Progressive-Toggle) — the typical item type used as a hosted prize
- [Authoring Items — Progressive](Authoring-Items-Progressive) — for prize cycles that don't need a separate "claimed" toggle
- [Map Locations → Multiple sections in one location](Map-Locations#multiple-sections-in-one-location) — user-facing view of a section with a hosted item
- [`locations.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/schema/locations.json) — authoritative JSON schema
