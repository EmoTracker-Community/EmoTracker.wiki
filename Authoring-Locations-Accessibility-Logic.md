# Authoring Locations — Accessibility Logic

This page documents the **rule string syntax** that EmoTracker packs use to express access and visibility requirements on locations and sections — the contents of `access_rules`, `visibility_rules`, `gate_access_rules`, and `gate_bypass_rules` arrays.

> See [Authoring Locations](Authoring-Locations) for the location and section structure these rules attach to. Visibility rules use the same syntax but are documented separately on [Authoring Locations — Visibility](Authoring-Locations-Visibility).

## The two-level structure: rule arrays vs rules

Every `*_rules` field is an **array of rule strings**. The runtime evaluates them like this:

- **Within a single rule string**, codes are separated by commas. **All** codes in the rule must be satisfied — this is logical **AND**.
- **Across rules in the array**, the location's accessibility is the **best** result from any of them — this is logical **OR**.

So an array of two rule strings reads as "either of these two ways works", and within each rule string, every code listed must be present.

```json
"access_rules": [
  "moonpearl, flippers",
  "moonpearl, mirror, glove:1"
]
```

Reads as: *(moonpearl AND flippers)* **OR** *(moonpearl AND mirror AND a glove)*.

## Code references

The simplest building block of a rule is a **code**. A code is a string that resolves to a numeric count via the runtime's code-providers (items, locations, scripts):

| Resolves to | Looks like |
|---|---|
| An item code | `bow`, `lamp`, `moonpearl` |
| An item code with a required count | `bottle:2`, `swordlevel:3`, `gt_key:5` |
| A location reference | `Eastern Palace` (true if the location is at least Unlockable) |
| A section reference | `Eastern Palace/Dungeon` (true if that section is at least Unlockable) |

Code matching is **case-insensitive**, and whitespace around commas / inside the rule string is ignored.

### Required counts

By default, a code must have at least one provider (e.g. one bottle, one big key). Append `:N` to require at least N:

```jsonc
"access_rules": [
  "bottle:2"           // need at least 2 bottles
]
```

For [progressive items](Authoring-Items-Progressive) the count is the **sum across all providers**, so `swordlevel:3` is true only when the player has a tempered sword or better, assuming the stage codes inherit upward.

## Modifiers

Codes inside a rule can be wrapped in special tokens that change how the rule resolves them.

### Sequence break — `[code]`

A code wrapped in **square brackets** is **sequence-breakable**: if the player doesn't have it, the rule still passes but downgrades the result to the `SequenceBreak` accessibility level (yellow). Use this for items that aren't strictly required if the player is willing to do an unsafe trick.

```jsonc
"access_rules": [
  "lamp, [pegasusboots]"   // boots help, but you can do it without them
]
```

If the player has both `lamp` and `pegasusboots`, the rule resolves at `Normal`. If they only have `lamp`, it resolves at `SequenceBreak`. If they don't have `lamp`, it fails entirely (`None`).

### Glitch — `[[code]]`

A code wrapped in **double square brackets** is glitch-required: same as sequence break but downgrades to the `Glitch` accessibility level instead. The glitch level is currently compiled out in builds without `ENABLE_GLITCH`, in which case it behaves identically to sequence break — but using `[[ ]]` for glitch-only requirements is still the right semantic choice.

```jsonc
"access_rules": [
  "moonpearl, [[fakeflippers]]"
]
```

### Inspect — `{rule}`

Wrap an **entire rule string** in curly braces to mark it as **inspectable only**. If the rule passes, the section's accessibility is capped at `Inspect` (blue) instead of `Normal` — meaning the player can *see* what's there (via a hint, a peek, etc.) but can't actually reach it yet.

```jsonc
"access_rules": [
  "moonpearl, flippers",
  "{ booksOfMudora }"
]
```

This reads as: "you can reach this with moonpearl + flippers, **or** you can inspect it with the Book of Mudora alone".

The `Inspect` modifier is dropped from the calculation when the section has a captured item — once the player has marked what's there, the inspect-only state is no longer interesting.

## Cross-referencing locations and sections

A code can also point at another **location** or **section** elsewhere in the pack:

| Syntax | Resolves to |
|---|---|
| `Eastern Palace` | `1` if the location's overall base accessibility is `>= Unlockable` |
| `Eastern Palace/Dungeon` | `1` if that section's accessibility is `>= Unlockable` |

Names are matched case-insensitively. The slash separator is the only punctuation that matters; everything else is treated as part of the name.

This is how you express "this section is reachable iff that other section is" without copy-pasting all of the other section's logic. Common uses:

- Routing logic: a section that requires "another section is cleared first"
- Boss reward logic: the prize section requiring the dungeon's chest section to be reachable

> Cross-references are evaluated lazily — the runtime walks the dependency graph at refresh time and the cache is invalidated when any item changes. You don't have to think about evaluation order yourself, but circular references are your responsibility to avoid.

## Accessibility levels — what each color means

Rules don't return a yes/no — they return one of eight **accessibility levels**, defined in `EmoTracker.Data.Locations.AccessibilityLevel`:

