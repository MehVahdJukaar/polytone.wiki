# Custom Colors

Custom Colors feature allows to change some hardcoded color values via a simple text file in your **Resource Pack**.
This system uses the same forma as Optifine one, ensuring backwards compatibility with old packs. 
However many new features have been added which are only available through this mod.

To start create a `color.properties` file in `assets/[your pack namespace]/polytone/color.properties`. Using the Optifine location also works.
Using `assets/minecraft/polytone/color.properties` will also work but note that like its usually the case for resource packs only one file with same path can exist so its better to use your own location to provide compatibility with other packs.

Inside the file you will be able to insert a list of color names and their **HEX** color value. 
The final file could look something like this

Note that, color values **have to be hexadecimal**, unlike what you'll find everywhere else in this mod (which require decimal)

```properties
map.grass = 62803d
map.sand = fcefc1
map.cloth = eaeded
dye.white = 0
dye.white.firework = 04343
```

The available ones are as follows. Note that using Optifine format these might have some older names (not listed here). These are the official names sued by Mojang so it is not encouraged to use the legacy ones.

## Map Colors:
These are the 64 separate colors that can be displayed on a map. Each block can have one associated. Note that if you want to change which block has a certain color instead of changing that color value you should refer the (link) Custom Block Properties section.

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

## Dye Colors

Each DyeColor has 3 color values associated to it. More precisely
* Texture Diffuse Color (main color, used for beacons, collars and fish)
* Firework Color
* Text Color

Using color.properties you'll be able to chage each of these values using the syntax `dye.[dye name].[color type]`. This also works with colors added by mods of course.


|Color Type| Example |
|----------|---------|
|Diffuse   | dye.red.diffuse (or just dye.red)|
|Fireworks |dye.orange.firework|
|Text |dye.light_blue.text|


## Particle Colors

Particle colors allows to easily change the color of ANY particle, modded or not.

To do so simply add the key `particle.[full particle id]`. As value you can either assign a color number or a Math Expression.

This feature is deprecated and only exists for backwards compatibility. It is encouraged to use the [Particle Modifier](https://github.com/MehVahdJukaar/polytone/wiki/Particle-Modifiers) system instead.

Here's an example


```properties
particle.minecraft:portal = 23223
particle.poof = 0
```

## Spawn Egg Colors

Spawn egg colors can be changed by using the key `egg.spots.[full spawn egg item id]` or `egg.shell.[full spawn egg item id]`. If the entity spawn egg follows standard namig convention you can also omit the `_spawn_egg` part

Here's an example

```properties
egg.shell.minecraft:villager_spawn_egg = 23223
egg.spots.minecraft:cow_spawn_egg = 23fa43
egg.shell.pig = -1
```


## Potion Effect Colors

To change a Mob Effect (the ones you get from potions and similar) color you can use the string  `effect.[full mob effect id]`

Note that the id is the one of the Mob Effect and not the one of the Potion!

For legacy reason the key `potion.` will also work but this is DEPRECATED and only there to assure backward compatibility with Optifine packs. Potions and Mob effects are 2 different things in the game, the correct name is Mob Effect.
You can also change the Water Bottle and Empty Potion colors using the special keywords `water` and `empty`.

Here's an example

```properties
effect.absorption = a32124
effect.minecraft:poison = 12231
effect.water = 0000bb
effect.empty = 444444
```

## Sheep Fur Colors

You know the drill by now.
Note that these will also change according to dye color but will have priority

```properties
sheep.white = ff00ff00
sheep.red = 4
```

## Text Colors

The game has 16 color codes that you can use in books, signs and similar. Their names do not match the dye color names so be sure to check them on the Minecraft Wiki. To change them you can either reference their numerical `code` or their name directly as such:

```properties
text.code.0 = ff00ff
text.gold = ffff00
```