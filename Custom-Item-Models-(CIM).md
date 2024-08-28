# Custom Item Models (CIM)

With CIM you'll be able to assing multiple arbitrary models to any items, similar to what bows do.

Some example are:

- Assing a model to named items
- Assing a model to items with a certain enchant

The system uses the vanilla Component system and is thus automatically compatible with ANY mod item and their associated components.

This means that watever item you are holding, if it has variants (being with different names, properties or data associated to it) you can give EACH of their combination a different model!

## Getting Started

You have two ways to add custom item models:

- via _Item Modifiers_
- via `custom_item_models` folder

### In Item Modifiers

You can define a custom item model list directly in your items modifiers. Syntax of your _Item Modifier_ `.json` can be as follows:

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
      }
    }
  ]
}
```

In this example we are assinging 2 models to an item when it is renamed to "staff" or "awesome_staff"

As you can see the file contains a `custom_models` field which houses a list of Model Overrides.
A Model override has the following syntax:

- `model`: the location of the model file to apply (remember to add *that* to your pack)
- `components`: the components the item needs to have to match. Note that the item can have other components too.


### In Custom Item Models Folder

This alternative method to defining CIM exist simply to make it easier and cleaner for pack makers to add models. Also the fact that Item Modifiers can target multuple items at once make them a but less intutive and suited for this task.

To start you will simply need to define a .json file in

