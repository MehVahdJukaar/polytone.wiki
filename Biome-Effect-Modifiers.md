# Biome Effect Modifiers

Biome Effect Modifiers feature allows you to tweak all the rendering parameters of a biome using a Resource Pack (client sided) insteaed of a Data Pack like its usually done.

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

## Getting Started

The file will have to be in `assets/[biome namespace]/polytone/biome_modifiers/[biome path].json`.

For example if you want to modify `quark:glimmering_weald` you can do so with a file located in `assets/quark/polytone/biome_modifiers/glimmering_weald.json`

### Explicit targeting

Alternatively, if you want to manually specify your targets you can place this json in `assets/[your pack namespace]/polytone/biome_modifiers/[some name].json` (Any path will work but this is recommended to avoid overwriting Implicit defined targets).

Then you can add the `targets` field to the json containing a list of valid Biome ids as follows:

```json
{
   "targets": ["minecraft:stony_beach", "minecraft:beach"]
}
```

Here is an example of how the `.json` could look.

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

Note that all fields are optional.

## Vanilla Resources

There are many more parameters you can add here, however this file serializes exactly the same as a vanilla BiomeSpecialEffect object found in any biome definition.

As such you can find more info on the [Official Minecraft Wiki](https://minecraft.wiki/w/Custom_biome)

You can also use Misode Datapack Generator to create the content of this file.
Note that we only care about the `"Effects"` sub section and copy paste it in the json directly (without the key `"effects"`)

https://misode.github.io/worldgen/biome/

For redundancy here is an image showing the revelant section on Misode website as well as the output json you can copy.

![image](https://github.com/MehVahdJukaar/polytone/assets/24719182/be11567b-051e-4494-94aa-fdeac8001f91)

![image](https://github.com/MehVahdJukaar/polytone/assets/24719182/88ceb250-d904-4c73-83ce-9b2d0877ca90)

## Fog Shape

Additionall thise json element can contain 2 more fields that can control the shape of fog in a particular biome.These are:

`fog_start` and `fog_end`

- `fog_end`: How far away the fog will be
- `fog_start`: This controls how harsh the transition from no fog to foggy will be. set to 0 for no transition, 1 for default one.

like this:

```json
{
  "fog_end": 0.5,
  "fog_start": 0.9
}
```

They will both scale the current fog far and near plane by their amount.
Fog End will scale the fog far plane and Fog Start will scale the distance from fog end to the fog near plane.

Alternatively, if you want more control for things such as making fog Weather or Day Time dependent you can use an _MathExpression_ (check out Scripting section), as follows:
In this example fog end will decrease when weather is rainy

```json
{
  "fog_end": "1 - RAIN"
}
```



