# Block Properties Modifiers

Using a _Block Modifiers_ file, you can change many features of a specific block, such as:
* Sound
* Model Tint (Colormap)
* Render Offset
* Map Color
* Particle Emission
* Sound Emission

## Getting Started

The file goes in `assets/[namespace]/polytone/block_modifiers/[path].json`.

For example, to modify `supplementaries:ash_bricks`, create `assets/supplementaries/polytone/block_modifiers/ash_bricks.json`.

Here is an example (uses implicit targeting, json at `assets/minecraft/polytone/block_modifiers/dirt.json`):

```json
{
  "sound_type": "stone",
  "map_color": "gold",
  "colormap": "minecraft:foliage_color",
  "offset_type": "xyz"
}
```

## JSON Format

These are the valid top level keys you can use:

| Field | Description |
|---|---|
| `targets` | Explicit target list or tag. See [Targeting](#targeting). |
| `sound_type` | Block sound type. See [Block Sounds](#block-sounds). |
| `map_color` | Map color. See [Map Color](#map-color). |
| `colormap` | Model tint colormap. See [Colormaps](#colormaps). |
| `offset_type` | Render offset. See [Block Offset](#block-offset). |
| `particle_emitters` | Make the block emit particles. See [Particle Emission](#particle-emission). |
| `sound_emitters` | Make the block emit sounds. See [Sound Emission](#sound-emission). |
| `block_set_type` | Door/button/pressure plate sound set. See [Block Set Type](#block-set-type). |
| `render_type` | Model render layer (mainly Fabric). See [Render Type](#render-type). |
| `can_occlude` | Whether the block hides neighboring block faces. See [Can Occlude](#can-occlude). |
| `spawn_particles_on_break` | Toggle break particles. See [Existing Particles](#existing-particles). |
| `tinted_breaking_particles` | Toggle tint on break particles. See [Existing Particles](#existing-particles). |
| `disable_particles` | Stop the target from emitting existing particles. See [Existing Particles](#existing-particles). |
| `voxel_flags` | Named flags shader packs can read per block. See [Voxel Flags](#voxel-flags). |

Below we'll see in detail what each of them does and how to use them.

## Block Sounds

To alter the sound of a block to an existing Sound Type simply add the string `"sound_type": "[sound type name]"`.
The resulting file could look like this:

```json
{
   "sound_type": "sculk"
}
```

Here is a list of existing vanilla Sound Types:

<details>
  <summary><strong>VANILLA SOUND TYPES</strong></summary>

| Sound Type Name     |
| ------------------- |
| empty               |
| wood                |
| gravel              |
| grass               |
| lily_pad            |
| metal               |
| stone               |
| glass               |
| wool                |
| sand                |
| snow                |
| powder_snow         |
| ladder              |
| anvil               |
| slime_block         |
| honey_block         |
| wet_grass           |
| coral_block         |
| bamboo              |
| bamboo_sapling      |
| scaffolding         |
| sweet_berry_bush    |
| crop                |
| hard_crop           |
| vine                |
| nether_wart         |
| lantern             |
| stem                |
| nylium              |
| fungus              |
| roots               |
| shroomlight         |
| weeping_vines       |
| twisting_vines      |
| soul_sand           |
| soul_soil           |
| basalt              |
| wart_block          |
| netherrack          |
| nether_bricks       |
| nether_sprouts      |
| nether_ore          |
| bone_block          |
| netherite_block     |
| ancient_debris      |
| lodestone           |
| chain               |
| nether_gold_ore     |
| gilded_blackstone   |
| candle              |
| amethyst            |
| amethyst_cluster    |
| small_amethyst_bud  |
| medium_amethyst_bud |
| large_amethyst_bud  |
| tuff                |
| calcite             |
| dripstone_block     |
| pointed_dripstone   |
| copper              |
| cave_vines          |
| spore_blossom       |
| azalea              |
| flowering_azalea    |
| moss_carpet         |
| pink_petals         |
| moss                |
| big_dripleaf        |
| small_dripleaf      |
| rooted_dirt         |
| hanging_roots       |
| azalea_leaves       |
| sculk_sensor        |
| sculk_catalyst      |
| sculk               |
| sculk_vein          |
| sculk_shrieker      |
| glow_lichen         |
| deepslate           |
| deepslate_bricks    |
| deepslate_tiles     |
| polished_deepslate  |
| froglight           |
| frogspawn           |
| muddy_mangrove_roots|
| mud                 |
| mud_bricks          |
| packed_mud          |
| hanging_sign        |
| nether_wood_hanging_sign |
| bamboo_wood_hanging_sign |
| bamboo_wood         |
| nether_wood         |
| cherry_wood         |
| cherry_sapling      |
| cherry_leaves       |
| cherry_wood_hanging_sign |
| chiseled_bookshelf  |
| suspicious_sand     |
| suspicious_gravel   |
| decorated_pot       |
| decorated_pot_cracked|

</details>

You can also define your own Sound Types. To do so you'll have to consult the minecraft wiki for a list of existing Sound Events or use the `playsound` command auto suggestion feature.

> [!NOTE]
> To add NEW Sound Events (that is, you want to add a new `.ogg` file), refer to the
> [Custom Sound Events](Custom-Sound-Events) page.

Once you have chosen your Sound Events you can add them to the block by adding a `break_sound`, `place_sound`, `hit_sound`, `fall_sound` and `step_sound` field as follows.
You'll also be able to specify a `volume` and `pitch`, though these two are optional.

```json
{
   "sound_type": {
      "break_sound": "block.wet_grass.break",
      "place_sound": "entity.witch.death",
      "hit_sound": "minecraft:wet_grass.break",
      "step_sound": "block.bamboo.step",
      "fall_sound": "block.bamboo.step",
      "pitch": 1,
      "volume": 1
   }
}
```

If you are feeling lazy you can also input a name of a _Block_ and it will work in `Copy Mode` using the function `copy()`.
For example this will copy whatever sound the Brewing Stand has:

```json
{
   "sound_type": "copy(minecraft:brewing_stand)"
}
```

If you are feeling fancy and would like to not define a new Sound Type each time, you can also define that `sound_type` block in the `assets/[your namespace]/polytone/custom_sound_types/[name].json` folder.
The file you'll place there could be as follows:

```json
{
   "break_sound": "block.wet_grass.break",
   "place_sound": "entity.witch.death",
   "hit_sound": "minecraft:wet_grass.break",
   "fall_sound": "block.bamboo.step",
   "step_sound": "block.bamboo.step"
}
```

Then inside your _Block Property_ file you'll be able to reference it using `"[your namespace]:[name]"`, as follows:

```json
{
   "sound_type": "my_awesome_resource_pack:my_sound_event"
}
```

## Block Set Type

This feature is only relevant to Doors, Trapdoors, Pressure Plates and Buttons.

A BlockSetType is a category of sound events that vanilla assigns to each of the above mentioned blocks.
This includes sound events such as door open, button push and such.

By changing it we can thus modify those non-standard sounds that these specific blocks have.

> [!NOTE]
> This should work for modded blocks too, but whether it does is up to the mod itself.

There are two ways to modify a BlockSetType:

By reference:

```json
{
   "block_set_type": "minecraft:cherry"
}
```

In this case we are referencing the vanilla cherry wood BlockSetType. Other existing BlockSetTypes won't be listed but you can figure them out as they match the existing vanilla doors.
Using the By Reference method we can also reference our own Custom BlockSetTypes (explained below), using their Ids, similar to what is explained above for _SoundEvents_.

By inlining a BlockSetType definition:

```json
{
   "block_set_type": {
      "door_open": "minecraft:ambient.cave",
      "door_close": "minecraft:ambient.cave"
   }
}
```

The parameters this definition takes are:
`door_open`, `door_close`, `trapdoor_close`, `trapdoor_open`, `pressure_plate_click_off`, `pressure_plate_click_on`, `button_click_off`, `button_click_on`

In this case we are defining a new BlockSetType just for our block.

If you are feeling fancy and would like to not define a new BlockSetType each time, you can also define that `block_set_type` block in the `assets/[your namespace]/polytone/custom_block_sets/[name].json` folder.
The file you'll place there could be as follows:

```json
{
   "door_open": "minecraft:ambient.cave",
   "door_close": "minecraft:ambient.cave"
}
```

You can then reference it in one or more `block_modifiers` files as explained above by using its ID.

> [!NOTE]
> Polytone allows you to register Custom SoundEvents. Use *that* if you want to, say, modify the door
> open sound to a new sound. Refer to the [Custom Sound Events](Custom-Sound-Events) page for more info.

## Existing Particles

`tinted_breaking_particles` will make tint apply or not apply to break particles. In vanilla this is normally handled by giving a block a colormap that yields a white color on tint_index 0. This works for all blocks EXCEPT for grass_block which is hardcoded to NEVER have tint no matter the colormap.
Use this field to remove that restriction.
`spawn_particles_on_break` is self explanatory while `disable_particles` will block the target from emitting existing particles. For example torch flame for torches.

## Particle Emission

With this feature you can make a block spawn particles just like a torch would.
You'll be able to do so by adding the `particle_emitters` field as follows:

```json
{
  "particle_emitters": [
     {
       "particle": "minecraft:flame",
       "chance": "0.2",
       "x": "cos(g.time)+0.5",
       "z": "cos(g.time)+0.5",
       "y": "1",
       "dx": "0",
       "dy": "0.001 + r.rand()*0.001",
       "dz": "0",
       "state_predicate": {
          "predicate_type": "minecraft:always_true"
       }
     }
  ]
}
```

In this example we are creating a flame particle right above the target block in a circle pattern, rotating with time around its circumference.

Each emitter will have to contain all the fields listed above. These directly control the type of particle and its parameters at every tick.
The value of each parameter is a Block Expression. Refer to the [Scripting Expressions](Scripting-Expressions) page for more info.

Here is a table explaining in more detail what each of the parameters do. Most parameters are optional.

|Parameter | Description | Type|
|----|-----|----|
|`particle`|Id of the target Particle Type you want to spawn, or an object carrying that particle's own options. See [Particles With Options](#particles-with-options)|String or Object|
|`chance`| Chance that this particle will be spawned|Block Expression|
|`count`| How many particles to spawn | Block Expression |
|`x`|Particle x position, relative to spawn_location|Block Expression|
|`y`|Particle y position, relative to spawn_location|Block Expression|
|`z`|Particle z position, relative to spawn_location|Block Expression|
|`dx`|Particle x velocity|Block Expression|
|`dy`|Particle y velocity|Block Expression|
|`dz`|Particle z velocity|Block Expression|
|`red`|Particle red|Particle Expression. Only works on custom particles|
|`green`|Particle green|Particle Expression. Only works on custom particles|
|`blue`|Particle blue|Particle Expression. Only works on custom particles|
|`alpha`|Particle alpha|Particle Expression. Only works on custom particles|
|`roll`|Particle roll|Particle Expression. Only works on custom particles|
|`size`|Particle size|Particle Expression. Only works on custom particles|
|`custom`|Particle custom|Particle Expression. Only works on custom particles|
|`tick_source`| What spawns the particle | Can be `animate_tick` (default), `block_broken` or `block_cracking`|
|`state_predicate`| Additional _Rule Test_ object to filter the given blockstate. Check out [official MC wiki](https://minecraft.fandom.com/wiki/Custom_world_generation/rule_test) on Rule Tests|always true test|
|`biomes`|List of biomes ids or biome tags or just biome tag (Holder set) where these can spawn|String list|
|`spawn_location`| Where, on the block the particle will spawn| Can be `lower_corner`, `center`, `block_faces`. Default is `center`|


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

On Block Modifiers a block based particle written as a plain id falls back to the block the emitter sits on,
so `"particle": "minecraft:block"` on a diamond block spawns diamond break particles.

> [!NOTE]
> What each particle does with the last 3 parameters (`dx`, `dy`, `dz`) is up to their own classes and
> may not equal their velocity all the time. Some might just use one for a different purpose, like
> noteblock particles that use `dx` for the note color. Refer to the Minecraft Wiki for more info on this.

## Sound Emission

Sound emission works very similar to particle emission. Just like that one you will need to be in particle ticking range for it to trigger.
You can start by adding a `sound_emitters` field as in the following example:

```json
{
  "sound_emitters": [
    {
      "sound": "my_pack:my_custom_sound",
      "chance": "r.rand()*0.3",
      "pitch": "0.2+r.gaussian()*0.3"
    }
  ]
}
```

Here are all the parameters on an emitter.

|Parameter| Description| Type|
|---|----|----|
|`sound`| ID of the sound event to play| String|
|`chance`| Chance that this sound will be spawned|Block Expression|
|`x`|Sound x position|Block Expression|
|`y`|Sound y position|Block Expression|
|`z`|Sound z position|Block Expression|
|`pitch`|Sound Pitch|Block Expression|
|`volume`|Sound Volume|Block Expression|
|`distance_delay`|Whether this sound is delayed the further you are (like fireworks)|Boolean|
|`biomes`|List of biomes ids or biome tags or just biome tag (Holder set) where these can spawn|String list|
|`state_predicate`| Additional _Rule Test_ object to filter the given blockstate. Check out [official MC wiki](https://minecraft.fandom.com/wiki/Custom_world_generation/rule_test) on Rule Tests|always true test|

## Block Offset

Block Offset determines the position at which the block will be rendered in world. It is used by blocks such as tall grass and flowers to offset the position randomly depending on the position where it is.
Its accepted values are: `none`, `xz`, `xyz`

As an example to change `minecraft:sugar_cane` to have an offset on xz axis you would use:

```json
{
   "offset_type": "xz"
}
```

Additionally to the pre made values one can also add custom values, altering _how much_ the block is offset in each axis.

```json
{
   "offset_type": {
     "max_y": 0.5,
     "max_z": 0
   }
}
```

## Render Type

Render Types can be one of the following: `cutout`, `solid`, `translucent`. If you are looking at this you likely want to set it to `cutout` for blocks with non solid textures or overlays.

```json
{
   "render_type": "cutout"
}
```

> [!NOTE]
> This feature is (mainly) Fabric only, as Forge already has no need for it since you can change it
> very similarly inside your block model json files.

## Can Occlude

This is a simple `true` | `false` boolean that determines if the block can hide nearby block faces.

> [!CAUTION]
> Experimental. Might alter behavior of some blocks in single player. Use with care.

## Voxel Flags

A list of names that shader packs can check for each block, through Polytone's [voxel volume](Shaders#voxel-flags). Use them to tell your shaders what a block is: water, foliage, something shiny.

```json
{
   "targets": ["#minecraft:leaves"],
   "voxel_flags": ["foliage"]
}
```

Names can only use `a-z`, `0-9` and `_`. Several packs can put flags on the same block, they add up.

## Map Color

Not to be confused with _Colormaps_ or color.properties, adding the `map_color` property allows you to change the Map Color of a specific block.
To know the name of a Map Color simply refer to the table in the [Map Colors/Custom Colors](Custom-Colors#map-colors) section of this wiki and remove the `map.` prefix.

Here is an example where we change a block Map Color to use the `plant` map color:

```json
{
   "map_color": "plant"
}
```

## Colormaps

Colormaps allow you to define custom Tint for your block models.
To be active your block models would need the `"tintindex" = [tint]` line in their model file. They can use multiple Tint Indexes too!

Colormaps use a separate folder to be defined as they are a concept that works INDEPENDENT of blocks, as it can be used by fluids, particles and more.

To _Link_ a colormap to a block you will however need to add the `colormap` field to your Block Properties. For more info refer to the dedicated [Colormaps](Colormaps) page.

There are 4 ways you can do this. Link an existing colormap (recommended), inline a new colormap, implicit colormap and single color colormap.

### Linking an existing colormap

Here's an example, referencing one of the built-in colormaps:

```json
{
   "colormap": "minecraft:foliage_color"
}
```

That colormap used is one of the builtin ones (see [Colormaps](Colormaps)). You can instead replace it with your colormap resource location referencing the one you created in the `/colormaps` folder.

### Inline new colormap

Here's a random colormap with a random sampler. See [Colormaps](Colormaps) for more info.

```json
{
   "colormap": {
    "default_color": 1,
    "x_axis": "0.5+cos(o.x*0.2)",
    "y_axis": "o.temperature"
  }
}
```

### Implicit colormap

If you **just** wish to add a colormap to a block you can omit the `.json` configuration file entirely and simply place a colormap `.png` with the right name in `/block_modifiers`.
Refer to the [Colormaps](Colormaps) page for more.

For example if you just want to assign a simple colormap to the `supplementaries:checker_block` block, you would simply add a texture at `assets/supplementaries/polytone/block_modifiers/checker_block.png`

This will internally create a simple Block Property object containing a new simple Colormap using the vanilla temperature/humidity sampler and assign it to that specific block.

### Single color colormap

This one should not be used really. Just recolor your textures instead. The only real use case is if you want to save space on high res texture packs.
Color given is in decimal format.

```json
{
   "colormap": 77777
}
```

### Compound Colormaps

Finally if you happen to have a block with multiple tint indexes you can have multiple colormaps as a Compound Colormap as follows (refer to [Colormaps](Colormaps) for more detailed info):

```json
{
   "colormap": {
      "0": 77777,
      "1": "minecraft:grass_color"
   }
}
```

## Targeting

By default the file name is the target: `block_modifiers/dirt.json` targets `minecraft:dirt`. To
target something else (a list, a `#tag`, or a regex), add a `targets` field:

```json
{
   "targets": ["minecraft:stone", "minecraft:andesite"]
}
```

or a tag:

```json
{
   "targets": "#minecraft:leaves"
}
```

See **[Targeting](Shared-Concepts#targeting)** for the full rules.
