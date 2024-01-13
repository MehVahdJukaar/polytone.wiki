Using _Custom Block Properties_ you will be able to change many features of a specific block such as:
* Block Sound
* Block Offset
* Block Map Color
* Block Colormap

Doing so is very simple!

First you'll need to create a `.json` file in your resource pack folder in `assets/[block namespace]/polytone/block_properties/[block name].json` (recommended) or in `assets/[your pack namespace]/polytone/block_properties/[block namespace]/[block name].json`.
Say for example the block you want to edit is `create:deployer`, then the file will be `assets/create/polytone/block_properties/deployer.json`

Note that vanilla blocks dont _need _the `/minecraft` folder

Here's how one of this files could look like:
```json
{
  "sound_type": "stone",
  "map_color": "gold",
  "colormap": "minecraft:foliage_color",
  "offset_type": "xyz"
}
```

Below we'll see what you can put in it to change each of those features.

## Block Sounds

To alter the sound of a block to an existing Sound Type simply add the string `"sound_type": "[sound type name]"`.
The resoulting file could look like this:
```json
{
   "sound_type": "sculk"
}
```

Here is a list of existing vanilla Sound Types:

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

You can also define your own Sound Types. To do so you'll have to consult the minecraft wiki for a list of existing Sound Events or use the `playsound` command auto suggestion feature.

Note that Polytone cannot (properly) register SoundEvents as those are not a client side concept. To do so, if you need to, you'll have to use a mod like _KubeJs_ or use the highly experimental Polytone [Custom Sound Events](https://github.com/MehVahdJukaar/polytone/wiki/Custom-Sound-Events) feature. Once you have registered one you can reference it in your SoundType file.

Once you have choosen your Sound Events you can add them to the block by adding a `break_sound`, `place_sound`, `hit_sound`, `fall_sound` and `step_sound` field as follows. 
You'll also be able to specify a `volume` and `pitch`, thought these two are optional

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

If you are feeling lazy you can also input a name of a _Block_ and it will work in `Copy Mode` using the function `copy()` For example this will copy whatever sound the Brewing Stand has:
```json
{
   "sound_type": "copy(minecraft:brewing_stand)"
}
```

If you are feeling fancy and would like to not define a new sound event each time, you can also define that `sound_type` block in the `assets/[your pack name]/polytone/sound_types/[your sound type name].json` folder.
The file you'll place there could be as follows:

```json
{
   "break_sound": "block.wet_grass.break",
   "place_sound": "entity.witch.death",
   "hit_sound": "minecraft:wet_grass.break",
   "fall_sound": "block.bamboo.step"
   "step_sound": "block.bamboo.step"
}
```

Then inside your _Custom Block Property_ file you'll be able to reference it using `"[your pack name]:[your sound type name]"`, as follows:

```json
{
   "sound_type": "my_awesome_resource_pack:my_sound_event"
}
```

## Block Offset

Block Offset determines the position at which the block will be rendered in world. It is used by blocks such as tall grass and flower to offset the position randomly depending on the position where it is.
Its accepted values are: `none`, `xz`, `xyz`

As an example to change `minecraft:sugar_cane` to have an offset on xz axis you would use
```json
{
   "offset_type": "xz"
}
```

## Map Color

Not to be confused with _Colormaps_ or color.properties, adding the `map_color` property allows to change the Map Color of a specific block.
To know the name of a Map Color simply refer to the table in the "Custom Colors" section of this wiki and remove the `map.` prefix.

Here is an example where we change a block Map Color to use the `plant` map color:

```json
{
   "map_color": "plant"
}
```

## Colormaps

Colormaps allow you to define custom Tint for your block models.
To be active your block models would need the `"tintindex" = [tint]` line in their model file. They can use multiple Tint Indexes too!

To function, Colormaps need a `.png` and/or a `.json` file in `/colormaps` or `/block_properties` as explained as follows.

### Png Texture

A Colormap `.png` needs to be added for each tint index you intend to use (texture can be any size). These will be placed right next the Colormap .json at the following path: `assets/[your pack namespace]/polytone/colormaps/[your colormap name]_[tint index].png`.

If you are only using 1 tint index you can omit the tint index information.


