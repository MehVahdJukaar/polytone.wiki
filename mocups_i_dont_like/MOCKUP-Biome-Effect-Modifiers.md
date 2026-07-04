# Biome Effect Modifiers

Retune how a biome looks — its **colors and grass/foliage tint** — per biome, from a resource pack.

## Your first modifier

Give the Forest a spooky green fog. Create:

```
assets/minecraft/polytone/biome_modifiers/forest.json
```
```json
{
  "attributes_modifiers": {
    "base": { "minecraft:visual/fog_color": 2324 }
  }
}
```

Load the pack (or `F3 + T` in game) and step into a forest.

The **file name is the target** — `forest.json` under the `minecraft` folder hits
`minecraft:forest`. Use any biome's name, in that mod's namespace folder, to reach it.

## Colors you can set directly

| Field | Sets |
|---|---|
| `water_color` | Water tint |
| `grass_color` | Grass tint |
| `foliage_color` | Leaf / plant tint |
| `dry_foliage_color` | Tint in dry biomes (badlands, savanna) |
| `grass_color_modifier` | `none`, `dark_forest`, or `swamp` recoloring |

```json
{
  "grass_color": "#4a8f3c",
  "foliage_color": "#3d7a2f"
}
```

## Everything else → Environment Attributes

Fog, sky, sunset, stars, clouds and the rest run through the `attributes_modifiers` block —
a modular system shared with dimensions. It's its own topic:
**[Environment Attributes](Environment-Attributes-Modifiers)**.

## Target more than one biome

Skip the file-name trick and list targets — including tags and regex:

```json
{
  "targets": ["minecraft:beach", "minecraft:stony_shore"],
  "grass_color": "#4a8f3c"
}
```

Full targeting rules → **[Targeting](Home#targeting)**.

> [!WARNING]
> Old top-level `fog_color`, `sky_color`, `fog_radius` and `fog_fade` fields are **deprecated** and
> `fog_radius`/`fog_fade` currently do nothing. Use `attributes_modifiers` instead.
