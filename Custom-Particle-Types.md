# Custom Particle Type

This feature allows you to define entirely new and unique particle.

These will be client only so only you will be able to see them.

For now the only way to actually spawn them is through `block_properties_modifiers`'s `[particle_emitters](https://github.com/MehVahdJukaar/polytone/wiki/Block-Properties#particle-emission)` so refer to that section.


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

Once you have your `custom particle type` json file you can add many attributes to it to alter the behavior of the particle.

|parameter | explanation | default value |
|--|--|--|
|`render_type`| Particle render type. Can be `opaque`, `translucent`, `terrain` | `opaque`|
|`initializer`| Particle initial parameters. See below for explanation | null |
|`ticker`| Particle ticker. How the particle parameters change with time| null |

