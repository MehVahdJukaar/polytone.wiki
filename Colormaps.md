# Colormaps

Colormaps are a special object added by the mod. By themselves they do nothing, but they can be _Attached_ to many things via other Polytone concepts to alter how their colors are chosen. These are:

* Fluids: [Fluid Properties Modifiers](Fluid-Properties-Modifiers)
* Blocks: [Block Properties Modifiers](Block-Properties-Modifiers)
* Particles: [Particle Modifiers](Particle-Modifiers)
* Sky/Fog: [Dimension Effects Modifiers](Dimension-Effects-Modifiers)
* Items: [Item Modifiers](Item-Modifiers)

> [!IMPORTANT]
> Remember to add a tint index to your models! A colormap has nothing to tint without one.

> [!WARNING]
> If you are using (some versions of) Sodium, due to [this issue](https://github.com/CaffeineMC/sodium-fabric/pull/2222#issuecomment-1890049349), some colormaps will be completely off until they fix it. Consider using Embeddium (fabric) instead.

## Usage

Colormaps are composed of 1 or 2 objects depending on their type: a `.png` texture and a `.json` configuration file.

There are 4 types of colormaps you can use/create:

- **Builtin**: [Built-in Colormap](Colormaps#built-in-colormaps). Can be added _By Reference_ in your _Modifiers_ (some kinds of these, such as grass color, don't need a new texture).
- **Standalone**: Colormap object created in its own folder in `colormaps`. It can be made with a `.png` and/or `.json`. Can be added _By Reference_ in your _Modifiers_.
- **Inlined**: Colormap json definition can be inlined directly into the `colormap` field IN your _Modifier_ (`.png` texture will have to be placed in the folder where your modifier lives).
- **Implicit Inlined**: Just like above but without anything in the modifier. Simply adding a `.png` file in the _Modifier_ folder will attach the colormap to it, provided the `.png` has a matching name to the _Modifier_.

Without delving into the specifics immediately, here are some examples to keep things practical.

Here we are using a **Builtin** colormap in a _Block Modifier_ `.json`, assigning the already existing grass color logic to the block.

```json
{
  "colormap": "minecraft:grass_color"
}
```

Here's another example of an **Inlined** colormap in a _Fluid Modifier_ file. A `.png` file needs to be added to the folder where this modifier lives.

```json
{
  "fog_colormap": {
    "x_axis": "o.y/256",
    "y_axis": 0
  }
}
```

Finally here is a colormap with idential logic to the above but defined as a **Standalone** one in `colormaps` folder. It can be them used _By Reference_ in any of our modifiers, very similar to the builtin example above, just having a different ID.

```json
{
  "x_axis": "o.y/256",
  "y_axis": 0
}
```

## The Colormaps Folder

Standalone Colormaps will be defined in their own `/colormaps` folder. Then they will be able to be Referenced and used elswhere.

To function, Colormaps need a `.png` and/or a `.json` file in `/colormaps`.

As stated previously, you can also inline colormaps by adding their `.png` to either the `/block_modifiers`, `/dimension_modifiers` or `/fluid_modifiers` folders to have them automatically attached to either entries. This mainly servers as a shorthand.

We'll first go over how to add one in `/colormaps`.

### Png Texture

A Colormap `.png` needs to be added for each tint index you intend to use (texture can be any size). These will be placed right next to the Colormap `.json` at the following path: `assets/[your namespace]/polytone/colormaps/[name]_[tint index].png`.

If you are only using 1 tint index you can omit the tint index information.

As an example, let's say you have a block model that uses `"tintindex = 1"` for one of its faces. The texture file will be called something like `my_colormap_1.png`. Note the last underscore matching the tint index.

### JSON Configuration

The json configuration file is used to precisely define the sampler behavior of the colormap.
You can omit it to have the vanilla biome `temperature/humidity` sampler used in grass color (refer to the Minecraft Wiki for more info).

It must be placed in the same folder as the `.png` file, so in: `assets/[your namespace]/polytone/colormaps/[name].json`

### How the Samplers Pick a Color

A colormap does not store one color per biome. It stores them all in the `.png`, and the two **samplers** decide _which pixel_ of that texture to read. `x_axis` and `y_axis` are [Scripting Expressions](Scripting-Expressions) that each output a number from `0` to `1` (anything outside that range is clamped). Together that pair is a coordinate into the texture:

- `x_axis` selects the **column**, `y_axis` selects the **row**.
- A value of `1` maps to the **top-left** corner, `0` to the bottom-right. This matches vanilla `grasscolor.png`: top-left is the hottest, wettest color.
- `triangular` makes the sampler read only the **lower-left triangle** of the image; the upper-right half is never reached and can be left blank. This is exactly how the vanilla grass and foliage colormaps behave.

![Diagram of how the two samplers pick a color. Left: a colormap square with x_axis running along the top (value 1 at the left edge, 0 at the right) and y_axis running up the left side (1 at the top, 0 at the bottom); the corners are labelled x1·y1 at top-left and x0·y0 at bottom-right, and a marked point at x_axis 0.7, y_axis 0.4 resolves to one pixel's color. Right: two squares comparing triangular false (the whole square is sampled) against triangular true (only the lower-left triangle is used, the upper-right half greyed out as unused, like vanilla grass). Footnote: defaults are x_axis = TEMPERATURE and y_axis = DOWNFALL, value 1 is the top-left corner, and rounds snaps to the nearest pixel.](images/colormap-sampling.png)

By default `x_axis` is `temperature` and `y_axis` is `downfall` (humidity), which reproduces vanilla biome coloring. Swap in any other expression to sample the texture however you like: by world position, time, block state, and so on.

Each JSON needs to have the following attributes:

| Attribute Name | Default Value | Explanation |
|---|----|----|
|`x_axis`| - (not optional) |X Sampler. A math expression picking the texture **column** (see [above](#how-the-samplers-pick-a-color)). Output must be 0 to 1 (clamped if not); `1` is the left edge. |
| `y_axis` | - (not optional)| Y Sampler. A math expression picking the texture **row** (see [above](#how-the-samplers-pick-a-color)). Output must be 0 to 1 (clamped if not); `1` is the top edge. |
| `default_color`| Color at texture 0.5, 0.5| The default color that blocks will have. Mainly relevant when said blocks will have an item form. If blank it will pick the center color. |
| `triangular` | false | Boolean. When `true`, only the lower-left triangle of the colormap is sampled (like vanilla grass color). Off by default, so the entire texture is used.
| `biome_blend` | true* | Boolean. If colors should blend in between biomes. Active by default for all maps that use the `temperature` or `downfall` samplers |
| `biome_id_mapper` | Hardcoded biome mapper | Assigns each biome name a unique number to be used by the `biome_id` sampler type|
| `rounds` | true | if output of the samplers is rounded to nearest pixel instead of floored to the greatest whole pixel below. Generally dont add this|
| `use_player_position` | true | Boolean. Items only. Position or biome based colormaps sample where the player stands, so icons change as you travel. Set to `false` to use `default_color` instead, like vanilla. |
| `color_modifier` | null | A set of 3 math expressions that will be applied to the colors components. The field is an object with a "red", "green" and "blue" expressions, these work the same as the samplers above with the addition of `o.red`, `o.green` and `o.blue`, which are the original colormap sampled colors. Use this to modify the output color of a colormap further. It can also have a `color` expression that returns the whole color at once, with the sampled one available as `o.color`, for example `hsb(hue(o.color), saturation(o.color) * 0.5, brightness(o.color))`. It runs before the per-channel ones, which then see its result. Advanced users only|
| `fallback_colormap` | `original` | Where the color comes from when the sampled pixel is fully transparent. Can be a colormap reference, a single color or an expression. See [Fallback](#fallback). |

For more info about expressions, visit the [Scripting Expressions](Scripting-Expressions) page.

Here's an example Colormap `.json` for Tint Index 0 and 1. Note that you can use `-1` to apply the colormap to all Tint Indexes.

```json
{
  "default_color": 23433,
  "x_axis": "0.5+cos(o.x*0.2)*0.5",
  "y_axis": "0.5+sin(o.z*0.1)*0.5 + o.temperature"
}
```

Once you have added your Colormap file the only thing you need to do is Reference it in all your _Block Modifiers_, _Fluid Modifiers_ _Item Modifiers_ or _Particle Modifers_ JSON files like so:

```json
{
   "colormap": "[your namespace]:[name]"
}
```
Note that some modifiers might use multiple Colormaps and thus have different names for their fields. Item Modifiers, for example, use the `colormap` field for item tint and `bar_colormap` for durability bar colors.

### Fallback

Fully transparent pixels in the texture use `fallback_colormap` instead. By default that's `original`: the color the block, fog or sky had before Polytone. 
Set it to any colormap, color or expression to change that, for example `"fallback_colormap": "grass_color"`.

## Inlining

> [!WARNING]
> Inlining will be deprecated soon. Prefer Standalone colormaps in the `/colormaps` folder for anything you reuse.

Inlining allows you to create and immediately associate Colormaps directly in any _Modifier_ `.json` that supports it (for example in `block_modifiers` and `item_modifiers`).

There are two ways of doing this:
- If you have a _Modifier_ .json already (such as a `biome_modifier` one), you can fill in its `colormap`(s) field(s) with a Colormap definition.
Then you will have to place the relevant textures in that same folder using the same name as the .json. For Modifiers that support multiple colormaps this name will be postfixed by some name (i.e. `_fog` and `_sky` for _Biome Modifiers_)
- If you dont have a _Modifier_ .json you can omit creating one. You can then just paste the colormap texture in the Modifier folder, calling with the same name as the _Target_ of that `Modifier`. For example `dirt` to target Dirt block in a _Block Modifier_.

> [!WARNING]
> Inlining is not recommended if you are using the **same** colormap multiple times. The game will create multiple Colormap instances, which needlessly wastes resources. This is especially relevant if those maps have Biome Blend on.

### In Block Properties

As an example, to give a custom Colormap to `minecraft:sugar_cane` you'll just have to place a file (one or more depending on tint index) at the location `assets/[your namespace]/polytone/block_properties/minecraft/sugar_cane_[tint index].png`. (Once again you can omit `/minecraft` or `_[tint index]` if you so choose.)

Note that when done this way the Colormap `.png` must be placed in the `./block_properties/[my property].json` folder, following same convention as its json file.

```json
{
   "colormap": {
      "1": {
         "x_axis": "o.blockStateValue('age')/7",
         "y_axis": "0",
         "default_color": 4764952
      }
   }
}
```
In this specific example we are creating a colormap for Wheat Block using a 8x1 texture. The sampler looks up the `age` BlockState Property and divides it by its max value to get a 0-1 range, sampling one of the 8 columns accordingly.

Note that if you intend to only have a tint applied to ALL tint indexes you can omit the `"[tint index]":{}` part and straight out define a colormap like you would in Fluid Properties here below.

### In Fluid Properties

These work exactly the same as block properties except you wont have to define any logic related to the tint index. As such the json can be as follows:

```json
{
   "colormap": {
      "x_axis": "o.temperature",
      "y_axis": "o.downfall",
   }
}
```

## Built-In Colormaps

Below follows a list of all the already defined colormaps (types) you can use incase you dont want to define your own.
Note that the first 3 types already have a texture associated as those are the 3 vanilla existing colormaps so you won't need to add a texture when using those.

| Default Colormap Types | Requires Custom Texture | Description             |
| ----------------|--------------|--------------------------|
| `grass_color` | false | Vanilla grass biome color resolver (grasscolor.png) |
| `foliage_color`| false |Vanilla foliage biome color resolver (foliagecolor.png)|
| `water_color`| false |Vanilla biome water color resolver (watercolor.png)|
| `original`| false | Whatever color was there before Polytone. Only useful as a `fallback_colormap`, used on its own it gives white |
| `biome_sample`| true |Samples with similar logic as `grass_color`, having `temperature` on one axis and `downfall` on the other. Unlike grass color its **not** triangular|
| `triangular_biome_sample`| true| Samples with same exact logic as `grass_color` (temperature/ humidity on each axis, with triangular shape)|
| `fixed` | true |Just gets a single pixel at 0,0 |
| `grid` | true | Assigns each biome its Registry numerical ID divided by 256 and uses it to sample the X axis. Y axis is sampled based on block y position. Just used for OptiFine backwards compat. Only use with `biome_id_mapper`. This interns uses `biome_id` sampler explained below. |
|`damage`| true | Used for Items only. Samples a texture picking a x value that depends on the damage of the item, 0 at no damage and 1 at max damage|

Example of using a pre defined (or custom) colormap by reference in _Block Properties Modifier_ JSON

```json
{
  "colormap": "fixed"
}
```

## Default Samplers

| Default Samplers| Description             |
|---|---|
|`zero`| always 0|
|`one`| always 1|
|`temperature`| gets the temperature of the biome at that pos. Same as `o.temperature`|
|`downfall`| gets the downfall of the biome at that pos. Same as `o.downfall`|
|`legacy_temperature`| returns height dependant temperature. This is how colormaps used to operate before 1.17|
|`biome_id` | returns the current biome Registry Index divided by 255 or the value given by `biome_id_mapper`. Ideally only use when paired with `biome_id_mapper` |
|`y_level`| block Y mapped over a 0-128 range, with a bit of random variance. This is the Y axis the `grid` type uses |
|`day_time`| current day time, inverted. 1 at midnight, 0 at the end of the day |
|`season`| current season number, inverted. Needs a season mod |
|`item_damage`| returns a number from 0 to 1 depending on the itemstack damage |

Example of using a pre defined sampler (on the y axis). Showing here a _Colormap_ JSON instead.
As you can see the second one is a script expression while the first one just names the pre defined temperature sampler.

```json
{
  "y_axis": "temperature",
  "x_axis": "o.temperature+2"
}
```

If you want to have something simple like a single color colormap, just set the samplers to 0 and give it a single pixel texture as colormap.
At that point however you should consider using for your model a different colored texture instead

### Biome Id (Grid) Colormap

When using the `biome_id` sampler or the pre defined `grid` colormap type it is recommended that you also include a `biome_id_mapper` to manually define the numerical "ID" of each biome.

See in modern versions registry entries such as biomes dont have a static numerical ID associated with them and instead they have a resource location (i.e. `minecraft:forest`). Moreover in a modded enrivonment the registry order of them could vary depending on the installed mods and thus is not static.

For these reason its necessary to have a way to tell the mod what numerical value to associated to each biome such that the biome texture can be sampled accordingly.

To do so you'll have to add a `biome_id_mapper` to your colormap json or alternatively define it in the `/polytone/biome_id_mappers/` folder and reference it by ID like we did many times before.

Note that when this is omitted, the mod will assign to each biome registry index divided by 255. It's clear how in a modded environment this isnt nearly enough control to guarantee that modded biomes work as expected.

To proceed, simply add this block to your _colormap_ json. It contains a map of biome IDs to numerical values. These values will have to be from 0 to 1.
Note that we use "biome_id" as sampler as that is the only one that will use the biome id mapper object.

```json
{
  "x_axis": "biome_id",
  "y_axis": "0",
  "biome_id_mapper": {
    "minecraft:forest": 0.01,
    "swamp": 0.9
  }
}
```

Note that all biomes that are **not** included will map to `0`. To change that add a `default` entry, like `"default": 1`. It uses the same units as the other values, so it gets divided by `texture_size` too.

This is also the case for modded biomes and custom biomes from servers. To leave their colors alone, start your mapper at `1` and make the pixels at `0` fully transparent: those biomes then keep their original colors (see [Fallback](#fallback)). The same goes for the `grid` colormap type.

If you wish to work with pixel coordinates instead, you can add the `texture_size` string to it. This will divide all your values by that amount, essentially letting you workwith pixel coordinates instead of relative ones.
Obviousluy texture size will have to match your colormap dimension.

```json
{
  "biome_id_mapper": {
    "minecraft:forest": 1,
    "swamp": 14,
    "plains": 15,

    "texture_size": 16
  }
}
```

Finally, if you do not wish to copy paste these into all your colormaps, you can also statically define them in `assets/[your namespace]/polytone/biome_id_mappers/[name].json`.

Once you have done that you can simply reference them in your colormaps as follows

```json
{
  "biome_id_mapper": "my_pack_name:my_mapper_name"
}
```

## Noise

Want to add perlin noise to your block colors? Check out the [Scripting Expressions](Scripting-Expressions) page to know more.
For a quick summary you'll be able to define custom 2d perlin noise samplers functions which you can reference in any expression field such as a colormap sampler. A simple usa case could be this where the X axis of our texture will be sampled according to some noise value calculated using the X and Z coordinates of the block. This uses the builtin noise function but you can add more with more octaves if you want.

```json
{
  "x_axis": "r.noise(o.x, o.z)",
  "y_axis": "0"
}
```

## Compound Colormap

These are a Colormap type that can combine 2 or more colormaps together. The final color will be decided by both, under their specific circumstances.

Like any other colormap they can be inlined or placed in their own file in the `colormaps` folder and then referenced by name. A file in that folder can also be a plain color, an expression or just a reference to another colormap. Compounds in the folder can reference other colormaps from the same folder.

### Compound Colormaps by Tint Index

> [!NOTE]
> Only BLOCK MODIFIERS (and ITEM MODIFIERS on 1.21.1) use the tint index. Anywhere else, only the `-1` entry is used, or the `0` entry if there's no `-1`.
>
> When an indexed compound lives in the `colormaps` folder, its inline colormaps take their textures from `<name>_<index>.png` next to the json, the same way block modifiers do.

Tint Index Compound colormaps are used to assign a _Different Colormap_ to each `tintindex`, useful if you want to have different colormaps for each model part, for example.

Here's an example that assigns the first colormap to tint index 1 and the second to tint index 3.
```json
{
  "1": "[first colormap definition/refence]",
  "3": "[second colormap definition/reference]"
}
```

### Compound Colormaps by Biome

> [!NOTE]
> The colormaps inside a biome compound must be BY_REFERENCE, a plain color or an expression. Define them in the colormap folder first. The compound itself can be inlined or placed in the colormaps folder too.

Biome Compound colormaps are used to assign a _Different Colormap_ to each `biome`, separately. This differs from using a sampler as the physical colormap image per biome will be different.

Here's an example colormap snippet. Note, as mentioned above, this will go into a dimension modifier field that accepts a colormap.
```json
{
  "biomes": {
    "minecraft:forest": "[first colormap refence]",
    "minecraft:plains": "[second colormap refence]",
  },
  "default: "[second colormap refence]"
}
```

An expression entry returns the color itself, so you don't need a texture. This one gives plains grass noisy patches that blend between two greens, while every other biome keeps vanilla grass color:

```json
{
  "biomes": {
    "minecraft:plains": "lerpColor(0xFF5E9E3A, 0xFFB5C94A, 0.5 + 0.5 * r.noise(o.x * 0.05, o.z * 0.05))"
  },
  "default": "minecraft:grass_color"
}
```
