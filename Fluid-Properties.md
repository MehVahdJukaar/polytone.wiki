# Fluid Properties

These are a very similar to Custom Block Properties but just allows changing fluid tint on a per Block Positon basis

Note that if you just want to modify **BIOME WATER COLORS** you should use [Custom Biome Effects](https://github.com/MehVahdJukaar/polytone/wiki/Custom-Biome-Effects).


## Getting Started

To start you'll do exactly what you did with Custom Block Properties (refer to their Colormap section).

Here too you'll need a `.png` and or a `.json` file in the `/fluid_properties` subfolder.

In short you'll place a `.json` in `assets/[target fluid namespace]/polytone/fluid_properties/[target fluid name].json` (recommended) or `assets/[your pack namespace]/polytone/fluid_properties/[target fluid namespace]/[target fluid name].json`

Should be noted that Flowing and Still fluids are 2 separate fluids so you'll need 2 colormaps for each.

This file will just contain the `colormap` field, being either a reference or inline definition of a Colormap. Again read on it in the Custom Block Properties section.

Here's an example:

```json
{
  "colormap": "foliage_color"
}
```

In this example we simply assing the pre existing `foliage_color` colormap to our fluid tint

Just like with Block Properties you can also skip this step and simply place a `.png` with the name of your fluid directly in the `fluid_properties` path
such as `assets/[target fluid namespace]/polytone/fluid_properties/[fluid name].png`. This will create a new colormap with the default TEMPERATURE/HUMIDITY sampler.

Btw Colormap files can be any size.


It's important to note that you dont NEED to create a fluid colormap if you just want change water color you can also use Custom Biome Effects jsons to tweak the specific water / water fog color in that specific biome