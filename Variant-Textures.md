# Variant Textures

Variant Textures cover two texture features: attribute-driven animated textures, and per-biome
texture swaps for a block model.

## Custom Animated Textures

This feature allows having a new type of Animated Texture that depends on Day Time, Weather, Season
or many other attributes instead of just Game Time.
You can use this to create smart animations that change at night. Think about a window block that
changes at night for example, or flowers that change as the day passes, simulating seasons.

To activate it all you need to do is add the `mode` parameter to your animated texture
`.png.mcmeta` file.

| `mode` | Description |
|---|---|
| `day_time` | Time of day. First frame at time 0, last frame at time 23999, by default. Loops back |
| `game_time` | Gametime. By default does not loop back |
| `weather` | Weather. First frame for clear, middle frame for rain, last frame for thunder. Doesn't loop back |
| `screen_time` | Time that the player has been in a particular screen in ticks. Doesn't loop back |
| `season` | Season, if a season mod is installed (FS & SS) |
| _Expression_ | A generic _Expression_. See the dedicated wiki page ([Scripting Expressions](Scripting-Expressions) for 1.21.11, [Math Expressions](Math-Expressions) for below) |

Here is an example:

```json
{
  "animation": {
    "interpolate": true,
    "frametime": 25,
    "mode": "day_time"
  }
}
```

If you want custom cycle durations (aka to make months for things like seasons), you can use the
`time_cycle_duration` variable, by default it is set at 24000 or 1 ingame day.

Note that the frame timing parameters that you can normally use in a `.mcmeta` file will still work
but won't represent time in ticks anymore.
Instead the entire animation duration will be stretched and scaled to fit exactly 1 Minecraft day
worth of ticks, or 24000 ticks, or whatever is specified in `time_cycle_duration`.

In case you have any mod that changes day time and does **not** change its value in SharedConstants (as
it should), you can add the `time_cycle_duration` parameter here. This is used for both `day_time`
mode, to represent max day duration, and `game_time` mode, to represent max days duration before the
animation loops back.

Remember that you can turn interpolation on or off depending on your needs.

## Block Model Biome Variant Textures

Biome Variant Textures let you define specific textures for a specific `Block Model` to have
variants based on the biome.

> [!WARNING]
> This feature has been **abandoned** and is considered **DEPRECATED**. Use Expression Driven
> Blockstates instead, in the [Models](Models-Improvements) section (1.21.11+).
>
> It could cause issues, not work with other mods, or even slow the game down. It only works on
> **FORGE** 1.20 and won't be ported, since there are other mods that can do this way better (like
> connected textures mods) and because maintaining it is extremely painful, as this stuff is always
> broken by rendering mods and by fabric itself.

The file goes in `assets/[namespace]/polytone/variant_textures/[path].json`.

Inside this file you'll have to define a Map of Texture locations to a Map of Biome ids to Texture
locations.

This is the format used:

```json
{
   "textures": {
      "[origin texture path]": {
         "[target biome id]": "[target texture path]"
      }
   }
}
```

Here is an example:

```json
{
   "textures": {
      "minecraft:block/bamboo_block_top": {
         "minecraft:forest": "block/dirt",
         "plains": "minecraft:block/bedrock"
      }
   }
}
```

In this example we are giving the Bamboo Block's `block/bamboo_block_top` texture two variants when
in the Forest and Plains biome, each being the Dirt texture and the Bedrock texture.

## Targeting

By default the file name is the target: `variant_textures/dirt.json` targets `minecraft:dirt`. To
target something else (a list, a `#tag`, or a regex), add a `targets` field containing a list of
valid block ids:

```json
{
   "targets": ["minecraft:dirt", "minecraft:grass_block"]
}
```

See **[Targeting](Shared-Concepts#targeting)** for the full rules.
