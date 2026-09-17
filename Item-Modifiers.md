# Item Modifiers

With these files you'll be able to modify some visual property of an Item. These include:

- Item Rarity
- Tooltips
- Durability Bar Color
- Item Tint
- Custom Item Models
- Worn (armor) models
- Other NeoForge client item extensions (armor tint/texture, arm pose, scope overlay, dropped item behaviour)

## Getting Started

Setup mirrors [Block Properties Modifiers](Block-Properties-Modifiers): an item modifier is a
`.json` and/or a `.png` file in the `item_modifiers` subfolder. (If only a `.png` is added, it is
assigned to the Item Tint property.)

The file goes in `assets/[namespace]/polytone/item_modifiers/[path].json`.

For example, to modify `supplementaries:quiver`, create
`assets/supplementaries/polytone/item_modifiers/quiver.json`.

## JSON Format

Once you have your Item Modifier json file you can add many attributes to it. All fields are
optional.

| Field | Type | Description |
|---|---|---|
| `colormap` | Colormap | Item model tint. Needs a model with `tint_index`. |
| `bar_color` | Colormap | Item durability bar color. |
| `rarity` | enum | Rarity of the item: `common`, `uncommon`, `rare`, `epic`. |
| `tooltips` | list of Components | Components, or components with positions, added to tooltips. |
| `removed_tooltips` | list of Regex | Regex strings used to figure out which components to remove. |
| `custom_models` | list of Custom Item Models | See [Custom Item Models](Custom-Item-Models-(CIM)). |
| `worn_model` | Model | Model rendered when the item is worn as armor. Inline, or a reference to a `custom_models` entry. See [Worn Models](#worn-models). |
| `armor_tint` | Colormap | Tints the worn armor layers. NeoForge only. |
| `armor_texture` | id (`namespace:path`) | Texture used for the worn armor layers. NeoForge only. |
| `arm_pose` | enum | Forces the player arm pose while holding the item, e.g. `item`, `block`, `bow_and_arrow`, `crossbow_hold`, `spyglass`, `toot_horn`, `spear`. NeoForge only. |
| `scope_overlay` | id | Override for the spyglass-style fullscreen scope overlay texture. NeoForge only. |
| `bob_as_entity` | boolean | Whether the dropped item bobs up and down. NeoForge only. |
| `spread_as_entity` | boolean | Whether stacked dropped items spread apart on the ground. NeoForge only. |

> [!IMPORTANT]
> Only `worn_model` works on both loaders. The remaining hooks rely on NeoForge's
> `IClientItemExtensions` and are ignored on Fabric.

Here is an example:

```json
{
  "colormap": "foliage_color",
  "bar_color": "damage",
  "rarity": "epic",
  "tooltips": [
    {
      "italic": true,
      "color": "green",
      "text": "Some Text"
    },
    {
      "position": 3,
      "component": {
         "bold": true,
         "color": "red",
         "text": "Some Other Text"
       },
    }
  ],
  "removed_tooltips": [
    "minecraft\\:"
  ]
}
```

In this example we give the item tint the existing `foliage_color` colormap. For the `bar_color` we
create a new `Colormap` with the built-in type of `damage` (see [Colormaps](Colormaps)), which
samples a colormap texture exactly the same way the normal durability color does, from 0 at no
damage to 1 at max damage. For tooltips we add a simple tooltip line and remove all the ones that
contain the keyword "minecraft:".

## Targeting

By default the file name is the target: `item_modifiers/quiver.json` targets
`supplementaries:quiver`. To target something else (a list, a `#tag`, or a regex), add a `targets`
field:

```json
{
   "targets": ["minecraft:emerald", "minecraft:iron_ingot"]
}
```

See **[Targeting](Shared-Concepts#targeting)** for the full rules.

## Colormaps

When adding Tint or Bar Colormaps you can, as usual, reference existing previously defined colormaps
like in the example above.

If you want, as in other places, you can also inline a colormap definition (read about them on the
[Colormaps](Colormaps) page as well as [Block Properties Modifiers](Block-Properties-Modifiers)).

When inlining, similarly to what was done in block modifiers, you'll have to place a texture file in
the same path as the `.json` file. Its name will have to be `[json_name].png` and/or
`[json_name]_bar.png`, depending on the colormaps that you added. When just adding one of the two,
adding a single texture called `[json_name].png` will also work.

> [!NOTE]
> If you DON'T add a json at all and just add a `.png` texture, like in Block and Fluid Modifiers, a
> modifier will be implicitly created using the default colormap type. A texture called
> `[item_name].png` becomes the item tint, using the default `biome_sample` colormap like blocks
> do. A texture called `[item_name]_bar.png` instead becomes the `bar_color` of item `[item_name]`,
> using the `damage` colormap type (same behavior as vanilla durability bar, read about it on the
> [Colormaps](Colormaps) page).

### Block items are not tinted by Block Modifiers

A _Block Modifier_ colormap only colors the block in the world, not its item form. Vanilla registers
an item tint for a short list of blocks only (grass block, short grass, fern, vine, the leaves, lily
pad), so anything else with a grayscale tintable texture shows up gray in the inventory. Add an
_Item Modifier_ with the same colormap and tint indexes to fix it.

### Item tints and the player position

Items have no world position, so a colormap reading position or biome (`o.temperature`, `o.downfall`,
`o.x`...) samples where the player stands and the icon changes color as you travel. Two ways to
get a fixed color:

- Set `use_player_position` to `false` on the colormap, so it returns its `default_color`.
- Give the item its own colormap with constant samplers, or just a flat color:

```json
{
  "targets": ["minecraft:dirt", "minecraft:grass_block"],
  "colormap": {
    "0": "#A47469",
    "1": "#7CBD6B"
  }
}
```

## Worn Models

The `worn_model` field lets an item render an arbitrary entity model when it is worn as armor
(helmet, chestplate, leggings, boots). The model is baked as a vanilla `HumanoidModel`, so it is
automatically posed with the wearer (walking, crouching, baby scaling, etc.).

> [!WARNING]
> Because it is a `HumanoidModel`, the model **must** declare all six humanoid bones (`head` with a
> `hat` child, `body`, `right_arm`, `left_arm`, `right_leg`, `left_leg`), even empty ones, or the
> bake will fail.

### Referencing a registered model

Models can be registered as their own files inside
`assets/[your namespace]/polytone/custom_models/[name].json`. These are baked through the game's entity
model pipeline, so model replacing mods like **EMF (Entity Model Features)** can hook them.

`assets/mypack/polytone/custom_models/wizard_robe.json`

```json
{
  "texture_size": [64, 32],
  "bones": {
    "head": {
      "cubes": [
        { "origin": [-4, -8, -4], "size": [8, 8, 8], "uv": [0, 0], "inflate": 1.0 }
      ],
      "children": {
        "hat": {
          "cubes": [
            { "origin": [-4, -8, -4], "size": [8, 8, 8], "uv": [32, 0], "inflate": 1.5 }
          ]
        }
      }
    },
    "body": {
      "cubes": [
        { "origin": [-4, 0, -2], "size": [8, 12, 4], "uv": [16, 16], "inflate": 1.0 }
      ]
    },
    "right_arm": {
      "pose": { "offset": [-5, 2, 0] },
      "cubes": [ { "origin": [-3, -2, -2], "size": [4, 12, 4], "uv": [40, 16], "inflate": 1.0 } ]
    },
    "left_arm": {
      "pose": { "offset": [5, 2, 0] },
      "cubes": [ { "origin": [-1, -2, -2], "size": [4, 12, 4], "uv": [40, 16], "inflate": 1.0, "mirror": true } ]
    },
    "right_leg": { "pose": { "offset": [-1.9, 12, 0] } },
    "left_leg":  { "pose": { "offset": [1.9, 12, 0] } }
  }
}
```

Then reference it from the item modifier:

`assets/mypack/polytone/item_modifiers/wizard_robe.json`

```json
{
  "targets": "minecraft:leather_chestplate",
  "worn_model": {
    "model": "mypack:wizard_robe",
    "layer_type": "humanoid"
  }
}
```

### Inlining a model

Instead of a string reference you can place the model definition directly in `model`. Inline models
are baked directly and are **not** visible to EMF, so use a reference if you need EMF compatibility.

```json
{
  "targets": ["minecraft:iron_helmet", "minecraft:golden_helmet"],
  "worn_model": {
    "model": {
      "texture_size": [64, 32],
      "bones": {
        "head": {
          "children": {
            "hat": {
              "cubes": [ { "origin": [-4.5, -9.5, -4.5], "size": [9, 3, 9], "uv": [0, 0] } ]
            }
          }
        },
        "body": {}, "right_arm": {}, "left_arm": {}, "right_leg": {}, "left_leg": {}
      }
    }
  }
}
```

### Fields

- `model`: either a string id pointing at a `custom_models` entry, or an inline model definition.
- `layer_type`: which armor layer this applies to. Optional, defaults to `humanoid`. Use
  `humanoid_leggings` for the leggings piece.

The model definition itself uses these fields:

| Field | Type | Default | Description |
|---|---|---|---|
| `texture_size` | `[width, height]` | `[64, 32]` | Size of the model texture. |
| `bones` | map | | Map of bone name to bone. Top level bones must be the six humanoid bones. |

Each bone:

| Field | Type | Default | Description |
|---|---|---|---|
| `pose` | object | | `{ "offset": [x,y,z], "rotation": [x,y,z] }`. Rotation is in **degrees**. Optional. |
| `cubes` | list | | List of boxes (see below). Optional. |
| `children` | map | | Nested bones, same format (recursive). Optional. |

Each cube:

| Field | Type | Default | Description |
|---|---|---|---|
| `origin` | `[x,y,z]` | | Corner of the box (vanilla `addBox` origin). |
| `size` | `[x,y,z]` | | Size of the box. |
| `uv` | `[u,v]` | `[0,0]` | Texture offset. |
| `inflate` | number | `0` | Outward inflation of the box. |
| `mirror` | boolean | `false` | Whether to mirror the texture. |

## Other Client Extensions (NeoForge only, if needed on fabric request them to me)

On NeoForge these extra fields drive the matching `IClientItemExtensions` hooks. They are ignored on
Fabric.

```json
{
  "targets": "minecraft:netherite_chestplate",
  "armor_tint": "foliage_color",
  "armor_texture": "mypack:textures/models/armor/custom.png",
  "arm_pose": "spyglass",
  "scope_overlay": "mypack:textures/misc/custom_scope.png",
  "bob_as_entity": false,
  "spread_as_entity": false
}
```

- `armor_tint` is a `Colormap` (same as `bar_color`), sampled per armor layer.
- `armor_texture` replaces the texture used for every worn armor layer of the item.
- `arm_pose` forces the holding pose; values match the vanilla `ArmPose` names lowercased.
- `scope_overlay` replaces the fullscreen overlay drawn while aiming (spyglass-style items).
- `bob_as_entity` / `spread_as_entity` control how the item behaves as a dropped entity.
