# Authoring Lua — Autotracking

**Autotracking** is the feature that lets your pack read the running game's memory directly and update the tracker without the player clicking anything. The user side — installing a provider, connecting an emulator — is documented on the user-facing [Autotracking](Autotracking) page. This page is for **pack authors**: how the connection is established, how to register memory watches, how to react to memory updates, and the patterns the official packs use.

> See [Authoring Lua Scripts](Authoring-Lua) for the broader scripting overview, and [Authoring Lua — Standard Callbacks](Authoring-Lua-Callbacks) for the `autotracker_started` / `autotracker_stopped` callbacks this page hooks into.

## What you need before you start

Four things have to be in place for autotracking to work:

1. **A provider for the platform.** EmoTracker ships with two: **SNI** for SNES and **NWA** for BizHawk and other NWA-capable emulators. The provider is what actually talks to the game; your Lua just consumes the bytes the provider produces.
2. **A `platform` value in your pack's `manifest.json`.** This is how the runtime decides which providers can talk to your pack — `AutoTrackingProviderRegistry.GetProvidersForPack` filters the registered providers to those whose `SupportedPlatforms` includes the pack's `platform`. If the manifest doesn't declare one, **no providers will match**, the autotracker context menu's `Provider` submenu will be empty, and autotracking won't work for your pack regardless of anything else you do. The valid values are the names of `EmoTracker.Data.Packages.GamePlatform`: `NES`, `SNES`, `N64`, `Gameboy`, `GBA`, `Gamecube`, `Genesis`. *(Advanced: instead of relying on platform matching, you can list specific provider UIDs in an `auto_tracker_providers` array in the manifest — only providers whose UID is listed will be offered for the pack.)* See [Authoring a Manifest](Authoring-Manifest) for the full manifest reference.
3. **The pack's `AutoTracker` flag set in `manifest.json`.** Without it, the Package Manager won't show the autotracker icon next to your pack and the autotracker UI won't enable for users who load it.
4. **A memory whitelist for the game in the EmoTracker service.** The runtime will not let your pack read any memory region the game's [`supported_games.json` entry](Service-Backend-Reference#supported_gamesjson) doesn't allow. If you need a region that isn't whitelisted, you have to PR a change to [`EmoTracker-Service`](https://github.com/EmoTracker-Community/EmoTracker-Service).

The user side (provider running, emulator connected, etc.) is documented at [Autotracking](Autotracking) — assume the user has done that part.

## The autotracker lifecycle

The most important thing to understand about EmoTracker's autotracker is that **memory watches must exist before the icon ever appears**. The status-bar autotracker icon's `Active` property is computed as `mApplicableProviders.Count > 0 && mActiveMemoryUpdates.Count > 0` (in `AutoTrackerExtension`). If your pack hasn't called `ScriptHost:AddMemoryWatch(...)` at least once, the icon is hidden — there's nothing for the user to click on to start autotracking.

That makes the lifecycle look like this:

1. **Pack init runs.** Your `init.lua` (and any scripts it loads) registers items, locations, layouts, **and creates all of your memory watches** via `ScriptHost:AddMemoryWatch(...)`. The watches exist immediately but no callbacks fire yet — the runtime only polls them when a provider is actively connected.
2. **The autotracker icon appears in the status bar.** Now that watches exist, the user has something to interact with. They right-click the icon, pick a provider and device, and click Start.
3. **`autotracker_started` fires (optional).** The runtime is now polling your watches and feeding them bytes. If you have any per-connection setup — a one-time notification, marking session-specific state dirty, etc. — this is the place. **You do NOT register watches here.**
4. **Memory-watch callbacks run.** The runtime polls each registered watch at its declared period and invokes your callback whenever the bytes change.
5. **`autotracker_stopped` fires.** The user clicked Stop, the connection dropped, or the pack is unloading. The runtime stops polling your watches but does **not** remove them — they're still registered, ready to resume the next time a provider connects.

## Registering a memory watch

