# Authoring — Image Filters

EmoTracker supports a small but flexible **image filter system** that lets pack authors modify an image at load time without pre-generating the modified copy. The main use case is deriving an "inactive" version of an icon — greying it out, dimming it, overlaying a badge — but the same system is available anywhere a pack specifies an image.

This page documents the filter spec syntax, every built-in filter, and how they chain together.

> New to authoring items? Start with [Authoring Items](Authoring-Items) and come back here when you need to understand `img_mods` / `disabled_img_mods`.

## When filters apply

Any field in a pack JSON file that accepts an `*_mods` sibling uses this filter spec. The common ones are:

| Field | Applied to |
|---|---|
| `img_mods` | The corresponding `img` (active-state icon) |
| `disabled_img_mods` | The corresponding `disabled_img`, **or**, if no `disabled_img` is supplied, derived from `img` |
| `disabled_image_filter` (item-level base field) | Overrides the tracker's global default filter used whenever an item needs an "off" state and no explicit disabled image is provided |

Filters are also applied internally by the runtime when an item needs an automatic inactive state — so if you don't specify anything, your images still get a sensible greyed-out version for free.

## Filter spec syntax

A filter spec is a **comma-separated list of filter commands**. Each command is a filter name, optionally followed by pipe-separated arguments:

```
<filter>[|arg1|arg2|...][, <filter>[|arg1|arg2|...] ...]
```

Rules:

- **Commands are separated by commas.** Whitespace around commas is ignored.
- **Arguments within a single command are separated by pipes (`|`).** Whitespace around pipes is ignored.
- **Filters are applied in order, left to right.** `grayscale, dim` greys the image first, then dims it.
- **Unknown filters are silently skipped** — the filter system uses a prefix match, so a typo like `greyscale` (with an `e`) does nothing but doesn't error out.

Examples:

```json
"img_mods": "grayscale"
"img_mods": "grayscale, dim"
"img_mods": "brightness|1.5"
"img_mods": "saturation|0.3|BT709"
"img_mods": "overlay|images/badges/done.png"
"img_mods": "grayscale, overlay|images/badges/done.png"
```

## Built-in filters

Parsed in `EmoTracker.UI/Media/Utility/IconUtility.cs:ApplyFilterSpecToImage`.

### `grayscale`

