# Environment Attributes

> [!NOTE]
> This feature is 1.21.11+.

Environment attributes are a powerful Vanilla Minecraft concept added in 1.21.11. They let you customize many of the game's parameters (each one called an `EnvironmentAttribute`) through a standardized, unified and modular system that automatically supports both spatial and temporal lerp of its attributes.

Polytone makes use of this system to allow arbitrary client-sided customization of the game's `EnvironmentAttribute`s through designated fields in `BiomeModifiers` and `DimensionModifiers`.

This system is intricate, but understanding it will unlock a lot of customization options for your resource pack. Some examples of what it can customize:

- fog
- sun angle
- cloud height
- sunset color
- much much more

The strength of the system is its **modularity**: different effects stack one on top of the other and blend automatically. As a concrete example, imagine the _base_ sky color is set by the **biome**, then made _bluer_ by your **dimension**, then _darker_ when it **rains**:

```mermaid
flowchart LR
    A["<b>Biome</b><br/>sets base sky color"] --> B["<b>Dimension</b><br/>shifts it bluer"] --> C["<b>Rain</b><br/>darkens it"] --> D(["final sky color"])
```

> [!NOTE]
> There is a dedicated page on the official [Minecraft Wiki](https://minecraft.wiki/w/Environment_attribute). This page will often relay you there: the info here is not exhaustive, it is more explanatory in nature.

## Example, TLDR

Given this page is very information dense, and to show that this isn't rocket science, here's a quick example of how a Biome Modifier's `attributes_modifiers` field might look:

```json
"attributes_modifiers": {
    "minecraft:visual/water_fog_color": "#332211",
    "minecraft:visual/water_fog_end_distance": "REMOVE",
    "minecraft:visual/cloud_height": {
      "argument": 2.0,
      "modifier": "multiply"
    },
    "minecraft:visual/sky_color": "my_pack:swamp_sky_color",
    "minecraft:visual/sun_angle": "rand() + 0.1"
}
```

This modifier will target a particular biome and do the following:

- set its water fog color to a specific value
- remove the `water_fog_end_distance` attribute modification that it was otherwise applying (i.e. Swamps)
- multiply the cloud height level by 2
- assign the value gotten from our own colormap `my_pack:swamp_sky_color` to the `sky_color` at that position (see [Colormaps](Colormaps))
- set `sun_angle` to a random value using a [Math Expression](Math-Expressions)
- all modifications are applied to the `base` layer, as a Layer has not been specified. More on this below

## Environment Attribute Types

As mentioned previously, the core idea of the system is to allow customization of various ingame attributes. These are called `EnvironmentAttribute`s.

Each attribute can represent a parameter the game uses, and can be purely visual, like `visual/moon_angle`, or have a gameplay function, like `gameplay/water_evaporates`.

While Polytone technically allows editing both, given the modification is client side (as opposed to what one can do by editing the `Biome` or `Dimension` .json definitions directly), it only makes sense to alter the client side ones.

Each attribute also has an `AttributeType`. This is merely the data type of the attribute, for instance `boolean`, `rgb_color`, `background_music`...

For a complete list of each Environment Attribute please consult the [Official Wiki](https://minecraft.wiki/w/Environment_attribute) page linked above.

## Layers

This is the core concept to understand.

Each attribute is not simply set with a static value: the system is built to allow an arbitrary amount of `Layers` per each `EnvironmentAttribute`.

Each layer can do one of 2 things:

- **Set** the value of the `EnvironmentAttribute`
- **Modify** the previously assigned value of the `EnvironmentAttribute`

In its most simple form you can think of a layer as an arithmetic operation on the attribute value.

Let's make this clear with a fictitious example where, for simplicity, we'll take the attribute `visual/cloud_height` that we'll call `X` for brevity.

- Layer 1: `X = 130`
- Layer 2: `X = X + 20`
- Layer 3: `X = X * 2`

In this example the final value of `X` will thus be `(130 + 20) * 2 = 300`.

```mermaid
flowchart LR
    L1["<b>Layer 1</b><br/>X = 130<br/><i>set</i>"] --> L2["<b>Layer 2</b><br/>X = X + 20<br/><i>= 150</i>"] --> L3["<b>Layer 3</b><br/>X = X × 2<br/><i>= 300</i>"]
```

### Layers Modularity

You might be wondering _what are layers for?_, since we could have achieved the same result with 1 layer `X = 300`. Well, here's where the system shines: each layer can be applied _conditionally_. For instance, we could have layer 2 be on only when in a _Taiga_ biome, and layer 3 be on when it rains.

### Vanilla Layer Ordering

Since we'll move to modifying vanilla layers soon, we first need to understand what these look like. In particular, given the application order of the layers matters, it's important to understand it.

The game layers are many but can be simplified into the following _groups_, listed in application order. Note each group can contain between 0 or 1 layer for each `EnvironmentAttribute`.

| Name                     | Can Be Changed By        | Content                          |
|--------------------------|--------------------------|----------------------------------|
| DIMENSION LAYER GROUP    | Dimension Modifiers      | Base dimension attributes        |
| BIOME LAYER GROUP        | Biome Modifiers          | Biome-changing attributes        |
| DIMENSION TIMELINE GROUP | None                     | Dimension timeline data          |
| WEATHER GROUP            | Dimension Modifiers      | Weather attributes. Can either be `rain` or `thunder` |
| BIOME POST PROCESS GROUP     | Biome Modifiers      | Empty (added by Polytone)        |
| DIMENSION POST PROCESS GROUP | Dimension Modifiers  | Empty (added by Polytone)        |

The same groups as a pipeline, applied top to bottom (each box holds at most one layer per
attribute), colored by which modifier can change it:

```mermaid
flowchart TB
    D["<b>Dimension Layer Group</b><br/><i>Dimension Modifiers</i>"]:::dim
    B["<b>Biome Layer Group</b><br/><i>Biome Modifiers</i>"]:::biome
    T["<b>Dimension Timeline Group</b><br/><i>not editable</i>"]:::none
    W["<b>Weather Group</b> (rain / thunder)<br/><i>Dimension Modifiers</i>"]:::dim
    BP["<b>Biome Post Process</b><br/><i>Biome Modifiers</i>"]:::biome
    DP["<b>Dimension Post Process</b><br/><i>Dimension Modifiers</i>"]:::dim
    D --> B --> T --> W --> BP --> DP --> R(["final attribute value"])
    classDef dim fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a;
    classDef biome fill:#dcfce7,stroke:#22c55e,color:#14532d;
    classDef none fill:#f3f4f6,stroke:#9ca3af,color:#374151;
```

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

This one is special, and here we need to open a parenthesis. Timelines are basically like an animation, a set of keyframes. These are defined inside a `dimension_type` json. It's not important to know how they work, since Polytone does NOT allow editing them (yet), as we have other ways to achieve similar things like Expressions. The only thing we should know is that each timeline can control various attributes, for instance the `sun_angle` or `sunset_color`, following intricate time-driven patterns.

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

As mentioned previously, these attribute layers are normally defined in 3 places: `biome` .json, `dimension_type` .json, and hardcoded in the game code.

As such, if you want to see exactly what is being modified by those (for instance if you want to override or remove a layer) you can consult those 2 json files. As for the code ones, a brief non-exhaustive list is provided below.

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
<summary>Allowed Operation values for modifier field</summary>

- `override`
- `alpha_blend`
- `add`
- `subtract`
- `multiply`
- `blend_to_gray`
- `minimum`
- `maximum`
- `and`
- `nand`
- `or`
- `nor`
- `xor`
- `xnor`

</details>

### Polytone Syntax

For the most part the syntax will be VERY similar to the one explained above that's visible in vanilla files, with the following 3 additions:

- An Attribute Layer can have the value of `REMOVE`. If it does, Polytone will remove the attribute layer that could be present.
- Layers that modify an `EnvironmentAttribute` of the `AttributeType` of `float`, `rgb_color` or `argb_color` will be able to use not only a number but also a [Math Expression](Math-Expressions) as `argument`, allowing for very rich and contextual customization options.
- Layers that modify an `EnvironmentAttribute` of the `AttributeType` of `rgb_color` or `argb_color` can use a [Colormap](Colormaps) as their `argument` or value.

Example:

```json
{
  "minecraft:visual/sun_angle": {
    "argument": "0.2 * RAIN",
    "modifier": "override"
  },
  "minecraft:visual/cloud_height": "0.2 * RAIN",
  "minecraft:visual/fog_color": "my_pack:fog_colormap",
  "minecraft:visual/sky_color": {
    "argument": "my_pack:sky_colormap",
    "modifier": "ADD"
  }
}
```

Note here that since we used the `override` modifier type, the first 2 attribute values are essentially equal.

You might have also noticed that expressions can do everything those `modifier` operations do, but as a single line. For instance addition. To gain access to the previous value of the attribute you can use the variable `THIS`. I.e. `THIS + 3` would be equivalent to an `ADD` modifier operation with argument `3`.

> [!NOTE]
> WIP: `THIS` is not implemented yet.

### In Biome Modifiers

This is the simplest of the two. The field content will be a simple map of attribute key to its values, _just like_ the vanilla examples shown above. We have already covered all there is to know here. An example could very well be the example from right above, inside the `attributes_modifiers` field, but here's one anyway:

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

The main difference is that here we can target `more than 1 Group` at the same time. Inside `attributes_modifiers` we'll then find the fields:

- `base`: targeting the base dimension Group
- `rain`: targeting the rain weather Group
- `thunder`: targeting the thunder weather Group
- `post_process`: a final Group added by Polytone that will be applied after all the others. Here removals don't make sense.

Here's an example:

```json
{
  "attributes_modifiers": {
    "base": {
      "minecraft:visual/sun_angle": 0
    },
    "rain": {
      "minecraft:visual/sun_angle": {
        "argument": "0.2 * TIME",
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

## Timelines Modifications

The before-mentioned `Timelines` can be found and viewed in the `timeline` data folder. I won't paste one here since they can be very big and are not really relevant to what we are doing. Timeline modification has not yet been added, as one can also do this stuff through Polytone Math Expressions by adding a Layer to your desired attribute in the `post_process` group in `Dimension Modifiers`.

Timelines define many time-varying values like `visual/sunrise_sunset_color` or `visual/star_brightness`. If you tried to change these with no avail in the biome or dimension base group, you now know why: the Timeline group is applied later on! Use one of the post process groups.

> [!TIP]
> Generally, if you want to just edit single values, you are better off adding stuff in the `post_process` layers. This will make sure that no other modification happens after yours, possibly overriding them.
