# Item Modifiers

With these files you'll be ableto modify some visual property of an Item. These include:

- Item Rarity
- Tooltips
- Durability Bar Color
- Item Tint

## Getting Started

To start you'll do exactly what you did with _Block Properties Modifiers_.

Here too you'll need a `.json` and or a `.png` file in the `/item_modifiers` subfolder.
(If only a png is added this will be assigned to the Item Tint property)

First you'll need to create a `.json` file in your resource pack folder in `assets/[item namespace]/polytone/item_modifiers/[item name].json`.

Say for example the block you want to edit is `supplementaries:quiver`, then the file will be `assets/supplementaries/polytone/item_modifiers/quiver.json`

### Explicit targeting

Alternatively, if you want to manually specify your targets items or need to target more than one, you can place this json in `assets/[your pack namespace]/polytone/item_modifiers/[some name].json` (Any path will work but this is recommended to avoid overwriting Implicit defined targets).
Useful if you want yo modify more than 1 target for the same json.

Then you can add the `targets` field containing a list of valid item ids to the json as follows:

```json
{
   "targets": ["minecraft:emerald", "minecraft:iron_ingot"]
}
```

### Json Format

Once you have your _Item Modifier_ json file you can add many attributes to it.

|parameter | explanation |
|--|--|
|`colormap`| A `Colormap` to be used for item model tint. Needs a model with `tint_index`|
|`bar_color`| A `Colormap` to be used for item durability bar color |
|`rarity`| Rairty of the item. Can be `common`, `uncommon`, `rare`, `epic` |
|`tooltips`| A list of `Components` to be added to tooltips|
|`removed_tooltips`| A list of Regex Strings that will be used to figure out which components to remove|

As usual all parameters are optional.

Here's an example:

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
    }
  ],
  "remove_tooltips": [
    "minecraft\\:"
  ]
}
```

In this example we are giving that item tint the existing `foliage_color` colormap.
As for the `bar_color` we are creating a new `Colormap` with the builit-in type of `damage` (see [Colormaps section](https://github.com/MehVahdJukaar/polytone/wiki/Colormaps)) which will sample a colormap texture exactly in the same way that normal durability color does, so from 0 at no damage to 1 at max damage.
For tooltips we are adding a simple tooltip line and removing all the ones that contain the keyword "minecraft:"

If you want to use colormaps it is recommended to refer to its appropriate section as well as read on the Scripting page