Very WIP section.

All this is likely to heavily change in format 

This feature allows you to give custom models to items. Only works in 1.21 and system is based of the game Components system.
You will have to get familiar with _that_ one first and you can do so on the official Minecraft wiki.


You can add a cusotm item model by adding a json file in `custom_item_models` directory. A file can look as follows:

```json
{
  "item": "minecraft:emerald",
  "overrides": [
    {
      "model": "minecraft:item/test",
      "components": {
        "minecraft:custom_name": "\"test\""
      }
    }
  ]
}
```

This examples adds a single model override to emerald item. The override object contains a list of single overrides.
Each of them has a model path, which is simply the model that will be used and will NEED to be added to your resource pack, and a `components` block which will contain the components the item needs to have to match the predicate.

also you might need to reload the pack twice for these to work