# Dimension Effects Modifiers

Dimension Effects Modifiers retune a dimension's whole environment from a resource pack. One file
can change:

- **The sky environment** — fog, sky, sunset, stars, clouds and more, with separate looks for
  clear, rainy, and stormy weather
- **The skybox** — which sky renderer the dimension uses
- **Lighting** — how bright it is, whether sunlight reaches it, and how light falls on blocks

## Getting Started

Say you want to brighten the Nether so its caves aren't pitch black. Make a file named after the
dimension:

`assets/minecraft/polytone/dimension_modifiers/the_nether.json`

```json
{
  "ambient_light": 0.5
}
```

Reload your pack and the Nether has a soft glow everywhere. Naming the file `the_nether` is what
attached it to the `minecraft:the_nether` dimension — to aim somewhere else, see
[Targeting](#targeting).

## Fields

All optional — use only the ones you need.

| Field | Value | What it does |
|---|---|---|
| `ambient_light` | number `0`–`1` | A floor of light everywhere, regardless of light sources |
| `has_skylight` | boolean | Whether sunlight reaches the dimension, like the Overworld |
| `skybox` | `none` · `end` · `overworld` | Which sky renderer is used <!-- VERIFY enum values vs DimensionType.Skybox --> |
| `cardinal_light` | `default` · `nether` | How light shades the sides of blocks <!-- VERIFY enum values vs CardinalLighting.Type --> |
| `lightmap` | Lightmap id | **Work in progress** — not fully wired up yet <!-- VERIFY: field marked TODO in code --> |

```json
{
  "skybox": "end",
  "has_skylight": false,
  "ambient_light": 0.1
}
```

## Sky, Fog & Colors

Anything visual — fog, sky, sunset, stars, clouds — is set through an `attributes_modifiers` block.
It's a modular system shared with biomes, big enough for its own page:
**[Environment Attributes](Environment-Attributes-Modifiers)**.

What's special to dimensions is that you can give them a different look per weather:

| Section | Applies |
|---|---|
| `base` | Always |
| `rain` | While it's raining |
| `thunder` | During a thunderstorm |
| `post_process` | Always, as a smoothing layer between neighbouring areas |

Here the Nether's fog deepens to a darker red during a thunderstorm:

```json
{
  "attributes_modifiers": {
    "base":    { "minecraft:visual/fog_color": "#1a0d0d" },
    "thunder": { "minecraft:visual/fog_color": "#0a0505" }
  }
}
```

## Targeting

To target something other than the file name, add a `targets` field. It works two ways.

**By id or tag** — one dimension, a list, or a `#tag`:

```json
{ "targets": ["minecraft:the_nether", "twilightforest:twilight_forest"] }
```

**By dimension properties** — describe dimensions instead of naming them, and every dimension
matching *all* the listed properties is affected. Useful for catching modded dimensions you can't
name ahead of time. Here we hit every roofed, sunless dimension — the Nether-likes:

```json
{
  "targets": {
    "has_ceiling": true,
    "has_skylight": false
  },
  "cardinal_light": "nether"
}
```

Properties you can match on:

| Property | Type |
|---|---|
| `has_skylight` `has_ceiling` `ultra_warm` `bed_works` `respawn_anchor_works` | boolean |
| `coordinate_scale` `ambient_light` | number |
| `min_y` `height` `logical_height` | integer |

<!-- VERIFY: `natural` and `fixed_time` template fields are accepted but currently no-op on 26.2 -->

For the rules shared by *every* Polytone modifier — regex targets, priority, load conditions — see
**[Targeting](Home#targeting)**.

> [!NOTE]
> **Coming from a pre-1.21.11 pack?** The old `fog_colormap`, `sky_colormap`, `sunset_colormap`,
> `cloud_level` and `sky_type` fields no longer exist — their jobs moved into the
> `attributes_modifiers` block above. <!-- VERIFY: exact old-field → attribute mapping -->
