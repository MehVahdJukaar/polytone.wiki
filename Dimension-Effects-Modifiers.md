# Dimension Effects Modifiers

Dimension Effects Modifiers let you tweak various visual Dimension parameters as well as other existing ones on a per Dimension basis.

These include:

* Fog Colormap
* Sky Colormap
* Sunset Colors
* Cloud Level
* Ambient Lighting

## Getting Started

The file goes in `assets/[namespace]/polytone/dimension_modifiers/[path].json`.

For example, to modify `minecraft:the_nether`, create `assets/minecraft/polytone/dimension_modifiers/the_nether.json`.

Here is an example:

```json
{
   "fog_colormap": "my_namespace:my_colormap",
   "cloud_level": 70,
   "has_ground": false
}
```

## JSON Format

Here's a list of all the json file attributes and their function.

### 1.21.5 and below

| Field | Type | Description |
|---|---|---|
| `fog_colormap` | Colormap | A Colormap that determines the fog color of the Dimension. Will override ALL biome specific colors in that dimension, even ones changed with Biome Effects |
| `sky_colormap` | Colormap | A Colormap that determines the sky color of the Dimension. Will override ALL biome specific colors in that dimension, even ones changed with Biome Effects |
| `sunset_colormap` | Colormap | A Colormap that determines the sunset color of the Dimension |
| `cloud_level` | number or expression | Cloud Y level |
| `has_ground` | boolean | Affects the sky renderer. Used in the end for example |
| `sky_type` | enum | Can be either `NONE`, `NORMAL` (`OVERWORLD` in 1.21.4+), `END` |
| `force_bright_lightmap` | boolean | Changes how lightmap work in the dimension. Used in The End |
| `constant_ambient_light` | boolean | Makes lightmap brighter. Used in The End |
| `no_weather_fog_darken` | boolean | Makes fog color not get darkened during rain and thunder |
| `no_weather_sky_darken` | boolean | Makes sky color not get darkened during rain and thunder |
| `no_night_fog_darken` | boolean | Makes fog color not get darkened at night. Your fog colormap then decides the night color on its own |
| `no_night_sky_darken` | boolean | Makes sky color not get darkened at night. Your sky colormap then decides the night color on its own |
| `translucent_sun_and_moon` | boolean | Draws the sun and moon with normal transparency instead of adding them on top of the sky color. Use it if your sun texture looks washed out on a bright sky. Black pixels are no longer see-through, use alpha instead |
| `targets` | list or object | A list of ids or tag of dimensions to target, used for explicit targeting. If empty it will go by the file name. Can also contain an entire _Dimension Type_ json instead and will match all dimensions that have those properties. Check the minecraft wiki for more info on dimension types jsons |

Here is an example of how the `.json` could look.

```json
{
   "fog_colormap": "my_namespace:my_colormap",
   "cloud_level": 70,
   "has_ground": false
}
```

Example of a "dimension template" explicit targeting type, will target all dimensions where fire does not get put off.

```json
{
   "targets": {
    "infiniburn": true
   },
   "sky_type": "END"
}
```

### 1.21.11 and above

| Field | Type | Description |
|---|---|---|
| `attributes_modifiers` | object | Attribute Modifiers. Allows to customize so many game parameters. Read about them on their wiki page |
| `skybox` | enum | Can be `none`, `end` or `overworld` |
| `cardinal_light` | enum | How light is applied onto blocks. Can be `default` or `nether` |
| `ambient_light` | number | Amount of ambient light in the dimension |
| `has_skylight` | boolean | If it has skylight like the end |
| `rain_fog_strength` | number or expression | Scales the fog distance reduction that rain applies. 1 is vanilla, 0 disables it. See below |
| `no_weather_fog_darken` | boolean | Makes fog color not get darkened during rain and thunder |
| `lightmap` | Lightmap | Unused (WIP) |
| `targets` | list or object | A list of ids or tag of dimensions to target, used for explicit targeting. If empty it will go by the file name. Can also contain an entire _Dimension Type_ json instead and will match all dimensions that have those properties. Check the minecraft wiki for more info on dimension types jsons |

## Rain Fog

> [!NOTE]
> 1.21.11+.

When it rains the game pulls the fog closer. This is done AFTER all Environment Attributes are applied, so the `rain` attribute group can't undo it. It also depends on the sky light at the camera, which is why the fog slides back out when you walk under a roof. Thunder does not change the distances, it only darkens the color.

<details>
<summary>Vanilla formula</summary>

```
strength  = rain_level * clamp((sky_light_at_camera - 8) / 7, 0, 1) * (biome has precipitation ? 1 : 0.5)
fog_start = fog_start_distance - 160 * strength
fog_end   = max(min(96, fog_end_distance), fog_end_distance - 256 * strength)
```

`strength` eases toward its target over a few ticks. Sky light 8 or below means no rain fog at all, 15 means full rain fog.

