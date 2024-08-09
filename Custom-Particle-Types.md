# Custom Particle Type

This feature allows you to define entirely new and unique particle.

These will be client only so only you will be able to see them.

For older versions, the only way to actually spawn them is through `block_properties_modifiers`'s [particle_emitters](https://github.com/MehVahdJukaar/polytone/wiki/Block-Properties-Modifiers#particle-emission) so refer to that section.


## Getting started

To start you'll have to create TWO files:
- A particle texture list json (vanilla concept)
- A custom particle type json (polytone concept)


### Particle Texture List

First place a particle list json in `assets/[your namespace]/particles/[particle name].json`.

The particle ID will be `[your namespace]:[particle name]`. Both of them cna be what you want but its suggested to use a unique namespace and a name of your choosing.

The json content is a list of sprites as follows. This is a vanilla concept so refer to the official minecraft wiki on the subject. Here's an example one

```json
{
  "textures": [
    "minecraft:spark_7",
    "minecraft:spark_6"
  ]
}
```

### Particle Type Json

The second file will have to be placed in `assets/[your namespace]/polytone/custom_particles/[particle name].json`.

You must use the same particle ID. Not doing so will throw an error.

Here's an example of what this file could look like (yes it can be left empty)

```json
{
}
```

Following section will explain what you can add to this file to tweak how the particle behaves and looks.


## Json Format

Once you have your _Custom Particle Type_ json file you can add many attributes to it to alter the behavior of the particle. There are 2 possible ways you can have this: completely custom and a copy of an existing particle. Here's the custm one.

|parameter | explanation | default value |
|--|--|--|
|`render_type`| Particle render type. Can be `opaque`, `translucent`, `terrain` | `opaque`|
|`initializer`| Particle initial parameters. See below for explanation | null |
|`ticker`| Particle ticker. How the particle parameters change with time| null |

If you instead wish to _Copy_ an existing particle behavior (with different sprites of course), you can use this simpler sintax here, just specify a particle ID. In this example we are adding a particle that behaves like `minecraft:flame`.

```json
{
  "copy_from": "minecraft:flame"
}
```

Information below will now only be relevant to the _Full Custom_ type

## Initializer

This object is a set of _Math Expressions_ (refer to the [scripting section](https://github.com/MehVahdJukaar/polytone/wiki/Scripting)), that determine how the particle initial parameters wil be setup. Here's a list of all of them with their function. All parameters are optional.

|parameter| explanation | default value |
|----|----|----|
|`size`|Particle size| random number from 0.1 to 2 (vanilla logic) |
|`lifetime`|Particle max age in ticks| Random number between 4 and 40 (vanilla logic)|
|`red`|Particle red channel (from 0 to 1)| "1" |
|`green`|Particle green channel (from 0 to 1)| "1" |
|`blue`|Particle blue channel (from 0 to 1)| "1" |
|`alpha`|Particle alpha channel (from 0 to 1)| "1" |
|`roll`|Particle z axis rotation| "0" |
|`friction`|Particle friction or drag| "0.98" |
|`has_physics`|Boolean value. Wether particle has physics or not| `true` |
|`habitat`| Where this particle can exist. Can be `air`, `liquid` or `any`|`any`|
|`colormap`| A polytone colormap. Overrides color info defined above.| none |
|`custom`| A variable that you can fill with whatever you want| 0|

Note that things like x,y,z, dx,dy,dz will be determined by the _Particle Emitter_ logic

Here's an example

```json
{
  "initializer":{
    "lifetime": "10+rand()*10",
    "size": "1+sin((GAMETIME%300)/300*pi)",
    "red": "0.3",
    "has_physics": false
  }
}
```

## Ticker

Similar to the initializer this block will contain expressions that will be run every tick and re assing values to the particle parameters.
All parameters are optional and when missing wont be applied.

|parameter| explanation |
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
|`colormap`| A polytone colormap. Overrides color info defined above.| none |
|`custom`| A variable that you can fill with whatever you want| 0|

In this example we'll make a particle that accelerates on the x axis and loses red color as time goes on while also rotating on z axis.

```json
{
  "ticker":{
    "dx": "DX*1.01",
    "red": "max(0,RED-0.01)",
    "roll": "(GAMETIME%50)/50*2*pi"
  }
}
```

