# Lightmaps

Lightmaps are a tool to tweak Sky and Block light colors as time varies.

> [!WARNING]
> This feature has been **removed in 1.21.5**, as Mojang moved lightmap calculation to shader code. On 1.21.11+ see [Lightmaps in 1.21.11+](#lightmaps-in-12111) at the bottom of this page.
>
> The rest of this page documents the feature as it worked on versions **1.21.4 and below**.

## Introduction

To understand Lightmaps its important to understand how lighting works in the game.

The game works by having two Light Values: Block Light and Sky Light.
Block light is emanated by blocks such as torches while skylight only depends on sky access. Certain dimensions have a constant skylight or no skylight at all.

Each of them can have an integer value between 0 and 15.
To get the actual light color at a certain position the game simply reads a 16x16 "Light Texture" pixel value at the coordinates `x = block light` and `y = sky light`

This "Light Texture" is not a static texture that can be edited with texture pack but something internal that is updated by the game every frame.
More precisely, Minecraft darkens/brightness the texture as a whole when time of day changes, as well as applies to it various other post processing like gamma correction or even random variation to torch light values to simulate torch flicker.

Polytone does **not** allow to alter said texture directly, instead provides a tool to affect how its created using Lightmaps.

Just for illustration purposes, here's the actual light texture that the game generated at noon.
As you can see each pixel represent a unique combination of sky and block light with full bright being on the bottom right.

![image](https://github.com/MehVahdJukaar/polytone/assets/24719182/22b223f1-f7d2-4273-a59a-0817f13dc9af)

## Getting Started

Polytone lightmap feature allows to fully customize the lightmap behavior through the use of some Lightmap Textures

To create a Lightmap, just like [Colormaps](Colormaps), you'll need a `.png` file and optionally a `.json` configuration file. Here `[namespace]` and `[path]` are the target dimension's id. These have to be at the location `assets/[namespace]/polytone/lightmaps/[path].png` (preferred), or, if you want to keep them under your own pack's namespace, `assets/[your namespace]/polytone/lightmaps/[namespace]/[path].png` (the nested folder is the target dimension's id).
Once again both files will need to have the same name to be associated with each other.

As you might have noticed Lightmaps are per dimension. They will work for both modded and vanilla ones.

To break up this text here's an image of a lightmap template, showing what will be explained below
![colormap template](https://github.com/MehVahdJukaar/polytone/assets/24719182/61044fcf-9854-440c-89c6-14210686c07b)

## Texture Format

Just like colormaps, Lightmaps are just a texture that will be sampled at specific points to gather certain information.

### Dimensions
* Width: can be any size. The bigger you make it, the more "detail" you'll be able to have, allowing for smoother color transitions
* Height: **must** be either 16, 32 or 64

Lightmaps work in Rows. Only the first one is required as the rest is optional.
Here's what each of them does

| row| texture height | use|
|----|----|----|
| 1| 16 | Sky light|
| 2| 32 |Torch Light |
|3| 48 |Night Vision Sky Light|
|4 | 64 |Night Vision Torch Light |

### Color Layout

* Vertical axis: Each Row Y value represents one specific Light Level (from 0 to 16). First Row will be relevant to sky light while second Row will e for  torch light.
* Horizontal axis: Each Row X value represents a time of day / math expression. The specific of this depends on the particular sampler used. Refer to sections below

## Rain and Thunder Lightmaps

By adding the string `_thunder` or `_rain` at the very end of your texture file you'll be able to define lightmaps specific for those events. Note that if you do the .json file will need its normal name. Obviously adding these extra textures is optional.
Note that if you dont the game will follow its normal logic, sampling the lightmap using lower skylight valye when its raining and thundering (say from 0 skylight to 10 instead of 15).

These textures fade in with the rain: at half rain strength you get half the rain colors and half the normal ones. Draw them for full rain and full thunder.

If you do however define them know that by default their sampling behavior will span the entire lightmap meaning you are likely want to darken them manually.

## Lightmap Configuration

In addition to adding one or more texture files you can also add a `.json` file to provide additional configuration. It can contain the following entries:

| Field | Default | Description |
|---|----|----|
|`targets`| `default` | A list of ids or tag of dimensions to target. If empty it will go by the file name. Can also contain an entire _Dimension Type_ JSON instead and will match all dimensions that have those properties. Check the Minecraft wiki for more info on dimension type jsons. |
|`sky_getter`| `default` | Determines how the game calculates which X axis pixel to choose from the Sky Lightmap (upper 16 pixels). |
|`torch_getter`| `random` | Determines how the game calculates which X axis pixel to choose from the Torch Lightmap (lower 16 pixels). |
|`lightning_strike_columns`| `true` | True if the last column should represent lightning strike colors. |
|`sky_lerp_factor`| `0.5` | Affects sky color interpolation time. Set to 0 to have instant transitions. Set to a higher number to have smoother transitions between colors. |
|`torch_lerp_factor`| `0` | Affects torch color interpolation time. Best to keep it low if you intend to use torch flicker. |
|`base_light`| `0.04` | Increases brightness slightly. Applied before and after the brightness setting, like vanilla, so the default keeps caves exactly as dark as vanilla. Only set to 0 if you intend on having a pitch black lightmap. |

All parameters are optional.

Let's see an example first

```json
{
   "sky_getter": "smooth",
   "torch_getter": "0.5 + 0.5*sin(g.time)",
   "torch_lerp_factor": 0.001
}
```

### Torch and Sky Getters

Getters (or samplers) are an advanced concept that give you fine grained control over WHICH colors are displayed at WHAT TIME during the day.

Why is this useful?

Vanilla behavior only samples from the first to the last row in a short time window at dusk and dawn. For the rest of the day the game will always either pick the last or first column.

This means we wouldnt have control over which colors would be displayed at say 10 in the morning or cant have a unique color during Dawn that is not the same as Dusk!

To break this up lets look at an example of how a Lightmap using the `smooth_2` sampler

![smooth](https://github.com/MehVahdJukaar/polytone/assets/24719182/dc9e07e1-32b2-43df-8d9d-e38fb343f9f3)

Getters are essentially a simple function that takes in 3 parameters, `time`, `rain` and `thunder` and spits out a number, normally used as the X texture coordinate.. The usual `global`, `player` and `camera` contexts are there too, but there is no `random` one here.

Their function is to essentially spit out a X value at which to sample the palette you provide. Their output goes from 0 to 1 but will be normalize depending on your Lightmap width. This means that if a _getter_ spits out 0.5, the game will pick the center row of your Lightmap at that instant.

As you might have noticed these 2 fields can either be a Reference or an Expression.

Here is a list of the already defined ones you can use by Reference.

| Getter | Explanation|
|---|---|
|`random`|Default torch sampler. Randomly spits out a number between 0 and 1 each frame|
|`default`|Vanilla sky sampler. Essentially a slanted Square Wave function that returns 0 for most of the night, 1 for most of the day and goes from 0 to 1 from dawn to dusk.|
|`smooth`|A sine wave. Starts at 0 at midning and smoothly rises to 1 at mid day following a sine curve|
|`linear`|A Sawtooth Wave. Starts at 0 at midnight, rires linearly to 1 at noon to then fall back down to 0. Useful if you want to have equally spaced colors for every hour of (half of a) day|
|`default_2`|Like default but with twice the resolution. Stays at 0 from midnight to dawn, then rises to 0.5 and stays there for mostof the day. Then rises again to 1 and stays there from sundown to midning|
|`smooth_2`|Just like smooth but twice the resolution. Half sine wave from midning at 0 to noon at 0.5. Then from 0.5 to 1 from noon to midning|
|`linear_2`|Rises linearly from 0 at midning to 0.5 at noon and continues linearly till 1 shortly before midning|

As you can see the ones marked with `_2` have the characteristic of being a Two-Way Function meaning that they map each time of day to an unique value. This can be very useful if say you want yo give a dark red color to dawn and a brigh yellow color to sunset as by default those 2 times of days would map to the same Lightmap X values.

If you still want even more control you can define your own Getter using an Expression (see the [Scripting Expressions](Scripting-Expressions) page), just as follows:

```json
{
   "sky_getter": "(time < 0.5 ? 0.5 : 0) + rain*0.5"
}
```
This silly example will return Lightmap X position 0 when time is day (<0.5) and 0.5 when night, all offsetted by the value of rain amount.
Essentially this way first column of your Lightmap would be for day and no rain, following ones till mid texture would be day & rain, and then the same for night for the other hald of the texture.

Here is a graph of all the builtin `getters`. As you can see they are function that map Time Of Day to Texture X coordinate.

You'll notice that all the non 2 variant are not two way functions meaning that for many times of day the light map will sample from the same pixel coordinate.
You can also notice how smooth_2 and linear_2 allow to map each time of day to a unique X position on the light texture and hence a unique color

![smooth](https://github.com/MehVahdJukaar/polytone/assets/24719182/6587c284-f788-4f14-812a-347f701a0984)

## Default lightmap

Adding a lightmap that targets `minecraft:default` will make it apply to all dimensions that dont have one automatically. You can achieve a similar result by using the `targets` field and using a smart regex, boroad tag or the dimension specific "dimension template" mode where you can add a dimesion json directly in the _targets_ field and it will match all dimensions with those parameters.

## Gui Lightmap

As a bonus feature, Polytone fixes the issue where gui will just sample from the world lightmap (using max sky and block light), making them insteaed sample a dedicated static texture.

This change allows for custom lightmap to have a non-white full bright color without altering the GUI color.

This also fixes issues such as warden darkness effect affecting GUI text elements making them turn blue.

To tweak the GUI lightmap simply add a texture in `assets/polytone/lightmaps/gui.png`. You can check out the one already there to see how its setup. Normally only the lower right pixel is sampled so you can make it a static color too. Normally you shouldnt have reasons to change this unless you intend to change GUI colors.

## Lightmaps in 1.21.11+

In newer versions lightmaps are shader driven. The vanilla shader `core/lightmap.fsh` builds the light texture, and resource packs can override it like any other vanilla shader. That shader is fed some of its colors from [Environment Attributes](Environment-Attributes).

The easiest way to change the most common things (torch color, night color, how dark it gets) is through those attributes directly:

| You want to change | Attribute | Vanilla default                                                    |
|---|---|--------------------------------------------------------------------|
| Torch / block light color | `minecraft:visual/block_light_tint` | `#ffd88c`                                                          |
| Sky light color | `minecraft:visual/sky_light_color` | `#ffffff` (animated by day/night, use `multiply` or an expression) |
| How strong sky light is | `minecraft:visual/sky_light_factor` | `1.0` by day, ~`0.2` at night (animated, use `multiply` or `v`)    |
| Color of total darkness (caves, nights) | `minecraft:visual/ambient_light_color` | `#000000`                                                          |
| Night vision color | `minecraft:visual/night_vision_color` | `#999999`                                                          |

Roughly, every lightmap pixel is:

```
ambient_light_color + sky_light_color * sky_level * sky_light_factor + block_light_tint * block_level
```

Torch light fades to white near level 15 on its own, so `block_light_tint` shows most at mid light levels.

The two sky ones are what vanilla animates over the day: that curve **is** the night darkening. Setting them to a fixed value flattens it, so day and night look the same. Multiply them, or use an expression with `v` (the vanilla value) like in the moon example below. The [Environment Attributes](Environment-Attributes) page and the Nautilus Studio attribute view show exactly which layers touch each attribute.

### Example: warm torches, blue nights

For starters you should know that these concepts are explained in the dedicated [Environment Attributes](Environment-Attributes) in much more detail.
Here is a simple example of a [Dimension Modifier](Dimension-Effect-Modifiers) that targets the overworld with implicit targeting, altering the following attributes in the post process group (so they override vanilla stuff completely).

`assets/minecraft/polytone/dimension_modifiers/overworld.json`

```json
{
  "attributes_modifiers": {
    "post_process": {
      "minecraft:visual/block_light_tint": "#ff9a3c",
      "minecraft:visual/ambient_light_color": "#070b1c",
      "minecraft:visual/sky_light_color": {
        "argument": "#a8c0ff",
        "modifier": "multiply"
      }
    }
  }
}
```

Use `post_process`: sky light is also animated by the day timeline, which would override a `base` layer.

The same keys work in a [Biome Modifier](Biome-Effect-Modifiers), so a swamp can get its own murky darkness in `assets/minecraft/polytone/biome_modifiers/swamp.json`:

```json
{
  "attributes_modifiers": {
    "minecraft:visual/ambient_light_color": "#0c1408"
  }
}
```

### Example: darker nights on a new moon

Instead of a plain number, a numeric attribute can take a [Scripting Expression](Scripting-Expressions). Inside it, `v` is the value the game computed so far, so you can tweak the vanilla day/night curve instead of replacing it. The moon phase is the day count modulo 8, and `4` is the new moon:

```json
{
  "attributes_modifiers": {
    "post_process": {
      "minecraft:visual/sky_light_factor": "floor(g.dayTime / 24000) % 8 == 4 ? v * 0.5 : v"
    }
  }
}
```

Same idea for plain darker nights: `"v * v"` leaves noon at 1.0 and squares the low night value.

### Going further: overriding the shader

Attributes only change colors. The brightness curve per light level is hardcoded in the vanilla shader `assets/minecraft/shaders/core/lightmap.fsh`. To change it, copy that file from the game jar into your pack and edit it. For example, pitch-black caves with a harsher falloff:

```glsl
float get_brightness(float level) {
    return level * level * level; // vanilla: level / (4.0 - 3.0 * level)
}
```

Polytone can also feed your own values into that shader with [expression uniforms](Shaders#expression-uniforms-on-any-shader). Add `assets/minecraft/polytone/shader_modifiers/core/lightmap.json`:

```json
{
  "InNether": "g.dimensionType == 'minecraft:the_nether' ? 1 : 0"
}
```

and use it in your `lightmap.fsh`:

```glsl
layout(std140) uniform InNether {
    float value;
} inNether;

// at the end of main()
fragColor.rgb = mix(fragColor.rgb, fragColor.rgb * vec3(1.0, 0.7, 0.6), inNether.value);
```

> [!TIP]
> Uniforms only see global, player and camera values. For anything per biome, use an attribute in a Biome Modifier instead.