Converts the image to grayscale using the **average** channel by default (the filter-spec form of `grayscale` doesn't expose the `LuminanceMode` options — see [`saturation`](#saturation-amount-mode) below for the variable version).

```json
"img_mods": "grayscale"
```

### `dim`

Subtracts half of each RGB channel from itself — effectively a rough "50% darker" filter. Alpha is preserved, so transparency stays intact.

```json
"img_mods": "dim"
```

### `halfdim`

Like `dim` but subtracts only a **quarter** of each channel (making the image dimmer more subtly).

```json
"img_mods": "halfdim"
```

### `quarterdim`

Like `dim` but subtracts only an **eighth** of each channel (the most subtle of the three).

```json
"img_mods": "quarterdim"
```

### `brightness|<multiplier>`

Multiplies every RGB channel by the given floating-point multiplier and clamps to `[0, 255]`. A multiplier of `1.0` is a no-op; `< 1.0` darkens; `> 1.0` brightens.

```json
"img_mods": "brightness|1.2"
"img_mods": "brightness|0.5"
```

- **`multiplier`** *(float, required)* — must be `>= 0`. Non-numeric strings make the filter a no-op.

### `saturation|<amount>|<mode>`

Mixes the image toward grayscale. Unlike `grayscale`, this gives you explicit control over how much desaturation and which luminance channel to use.

```json
"img_mods": "saturation|0.5"
"img_mods": "saturation|0.2|BT709"
```

- **`amount`** *(float, required, clamped to `[0.0, 1.0]`)* — `0.0` is fully desaturated (grayscale), `1.0` leaves the image untouched.
- **`mode`** *(string, optional, default `Average`)* — which luminance formula to use when collapsing RGB down to a single value:
  - `Avg` / `Average` — simple arithmetic mean of R, G, B (default)
  - `Max` — per-pixel max of R, G, B
  - `Red` / `Green` / `Blue` — use one channel as the luminance
  - `BT709` — Rec. 709 weighted average (closest to human perception for modern HD content)
  - `BT601` — Rec. 601 weighted average (closer match for SD / legacy content)

> Note that these are the values parsed by `Enum.TryParse<LuminanceMode>` — matching is case-insensitive.

### `overlay|<path>`

Layers a second image on top of the current image using standard alpha blending. Useful for adding badges, checkmarks, or "collected" indicators on top of base item art.

```json
"img_mods": "overlay|images/badges/collected.png"
```

- **`path`** *(string, required)* — path to the overlay image, **relative to the pack root** (same rules as any other pack image).
- The overlay image **must match the base image's dimensions exactly**. If it doesn't, the overlay is rejected and the runtime logs an error to the script console — useful to know when debugging why a badge isn't appearing.

### `@disabled`

Applies whatever filter spec the **item's `disabled_image_filter`** is set to (or, if the item doesn't override it, the tracker's global default — `"grayscale, dim"`).

This is useful when you want to piggy-back on the pack's standard "inactive" look from a different state — for example a progressive item's disabled stage inheriting the same treatment the tracker uses everywhere else.

```json
"img_mods": "@disabled"
```

## The default disabled filter

When an item needs an inactive/empty image and no `disabled_img` is supplied, the runtime derives one automatically:

1. If the item's `disabled_img_mods` field was set, it uses that filter spec.
2. Otherwise it falls back to the item's `disabled_image_filter` (base field).
3. Otherwise it falls back to the **pack-level default**, which is configured in your pack's `settings.json` (see below).
4. Otherwise it falls back to the **tracker default**: `"grayscale, dim"`.

So out of the box, every pack's inactive items are greyscaled and dimmed without you having to do anything.

### Setting a pack-wide default

To customise the default disabled filter for your entire pack, add a `disabled_image_filter` property to a `settings.json` file at the **root of your pack**. EmoTracker reads this file as part of `Tracker.LoadPackageSettings()` when the pack is loaded.

```json
{
  "disabled_image_filter": "saturation|0.2|BT709, brightness|0.6"
}
```

After that, every item that doesn't override the filter at the item or field level inherits your custom spec.

> **Don't set this from Lua.** `Tracker.DisabledImageFilterSpec` is the underlying property and is settable, but the supported authoring path is `settings.json` — that's the file the package loader reads, the value is reset to the tracker default whenever the pack is reloaded, and Lua-set values won't survive a reload cleanly.

> Older packs may use `tracker_layout.json` for the same setting; that path is still loaded as a legacy fallback when `settings.json` is missing, but new packs should use `settings.json`.

## Chaining in practice

The examples below show how the filter pipeline composes cleanly.

### Custom inactive icon

Give a toggle a slightly desaturated and darkened "off" appearance:

```json
{
  "name": "Hookshot",
  "type": "toggle",
  "img": "images/items/hookshot.png",
  "disabled_img_mods": "saturation|0.3, brightness|0.7",
  "codes": "hookshot"
}
```

### Badge on top of base art

Add a "collected" checkmark badge on top of a progressive item's final stage:

```json
{
  "name": "Big Key",
  "type": "progressive",
  "stages": [
    { "img": "images/items/bigkey.png", "codes": "bigkey" },
    {
      "img": "images/items/bigkey.png",
      "img_mods": "overlay|images/badges/used.png",
      "codes": "bigkey,bigkeyused"
    }
  ]
}
```

### Reuse the default disabled treatment as part of a composite

```json
{
  "disabled_img_mods": "@disabled, overlay|images/badges/locked.png"
}
```

This applies the pack's standard disabled look, *then* layers a padlock badge on top.

## Tips and pitfalls

- **Match dimensions for overlays.** The `overlay` filter refuses to blend images of differing sizes. If your badge doesn't appear, check the script console for "dimensions don't match" errors.
- **Order matters.** `dim, overlay|badge.png` dims the base icon before the badge is drawn on top — so the badge stays at full brightness. `overlay|badge.png, dim` dims the entire composite including the badge. Pick deliberately.
- **Prefer `saturation|<amount>` over `grayscale`** if you want a less harsh desaturation — grayscale takes the image all the way to 0 saturation, which is often too much for pixel art.
- **Don't pre-bake filters into your PNGs.** Let the runtime do the work; it keeps your pack smaller and lets the user (and you) experiment with the pack's disabled look by editing one line.
- **Whitespace is your friend.** The parser trims around commas and pipes, so `grayscale, dim` and `grayscale,dim` and `grayscale | dim` all parse the same — use the form that reads clearly.
- **Typos are silent.** If an effect isn't showing up, double-check the filter name against [Built-in filters](#built-in-filters) — the parser silently ignores unrecognized names rather than erroring.

## See also

- [Authoring Items](Authoring-Items) — the top-level items format; every `img_mods` field in an item definition uses this filter spec
- [Authoring Items — Toggle](Authoring-Items-Toggle) / [Progressive](Authoring-Items-Progressive) / [Consumable](Authoring-Items-Consumable) / [Progressive Toggle](Authoring-Items-Progressive-Toggle) / [Composite Toggle](Authoring-Items-Composite-Toggle) / [Badged Toggle](Authoring-Items-Badged-Toggle) — per-type image fields that accept filters
- [`items.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/schema/items.json) — the JSON schema that documents `img_mods` / `disabled_img_mods` on every item type
