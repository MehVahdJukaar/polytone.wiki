# Custom Colors

Custom Colors lets you change some of Minecraft's hardcoded color values with a simple text file in your resource pack.

These colors are defined in a `colors.json` (preferred) or `color.properties` file. The file goes in `assets/[your namespace]/polytone/colors.json` or `assets/[your namespace]/polytone/color.properties`.

Inside the file you list color names and their **HEX** color value. The final file could look something like this:

```properties
map.grass = 62803d
map.sand = fcefc1
map.cloth = eaeded
dye.white = 0
dye.white.firework = 04343
```

## Integer vs Hex

Every color here can be given either as a plain integer (decimal color) or as a hex string.

## Properties vs JSON

As you might have noticed, `.properties` and `.json` are the two supported schemas. The properties file is there for legacy reasons: it's familiar to resource pack creators, and its simplicity suits a string-to-color mapping system like this one well.

That said, prefer the JSON format when you can, as it's more powerful and cleaner. Some features, specifically anything that has IDs, only work with the `.json` schema.

Here's an example of two files in the different schemas with equivalent semantics. For more info, look up both standards; they are nothing specific to MC.

Properties syntax:

```properties
dye.black.firework = e3223
dye.black.text = 23532
dye.yellow.text = 8
map.grass = 777
```

JSON syntax:
```json
{
  "dye": {
     "black": {
        "firework": "ff00ff",
        "text": "23532"
     },
     "yellow": {
        "text": "8"
     }
  },
  "map": {
     "grass": "777"
  }
}
```

Below I'll use both standards interchangeably; just know how one translates to the other. I suggest you use the `.json` format so you get familiar with it, as it's already used in all vanilla datapack stuff and for every other Polytone object.

## Map Colors

These are the 64 separate colors that can be displayed on a map. Each block can have one associated.

> [!NOTE]
> To change *which* block uses a given color (rather than the color value itself), see
> [Block Properties Modifiers](Block-Properties-Modifiers).

<details>
  <summary><strong>MAP COLORS LIST</strong></summary>

| Color Name |
| -------- |
|map.none   |
|map.grass   |
|map.sand|
|map.wool|
|map.fire|
|map.ice|
|map.metal|
|map.plant|
|map.snow|
|map.clay|
|map.dirt|
|map.stone|
|map.water|
|map.wood|
|map.quartz|
|map.color_orange|
|map.color_magenta|
|map.color_light_blue|
|map.color_yellow|
|map.color_light_green|
|map.color_pink|
|map.color_gray|
|map.color_light_gray|
|map.color_cyan|
|map.color_purple|
|map.color_blue|
|map.color_brown|
|map.color_green|
|map.color_red|
|map.color_black|
|map.gold|
|map.diamond|
|map.lapis|
|map.emerald|
|map.podzol|
|map.nether|
|map.terracotta_white|
|map.terracotta_orange|
|map.terracotta_magenta|
|map.terracotta_light_blue|
|map.terracotta_yellow|
|map.terracotta_light_green|
|map.terracotta_pink|
|map.terracotta_gray|
|map.terracotta_light_gray|
|map.terracotta_cyan|
|map.terracotta_purple|
|map.terracotta_blue|
|map.terracotta_brown|
|map.terracotta_green|
|map.terracotta_red|
|map.terracotta_black|
|map.crimson_nylium|
|map.crimson_stem|
|map.warped_hyphae|
|map.warped_wart_block|
|map.deepslate|
|map.raw_iron|
|map.glow_lichen|

</details>

Here is an example:

```json
{
  "map": {
      "gold": "-1",
      "deepslate": "0"
   }
}
```

## Dye Colors

Each DyeColor has 3 color values associated to it. More precisely
* Texture Diffuse Color (main color, used for beacons, collars and fish)
* Firework Color
* Text Color

Using `color.properties` you can change each of these values with the syntax `dye.[dye name].[color type]`. This also works with colors added by mods, of course.

|Color Type| Example |
|----------|---------|
|Diffuse   | dye.red.diffuse (or just dye.red)|
|Fireworks |dye.orange.firework|
|Text |dye.light_blue.text|

Firework colors are saved on the item when it's crafted, so Polytone leaves the stored value alone and swaps it when the star or the explosion is drawn. This means it also works on servers and on fireworks crafted before the pack was loaded.

## Biome Colors

Minecraft has 4 global biome color functions: grass, foliage, dry foliage and water. Every block that uses them asks the same function, and so do most modded blocks. For example grass, ferns and sugar cane all use the grass one, while oak, jungle, acacia, dark oak and mangrove leaves and vines all use the foliage one.

With `biome_colors` you can replace these functions with a colormap of your own, so all of those blocks follow it at once, modded ones included. The value can be a colormap id or an inline colormap.

