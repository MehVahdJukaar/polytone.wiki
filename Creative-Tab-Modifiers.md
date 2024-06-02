# Creative Tab Modifiers

This feature allows you to edit the content of a creative tab. This inclues:

- Adding new items (at a certain position)
- Removing existing items
- Changing icon (WIP)
- Adding a new tab (WIP)
- Removing a tab entirely (WIP)

Getting Started
To start you'll need to create a .json file in your resource pack folder in `assets/[tab namespace]/polytone/creative_tab_modifiers/[tab name].json`.

This will implivitly target a tab with the ID `[tab namespace]:[tab name]`

Alternatively you can explicitly define the target tab(s) in the json iteself using the `target` block. When doing so its recommended to place this file in `assets/[your namespace]/polytone/creative_tab_modifiers/[your tab modifier name].json`

Json content
Here are all the parameters that you can include in your modifier. All fields are optional

| field | explanation|
|---|----|
|`icon`| An ItemStack. Will modify the tab icon (NYI) |
|`removals`| A list of `Item Predicates` (see below) that will determine which items to remove|
|`additions`| A list of `Item Additions` (see below) that will determing which items to add|
|`targets`|A list of IDS to use for explicit targeting|