</details>

`rain_fog_strength` multiplies that `strength`. Set it to `0` to turn rain fog off, to `0.5` to soften it, or use an expression for full control:

```json
{
  "rain_fog_strength": "0.3 + 0.7 * g.thunder"
}
```

`no_weather_fog_darken` is the color side of the same thing: the fog's sky component is darkened during rain and thunder outside the attribute system. Set it to `true` to skip that.

Note that one could have also pre scaled fog distance with env attribute to cancel out this effect.

## Colormaps

> [!NOTE]
> Applies to 1.21.5 and below.

When adding Sky, Fog or Sunset Colormaps you can, as usual, reference existing previously defined Colormaps like in the example above.

If you want, as in other places, you can also _inline_ a colormap definition (read about them in their own page as well as the [Block Properties Modifiers](Block-Properties-Modifiers) page).

Sky and Fog Colormaps can also be a plain [Scripting Expression](Scripting-Expressions). In there `v` is the color the biome would have had, so you can tweak it instead of replacing it. This makes the sky a deeper blue in every biome:

```json
{
  "sky_colormap": "hsb(hue(v), min(1, saturation(v) * 1.35), brightness(v))"
}
```

The game still darkens both of them at night on top of what you return. To pick the night colors yourself, set `no_night_sky_darken` / `no_night_fog_darken` and blend towards your night color with a time based expression, for example:

```json
{
  "no_night_sky_darken": true,
  "sky_colormap": "lerpColor(0xFF0C1838, v, clamp(2 * cos(fract(g.dayTime / 24000 - 0.25) * TAU) + 0.5, 0, 1))"
}
```

If you set `no_night_fog_darken` you need a `fog_colormap` too, or the fog will stay as bright as the day at night.

> [!WARNING]
> These fields don't exist on 1.21.11 and above. They get ignored without any error. There the night darkening comes from the timeline, so you override it with a `post_process` layer instead:
>
> ```json
> {
>   "attributes_modifiers": {
>     "post_process": {
>       "minecraft:visual/sky_color": "lerpColor(0xFF0C1838, v, clamp(2 * cos(fract(g.dayTime / 24000 - 0.25) * TAU) + 0.5, 0, 1))",
>       "minecraft:visual/fog_color": "lerpColor(0xFF0C1838, v, clamp(2 * cos(fract(g.dayTime / 24000 - 0.25) * TAU) + 0.5, 0, 1))"
>     }
>   }
> }
> ```
>
> See [Environment Attributes](Environment-Attributes) for how the groups work.

When inlining, similarly to what was done in block modifiers, you'll have to place a texture file in the same path as the .json file.

Its name will have to be `[json_name]_sky.png`, `[json_name]_fog.png`, `[json_name]_sunset.png` and/or `[json_name]_terrain_fog.png` depending on the colormaps that you added. When just adding one of them, adding a single texture called `[json_name].png` will also work.

### Sunset Colormaps

> [!NOTE]
> Applies to 1.21.5 and below.

Being a little different than the rest, here's a section talking about the Sunset Colormap specifically.

The colormap works like any other, so you can tweak them like you did with those.

By default it will use these samplers (you don't need to copy these, they are implied, just here to explain the vanilla behavior):

```json
{
 "x_axis": "day_time",
 "y_axis": "0"
}
```

The Vanilla-equivalent "implementation" of a sunset color samples a 1D texture linearly depending on the time of day (0-24000). The x_axis sampler above is also equivalent to the builtin "day_time" one too.

Here's a high resolution texture which closely matches what the game uses internally. Note that as with all colormaps the smoother the texture is, the smoother color transitions will be. The texture is 10 pixels wide just because it's easier to see. You can make any dimension you like but the vanilla Impl just has it as a 1D one since the Y sampler is 0. The texture is quite large so you might want to scale it down.

![sunrise_colors](https://github.com/user-attachments/assets/8a23563e-d5ef-4090-8deb-8ec7e1cd67eb)

## Attributes Modifiers

> [!NOTE]
> 1.21.11+.

Environment Attribute modifiers are a very powerful concept explained in detail in the [Environment Attributes](Environment-Attributes) Wiki page.

These will allow you to edit a myriad of game parameters like fog, sun, stars, sky, cloud and much more in a modular and per dimension fashion.

To do so you'll have to follow the instructions on the before mentioned page and add it to the `attributes_modifiers` field in your Dimension Modifier json.

## Targeting

By default the file name is the target: `dimension_modifiers/the_nether.json` targets `minecraft:the_nether`. To target something else (a list, a `#tag`, or a regex), add a `targets` field:

```json
{
   "targets": ["minecraft:overworld", "twilightforest:twilightforest"]
}
```

Dimensions also support a "dimension template" target: instead of ids, give a partial _Dimension Type_ json and it matches every dimension with those properties. See **[Targeting](Shared-Concepts#targeting)** for the full rules.
