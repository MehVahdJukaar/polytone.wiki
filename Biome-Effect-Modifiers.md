# Biome Effect Modifiers

Biome Effect Modifiers let you tweak all the rendering parameters of a biome using a Resource Pack (client sided) instead of a Data Pack like it's usually done.

These include:

* Water Color
* Fog Color
* Water Fog Color
* Sky Color
* Foliage Color Override
* Grass Color Override
* Ambient Particle
* Music
* Biome Sounds

> [!NOTE]
> Some of the examples on this page are only relevant for older Minecraft versions. Things such as `sky_color`, `fog_color` and more are done in 1.21.11 with the `attributes_modifiers` block. See the [Environment Attributes](Environment-Attributes) page.

## Getting Started

The file goes in `assets/[namespace]/polytone/biome_modifiers/[path].json`.

For example, to modify `quark:glimmering_weald`, create `assets/quark/polytone/biome_modifiers/glimmering_weald.json`.

Here is an example (using implicit target mode: the file at `assets/minecraft/polytone/biome_modifiers/forest.json` targets `minecraft:forest`):

```json
{
   "fog_color": 2324,
   "water_fog_color": 0,
   "sky_color": 33,
   "particle": {
      "options": {
         "type": "minecraft:poof"
      },
      "probability": 0.2
    }
}
```

All fields are optional.

## Vanilla Resources

There are many more parameters you can add here. This file serializes exactly the same as a vanilla BiomeSpecialEffect object found in any biome definition.

As such you can find more info on the [Official Minecraft Wiki](https://minecraft.wiki/w/Custom_biome).

You can also use the Misode Datapack Generator to create the content of this file. Note that we only care about the `"effects"` sub section, and copy paste it in the json directly (without the key `"effects"`).

https://misode.github.io/worldgen/biome/ (be sure to select the correct MC version)

For redundancy, here is an image showing the relevant section on the Misode website as well as the output json you can copy.

![image](https://github.com/MehVahdJukaar/polytone/assets/24719182/be11567b-051e-4494-94aa-fdeac8001f91)

![image](https://github.com/MehVahdJukaar/polytone/assets/24719182/88ceb250-d904-4c73-83ce-9b2d0877ca90)

## Colors From Configs

The color fields (`fog_color`, `water_color`, `water_fog_color`, `sky_color`, `foliage_color`, `grass_color`) can also read a [color config](Polytone-Configs):

```json
{
  "targets": "minecraft:.*",
  "grass_color": { "config": "my_pack:grass" }
}
```

When the config is `0` the biome keeps its own color and modification wont happen

## Removing Overrides

`foliage_color`, `dry_foliage_color` and `grass_color` can be set to `"none"` (or `"unset"`, `"undefined"`) to remove the biome's color override, so it falls back to the vanilla colormap (or any Polytone colormap tied to it):

```json
{
  "targets": "minecraft:badlands",
  "grass_color": "none"
}
```

## Fog Shape

> [!NOTE]
> These fields are for 1.21.5 and below.

Additionally this json element can contain 2 more fields that control the shape of fog in a particular biome. These are `fog_fade` and `fog_radius`:

- `fog_radius`: How far away the fog will be.
- `fog_fade`: This controls how harsh the transition from no fog to foggy will be. Set to 0 for no transition, 1 for the default one.

Both are multipliers for the game's current fog radius and fade values. Set to 1 to have no effect.

(in previous versions these were called `fog_end` and `fog_start`)

Like this:

```json
{
  "fog_radius": 0.5,
  "fog_fade": 0.9
}
```

Alternatively, if you want more control for things such as making fog Weather or Day Time dependent, you can use a math expression (see [Scripting Expressions](Scripting-Expressions)). In this example fog end will decrease when weather is rainy:

```json
{
  "fog_radius": "1 - g.rain"
}
```

## Precipitation

`has_precipitation` overrides the biome's own value.

```json
{
  "targets": ["minecraft:jungle", "minecraft:bamboo_jungle"],
  "has_precipitation": false
}
```

## Attributes Modifiers

> [!NOTE]
> 1.21.11+ only.

Environment Attribute modifiers are a very powerful concept explained in detail in the [Environment Attributes](Environment-Attributes) Wiki page.

These will allow you to edit a myriad of game parameters like fog, sun, stars, sky, cloud and much more in a modular and per biome fashion.

To do so you'll have to follow the instructions on the before mentioned page and add it to the `attributes_modifiers` field in your Biome Modifier json.

Here is an example of how to modify the fog color and fog start in 1.21.11. More on its wiki page.

```json
{
  "attributes_modifiers": {
    "base": {
       "minecraft:visual/fog_color": 2324,
       "minecraft:visual/fog_start_distance": {
         "argument": 0.2,
         "modifier": "multiply"
       }
    }
  }
}
```

## Targeting

By default the file name is the target: `biome_modifiers/forest.json` targets `minecraft:forest`. To target something else (a list, a `#tag`, or a regex), add a `targets` field:

```json
{
   "targets": ["minecraft:stony_beach", "minecraft:beach"]
}
```

See **[Targeting](Shared-Concepts#targeting)** for the full rules.