```json
{
  "biome_colors": {
    "grass": "my_pack:grass",
    "foliage": "my_pack:foliage",
    "dry_foliage": "my_pack:leaf_litter",
    "water": "my_pack:water"
  }
}
```

A flat color works too. Expression colors don't, since these functions only know the biome and position, not the block.

> [!NOTE]
> Polytone also does this on its own when a Block Modifier gives a colormap to `grass_block`, `oak_leaves` or `leaf_litter`, or a Fluid Modifier gives one to `water`. An entry here always wins over that.
>
> Spruce and birch leaves are not in this list as they use a fixed color, not a biome one. Change those with a Block Modifier.

## Particle Colors

Particle colors let you easily change the color of ANY particle, modded or not.

To do so, simply add the key `particle.[full particle id]`. As the value you can assign either a color number or a [legacy math expression](Scripting-Expressions#legacy-math-expressions). Scripting is not supported here.

This feature only changes to a static color. For more control, use the [Particle Modifiers](Particle-Modifiers) system instead.

Here is an example:

```properties
particle.minecraft:portal = 23223
particle.poof = 0
```

## Redstone

Special color that a redstone block applies to the redstone particle. You could do this with particle modifiers too, but it would be trickier since redstone does **not** have a dedicated particle. Colors here let you replace the color array used there directly. Specify colors from 0 to 15 to work properly.

```properties
redstone.0 = ff00ff
redstone.1 = bb00ff
...
redstone.15 = 220000ff
```

## Fishing Line

Here you can change the color and offset of the fishing line from a fishing rod

```json
{
  "fishing_line": {
    "color": "0xff00ffff",
    "offset": {
      "x": 1,
      "y": 1,
      "z": 2
    }
  }
}
```

## Lightning Bolt

Changes the color of lightning bolts. If you leave out the alpha it keeps the vanilla transparency.

```json
{
  "lightning_bolt": {
    "color": "0x7373ff"
  }
}
```

## Block Outline

Changes the color of the outline drawn around the block you are looking at. Same alpha rule as lightning: leave it out to keep the vanilla one.

```json
{
  "block_outline": {
    "color": "0xffffff"
  }
}
```

## Spawn Egg Colors

> [!NOTE]
> This feature is 1.21.1 and below only; newer MC versions don't need it.

Spawn egg colors can be changed with the key `egg.spots.[full spawn egg item id]` or `egg.shell.[full spawn egg item id]`. If the entity spawn egg follows the standard naming convention you can also omit the `_spawn_egg` part.

Here is an example:

```json
{
 "egg": {
   "minecraft:villager_spawn_egg":{
     "shell": 23223,
     "spots": "23fa43"
    },
    "pig": "0xffaaffff"
 }
}
```

## World Border Colors

Used to change the world border colors. Here listed are them with their default values

```json
{
  "world_border":{
    "growing": "4259712",
    "shrinking": "16724016",
    "stationary": "2138367"
  }
}
```

## Potion Effect Colors

To change a Mob Effect color (the ones you get from potions and similar) you can use the key `effect.[full mob effect id]`.

> [!NOTE]
> The id is the one of the Mob Effect, not the one of the Potion!

Adding the `particle` key lets you change the particle of the effect (1.21.4+). You can also change the Water Bottle and Empty Potion colors using the special keywords `water` and `empty`.

> [!WARNING]
> For legacy reasons the key `potion.` also works, but it is **deprecated** and only there to assure backward compatibility with OptiFine packs. Potions and Mob Effects are two different things in the game; the correct name is Mob Effect.

Here is an example:

```json
{
  "effect": {
      "minecraft:poison": {
          "color": "0xff00ffff",
          "particle": "minecraft:poof"
      }
   }
}
```

Or using the older format:

```properties
effect.absorption = a32124
effect.minecraft:poison = 12231
effect.water = 0000bb
effect.empty = 444444
```

## Sheep Fur Colors

> [!NOTE]
> These also change according to dye color, but the values you set here take priority.

```properties
sheep.white = ff00ff00
sheep.red = 4
```

## Text Colors

The game has 16 color codes that you can use in books, signs and similar. Their names do not match the dye color names so be sure to check them on the [Minecraft Wiki](https://www.digminecraft.com/lists/color_list_pc.php). To change them you can either reference their numerical `code` or their name directly as such:

```properties
text.code.0 = ff00ff
text.gold = ffff00
```

## Splash color

Title screen splash color

```json
{
  "text":{
    "splash": "0x00ff22"
  }
}
```

## Xp Bar

Changes the xp number on your xp bar. Uses `text.xpbar` like so

```json
{
  "text":{
    "xpbar": "0x00ff22"
  }
}
```

or like so:

```json
{
  "text":{
    "xpbar": {
       "foreground": "0x00ff22",
       "background": "-1"
    }
  }
}
```

## Black Glowing Sign Outline

Glowing sign text gets its outline from the dye text color, except for black, which has a hardcoded cream outline. Use `text.black_sign_glow` to change it

```json
{
  "text":{
    "black_sign_glow": "0x550000"
  }
}
```

## Xp Orb

Changes the color of xp orb entities.
You can either define a `color` or its `red`, `green` and `blue` components.
The content here is actually an Expression. `object` is the xp orb entity, so you can use `o.x`, `o.y`, `o.z`, `o.age` and so on, plus the usual `global`, `player` and `camera` contexts. Check out the [Scripting Expressions](Scripting-Expressions) section.

```json
{
  "xporb":{
    "red": "1",
    "green": "0.2",
    "blue": "0.5*(sin(g.time)+1)"
  }
}
```

## Special Grass Color

> [!WARNING]
> This section applies to 1.21.11 and is discouraged. Prefer Colormaps together with
> [Block Properties Modifiers](Block-Properties-Modifiers) when you can.

What this does is much simpler and closer to vanilla logic. The three colors here alter the hardcoded vanilla special grass colors (which can be disabled with Block Properties Modifiers), and only affect dark oak and swamp coloring.

```json
{
 "special_grass_color":{
   "swamp_dark": -1,
   "swamp_light": -1,
   "dark_forest": "0xff00ffff"
 }

}

```

## Environment

> [!NOTE]
> `sky_flash`, `void_darkness_offset` and `horizon_height` are 1.21.11+ only.

This is a misc category that contains some colors and other parameters. Here is an example:

```json
{
  "environment": {
     "sky_flash": "0xff00ffff",
     "void_darkness_offset": 40,
     "horizon_height": 70,
     "water_fog_brightening": 0,
     "water_fog_brightening_time": 200,
     "powder_snow_fog": "#c0c0d0",
     "blindness_fog_distance": 5,
     "darkness_fog_distance": 15,
     "boss_fog_distance": 96,
     "sky_render_distance": 12,
     "fog_color_render_distance": 32,
     "star_size": "0.15 + r.rand() * 0.1",
     "star_count": 1500
  }
}

```
These control respectively the sky flash color, the void darkness effect offset from min y and the level horizon height.
These are global and not per dimension as thats how vanilla game has them setup. Moreover the last 2 don't affect superflat.
Default values are [204, 204, 255], 32 and 63 respectively.

The last two deal with how vanilla washes out the underwater fog color: the longer you stay submerged, the more
it scales that color up until its brightest channel is full, so dark or murky water fog never stays dark.
`water_fog_brightening` scales that effect, 1 being vanilla and 0 keeping the fog exactly the color you gave it.
`water_fog_brightening_time` is how many ticks it takes to get there, 600 (30 seconds) by default. Going above
600 also means it never quite reaches full brightness, as the game stops counting there.
Note that a fluid `fog_colormap` is applied after all of this, so it's never affected by it.

`powder_snow_fog` is the fog color while the camera is inside powder snow, which vanilla hardcodes. Lava fog is a fluid, so use a [Fluid Properties Modifier](Fluid-Properties-Modifiers) for that one.

The three `_fog_distance` ones are the fog end distances the game hardcodes for the Blindness effect (5), the Darkness effect (15) and for bosses that add world fog like the Wither and the Ender Dragon (96, with fog starting at 10). Values above are the vanilla ones.

`sky_render_distance` locks the sky and fog color to how they look at that render distance (2 to 128).  Dont set to have vanilla behavior.

`fog_color_render_distance` does the same for the fog color only. Lower render distances mix more sky color into the fog, so set this higher than `sky_render_distance` to keep the sky fade short without the fog turning blue. Falls back to `sky_render_distance` when not set.

`star_size` and `star_count` change the star mesh. Both take a number or a [Scripting Expression](Scripting-Expressions).
`star_size` is the half width of each star quad and runs once per star, so use `r` to vary it: a plain number makes every star the same size. `v` is the size vanilla rolled for that star.
`star_count` runs once on load. Vanilla tries 1500 random points and keeps roughly half, so the visible count is about half of what you set.

## Entity Shadows

Set `entity_shadows` to `false` to block the blob shadows that vanilla renders under entities. This affects every entity globally, just like turning the "Entity Shadows" video option off, but it stays on regardless of the player's settings.

```json
{
  "entity_shadows": false
}
```

or as a property:

```properties
entity_shadows = false
```

## Render Types

> [!CAUTION]
> Experimental, 1.21.11+ only. This swaps the render type on some entities.

As of now just painting entities are supported.

```json
{
  "render_type": {
    "painting": "translucent"
  }
}
```

Valid values are `translucent`, `cutout` and `solid`.
