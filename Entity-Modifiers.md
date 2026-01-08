# Entity Modifiers

This is a new 1.21.11 feature (for now) that allows you to make **Entity Models** emit **Particles**

<img width="618" height="361" alt="image" src="https://github.com/user-attachments/assets/0d6abef0-3868-4045-8934-75369119bde3" />


The file will have to be in `assets/[entity namespace]/polytone/entity_modifiers/[entity name].json`.

Alternatively, if you want to manually specify your targets you can place this json in `assets/[your pack namespace]/polytone/biome_modifiers/[some name].json` (Any path will work but this is recommended to avoid overwriting Implicit defined targets).

Then you can add the `targets` field to the json containing a list of valid Biome ids as follows:

```json
{
   "targets": ["minecraft:zombie", "minecraft:pig"]
}
```

## Json Syntax

Syntax of these ones is extremly simple so I wil be showcasing it with an example.

```json
{
  "emitters": [
     {
        "bone": "left_hand",
        "particle": "minecraft:flame",
        "chance": "1",
        "count": "1"
        "y": "0.5",
        "dy": "0.1"
     }
  ]
  "bone": "left_arm"
  "particle":
}
```

The `bone` field is the bone name in your model that the particles should spawn at. If your model has nested bones you can reference them like this `"left_arm.left_hand.thumb"`.

The `chance` and `count` are optional fileds that can hold an Entity Scripting Expression (see its page). Together with these two you can also set the following fields, just like in Particle Modifiers:
`x`, `y`, `z`, `dx`, `dy`, `dz`, `r`, `g`, `b`, `a`, `roll`, `size`, `custom`.

Also note that position and direction are relative to the model part. if a model part **own coordinates**, not the world coordinate. thats's why the zombie arm needs to have `dy` instead of `dz` to shoot foward as the arm itself is rotated!

