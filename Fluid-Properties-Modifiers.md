# Fluid Properties Modifiers

Fluid Properties Modifiers change a fluid's tint (and fog) on a per-block-position basis, much like
[Block Properties Modifiers](Block-Properties-Modifiers) do for blocks.

> [!NOTE]
> If you only want to recolor **biome water**, use [Biome Effect Modifiers](Biome-Effect-Modifiers)
> instead. This page is for tinting the fluid itself.

## Getting Started

Setup mirrors [Block Properties Modifiers](Block-Properties-Modifiers): a fluid modifier is a
`.json` (and/or a `.png`) in the `fluid_modifiers` subfolder.

The file goes in `assets/[namespace]/polytone/fluid_modifiers/[path].json`.

For example, to modify `create:honey`, create `assets/create/polytone/fluid_modifiers/honey.json`.

> [!IMPORTANT]
> Modifiers apply per **fluid id**, and flowing and still fluids are two separate fluids. For most
> cases you need to target both (for water, that's `water` and `flowing_water`).

## JSON Format

All fields are optional.

| Field | Type | Description |
|---|---|---|
| `colormap` | Colormap (id or inline) | Colormap for the liquid tint |
| `fog_colormap` | Colormap (id or inline) | Colormap for the fog tint |
| `fog_radius` | number or expression | Liquid fog radius multiplier. 1 is vanilla |
| `fog_fade` | number or expression | Liquid fog fade multiplier. 1 is vanilla, 0 makes the fog a hard wall |

Both apply on top of whatever the game (or another mod) set for that fluid, so lava's tiny fog gets scaled too. Expressions are evaluated at the camera position, so `c.skyLight` and friends work. For the general idea see the analogous section on
[Biome Effect Modifiers](Biome-Effect-Modifiers). Colormaps are covered in full on
[Colormaps](Colormaps).

Here are a few examples.

Here we assign the pre-existing `foliage_color` colormap to the fluid tint, and a flat color to the
fog:

```json
{
  "colormap": "foliage_color",
  "fog_colormap": "00ff00"
}
```

This one uses the built-in `grid` colormap type (which needs an accompanying texture, unlike the
example above):

```json
{
  "colormap": "grid"
}
```

And here we go fully custom with an inline colormap that uses perlin noise to sample a texture,
varying the y coordinate by temperature:

```json
{
  "colormap": {
    "x_axis": "r.noise(o.x,o.z)",
    "y_axis": "o.temperature"
  }
}
```

## Targeting

By default the file name is the target: `fluid_modifiers/water.json` targets `minecraft:water`. To
target something else (a list, a `#tag`, or a regex), add a `targets` field:

```json
{
  "targets": ["minecraft:lava", "minecraft:water", "minecraft:flowing_water"]
}
```

See **[Targeting](Shared-Concepts#targeting)** for the full rules.

## Texture only

As with Block Properties, you can skip the `.json` and just drop a `.png` named after your fluid into
the `fluid_modifiers` folder, at
`assets/[namespace]/polytone/fluid_modifiers/[path].png`. This creates a colormap with the default
temperature/humidity sampler. Colormap textures can be any size.

> [!TIP]
> You don't need a fluid colormap at all just to change water color in one biome, you can instead
> tweak that biome's water and water-fog color with [Biome Effect Modifiers](Biome-Effect-Modifiers).
