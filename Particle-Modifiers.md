# Particle Modifiers

Particle Modifiers are a simple way to customize any particle in the game.

While changing the behavior of a particle during its lifetime is not possible, these allow you to
change some simple properties of them on creation, such as:

- Color
- Size
- Speed
- Lifetime

> [!NOTE]
> If you just want to change the color of a particle to a simple static one, use
> [Custom Colors](Custom-Colors) instead, as it's simpler to use.

## Getting Started

The file goes in `assets/[namespace]/polytone/particle_modifiers/[path].json`.

For example, to modify `minecraft:smoke`, create
`assets/minecraft/polytone/particle_modifiers/smoke.json`.

## JSON Format

Inside this file you place a list of expressions (see
[Scripting Expressions](Scripting-Expressions)), one for each of the values you would like to
modify. Here is an example:

```json
{
   "red": "(g.time % 1000)/1000",
   "green": "0.2",
   "size": "o.size * 2",
   "speed": "sin(r.rand()*2*PI)",
   "life": "20 + r.rand()*20"
}
```

Here are all the particle properties you can modify:

| Field | Type | Description |
|---|---|---|
| `colormap` | Colormap | Particle color (via colormap, same as block or fluid modifiers). |
| `color` | expression | Particle color (packed color integer). |
| `red` | expression | Particle color red channel (0 to 1 float). |
| `green` | expression | Particle color green channel (0 to 1 float). |
| `blue` | expression | Particle color blue channel (0 to 1 float). |
| `alpha` | expression | Particle color alpha channel (0 to 1 float). |
| `size` | expression | Particle size. |
| `life` | expression | Particle lifetime in ticks. |
| `speed` | expression | Particle initial speed magnitude. |

## Targeting

By default the file name is the target: `particle_modifiers/smoke.json` targets `minecraft:smoke`.
To target something else (a list, a `#tag`, or a regex), add a `targets` field:

```json
{
   "targets": ["minecraft:poof", "minecraft:smoke"]
}
```

See **[Targeting](Shared-Concepts#targeting)** for the full rules.

## Filtering

Some particle types contain extra information when they are created. In vanilla these are **only** the
terrain and item break particles, which, alongside the before mentioned parameters, are also passed
a BlockState or ItemStack of the block/item they belong to.

Filtering allows you to create a modifier that only targets particles of a certain type which have
been given a certain parameter. These include `BlockParticleOptions` (given a BlockState) and
`ItemParticleOption` (given an ItemStack). In vanilla these two are just used for Block Break
Particles and Item Break Particles.

To add a filter simply add the key `filter` to your modifier as follows. The filter object can then
contain a `block` and/or an `item` field, both containing an ID for the specific block or item you
want to target.

```json
{
   "filter": {
      "block": "minecraft:red_sand",
      "item": "minecraft:iron_pickaxe"
   }
}
```

Both fields also accept a list, matching any of the given blocks or items:

```json
{
   "filter": {
      "block": ["minecraft:red_sand", "minecraft:sand"]
   }
}
```

Filtering is thus useful if you want to modify certain particle types such as dust or item break
particles but don't want to change the colors and attributes of these for ALL blocks and items that
these are spawned for.