| Level | UI color | When you'd see it |
|---|---|---|
| `None` | Red | Inaccessible. At least one required code is missing and no modifier covers it. |
| `Partial` | Orange | Some sections of a location are accessible but others are not. (Computed at the location level, not the rule level.) |
| `Unlockable` | Purple | Reachable, but the runtime treats this as "needs more keys" — typically only used internally for gated sections. |
| `Inspect` | Blue | Visible/peekable but not reachable. Result of an `{inspect}` rule. |
| `Glitch` | Purple-ish | Reachable only with a glitch. Result of a `[[glitch]]` rule (only when builds enable the glitch level). |
| `SequenceBreak` | Yellow | Reachable via sequence break / out-of-logic trick. Result of a `[seq-break]` rule. |
| `Normal` | Green | Fully accessible right now. |
| `Cleared` | Grey | Section is empty / fully checked. |

For the user-facing meaning of each color, see [Map Location Colors](Map-Location-Colors).

## Worked example — combining the modifiers

```json
{
  "name": "Spectacle Rock Cave",
  "access_rules": [
    "moonpearl, glove:2, lamp",
    "moonpearl, glove:2, [firerod]",
    "{ telepathic_tile }"
  ]
}
```

What this says:

- **Rule 1** (`moonpearl, glove:2, lamp`) — fully accessible (Green) if you have moon pearl, the titan's mitt (gloves with count ≥ 2), and the lamp.
- **Rule 2** (`moonpearl, glove:2, [firerod]`) — accessible via sequence break (Yellow) if you have moon pearl and titan's mitt — the fire rod is sequence-breakable so it isn't strictly required.
- **Rule 3** (`{ telepathic_tile }`) — inspectable (Blue) if you have whatever code `telepathic_tile` represents (perhaps a hint item).

The location's effective level is the **best** of these three: Green > Yellow > Blue > Red.

## Gates

A **gate** is a special section requirement that depends on a [Consumable](Authoring-Items-Consumable) item — usually small keys. Instead of "do you have this item?" the gate asks "do you have *enough* of this item, given how many other gated sections in this dungeon also need to consume it?"

This is what makes the runtime's "1 key required, 2 still needed" logic possible: the runtime aggregates how many of the gate item every reachable gated section needs across the location and reports `Unlockable` (purple) when more keys exist somewhere on the way to this section than the player currently has.

### Gate-related fields on a section

| Field | Type | Description |
|---|---|---|
| `gate_item` | string | A code identifying the consumable that gates this section. Resolved at load time, must reference an item that's already loaded. |
| `gate_access_rules` | array of string | Rules evaluated **without** counting the cost of consuming the gate item. Used to determine "could you even reach the gate from where you stand?" |
| `gate_bypass_rules` | array of string | Rules that, if satisfied, let the player skip the gate entirely (e.g. an item that opens locked doors directly). |
| `show_gate_item` | boolean | Whether the gate item icon is rendered next to the section in the UI. Defaults to true. |

### How the runtime resolves a gated section

`Section.RefreshAccessibility()` does the work, but the high level is:

1. Compute the section's normal `access_rules` accessibility — this is the **base** answer.
2. If the section is at `Inspect` or above and the player **doesn't yet** have the `gate_item`'s code:
   - Walk the dependency graph to total up how many of the gate item every reachable section in this dungeon's chain needs (`ComputeGateDependencies`).
   - Compute the **bypass** path's level if the player meets `gate_bypass_rules`.
   - Compute the **gated** path's level if the player has enough of the gate item to actually consume one here.
   - Combine the two — bypass + gate — into the final accessibility.
3. Sections that are reachable only because the player has *exactly* the right number of keys are reported as `Unlockable` (purple), prompting the user that they have just enough.

### Practical advice

- **Use gates for small keys**, not for arbitrary items. The gate logic specifically handles consumables that the player has a finite supply of.
- **Use a regular `access_rules` entry** for "do you have a non-consumable key?" requirements like big keys.
- **`gate_bypass_rules` is optional.** Most packs don't need it; it's useful when a single late-game item makes all keys redundant.
- See the official ALttPR pack for production-grade examples of gating an entire dungeon's chest sections off a shared key pool.

## Tips and pitfalls

- **Comma vs array.** A comma inside one string is AND; a new array element is OR. Mixing them up is the most common logic bug.
- **Case-insensitive but consistent.** Code matching ignores case but **stay consistent** for grep-ability — pick `swordlevel:2` or `SwordLevel:2` and use it everywhere.
- **Whitespace is allowed.** `lamp,bow` and `lamp, bow` and `  lamp ,  bow  ` all parse the same. Pick the form that reads cleanest.
- **An empty rules array means "always accessible"**, not "never accessible". To make a section never accessible, use a rule that references a code that nothing provides.
- **The runtime ignores ALL logic when the user enables "Ignore All Logic".** Your rules don't have to handle the off case — the engine bypasses them entirely.
- **Visibility uses the same syntax** but evaluates `Inspect` differently (it's filtered out for visibility purposes). See [Visibility Rules](Authoring-Locations-Visibility).

## See also

- [Authoring Locations](Authoring-Locations) — top-level format and per-location/section fields
- [Authoring Locations — Visibility](Authoring-Locations-Visibility) — same syntax, applied to whether a section appears at all
- [Authoring Items — Consumable](Authoring-Items-Consumable) — the item type used for gate items
- [Map Location Colors](Map-Location-Colors) — user-facing meaning of each accessibility level
- [`locations.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/schema/locations.json) — authoritative JSON schema
