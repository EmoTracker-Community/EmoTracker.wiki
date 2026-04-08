# Authoring Lua — Lua Items

A **LuaItem** is a fully-scripted item type whose entire behavior — click handlers, code provision, save/load, and state — is defined in Lua rather than JSON. Use it when none of the [built-in item types](Authoring-Items) fit and you need to author the item's behavior from scratch.

> See [Authoring Items](Authoring-Items) for the JSON-driven item types you should reach for first. Lua Items are an escape hatch for cases the built-in types can't express; they're more work and don't get the same UI affordances out of the box.

## When to use a LuaItem

The vast majority of items in a typical pack are simple toggles, progressives, or consumables that work fine via the JSON definitions. Reach for a LuaItem only when:

- You need state shapes the built-in types don't support — for example a counter with multiple independent dimensions, or an item that derives its state from other items.
- The mouse-click behavior is more complex than "advance / increment" — for example a click that triggers a multi-step state machine.
- You need custom save/load logic that the built-in items don't expose.
- You need to be notified when the item's state changes from any source (other Lua, autotracker, etc.) and react.

If your case fits any of the built-in item types, use those instead. They're smaller to author, render correctly in capture pickers and item grids, and integrate cleanly with the save system.

## Creating one

Create a LuaItem via [`ScriptHost:CreateLuaItem()`](Authoring-Lua-API-Reference#scripthostcreateluaitem):

```lua
local item = ScriptHost:CreateLuaItem()
item.Name = "My Custom Item"
item.ItemState = { acquired = false, level = 0 }
```

The created item is automatically registered with the item database, so it participates in code lookups, capture pickers (if `Capturable` is set), and the save system. You'll typically wire its properties up immediately after creating it.

## Properties on a LuaItem

LuaItems inherit the standard item base fields and add a few of their own. The Lua-side names match the C# names exactly (NLua exposes them via property accessors).

### Inherited from the item base

| Property | Type | Description |
|---|---|---|
| `Name` | string | Display name. Required for the item to be useful. |
| `Capturable` | boolean | Whether the item can be picked in a [section capture slot](Authoring-Locations-Captured-Items). |
| `MaskInput` | boolean | If true, only the visible (non-transparent) pixels of the icon are clickable. |
| `IgnoreUserInput` | boolean | If true, mouse clicks are ignored. |
| `Icon` | ImageReference | The currently displayed icon. Construct via [`ImageReference:FromPackRelativePath(...)`](Authoring-Lua-API-Reference#imagereferencefrompackrelativepathpath-filter). |
| `PotentialIcon` | ImageReference | The icon shown in faded form when the item is "potentially providing" a code (used by location capture slots). |
| `BadgeText` | string | Optional text drawn over the item icon (e.g., a count). |
| `BadgeTextColor` | string | Color for the badge text in web color format. |

### LuaItem-specific

| Property | Type | Description |
|---|---|---|
| `ItemState` | LuaTable | A free-form Lua table you can use as the item's state. The runtime persists this for you (subject to your `SaveFunc` / `LoadFunc`). |
| `OnLeftClickFunc` | function | Lua function called on left click. Signature: `function(item) end`. |
| `OnRightClickFunc` | function | Lua function called on right click. Signature: `function(item) end`. |
| `ProvidesCodeFunc` | function | Lua function returning the count this item provides for a given code. Signature: `function(item, code) return count end`. |
| `CanProvideCodeFunc` | function | Lua function returning true/false for whether this item *could ever* provide the given code. Signature: `function(item, code) return bool end`. |
| `AdvanceToCodeFunc` | function | Lua function called when the runtime asks the item to advance toward providing a particular code (e.g., when the user clears a section that hosts this item). Signature: `function(item, code) end`. |
| `SaveFunc` | function | Lua function returning a Lua table to be persisted in the save file. Signature: `function(item) return table end`. |
| `LoadFunc` | function | Lua function called with the loaded table during save loading. Signature: `function(item, data) end`. |
| `PropertyChangedFunc` | function | Lua function called whenever any of the item's WPF/Avalonia-bound properties change. Signature: `function(item, propertyName) end`. |

The `item` argument passed into each callback is the LuaItem itself, so the callbacks can read and write its `ItemState` and other properties.

## A worked example: a "two-stage with a side flag" item

This is a hypothetical item with three independent pieces of state — a stage (0/1/2), an active flag, and a "is gold" toggle — wired up entirely in Lua.

```lua
-- scripts/items/special_sword.lua

local function update_icon(item)
    local stage = item.ItemState.stage
    local active = item.ItemState.active
    local is_gold = item.ItemState.is_gold

    local img
    if stage == 0 then
        img = "images/items/sword_none.png"
    elseif stage == 1 then
        img = is_gold and "images/items/sword1_gold.png" or "images/items/sword1.png"
    else
        img = is_gold and "images/items/sword2_gold.png" or "images/items/sword2.png"
    end

    if active then
        item.Icon = ImageReference:FromPackRelativePath(img)
    else
        item.Icon = ImageReference:FromPackRelativePath(img, "@disabled")
    end
end

function create_special_sword()
    local item = ScriptHost:CreateLuaItem()
    item.Name = "Special Sword"
    item.ItemState = { stage = 0, active = false, is_gold = false }

    item.OnLeftClickFunc = function(self)
        -- Left click toggles the active flag
        self.ItemState.active = not self.ItemState.active
        update_icon(self)
        self:InvalidateAccessibility()
    end

    item.OnRightClickFunc = function(self)
        -- Right click cycles through stages
        self.ItemState.stage = (self.ItemState.stage + 1) % 3
        update_icon(self)
        self:InvalidateAccessibility()
    end

    item.ProvidesCodeFunc = function(self, code)
        if not self.ItemState.active then return 0 end
        if code == "special_sword" and self.ItemState.stage > 0 then
            return self.ItemState.stage
        end
        if code == "gold_sword" and self.ItemState.is_gold then
            return 1
        end
        return 0
    end

    item.CanProvideCodeFunc = function(self, code)
        return code == "special_sword" or code == "gold_sword"
    end

    item.AdvanceToCodeFunc = function(self, code)
        -- When a section that hosts this item is cleared, advance to the
        -- minimum state that provides the requested code
        if code == "special_sword" and self.ItemState.stage == 0 then
            self.ItemState.stage = 1
            self.ItemState.active = true
        end
        update_icon(self)
    end

    item.SaveFunc = function(self)
        return {
            stage = self.ItemState.stage,
            active = self.ItemState.active,
            is_gold = self.ItemState.is_gold,
        }
    end

    item.LoadFunc = function(self, data)
        if data == nil then return end
        self.ItemState.stage = data.stage or 0
        self.ItemState.active = data.active or false
        self.ItemState.is_gold = data.is_gold or false
        update_icon(self)
    end

    update_icon(item)   -- Set the initial icon
    return item
end
```

```lua
-- scripts/init.lua
ScriptHost:LoadScript("scripts/items/special_sword.lua")
Tracker:AddItems("items/common.json")
local sword = create_special_sword()  -- Creates and registers the LuaItem
-- (You typically wouldn't keep the local; the item database holds the reference)
```

The result: a single icon that exposes both `special_sword` (with a count of 0/1/2) and `gold_sword` (boolean) codes to logic, behaves correctly when other parts of the pack ask it to advance to a code, and persists its full state across save / load.

## How LuaItems compare to built-in items

| Built-in (JSON) | LuaItem |
|---|---|
| Authored entirely in JSON | Authored entirely in Lua |
| One of nine fixed types | Custom behavior per item |
| Click semantics determined by type | Click semantics defined by `OnLeftClickFunc` / `OnRightClickFunc` |
| State model determined by type | Arbitrary `ItemState` table |
| Save/load handled automatically | You write `SaveFunc` and `LoadFunc` |
| Renders consistently with other items of the same type | Renders based on whatever `Icon` you assign |
| Works in capture pickers automatically | Must set `Capturable = true` and provide a meaningful `PotentialIcon` |

If your item maps cleanly to one of the built-in types, use it. Reach for a LuaItem only when none of them work.

## Tips and pitfalls

- **Set `Icon` immediately after creation.** A LuaItem with no icon is invisible in the items grid and capture pickers. Always assign an `Icon` (and probably a `PotentialIcon`) before the item participates in any UI.
- **Call `self:InvalidateAccessibility()` after state changes.** When your click handler modifies `ItemState`, the runtime doesn't know to re-evaluate location accessibility unless you tell it. The `InvalidateAccessibility()` method on `ItemBase` (inherited by LuaItem) triggers a refresh.
- **Keep `ItemState` simple and serializable.** Stick to plain values, strings, booleans, numbers, and nested tables of those. Don't store function references or non-serializable objects there if you also implement `SaveFunc` / `LoadFunc`.
- **`SaveFunc` returns the table; `LoadFunc` receives it back.** Make sure they're symmetric — fields you save should be read in load, with sensible defaults for missing fields (since old save files might not have them).
- **`ProvidesCodeFunc` returns a count, not a boolean.** Return `0` for "doesn't provide", `>= 1` for "provides this many". Make sure your `CanProvideCodeFunc` says yes for any code your `ProvidesCodeFunc` might return non-zero for.
- **`AdvanceToCodeFunc` is called when a hosted section is cleared.** It should mutate the item to satisfy the requested code if possible — typically by activating the relevant stage and flag.
- **Don't replace `ItemState` with a new table** unless you mean to. Mutate fields in place; assigning a fresh table breaks any existing observers.
- **Don't `print` from `PropertyChangedFunc`.** It fires constantly and will flood the script console.

## See also

- [Authoring Lua Scripts](Authoring-Lua) — top-level overview
- [Authoring Items](Authoring-Items) — built-in item types you should prefer when they fit
- [Authoring Lua — API Reference → ScriptHost:CreateLuaItem](Authoring-Lua-API-Reference#scripthostcreateluaitem) — the factory call
- [Authoring Lua — API Reference → ImageReference](Authoring-Lua-API-Reference#imagereference) — for constructing the `Icon` and `PotentialIcon` values
- [Authoring — Image Filters](Authoring-Image-Filters) — the filter spec used when constructing image references