The single API call you need is [`ScriptHost:AddMemoryWatch(name, startAddress, length, callback, period)`](Authoring-Lua-API-Reference#scripthostaddmemorywatchname-startaddress-length-callback-period):

| Argument | Type | Description |
|---|---|---|
| `name` | string | A label for the watch — shown in logs and useful for debugging. Doesn't have to be unique but probably should be. |
| `startAddress` | integer | The base address of the region you want to read. Must be inside the game's memory whitelist. |
| `length` | integer | How many bytes the watch covers. The whole region must fit inside the whitelist. |
| `callback` | function | A Lua function `function(segment) ... end` invoked each time the runtime polls and the bytes might have changed. |
| `period` | integer | Polling period in milliseconds. Defaults to `1000` (one read per second) if you omit it. |

The function returns an `IMemorySegment` handle you can pass to `ScriptHost:RemoveMemoryWatch(segment)` later if you want to remove the watch manually. In normal use you don't need to — the runtime tears the whole Lua state (including any registered watches) down when the pack is unloaded.

`AddMemoryWatch` does **not** require an active provider — you can (and should) call it from `init.lua` while no autotracker is connected. The watch sits registered until a provider connects, at which point the runtime starts polling it.

### The callback contract

Your callback receives the **`IMemorySegment`** for that watch. The segment exposes:

| Method / property | Description |
|---|---|
| `segment.Name` | The name you gave the watch. |
| `segment.StartAddress` | The base address of the watched region. |
| `segment.Length` | Number of bytes in the watched region. |
| `segment:ReadUInt8(address)` | Read a single byte at the given absolute address. |
| `segment:ReadInt8(address)` | Same as above, but interpreted as signed. |
| `segment:ReadUInt16(address)` | Read a 16-bit unsigned word. |
| `segment:ReadInt16(address)` | Same as above, but signed. |

Addresses passed to the read methods are **absolute** — typically the same address you'd see in a memory editor or in the game's RAM map. The runtime translates them to offsets inside the segment for you.

The callback should return `true` to indicate it processed the update successfully (or `false` / nothing on error — the runtime tolerates either). The return value is currently used as a hint for tracing and doesn't affect future polling.

## A first watch

Register watches at pack init time, not from inside a callback. The typical pattern is to put your autotracking code in its own file and load it from `init.lua`:

```lua
-- scripts/init.lua
ScriptHost:LoadScript("scripts/autotracker.lua")
-- ...rest of init: AddItems, AddLocations, AddLayouts, etc.
```

```lua
-- scripts/autotracker.lua

function items_callback(segment)
    -- Sword level lives at 0x7EF359 in ALttPR
    local sword_level = segment:ReadUInt8(0x7EF359)
    update_sword_item(sword_level)

    -- Bow + arrow flag at 0x7EF38E
    local bow_state = segment:ReadUInt8(0x7EF38E)
    update_bow_item(bow_state)

    return true
end

ScriptHost:AddMemoryWatch("ItemsAndDungeons", 0x7EF340, 0x200, items_callback, 500)
```

This registers a single watch covering 512 bytes starting at `0x7EF340`, polled every 500ms while a provider is connected. The watch exists from the moment `autotracker.lua` is loaded — that's what makes the autotracker icon appear in the status bar, where the user can then connect a provider.

## Updating items from memory

The autotracker callback can do anything any other Lua code can do. The standard pattern is to look up tracked items by code via `Tracker:FindObjectForCode(...)` and write to their state directly:

```lua
function update_sword_item(level)
    local sword = Tracker:FindObjectForCode("sword")
    if sword == nil then return end

    -- For a progressive item, set CurrentStage directly
    sword.CurrentStage = level
end

function update_bow_item(bow_state)
    local bow = Tracker:FindObjectForCode("bow")
    if bow == nil then return end

    -- For a progressive_toggle, set both stage and active
    if bow_state == 0 then
        bow.Active = false
    else
        bow.Active = true
        if bit.band(bow_state, 0x80) ~= 0 then
            bow.CurrentStage = 1   -- silver arrows
        else
            bow.CurrentStage = 0   -- regular arrows
        end
    end
end
```

The exact property names depend on the item type — see [Authoring Items](Authoring-Items) for each type's state model:

- **[Toggle](Authoring-Items-Toggle):** `item.Active = true / false`
- **[Progressive](Authoring-Items-Progressive):** `item.CurrentStage = N`
- **[Consumable](Authoring-Items-Consumable):** `item.AcquiredCount = N`
- **[Progressive Toggle](Authoring-Items-Progressive-Toggle):** `item.Active`, `item.CurrentStage`

These setters trigger location-database refreshes immediately, so write all the items in a single callback rather than scheduling them across multiple updates.

## Multiple watches

For larger games it's often cleaner to break memory access into several focused watches with their own callbacks rather than reading everything from one big region. Each watch has its own period, so you can poll high-churn regions (current room, current health) more often than rarely-changing ones (item state):

```lua
-- scripts/autotracker.lua, loaded from init.lua
ScriptHost:AddMemoryWatch("Items",      0x7EF340, 0x100, items_callback,      500)
ScriptHost:AddMemoryWatch("Dungeons",   0x7EF4C0, 0x040, dungeon_callback,   1000)
ScriptHost:AddMemoryWatch("RoomFlags",  0x7EF000, 0x100, room_flags_callback, 250)
```

Each callback handles one logical chunk of the game's state. The runtime polls them independently when a provider is connected, and only invokes a callback when its bytes have actually changed since the last read.

## Reading from outside any registered watch

For reads that don't fit cleanly into a polled watch — for example a one-off read in response to a different event — you can call directly into the `AutoTracker` global:

```lua
local sword_level = AutoTracker:ReadU8(0x7EF359)
```

The available methods on the `AutoTracker` global are:

| Method | Returns |
|---|---|
| `AutoTracker:ReadU8(address, default)` | Unsigned 8-bit byte. `default` is returned if the read fails. |
| `AutoTracker:Read8(address, default)` | Signed 8-bit byte. |
| `AutoTracker:ReadU16(address, default)` | Unsigned 16-bit word. |
| `AutoTracker:Read16(address, default)` | Signed 16-bit word. |

These calls go through the active provider directly and don't get cached, so use them sparingly. For anything that updates regularly, register a memory watch instead.

## Removing watches manually

Watches you register stay registered until the pack unloads, regardless of whether a provider is currently connected. The runtime tears them down with the rest of the Lua state when the user switches packs or quits, so 99% of packs never need to remove a watch explicitly.

If you do need to (e.g., a watch that should only be active during a specific phase of a run), keep the segment handle the registration call returns and pass it back later:

```lua
local mode_watch = ScriptHost:AddMemoryWatch("Mode", 0x7E0010, 1, mode_callback)

function some_event()
    if mode_watch ~= nil then
        ScriptHost:RemoveMemoryWatch(mode_watch)
        mode_watch = nil
    end
end
```

Note that removing **all** of your watches will hide the autotracker icon entirely (since `mActiveMemoryUpdates.Count` is the second condition for `Active`). Don't tear down all your watches as cleanup unless you specifically intend the icon to disappear.

## Tips and pitfalls

- **Set `platform` in `manifest.json`.** This is the most common reason a pack's autotracker submenu shows up empty in EmoTracker. The runtime filters providers by their `SupportedPlatforms` against your pack's declared platform; with no platform, no providers match. See the [What you need before you start](#what-you-need-before-you-start) section above for the valid values.
- **Register watches at pack init, not in `autotracker_started`.** The autotracker icon is hidden until at least one watch is registered (its `Active` state is `mApplicableProviders.Count > 0 && mActiveMemoryUpdates.Count > 0`). If you wait until `autotracker_started` to call `AddMemoryWatch`, the user has nothing to click on to *get* `autotracker_started` to fire — autotracking never starts. Always register watches in `init.lua` (or scripts loaded from it).
- **`autotracker_started` is for per-connection setup, not registration.** Use it for things like "log a message", "send a notification", or "reset session-specific state". You don't need to implement it at all if you don't have anything connection-specific to do.
- **Whitelisted regions only.** Memory reads outside the game's `memory_watch_config.memory_range_whitelist` (in the service's [`supported_games.json`](Service-Backend-Reference#supported_gamesjson)) are silently rejected by the provider. If your pack needs a region that isn't whitelisted, open a PR against the service repo.
- **Suspend location refresh during big updates.** The runtime already wraps the memory-watch callback in a `LocationDatabase.SuspendRefreshScope`, so multiple item writes in one callback batch into a single accessibility refresh. Don't fight that — do all your writes in the callback rather than scheduling them.
- **Don't read everything in one watch.** Smaller watches with focused callbacks are easier to debug and let you set per-watch polling frequencies.
- **Watch out for stale state across reconnects.** When the user disconnects and reconnects the autotracker, your watches resume polling but any per-session Lua state your callbacks accumulate isn't automatically reset. If you need to flush something on each new connection, do it in `autotracker_started`.
- **Be defensive about item lookups.** `Tracker:FindObjectForCode("sword")` returns `nil` if no item provides that code. Check for `nil` before writing to its properties — failing silently with a `nil reference` error in the script console is much harder to debug than an explicit branch.
- **Use the right item-state property.** Setting `Active` on a progressive item won't do anything; setting `CurrentStage` on a toggle won't either. Match the property to the item type.
- **Don't sleep, loop, or block in the callback.** The runtime polls memory on a timer; tying it up with long-running work blocks the next poll and stutters the UI.

## See also

- [Authoring Lua Scripts](Authoring-Lua) — top-level overview
- [Authoring Lua — Standard Callbacks](Authoring-Lua-Callbacks) — `autotracker_started` / `autotracker_stopped` lifecycle
- [Authoring Lua — API Reference](Authoring-Lua-API-Reference) — `ScriptHost:AddMemoryWatch`, `AutoTracker:ReadU8` and friends, the `IMemorySegment` interface
- [Autotracking](Autotracking) — the user-facing guide to providers, devices, and the autotracker UI
- [Service Backend Reference → `supported_games.json`](Service-Backend-Reference#supported_gamesjson) — the per-game memory whitelist your pack is bound by
- [Authoring Items](Authoring-Items) — item types and the property names you'll set from autotracker callbacks