### Json Configuration

Json configuration file is used to precisely define the sampler behavior of the colormap.
You can omit it to have the vanilla biome `temperature/humidity` sampler used in grass color

Must be placed in the same folder as the `.png` file, so in: `assets/[your pack namespace]/polytone/colormaps/[your colormap name].json`


Inside your colormap json file you'll be able to define a map of `Tint Index` to `Sampler`.
Each `Sampler` is responsible to sample your Colormap .png texture and needs to have the following attributs:


* `default_color` (otional): the default color that blocks will have. Mainly relevant when said blocks will have an item form. If blank it will pick the center color.
* `x_axis`: a math expression that determines the colormap texture x coordinate. Output has to be from 0 to 1 (will be clamped if not)
* `y_axis`: a math expression that determines the colormap texture y coordinate. Output has to be from 0 to 1 (will be clamped if not)
* `triangular` (optional): Determines if only lower half of the colormap will be used (like vanilla grass color). By default is off so the entire texture will be used.

Note that math expressions can use the following special functions and variables
For more info about Math Expressions Scripting visit its respective [Page](https://github.com/MehVahdJukaar/polytone/wiki/Scripting).

| Special Function/Variable Name     | Description             |
| ------------------- |----------------------------------------|
| state_prop(int)     | Takes as argument the index of a BlockStateProperty of the block and spits out its value index |
| rand()              | Spits ot a random number from 0 to 1 |
| POS_X | X position of the block |
| POS_Y | Y position of the block |
| POS_Z | Z position of the block |
| TEMPERATURE| Temperature value of the Biome at the current Position |
| DOWNFALL | Humidify value of the Biome at the current Positon |

Here's an example Colormap .json for Tint Index 0 and 1. Note that you can use -1 to apply the colormap to all Tint Inexes.

```json
{
  "0" : {
    "default_color": 23433,
    "x_axis": "0.5+cos(POS_X*0.2)*0.5",
    "y_axis": "0.5+sin(POS_Z*0.1)*0.5 + TEMPERATURE"
  }
  "1": {
     "x_axis": "TEMPERATURE",
     "y_axis": "1-HUMIDIFY",
     "triangular": true
  }
}
```

Once you have added your Colormap file the only thing you need to do is reference it in all your Custom Block Property json files like so:

```json
{
   "colormap": "[your pack namespace]:[your colormap name]"
}
```

If this is too much and you just want a simple colormap with vanilla sampler you can place your texture file(s) directly in `./block_properties` with the name of any block of your choosing and it will be assigned to that block.
For example to give a custom Colormap to `minecraft:sugar_cane` you'll just have to place (one or more depending on tint index) file at the location `assets/[your pack name]/polytone/block_properties/minecraft/sugar_cane_[tint index].png`. (Once again you can omit `/minecraft` or `_[tint index]` if you so choose.)

Alternatively you can also define the colormap information inline directly in the Block Property json file, just like you did previously with Sound Types.
For redundancy here's how you can do it. This map definition will behave exactly like the vanilla GrassColor Colormap for grass block, only applying to the `"snowy"=false` state.
Note that when done this way the Colormap .png must be placed in the `./block_properties/[my property].json` folder, following same convention as before.

```json
{
   "colormap": {
      "-1": {
         "x_axis": "TEMPERATURE",
         "y_axis": "DOWNFALL",
         "default_color": 4764952
      }
   }
}
```

Below follows a list of all the already defined colormaps you can use incase you dont want to define your own. Note that `biome_sample` is the only that requires a texturefile as the others will just use the vanilla textures which you can override normally with your reource pack.


| Default Colormaps | Description             |
| ----------------|----------------------------------------|
| grass_color | Vanilla grass biome color resolver |
| foliage_color| Vanilla foliage biome color resolver|
| water_color| Vanilla biome water color resolver|
| biome_sample| Samples with same logic as `grass_color` but its NOT triangular and requires a custom texture file|
| triangular_biome_sample| Samples with same logic as `grass_color` and requires a custom texture file|

If you want to have something simple like a single color colormap, just set the samplers to 0 and give it a single pixel texture as colormap.
At that point however you should consider using for your model a different colored texture instead
