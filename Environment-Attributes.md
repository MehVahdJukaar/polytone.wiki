# Environment Attributes

> [!NOTE]
> This feature is 1.21.11+.

Environment attributes are a powerful Vanilla Minecraft concept added in 1.21.11. They let you customize many of the game's parameters (each called an `EnvironmentAttribute`) through a unified, **modular** system that automatically lerps them across **space and time**.

Polytone makes use of this system to allow arbitrary client-sided customization of the game's `EnvironmentAttribute`s through designated fields in `BiomeModifiers` and `DimensionModifiers`.

This system is intricate, but understanding it will unlock a lot of customization options for your resource pack. Some examples of what it can customize:

- fog
- sun angle
- cloud height
- sunset color
- much much more

The strength of the system is its **modularity**: different effects stack one on top of the other and blend automatically. As a concrete example, imagine the _base_ sky color is set by the **biome**, then made _bluer_ by your **dimension**, then _darker_ when it **rains**:

> **Biome** (sets base sky color) → **Dimension** (shifts it bluer) → **Rain** (darkens it) → final sky color

> [!NOTE]
> There is a dedicated page on the official [Minecraft Wiki](https://minecraft.wiki/w/Environment_attribute). This page will often relay you there: the info here is not exhaustive, it is more explanatory in nature.

## Example, TLDR

This page is dense, so here's a quick taste first. A Biome Modifier's `attributes_modifiers` field might look like this:

```json
"attributes_modifiers": {
    "minecraft:visual/water_fog_color": "#332211",
    "minecraft:visual/water_fog_end_distance": "REMOVE",
    "minecraft:visual/cloud_height": {
      "argument": 2.0,
      "modifier": "multiply"
    },
    "minecraft:visual/sky_color": "my_pack:swamp_sky_color",
    "minecraft:visual/sun_angle": "r.rand() + 0.1"
}
```

This modifier will target a particular biome and do the following:

- set its water fog color to a specific value
- remove the `water_fog_end_distance` attribute modification that it was otherwise applying (i.e. Swamps)
- multiply the cloud height level by 2
- assign the value gotten from our own colormap `my_pack:swamp_sky_color` to the `sky_color` at that position (see [Colormaps](Colormaps))
- set `sun_angle` to a random value using a [Scripting Expression](Scripting-Expressions)
- all modifications are applied to the `base` layer, as a Layer has not been specified. More on this below

## Environment Attribute Types

Each customizable parameter is one `EnvironmentAttribute`. An attribute is either:

- **purely visual**, like `visual/moon_angle`, or
- a **gameplay** one, like `gameplay/water_evaporates`.

Every attribute also has an `AttributeType`: its data type, for instance `boolean`, `rgb_color`, or `background_music`. The type decides what you may put as its value (see [Polytone Syntax](#polytone-syntax)).

> [!IMPORTANT]
> Polytone edits attributes **client-side**, unlike editing the `Biome` or `Dimension` .json directly. Both kinds can technically be changed, but only the **visual** ones make sense to alter.

For the full list of attributes, see the [Official Wiki](https://minecraft.wiki/w/Environment_attribute) page linked above.

## Layers

This is the core concept to understand.

Each attribute is not simply set with a static value: the system is built to allow an arbitrary amount of `Layers` per each `EnvironmentAttribute`.

Each layer can do one of 2 things:

- **Set** the value of the `EnvironmentAttribute`
- **Modify** the previously assigned value of the `EnvironmentAttribute`

In its most simple form you can think of a layer as an **arithmetic operation** on the attribute value.

Let's make this clear with a fictitious example where, for simplicity, we'll take the attribute `visual/cloud_height` that we'll call `X` for brevity.

- Layer 1: `X = 130`
- Layer 2: `X = X + 20`
- Layer 3: `X = X * 2`

The layers apply in order, so the final value of `X` is `(130 + 20) * 2 = 300`:

![Three layers applied in sequence to visual/cloud_height: layer 1 sets X to 130, layer 2 adds 20 for 150, layer 3 multiplies by 2 for a final value of 300.](images/env-attr-layers.png)

### Layers Modularity

You might be wondering _what are layers for?_, since we could have achieved the same result with 1 layer `X = 300`. Well, here's where the system shines: each layer can be applied _conditionally_. For instance, we could have layer 2 be on only when in a _Taiga_ biome, and layer 3 be on when it rains.

### Vanilla Layer Ordering

Before modifying vanilla layers, we need to know what they look like, and crucially the **order** they apply in.

The game's many layers can be simplified into the following **groups**, listed in application order. Each group holds **0 or 1** layer per `EnvironmentAttribute`.

| Name                     | Can Be Changed By        | Content                          |
|--------------------------|--------------------------|----------------------------------|
| DIMENSION LAYER GROUP    | Dimension Modifiers      | Base dimension attributes        |
| BIOME LAYER GROUP        | Biome Modifiers          | Biome-changing attributes        |
| DIMENSION TIMELINE GROUP | None                     | Dimension timeline data          |
| WEATHER GROUP            | Dimension Modifiers      | Weather attributes. Can either be `rain` or `thunder` |
| BIOME POST PROCESS GROUP     | Biome Modifiers      | Empty (added by Polytone)        |
| DIMENSION POST PROCESS GROUP | Dimension Modifiers  | Empty (added by Polytone)        |

![The six attribute groups in application order, top to bottom: Dimension Layer Group, Biome Layer Group, Dimension Timeline Group, Weather Group (rain or thunder), Biome Post Process Group, Dimension Post Process Group, flowing into the final attribute value. Each is color-coded by which modifier can change it: blue for Dimension Modifiers, green for Biome Modifiers, gray for the not-editable timeline group.](images/env-attr-groups.png)

The groups apply **top to bottom**, each holding at most one layer per attribute, so a layer in a later group runs on top of (and can override) one from an earlier group. This is why the two `post_process` groups are handy: they run last, so nothing else can override them.

Note that usually the `First` layer of each `AttributeType` will be a `SET` operation (basically setting its base value). For instance the dimension group might set `visual/cloud_height` at 128, and then the biome layer could modify that by adding 20 to it.

Following is a list of one example for each of the `EnvironmentAttribute`s that are part of each group.

<details>
<summary>Dimension Layer Group</summary>

These vary from dimension to dimension. Example: `minecraft:overworld`. Only client ones are shown.

- `minecraft:audio/ambient_sounds`
- `minecraft:audio/background_music`
- `minecraft:visual/cloud_color`
- `minecraft:visual/cloud_height`
- `minecraft:visual/fog_color`
- `minecraft:visual/sky_color`

</details>

<details>
<summary>Biome Layer Group</summary>

These vary from biome to biome. Example: `minecraft:forest`. Only client ones are shown.

- `minecraft:audio/background_music`
- `minecraft:visual/sky_color`

</details>

<details>
<summary>Dimension Timeline Group</summary>

This one is special, and here we need to open a parenthesis. Timelines are basically like an animation, a set of keyframes. These are defined inside a `dimension_type` json. It's not important to know how they work, since Polytone does **not** allow editing them (yet), as we have other ways to achieve similar things like Expressions. The only thing we should know is that each timeline can control various attributes, for instance the `sun_angle` or `sunset_color`, following intricate time-driven patterns.

- `minecraft:audio/firefly_bush_sounds`
- `minecraft:visual/cloud_color`
- `minecraft:visual/fog_color`
- `minecraft:visual/moon_angle`
- `minecraft:visual/sky_color`
- `minecraft:visual/sky_light_color`
- `minecraft:visual/sky_light_factor`
- `minecraft:visual/star_angle`

</details>

<details>
<summary>Weather Group</summary>

There are 2 groups for Weather. One is `THUNDER` and one is `RAIN`. The game automatically applies only the relevant one when it rains or thunders, or none at all if it doesn't rain.

- `minecraft:visual/sunrise_sunset_color`
- `minecraft:visual/fog_color`
- `minecraft:visual/star_brightness`
- `minecraft:gameplay/sky_light_level`
- `minecraft:visual/cloud_color`
- `minecraft:visual/sky_light_factor`
- `minecraft:visual/sky_light_color`
- `minecraft:visual/sky_color`

</details>

## Datapack Parallel

These attribute layers are normally defined in **3 places**: the `biome` .json, the `dimension_type` .json, and hardcoded in the game code.

To see exactly what is being modified (for instance before overriding or removing a layer) you can open those two json files. For the hardcoded ones, a short non-exhaustive example follows.

Here is an example of the exact values that these have in the Dimension `minecraft:overworld` (visible under the `attributes` field):

```json
  "attributes": {
    "minecraft:audio/ambient_sounds": {
      "mood": {
        "block_search_extent": 8,
        "offset": 2.0,
        "sound": "minecraft:ambient.cave",
        "tick_delay": 6000
      }
    },
    "minecraft:audio/background_music": {
      "creative": {
        "max_delay": 24000,
        "min_delay": 12000,
        "sound": "minecraft:music.creative"
      },
      "default": {
        "max_delay": 24000,
        "min_delay": 12000,
        "sound": "minecraft:music.game"
      }
    },
    "minecraft:gameplay/bed_rule": {
      "can_set_spawn": "always",
      "can_sleep": "when_dark",
      "error_message": {
        "translate": "block.minecraft.bed.no_sleep"
      }
    },
    "minecraft:gameplay/nether_portal_spawns_piglin": true,
    "minecraft:gameplay/respawn_anchor_works": false,
    "minecraft:visual/cloud_color": "#ccffffff",
    "minecraft:visual/cloud_height": 192.33,
    "minecraft:visual/fog_color": "#c0d8ff",
    "minecraft:visual/sky_color": "#78a7ff"
  }
```

And here is what a Biome one looks like, in this case `minecraft:swamp`:

```json
  "attributes": {
    "minecraft:audio/background_music": {
      "default": {
        "max_delay": 24000,
        "min_delay": 12000,
        "sound": "minecraft:music.overworld.swamp"
      }
    },
    "minecraft:gameplay/increased_fire_burnout": true,
    "minecraft:visual/sky_color": "#78a7ff",
    "minecraft:visual/water_fog_color": "#232317",
    "minecraft:visual/water_fog_end_distance": {
      "argument": 0.85,
      "modifier": "multiply"
    }
  }
```

Finally, here is what the hardcoded Weather Rain group would look like if it were editable in json.

```json
{
  "minecraft:visual/sunrise_sunset_color": {
    "argument": -12632244,
    "modifier": "multiply"
  },
  "minecraft:visual/fog_color": {
    "argument": "#3f3f4c",
    "modifier": "multiply"
  },
  "minecraft:visual/star_brightness": 0.0,
  "minecraft:gameplay/sky_light_level": {
    "argument": {
      "value": 4.0,
      "alpha": 0.52734375
    },
    "modifier": "alpha_blend"
  },
  "minecraft:visual/cloud_color": {
    "argument": {
      "brightness": 0.095,
      "factor": 0.94
    },
    "modifier": "blend_to_gray"
  },
  "minecraft:visual/sky_light_factor": {
    "argument": {
      "value": 0.24,
      "alpha": 0.52734375
    },
    "modifier": "alpha_blend"
  },
  "minecraft:visual/sky_light_color": {
    "argument": "#867a7aff",
    "modifier": "alpha_blend"
  },
  "minecraft:gameplay/bees_stay_in_hive": true,
  "minecraft:visual/sky_color": {
    "argument": {
      "brightness": 0.24,
      "factor": 0.94
    },
    "modifier": "blend_to_gray"
  }
}
```

This syntax is very similar to what Polytone will require you to use when, precisely, targeting these very files.

## Attribute Modifications

Here is where we'll actually see how to modify all this stuff described above.

We have 2 places to do so: `BiomeModifiers` and `DimensionModifiers`'s `attributes_modifiers` field.

### Vanilla Syntax

First let's explain how vanilla Attribute Layers syntax works (more info on the MC Wiki linked above). Inside an `attributes` or `attributes_modifiers` field you'll see a map whose keys are the `EnvironmentAttribute`s IDs.

Their value can be one of two:

- A static value (simple SET operation)
- A `Modifier` object. Each `Modifier` has an `argument` and a `modifier` field (MODIFY operation)

Here is a simple example where we multiply fog color by two and set sun angle to 0.

```json
{
  "minecraft:visual/fog_color": {
    "argument": 0.2,
    "modifier": "multiply"
  },
  "minecraft:visual/sun_angle": 0
}
```

There are many `modifier` values that can be used, each representing a different math operation to merge `argument` and input (the previous value). Below is a list of all their allowed values. Note that the `argument` value object type could change based off the operation, so refer to the vanilla files for more examples. Moreover, some operations only make sense with certain `AttributeType`s.

<details>
<summary>Allowed values for the modifier field</summary>

| Category | Values |
|---|---|
| Set | `override` |
| Arithmetic | `add`, `subtract`, `multiply`, `minimum`, `maximum` |
| Color blend | `alpha_blend`, `blend_to_gray` |
| Boolean | `and`, `nand`, `or`, `nor`, `xor`, `xnor` |

</details>

### Polytone Syntax

The syntax is almost identical to the vanilla one above, with **3 additions**:

| Addition | Works on | What it does |
|---|---|---|
| `REMOVE` as the value | any attribute | removes the layer that would otherwise be applied |
| [Scripting Expression](Scripting-Expressions) as the value or `argument` | `float`, angles (like `sun_angle`), `rgb_color`, `argb_color` | computes the value dynamically instead of using a plain number |
| [Colormap](Colormaps) as the value or `argument` | `rgb_color`, `argb_color` | samples the value from a colormap |

Example:

```json
{
  "minecraft:visual/sun_angle": {
    "argument": "0.2 * g.rain",
    "modifier": "override"
  },
  "minecraft:visual/cloud_height": "0.2 * g.rain",
  "minecraft:visual/fog_color": "my_pack:fog_colormap",
  "minecraft:visual/sky_color": {
    "argument": "my_pack:sky_colormap",
    "modifier": "ADD"
  }
}
```

Note here that since we used the `override` modifier type, the first 2 attribute values are essentially equal.

Expressions can also do anything the `modifier` operations do, but inline. On numeric attributes (`float`, angles) the value coming from the previous layers is available as `v`, so `"v + 3"` is the same as an `add` modifier with argument `3`, and `"v * v"` squares whatever the game computed so far. Use `v` with a plain string value: inside an `argument` the modifier would apply on top of it again. Color expressions get `v` too, as a packed color, so `"lerpColor(v, 0xFF404858, g.rain)"` fades whatever color the game computed towards a gray-blue while it rains.

### Blending

Attributes set to a plain value blend across biome borders on their own: the game samples the biomes around you and mixes their values, so a color changes gradually over roughly 16 blocks instead of snapping the moment you step across.

Colormaps and Expressions get the same treatment. When one is used as a value, it is evaluated for each of the neighboring biomes and the results are mixed with the same weights the game uses, so a colormap driven by temperature, downfall or biome id fades exactly like a plain value would. Inside a biome there is nothing to mix and it costs nothing extra.

If you want a hard edge instead, use the object form and set `biome_blend` to `false`. The value is then computed only for the biome you are standing in, and changes the instant you cross the border:

```json
{
  "minecraft:visual/fog_color": {
    "argument": "my_pack:fog_colormap",
    "modifier": "override",
    "biome_blend": false
  }
}
```

A colormap or expression can also jump for reasons that have nothing to do with biomes: one that returns a different color for `x < 0`, or that switches on rain or on a config value, snaps the moment the condition flips. There is no neighboring biome to mix in there, so the value is instead faded over a short time. Set `time_blend` to `false` to get the instant change back:

```json
{
  "minecraft:visual/fog_color": {
    "argument": "my_pack:fog_colormap",
    "modifier": "override",
    "time_blend": false
  }
}
```

> [!NOTE]
> The fade length is set by the user in Polytone's own config, under `Attribute Smoothing`. Setting it to 0 turns the fade off everywhere. Attributes the game never interpolates, like booleans, are never faded.

### In Biome Modifiers

This is the **simpler** of the two: just a map of attribute id to value, exactly like the vanilla examples above. Here is a minimal one:

```json
{
  "attributes_modifiers": {
    "minecraft:visual/sky_color": 0
  }
}
```

Similar to dimension modifiers, biome modifiers can also optionally have a `post_process` group. The normal attributes would then be stored in the `base` field. This will allow you to have easy biome-varying parameters without needing to use colormaps or complex expressions, that will be able to override attributes defined in later groups like `Weather` or `Timelines` (i.e. sunset color).

### In Dimension Modifiers

These are a bit more complicated, but nothing crazy.

The one difference is that here you can target **more than one group** at once. Inside `attributes_modifiers` you can use these fields:

| Field | Targets |
|---|---|
| `base` | the base dimension group |
| `rain` | the rain weather group |
| `thunder` | the thunder weather group |
| `post_process` | a final group added by Polytone, applied after all others (removals don't make sense here) |

Here's an example:

```json
{
  "attributes_modifiers": {
    "base": {
      "minecraft:visual/sun_angle": 0
    },
    "rain": {
      "minecraft:visual/sun_angle": {
        "argument": "0.2 * g.time",
        "modifier": "ADD"
      }
    },
    "post_process": {
      "minecraft:visual/sky_color": -1
    }
  }
}
```

You can also omit the inner keys and just use the `same` syntax as Biome Modifiers. In that case the modifications will be applied to the `base` Group.

```json
{
  "attributes_modifiers": {
    "minecraft:visual/sky_color": -1
  }
}
```

## Sky and Fog Colormaps

The replacement for OptiFine's `sky0.png` / `fog0.png` and for the old `sky_colormap` / `fog_colormap` fields. Use a Biome Modifier that targets every biome in the dimension:

```json
{
  "targets": "#minecraft:is_overworld",
  "attributes_modifiers": {
    "minecraft:visual/sky_color": "my_pack:sky",
    "minecraft:visual/fog_color": "my_pack:fog"
  }
}
```

The biome group runs before the timeline and weather, so the sky still gets dark at night and during rain. Don't put these in a Dimension Modifier: in `base` the biomes override them, and in `post_process` the night stays as bright as the day.

## Timelines Modifications

The before-mentioned `Timelines` can be found and viewed in the `timeline` data folder. I won't paste one here since they can be very big and are not really relevant to what we are doing. Timeline modification has not yet been added, as one can also do this stuff through Polytone [Scripting Expressions](Scripting-Expressions) by adding a Layer to your desired attribute in the `post_process` group in `Dimension Modifiers`.

Timelines define many time-varying values like `visual/sunrise_sunset_color` or `visual/star_brightness`. If you tried to change these with no avail in the biome or dimension base group, you now know why: the Timeline group is applied later on! Use one of the post process groups.

> [!TIP]
> `post_process` layers make sure nothing overrides your value, but they also override the timeline: a day sky or fog color set there stays bright at night.
