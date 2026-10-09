# Custom Item Models (CIM)

CIM lets you assign multiple arbitrary models to any item, chosen by the item's components, similar to how bows work.

> [!NOTE]
> This feature is exclusive to **1.21.1**. It relies on that version's new components, and was removed in 1.21.4 once Mojang added a very similar thing. On **1.21.4+** you don't need CIM: you can replicate every aspect of it using the new vanilla model system. It won't be as convenient, but it's fully possible.

Some examples:

- assign a model to named items
- assign a model to items with a certain enchant

The system uses the vanilla Component system, so it's automatically compatible with ANY mod item and its associated components. Whatever item you are holding, if it has variants (different names, properties, or data associated to it) you can give each combination a different model.

The syntax of a _Component Map_, used throughout this page, is documented on the [Official Minecraft Wiki](https://minecraft.wiki/w/Data_component_format#List_of_components).

## Getting Started

You have two ways to add custom item models:

- via _Item Modifiers_
- via the `custom_item_models` folder

## In Item Modifiers

You can define a custom item model list directly in your item modifiers by adding the `custom_models` field, which contains a LIST of model overrides.

Here is an example:

```json
{
  "custom_models": [
    {
      "model": "my_namespace:item/awesome_staff",
      "components": {
        "minecraft:custom_name": "\"awesome_staff\""
      }
    },
    {
      "model": "my_namespace:item/staff",
      "components": {
        "minecraft:custom_name": "\"staff\""
      },
      "stack_count": 1
    }
  ]
}
```

Here we assign 2 models to an item: one when it is renamed to "awesome_staff" and one when renamed to "staff". The `custom_models` field houses a list of Model Overrides, each with the following syntax:

| Field | Type | Description |
|---|---|---|
| `model` | Resource Location | The location of the model file to apply (remember to add *that* to your pack) |
| `components` | Component Map | The components the item needs to have to match. Note that the item can have other components too |
| `stack_count` | integer | Required item stack count |
| `name_pattern` | Regex string | A regex pattern that will match the item custom name. Only use this if you really need it, as it's slower. For an exact match use the component name instead |
| `entity_nbt` | NBT | A partial entity NBT which the holding entity will need to have for this model to be applied (can contain partial matches) |
| `item_nbt_components` | map | A map of component types to NBT. The NBT is gotten from one of the few "custom_data" component types in the game which contain NBT. Can contain partial matches |
| `expression` | [Legacy math expression](Scripting-Expressions#legacy-math-expressions) | A legacy math expression for further filtering, scripting is not supported here. Notably you can use the `DAMAGE` variable here to filter items with a range of damage values. The expression evaluates to true when its output is not zero |

> [!TIP]
> Try to avoid the last 3 fields (`entity_nbt`, `item_nbt_components`, `expression`) when possible, as those must be checked every render tick for all your models for a specific item. Using just `components` is much faster, especially when one item has many models.

> [!NOTE]
> You can **not** use the auto-generated `generated` model type here. Only references to actual model files.

## In Custom Item Models Folder

This alternative method exists simply to make it easier and cleaner for pack makers to add models. It also helps because Item Modifiers can target multiple items at once, which makes them a bit less intuitive and suited for this task.

The file goes in `assets/[your namespace]/polytone/custom_item_models/[name].json`.

The file name and namespace have little importance here.

Here is an example:

````json
{
  "item": "minecraft:leather_chestplate",
  "model": "generated",
  "components": {
    "minecraft:dyed_color": {
       "rgb": -1
     }
  }
}
````

The JSON syntax is the same as the one seen above in item modifiers, with the addition of the `item` field which specifies the only target.

| Field | Type | Description |
|---|---|---|
| `item` | Resource Location | Target item that will have this model |
| `components` | Component Map | A Component Map containing all the components and their values. Each of them will need to match what an item has for the model to be applied |
| `model` | Resource Location | Path to the model file. When left to `generated`, the mod automatically generates a flat item model for you, provided you have a texture file |
| `stack_count` | integer | Required item stack count |
| `name_pattern` | Regex string | A regex pattern that will match the item custom name. Only use this if you really need it, as it's slower. For an exact match use the component name instead |
| `entity_nbt` | NBT | A partial entity NBT which the holding entity will need to have for this model to be applied |
| `item_nbt_components` | map | A map of component types to NBT. The NBT is gotten from one of the few "custom_data" component types in the game which contain NBT. Can contain partial matches |
| `expression` | [Legacy math expression](Scripting-Expressions#legacy-math-expressions) | A legacy math expression for further filtering, scripting is not supported here. Notably you can use the `DAMAGE` variable here to filter items with a range of damage values. The expression evaluates to true when its output is not zero |

As explained above, the `generated` model can be used as a shorthand to avoid manually adding a model json. For it to be valid, simply add a `.png` file with the same name as your `.json` in the same directory.

## Tips

- If you want a specific item to only appear when on your head or maybe in the inventory, you can use a `separate_transform` model. Check that out on the [Extra Features & Tweaks](Extra-Features-&-Tweaks) page.

- If you want to easily see what the Components of an item are, you can use the `/data get` command on your player or a dropped item. Component syntax is the same as anywhere else in the game, such as in recipes, so those are another place where you can find examples.

- When not using the `generated` model type, remember that you will have to manually add a model file in your resource pack.

## NBT match example

This field is used to **partially** match one of the CustomData component types (components that hold NBT). This must **only** be used when partial matching is needed. If an exact match is needed you should use the `components` block normally.

The components that this applies to in vanilla are `custom_data`, `entity_data`, `block_entity_data`, and `bucket_entity_data`. Mods might add more.

Here is an example:

```json
{
  "item": "minecraft:salmon_bucket",
  "model": "my_namespace:item/my_custom_model",
  "item_nbt_components": {
     "minecraft:bucket_entity_data": {
       "age": 0
     }
  }
}
```
