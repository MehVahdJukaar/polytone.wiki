# Screen Sprite Modifiers

Screen Sprite Modifiers let you modify arbitrary textures of any screen sprite, whether it's rendered in a HUD or a GUI.

> [!NOTE]
> This feature is 1.20.4+ only.

Some practical examples are:
- moving the xp bar
- making the hotbar texture bigger
- removing overlays
- moving the off hand slot to the left
- adding an overlay to your minimap border texture

Sprite modifiers act on sprites and can modify their position, texture location, or UV.

## Getting Started

The file goes in `assets/[your namespace]/polytone/overlay_modifiers/[name].json`.

The namespace and file name can be whatever you want, since those ids aren't used.

## JSON Format

Only `texture` is mandatory, all other fields are optional.

| Field | Type | Description |
|---|---|---|
| `texture` | Resource Location or Regex string (1.21.11+) | Texture id to target (required) |
| `x_inc` | integer | How much the sprite should be moved on the x axis |
| `y_inc` | integer | How much the sprite should be moved on the y axis |
| `width_inc` | integer | How much the sprite width should be increased |
| `height_inc` | integer | How much the sprite height should be increased |
| `u0` | float | New UV u0 value |
| `u1` | float | New UV u1 value |
| `v0` | float | New UV v0 value |
| `v1` | float | New UV v1 value |
| `color` | int | New color value |
| `new_texture` | Resource Location | New texture location to use instead |
| `overlays` | list | Extra sprites to render. Their syntax is the same as the fields above (`x_inc`...) |

> [!NOTE]
> All texture paths are relative to the `textures/gui/sprites/` folder.

Here is an example. It makes the hotbar texture appear bigger:

```json
{
  "texture": "minecraft:hud/hotbar",
  "x_inc": -5,
  "width_inc": 10,
  "overlays":[
    {
      "texture": "my_pack:hud/my_overlay",
      "y_inc": -2,
      "height_inc": 4
    }
  ]
}
```
