# Creative Tab Modifiers

Creative Tab Modifiers let you edit the contents of a creative tab. You can:

- Add new items (at a specific position)
- Remove existing items
- Change the tab icon
- Add a search bar
- Change the background texture
- Add a whole new tab
- Hide a tab entirely (WIP)

> [!NOTE]
> Several fields take an _Item_ or an _Item Stack_. An Item Stack is an item plus its count and its
> NBT/Components, the same concept used in loot tables and recipes (documented on the Official
> Minecraft wiki).

Item:
```json
{
 "some_item_field": "minecraft:dirt"
}
```

Item Stack:
```json
{
 "some_itemstack_field": {"id":"minecraft:dirt", "count": 1, "components": {} }
}
```

## Getting Started

The file goes in `assets/[namespace]/polytone/creative_tab_modifiers/[path].json`.

For example, to modify `minecraft:combat`, create
`assets/minecraft/polytone/creative_tab_modifiers/combat.json`.

## JSON Format

All fields are optional.

| Field | Type | Description |
|---|---|---|
| `icon` | Item or Item Stack | Modifies the tab icon |
| `can_scroll` | boolean | Whether the tab can scroll or not |
| `show_title` | boolean | Whether the tab has a title or not |
| `name` | Component | Tab name |
| `removals` | list | A list of `Item Predicates` (see below) that determine which items to remove |
| `additions` | list | A list of `Item Additions` (see below) that determine which items to add |
| `targets` | id list | A list of ids to use for explicit targeting |
| `search_bar` | boolean | Forge Only. Whether the tab has a search bar |
| `search_bar_width` | number | Forge Only. Search bar width |
| `background` | resource location | Forge Only. Background texture location |
| `tabs_image` | resource location | Forge Only. Tabs background texture location |
| `before_tabs` | id list | Forge Only. A list of creative tab ids that should come before this tab is added |
| `after_tabs` | id list | Forge Only. A list of creative tab ids that should come after this tab position |
| `create_new` | boolean | Registers a new tab with the id of this modifier. Newer way of doing things, you don't need the csv with this. Incompatible with `targets` and `removals` |

Here is an example of how a basic modifier could look:

```json
{
  "removals": [
    {
      "type": "tag_match",
      "tag": "swords"
    }
  ],
  "additions": [
    {
      "items":[
       "minecraft:diamond",
       {
        "id":"minecraft:diamond_hoe",
        "components":{
          "minecraft:custom_name":"\"bro\""
        }
       }
      ]
    },
    {
      "items": "Minecraft:dirt"

    }
  ],
  "after_tabs": [
     "minecraft:combat"
  ]
}
```

### Removals

The `removals` block contains a list of _Item Predicate_ objects.

Each predicate is essentially a _Tester_ that returns True or False when queried with an item.
These are used to determine WHICH item to target (in this case remove).

Each _Item Predicate_ has the following syntax:

| Field | Description |
|---|---|
| `type` | The type of the predicate |
| `[value]` | The value(s) of the predicate. Each predicate type has its own and they are listed below |

Here is a list of all the types you can use:

| Predicate name | Value(s) | Description |
|---|---|---|
| `or` | `predicates`. A list of Item Predicate objects | Returns true if just one of its predicates is true |
| `and` | `predicates`. A list of Item Predicate objects | Returns true if any predicate is true |
| `not` | `predicate`. A single predicate object | Returns true if that predicate is false |
| `tag_match` | `tag`. An item tag | Returns true if an item belongs to that tag |
| `items_match` | `items`. A list of Items | Returns true if an item is contained in that list |
| `itemstack_match` | `itemstack`. An Item Stack (using vanilla syntax) | Returns true if an item matches the entire itemstack, this includes its NBT |
| `id_match` | `namespace`, `path`. Two Regular Expression strings. Only one is required | Returns true if the item id's namespace and path both match those regular expressions |
| `true` | None | Matches all items |

Here is an example defining a predicate that targets all items that do **not** contain "block" in their
name:

```json
{
  "type": "not",
  "predicate": {
    "type": "id_match",
    "path": "block"
  }
}
```

```json
{
  "type": "items_match",
  "items": [
    "minecraft:dirt",
    "minecraft:stone"
  ]
}
```

### Additions

The `additions` block contains a list of _Item Addition_ objects.
The purpose of each of these is to determine WHICH items to add and WHERE to add them.

An _Item Addition_ object has the following syntax:

| Field | Description |
|---|---|
| `items` | A list or single of either an Item or an Item Stack to be added to the tab. A single tag will also work. |
| `before` | Optional, boolean. Whether to add these items before or after the items targeted by `predicate` |
| `predicate` | Optional. An _Item Predicate_ (explained above). Determines before or after which item these items will be added |
| `inverse` | When true will add all registered items except what's inside the `items` field |

The _Item Predicate_ object from before is reused here, see it above.

If `predicate` is left out, the items will be added at the end of the tab.

Here is an example of some items added after the Iron Axe item:

```json
{
  "items": [
     "iron_shovel",
     "iron_sword"
  ],
  "before": false,
  "predicate": {
    "type": "items_match",
    "items": [
      "minecraft:iron_axe"
    ]
  }
}
```

### Icon

The `icon` field takes a single itemstack.

## Targeting

By default the file name is the target: `creative_tab_modifiers/combat.json` targets
`minecraft:combat`. To target something else (a list, a `#tag`, or a regex), add a `targets` field
containing a list of valid creative tab ids:

```json
{
   "targets": ["minecraft:combat", "minecraft:building_blocks"]
}
```

See **[Targeting](Shared-Concepts#targeting)** for the full rules.

## Custom Creative Tabs

Polytone lets you register custom Creative Tabs via resource pack.

> [!IMPORTANT]
> This section only explains how to register them. To actually configure them properly you will
> HAVE to also add a Creative Tab Modifier that adds items to them, otherwise they won't show up.
> It's recommended to also add a `name` field to their modifier to give them a proper display name.

> [!WARNING]
> One known side effect is that tabs will **not** get un-registered once you disable a pack that adds
> them, and they WILL require a game reboot.
>
> Moreover, if you have access to mods like KubeJS it is recommended to register your Creative Tabs
> there instead.

### Registering

To create new tabs there are 2 ways: the old way with a csv file, and the new one using
`create_new` in the creative tab modifiers themselves.

Csv method: in older versions, to register tabs simply add a list of comma separated creative tab
names in `assets/[your namespace]/polytone/creative_tabs.csv`.

Here is an example:

```csv
bows,
scary_items,
greg_stuff
```

This will register those 3 creative tabs under YOUR PACK namespace. This means that to reference
them you'll need to call them with their fully qualified id `[your namespace]:[creative tab name]`.
Say for example that your pack is called `my_pack`, then the creative tab id will be something like
`my_pack:scary_items`.
