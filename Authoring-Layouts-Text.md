# Authoring Layouts — Text

A **text** layout element displays a static text string. It's a small element used for labels, headers (when not using a [Group](Authoring-Layouts-Group)'s built-in header), or any other place where you need a few words of text on screen.

> See [Authoring Layouts](Authoring-Layouts) for the file format and base fields. This page only covers fields specific to the `text` type.

## JSON schema

Parsed in `EmoTracker.Data/Layout/TextBlock.cs`. Note: this type is not currently listed in the schema's element-type enum, so VS Code may show a validation warning. The parser supports it.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `type` | `"text"` | **yes** | — | Literal string. |
| `text` | string | **yes** | — | The text to display. |
| `font_size` | number | no | `-1.0` | Font size for the text, in points. Omit or set to `-1.0` to inherit the font size from the visual tree. |

Plus the standard base fields from [Authoring Layouts → Fields every layout element shares](Authoring-Layouts#fields-every-layout-element-shares). Use `foreground` for text color and `background` for the surrounding fill.

## Examples

### A simple label

```json
{
  "type": "text",
  "text": "Items"
}
```

### A styled header label

```json
{
  "type": "text",
  "text": "DUNGEON PRIZES",
  "foreground": "#FFFFE066",
  "background": "#FF222222",
  "h_alignment": "center",
  "margin": "10, 5"
}
```

### A label with an explicit font size

```json
{
  "type": "text",
  "text": "Key Items",
  "font_size": 16,
  "h_alignment": "center"
}
```

### A label inside a docked header

```json
{
  "type": "container",
  "dock": "top",
  "height": 28,
  "background": "#FF333333",
  "content": {
    "type": "text",
    "text": "Tracker",
    "h_alignment": "left",
    "v_alignment": "center",
    "margin": "10, 0"
  }
}
```

## Tips and pitfalls

- **No formatting markup.** The `text` field is plain text — there's no markdown, HTML, or rich-text support. For multi-line text, embed `\n` newlines in the JSON string.
- **Foreground = text color.** Use the base `foreground` field, which is parsed as a web color. Defaults to whatever the runtime theme provides if you don't set it.
- **Font size only.** You can control font size with `font_size`. Font face and style are not configurable from JSON.
- **Text doesn't auto-shrink.** If the text is longer than the layout slot allows, it overflows. Pair text with a sized parent or use a short label.
- **Schema status.** The `text` element type is currently absent from the layouts schema's `enum`, so VS Code's JSON validator may flag it. The parser still supports it.

## See also

- [Authoring Layouts](Authoring-Layouts) — top-level format and base fields
- [Authoring Layouts — Group](Authoring-Layouts-Group) — for "labeled section" UI rather than free-floating text
- [`layouts.json` schema](https://github.com/EmoTracker-Community/EmoTracker-Service/blob/main/sdk/schema/layouts.json) — authoritative JSON schema
