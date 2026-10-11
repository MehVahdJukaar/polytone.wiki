# Custom Particle Types

This feature allows you to create entirely NEW and unique particles or OVERRIDE existing ones.

These are client side, so only you will be able to see them.

> [!NOTE]
> On older versions, the only way to actually spawn them is through `block_properties_modifiers`'s
> [particle emitters](Block-Properties-Modifiers#particle-emission), so refer to that section.

## Getting Started

To start you'll have to create two identically named files:
- A particle texture list json (vanilla concept)
- A custom particle type json (Polytone concept)

### Particle Texture List

This step is only mandatory for new custom particles.

First place a particle list json in `assets/[your namespace]/particles/[particle name].json`.

The particle ID will be `[your namespace]:[particle name]`. You can choose any particle name, and put it under a custom namespace, or under the vanilla namespace, which would look like `minecraft:[particle name]`.

The json content is a list of sprites as follows. The sprites play in order like an animated texture; for particles with a texture that is not animated, simply list one texture. All texture files must be located in the particles texture folder. This is a vanilla concept, so refer to the official Minecraft wiki on the subject. Here is an example:

```json
{
  "textures": [
    "minecraft:spark_1",
    "minecraft:spark_2"
  ]
}
```

### Particle Type JSON

The second file will have to be placed in `assets/[your namespace]/polytone/custom_particles/[particle name].json`.

This means the particle ID is `[your namespace]:[particle name]`.
In case you want to override an existing particle, this ID will have to match _that_.
For custom particles it's good convention to use your own namespace.

> [!IMPORTANT]
> You must use the same particle ID as the one in the texture list above. Not doing so will throw an error.

Here is an example of what this file could look like:

```json
{
  "initializer": {
    "lifetime": "10",
    "alpha": "0.5",
    "size": "0",
    "dx": "r.rand()",
    "dy": "r.rand()",
    "dz": "r.rand()"
  },
  "ticker": {
    "dx": "0.05",
    "dy": "-0.5",
    "dz": "0.05",
    "size": "0.1 * (o.age / 10)",
  },
  "render_type": "translucent",
  "liquid_affinity": "non_liquids"
}
```

The following sections explain what you can add to this file to tweak how the particle behaves and looks.

## JSON Format

Once you have your _Custom Particle Type_ json file you can add many attributes to create the behavior of the particle. Additionally, you can copy the behavior of an existing vanilla particle. Here is the custom one.

There are three kinds of custom particle, picked by the `type` field: `custom` (this page), `semi_custom` (copies a vanilla particle, see below) and `gpu` (see [GPU Particles](GPU-Particles)). `type` is optional for the first two: without it, a file with `copy_from` is semi custom and anything else is custom.

|Parameter | Description | Default value |
|--|--|--|
|`type`| `custom`, `semi_custom` or `gpu` | `custom`, or `semi_custom` when `copy_from` is present |
|`render_type`| Particle render type. Can be `opaque`, `translucent`, `invisible` or `additive_translucent` | `opaque`|
|`model`| A 3d model drawn in place of the sprite. Either the id of a block/item model, or an entity model object. See [Particle models](#particle-models) | null |
|`offset`| Particle render offset. Either a world offset `[x, y, z]`, or `{"world": [x, y, z], "camera": 0.4}` where `camera` pulls the particle that many blocks toward the eye, so a glow inside a torch or against a wall draws over it without moving on screen |`"offset": [0, 0, 0]`|
|`rotation_mode`| The way this particle will rotate. Can be `look_at_xyz`, `look_at_y`, `look_at_x`, `look_at_z`, `look_at_xz`,`none`, `look_up`,`look_west`, `movement_aligned`, `look_at_player`, `look_at_player_y` or custom (explained below)|`look_at_xyz`|
|`light_level`| Particle block light emission, when combined with "lit" rendertype can set the brightness of a particle (0-15)|0|
|`colormap`| Defines the colormap set to a particle, must be a Polytone colormap, not OptiFine. Overrides color info defined above. Can also take a `{colormap, cache}` object to control how often it refreshes, see [Colormap caching](#colormap-caching) below.| null |
|`random_sprite`| When true the particle will pick a random sprite from its sprite set instead of cycling through them as it ages |
|`has_physics`|Boolean value. Wether particle has physics or not. **If true particle will despawn when not moving**| `true` |
|`limit`| Integer value. Particle group limit, how many particles the game can spawn at most. In vanilla, just spore blossom has this, set to 1000 | none |
|`tick_interval`| Integer value. Every how many ticks the particle tick logic should run. Advanced one, leave alone | 1 |
|`kill_on_contact`|Boolean value. Wether particle will despawn when colliding with anything. Collision will only occur when it has physics| `false` |
|`kill_when_still`|Boolean value. Wether particle will despawn when not moving. Will only occur when it has physics| `true` |
|`kill_when_not_in_view` |Boolean value. Wether particle will despawn when not in view| `true` |
|`liquid_affinity`| Where this particle can exist in liquids or not. Can be `non_liquids`, `liquids` or `any`|`any`|
|`initializer`| Particle initial parameters. See below for explanation | null |
|`ticker`| Particle ticker. How the particle parameters change with time| null |
|`sound_emitters`| A list of Particle Sound Emitters to run each tick | empty |
|`tick_rate`| After how many ticks the tick logic runs. Generally just used for optimization purposes | 1 |
|`exclusion_radius`| Radius in which this particle won't spawn if another particle of the same type is aleady present | 0 |
|`force_spawn`| makes this particle ignore the player proximity check when spawning| false |
|`particle_emitters`| A list of Particle Particle Emitters to run each tick | empty|

### Colormap caching

By default a particle re-samples its `colormap` **every tick**, so a colormap that depends on time (`day_time`, `season`, ...), light, or position stays up to date as the particle lives and moves. This is the most expensive option, so for colormaps that don't need it you can opt into caching to save work.

To do so, give `colormap` an object with a `cache` field instead of a bare colormap:

```json
{
  "colormap": {
    "colormap": "mymod:my_colormap",
    "cache": "per_position"
  }
}
```

The `colormap` field takes anything the plain `colormap` entry accepts (a reference, an inline colormap, a color, or an expression). The `cache` field can be:

| `cache` value | Behavior |
|--|--|
| `none` | No caching, re-sample every tick. **Default** (also what a bare `colormap` uses). Needed for colormaps driven by time, weather, light or the player. Most expensive. |
| `per_position` | Re-sample only when the particle moves into a new block (or that block / its light changes). Good for position-, biome- or state-based colormaps. |
| `on_spawn` | Sample once at spawn and freeze for the particle's whole life. Cheapest; use when the color never needs to change. |

Writing `"colormap": "mymod:my_colormap"` is exactly the same as `{"colormap": "mymod:my_colormap", "cache": "none"}`.

### Particle models

`model` swaps the falt sprite for a 3d model. The particle still needs its sprite list, and `size`, `rotation_mode`, `roll`, colors and `render_type` all keep working.

A plain id is a normal block/item model json (`assets/[namespace]/models/...`):

```json
{
  "model": "mypack:particle/leaf"
}
```

An object is an entity model, the cube and bone kind that mobs use:

```json
{
  "render_type": "cutout",
  "rotation_mode": "movement_aligned",
  "model": {
    "geometry": "mypack:moth",
    "texture": "mypack:textures/particle/moth.png",
    "animation": {
      "left_wing": { "rotation": [0, 0, "sin(o.age * 0.9) * 50"] },
      "right_wing": { "rotation": [0, 0, "-sin(o.age * 0.9) * 50"] },
      "body": { "offset": [0, "cos(o.age * 0.2)", 0], "scale": "1 + o.custom" }
    }
  }
}
```

|Parameter | Description |
|--|--|
|`geometry`| The model shape. Either the id of a file in `assets/[namespace]/polytone/custom_models/`, or the same definition written inline. The format is the one described in [Worn Models](Item-Modifiers#worn-models), without the humanoid bone requirement |
|`texture`| Full path of the texture to wrap the model with. It is a standalone texture, not part of the particle atlas |
|`animation`| Optional. Maps a bone name to the expressions that move it |

The model origin sits on the particle position with y pointing up, and 16 model pixels are `size` blocks wide.

Each entry in `animation` targets one bone. A plain name finds the bone at any depth, and a dotted path (`body.left_wing`) walks down from the top. All of its fields are optional _Particle Expressions_ (or plain numbers):

|Parameter | Description |
|--|--|
|`rotation`| `[x, y, z]` in degrees, added to the rotation the bone has in the geometry. To only move some axis write them by name, like `{"z": "sin(o.age) * 50"}` |
|`offset`| `[x, y, z]` in model pixels, added to the bone position. Also accepts the `{"y": ...}` form |
|`scale`| Multiplies the bone size |
|`visible`| The bone and its children are hidden when this is 0 or less |

Animations run once per tick and are smoothed in between, like the rest of the particle parameters.

If you instead wish to _Copy_ an existing particle behavior (with different sprites of course), you can use this simpler syntax here, just specify a particle ID. In this example we are adding a particle that behaves like `minecraft:flame`. Please note that particles with copied behaviour cannot be modified by most other parameters.

```json
{
  "copy_from": "minecraft:flame"
}
```

If you want to use the 'custom' rotation mode here is its syntax. All params are optional. (1.21+). This will set the rotation of the quad to the 3 specific angles you specify.

```json
{
  "rotation_mode": {
    "x_rot": "0.2",
    "y_rot": "o.age *2"
  }
}
```
Alternatively you can specify a forward fector that the particle will align to, while also facing the camera on the remaining degree of freedom like this (1.21.11+)
```json
{
  "rotation_mode": {
    "x_forward": "1.5",
    "z_forward": "o.age * 2"
  }
}
```

Information below will now only be relevant to the _Full Custom_ type

## Initializer

This object is a set of _Block Expressions_ (refer to the [Scripting Expressions](Scripting-Expressions) section) that determine how the particle's initial parameters will be set up. Here's a list of all of them with their function. All parameters are optional.

|Parameter | Description | Default value |
|----|----|----|
|`size`|Particle visual size (Size 1 = 2 Blocks)| random number from 0.1 to 2 (vanilla logic) |
|`hitbox_size`|Particle hitbox size. Used when particle has physics| "0.1" |
|`lifetime`|Particle max age in ticks| Random number between 4 and 40 (vanilla logic)|
|`red`|Particle red channel (from 0 to 1)| "1" |
|`green`|Particle green channel (from 0 to 1)| "1" |
|`blue`|Particle blue channel (from 0 to 1)| "1" |
|`alpha`|Particle alpha channel (from 0 to 1)| "1" |
|`roll`|Particle z axis rotation| "0" |
|`friction`|Particle friction or drag| "0.98" |
|`custom`| A variable that you can fill with whatever you want| 0|
|`customs`| An object of _named_ variables, when one is not enough. See [Named variables](#named-variables) | empty |

> [!NOTE]
> Things like `x`, `y`, `z`, `dx`, `dy`, `dz` will be determined by the _Particle Emitter_ logic.

Here is an example:

```json
{
  "initializer":{
    "lifetime": "10+r.rand()*10",
    "size": "1+sin((g.time%300)/300*PI)",
    "red": "0.3",
    "has_physics": false
  }
}
```

## Ticker

Similar to the initializer, this block contains expressions that run every tick and reassign values to the particle parameters.
All parameters are optional and, when missing, won't be applied.
All parameters are of type _Particle Expression_. See the [Scripting Expressions](Scripting-Expressions) section for more.

|Parameter| Description|
|----|----|
|`x` |Force sets particle x position|
|`y` |Force sets particle y position|
|`z` |Force sets particle z position|
|`dx` |Particle x movement|
|`dy` |Particle y movement|
|`dz` |Particle z movement|
|`size`|Particle size|
|`red`|Particle red channel (from 0 to 1)|
|`green`|Particle green channel (from 0 to 1)|
|`blue`|Particle blue channel (from 0 to 1)|
|`alpha`|Particle alpha channel (from 0 to 1)|
|`roll`|Particle z axis rotation|
|`remove_condition`|Kills this particle when this expression is not 0|
|`custom`| A variable that you can fill with whatever you want| 0|
|`customs`| An object of _named_ variables. See [Named variables](#named-variables)|

### Named variables

`custom` is a single number the particle carries around. When one is not enough, declare as many as
you like under `customs`, giving each a name:

```json
{
  "initializer": {
    "customs": {
      "phase": "random.rand()*2*PI",
      "wobble": "0.2+random.rand()*0.3"
    }
  },
  "ticker": {
    "dx": "sin(o.age()*0.1 + o.custom('phase')) * o.custom('wobble')",
    "customs": {
      "wobble": "o.custom('wobble') * 0.99"
    }
  }
}
```

A variable declared as `phase` is read back with `o.custom("phase")`, and written with
`o.custom("phase", value)` if you prefer setting it inline over declaring it under `customs`. Names
are case insensitive, so `Phase` and `phase` are the same variable, and ones that were never
assigned read as `0`.

> [!NOTE]
> Named variables are only available in the scripting syntax, not in the older uppercase-variable
> one, which has no way to declare new names. `CUSTOM` there still refers to the single unnamed
> variable.

`customs` works in the initializer (set once at spawn), in the ticker (reassigned every tick) and on
particle emitters (seeding the value of the particle being spawned). The plain `custom` field keeps
working exactly as before and is unrelated to any named variable.

In this example we'll make a particle that accelerates on the x axis and loses red color as time goes on while also rotating on z axis.

```json
{
  "ticker":{
    "dx": "o.xd*1.01",
    "red": "max(0,o.red-0.01)",
    "roll": "(g.time%50)/50*2*PI"
  }
}
```

## Particle Emission

With this feature you can make a particle spawn other particles, just like an explosion emitter particle would.
This feature is **very** similar to Block Modifiers' Particle Emitters, so refer to that section first.
The main difference is that these use _Particle Expressions_ instead of _Block Expressions_ (refer to the [Scripting Expressions](Scripting-Expressions) page).

You'll be able to do so by adding the `particle_emitters` field as follows:

```json
{
  "particle_emitters": [
     {
       "particle": "minecraft:flame",
       "chance": "0.2",
       "x": "cos(o.age)+0.5",
       "z": "cos(o.age)+0.5",
       "y": "1",
       "dy": "o.xd"
     }
  ]
}
```

In this example we are creating a flame particle on the current particle in a circle pattern, rotating and giving it the same Y velocity as the spawner particle.

The value of each parameter is a Particle Expression. Refer to the [Scripting Expressions](Scripting-Expressions) section for more info.

Here is a table explaining in more detail what each of the parameters do. Most parameters are optional.

|Parameter | Description | Type|
|----|-----|----|
|`particle`|Id of the target Particle Type you want to spawn, or an object carrying that particle's own options. See [Particles With Options](#particles-with-options)|String or Object|
|`chance`| Chance that this particle will be spawned|Particle Expression|
|`x`|Particle x position, relative to spawn_location|Particle Expression|
|`y`|Particle y position, relative to spawn_location|Particle Expression|
|`z`|Particle z position, relative to spawn_location|Particle Expression|
|`dx`|Particle x velocity|Particle Expression|
|`dy`|Particle y velocity|Particle Expression|
|`dz`|Particle z velocity|Particle Expression|
|`red`|Particle red|Particle Expression. Only works on custom particles|
|`green`|Particle green|Particle Expression. Only works on custom particles|
|`blue`|Particle blue|Particle Expression. Only works on custom particles|
|`alpha`|Particle alpha|Particle Expression. Only works on custom particles|
|`roll`|Particle roll|Particle Expression. Only works on custom particles|
|`size`|Particle size|Particle Expression. Only works on custom particles|
|`custom`|Particle custom|Particle Expression. Only works on custom particles|
|`customs`|Named variables to seed on the spawned particle. See [Named variables](#named-variables)|Object of Particle Expressions. Only works on custom particles|
|`state_predicate`| Additional _Rule Test_ object to filter the blockstate where the particle is. Can be expensive if overused. Check out the official Minecraft wiki. | Rule Test|
|`biomes`|List of biome ids or biome tags, or just a biome tag (Holder set) where these can spawn|String list|


### Particles With Options

Some particles need more than an id: `block`, `falling_dust`, `block_marker`, `dust_pillar` and `item` need a
block, `dust` needs a color and a scale, `sculk_charge` a roll, `shriek` a delay, and so on. Write `particle`
as an object to give them one, using the same format Minecraft itself uses:

```json
{
  "particle": {
    "type": "minecraft:block",
    "block_state": "minecraft:diamond_block"
  }
}
```

`block_state` takes a plain block id or a full block state object. Any particle type with its own options works
here, modded ones included. Refer to the Minecraft Wiki for what fields each one takes.

> [!NOTE]
> What each particle does with the last three parameters (`dx`, `dy`, `dz`) is up to its own class, and
> they may not equal its velocity all the time. Some might use one for a different purpose, like noteblock
> particles using `dx` for the note color. Refer to the Minecraft Wiki for more info on this.

## Sound Emission

These too are very similar to their Block Modifiers counterpart with only difference being the type of Expression type used (Particle Expressions instead of Block Expressions)

Sound emission works very similar to particle emission. Just like that one you will need to be in particle ticking range for it to trigger.
You can start by adding a `sound_emitters` field as in the following example:

```json
{
  "sound_emitters": [
    {
      "sound": "my_pack:my_custom_sound",
      "chance": "r.rand()*0.3",
      "pitch": "0.2+r.gaussian()*0.3",
      "volume": "sqrt(square(o.xd)+square(o.yd)+square(o.zd))"
    }
  ]
}
```

Here we create a sound that changes its volume depending on the particle speed

Here are all the parameters on an emitter.

|Parameter| Description| Type|
|---|----|----|
|`sound`| ID of the sound event to play| String|
|`chance`| Chance that this sound will be spawned|Particle Expression|
|`x`|Sound x position|Particle Expression|
|`y`|Sound y position|Particle Expression|
|`z`|Sound z position|Particle Expression|
|`pitch`|Sound Pitch|Particle Expression|
|`volume`|Sound Volume|Particle Expression|
|`distance_delay`|Wether this sound is delayed the further you are (like fireworks)|Boolean|
|`biomes`|List of biomes ids or biome tags or just biome tag (Holder set) where these can spawn|String list|
