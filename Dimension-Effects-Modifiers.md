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
| `lightmap` | Lightmap | Unused (WIP) |
| `targets` | list or object | A list of ids or tag of dimensions to target, used for explicit targeting. If empty it will go by the file name. Can also contain an entire _Dimension Type_ json instead and will match all dimensions that have those properties. Check the minecraft wiki for more info on dimension types jsons |

## Colormaps

> [!NOTE]
> Applies to 1.21.5 and below.

When adding Sky, Fog or Sunset Colormaps you can, as usual, reference existing previously defined Colormaps like in the example above.

If you want, as in other places, you can also _inline_ a colormap definition (read about them in their own page as well as the [Block Properties Modifiers](Block-Properties-Modifiers) page).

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
 "x_axis": "1 - ((DAY_TIME/24000)%1)",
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
