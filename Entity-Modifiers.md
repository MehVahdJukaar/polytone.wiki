# Entity Modifiers

Entity Modifiers let you make **Entity Models** emit **Particles**.

> [!NOTE]
> This feature is 1.21.11+ (for now).

<img width="618" height="361" alt="image" src="https://github.com/user-attachments/assets/0d6abef0-3868-4045-8934-75369119bde3" />

## Getting Started

The file goes in `assets/[namespace]/polytone/entity_modifiers/[path].json`.

For example, to modify `minecraft:zombie`, create
`assets/minecraft/polytone/entity_modifiers/zombie.json`.

## Targeting

By default the file name is the target: `entity_modifiers/zombie.json` targets `minecraft:zombie`.
To target something else (a list, a `#tag`, or a regex), add a `targets` field containing a list of
valid Entity ids:

```json
{
   "targets": ["minecraft:zombie", "minecraft:pig"]
}
```

See **[Targeting](Shared-Concepts#targeting)** for the full rules.

## JSON Format

For now Entity Modifiers just contain the `emitters` field.
Each entry in `emitters` defines a particle emitter attached to a model bone. All numeric values are
**Entity Scripting Expressions**. Position and velocity are evaluated in the bone's **local
coordinate space**, not world space, so rotated bones affect emission direction. EMF and ETF fields
are only relevant when those mods are present.

Here is a practical example:

```json
{
  "emitters": [
     {
        "bone": "left_arm",
        "particle": "minecraft:flame",
        "chance": "1",
        "count": "1",
        "y": "0.5",
        "dy": "0.1"
     }
  ]
}
```

And here is the full syntax:

| Field | Type / Default | Description |
|------|---------------|-------------|
| `bone` | `string` | Model bone where particles spawn. Nested bones can be referenced with dot notation (`arm.hand.thumb`). |
| `particle` | `identifier` or object | Particle type id from the particle registry, or an object carrying that particle's own options, as in [Particles With Options](Custom-Particle-Types#particles-with-options). |
| `target_texture` | `identifier` or Identifier list (optional) | Only apply this particle to model renderers that are using a specific (base) texture. |
| `target_etf_variant` | `int` or Int list (optional) | ETF variant index to match. |
| `target_emf_variant` | `int` or Int list (optional) | EMF variant index to match. |
| `max_distance` | `float` (default `32`) | Max distance from the camera after which the particle won't even attempt to spawn |
| `chance` | `expression` (default `1`) | Probability per tick that the emitter triggers. |
| `count` | `expression` (default `1`) | Number of particles spawned per trigger. |
| `x`,`y`,`z` | `expression` (default `0`) | Position offset relative to the bone's local coordinates. |
| `dx`,`dy`,`dz` | `expression` (default `0`) | Initial particle velocity in bone-local space. |
| `r`,`g`,`b`,`a` | `expression` (optional) | Color and alpha override. |
| `roll` | `expression` (optional) | Particle roll angle. |
| `size` | `expression` (optional) | Particle size multiplier. |
| `custom` | `expression` (optional) | Particle-specific custom parameter. |

The `bone` field is the bone name in your model that the particles should spawn at. If your model
has nested bones you can reference them like this: `"left_arm.left_hand.thumb"`.

The `chance` and `count` are optional fields that can hold an Entity Scripting Expression (see its
page). Together with these two you can also set the following fields, just like in Particle
Modifiers:
`x`, `y`, `z`, `dx`, `dy`, `dz`, `r`, `g`, `b`, `a`, `roll`, `size`, `custom`.

Also note that position and direction are relative to the model part, its **own coordinates**, not
the world coordinates. That's why the zombie arm needs to have `dy` instead of `dz` to shoot forward,
as the arm itself is rotated!

### How to view the bone names

Each model is made of `bones`, each bone can contain one or more cubes.
Bones are what you see as folders in Blockbench.

To view the vanilla bone names you can use third party programs or ask around, as many are known.
Even asking the developers is an option.
You could even use the Blockbench custom entity models plugin, but note that those were done by hand
and just look like the vanilla models and might not match at all what the game actually uses.

A better way to view the existing bones is through the use of the
[Entity Model Features Mod](https://www.curseforge.com/minecraft/mc-mods/entity-model-features/files/7400754)
which allows us to view the vanilla models ingame.

The instructions below work for EMF but you can also use them just to see what names vanilla uses.

When addressing EMF models try this:

1. First open the EMF settings screen, go to `> models > all models > {modelname} > export to .jem`,
   then look at your game log and see if there is any difference between the OptiFine format name
   mappings (which is the part names the .jem file will likely use) and the vanilla names. (e.g. most
   vanilla mobs use "leg1..." in OptiFine but the vanilla name is actually different!)

2. Once you are sure these parts are correct then there is one more thing to consider: ANY part that
   is not one of these parts that exist in the vanilla model may potentially have the prefix "EMF_"
   applied internally (you can verify this by turning on the setting to log model creation info and
   checking the final part names it prints upon closing the config, fyi they might only print
   properly if your model has animations) (fyi this may change soon in EMF)

3. Less likely to be an issue, if a part has multiple other parts with the same id, it may have any
   number of "#"'s added to the end of it (this can also be verified via the same steps above)

4. Lastly, some/most people name their top level .jem groups the same as the part they attach to
   (e.g. id="head" in the .jem attaches to part="head"), this can be confusing when needing to
   address its final layout. In this case the model layout in-game would look like this
   `head.EMF_head.EMF_child_of_head_in_the_jem`
