# Gui Modifiers

Gui Modifiers let you tweak many aspects of a GUI.

These include:
* Moving slots
* Adding images
* Changing a slot's highlight color
* Moving some specific GUI elements
* Applying any of the above conditionally, e.g. only for a specific villager profession

Gui Modifiers were a feature from 'Slotify'. It has since been merged into Polytone; you can also refer to its [old wiki page here](https://github.com/MehVahdJukaar/slotify/wiki/How-to-use-Slotify).

## Getting Started

The file goes in `assets/[your namespace]/polytone/gui_modifiers/[name].json`.

You can name them whatever you want, since those ids aren't used, but you'll need **ONE PER GUI** you want to target.

Here is an example of a simple gui modifier. A more in depth explanation follows:

```json
{
  "target_type": "menu_id",
  "target": "generic_9x3",
  "slot_modifiers": [
    {
      "slots": "27->62",
      "x_offset": 0,
      "y_offset": 7
    }
  ],
  "sprites": [
    {
      "x": -8,
      "y": -8,
      "z": -500,
      "width": 16,
      "height": 16,
      "texture": "minecraft:icon/accessibility"
    }
  ]
}
```

This is a simple gui modifier for the normal chest. It places a 16x16 sprite of the minecraft accessibility icon texture in the middle of the screen, and offsets the entire player inventory by 7 pixels to the bottom.

## JSON Format

Each modifier can contain these fields:

| Field | Type | Description |
|---|---|---|
| `target_type` | enum string | GUI targeting strategy |
| `target` | string | Information on the GUI to target |
| `slot_modifiers` | list | Slot modification logic |
| `widget_modifiers` | list | Button modification logic |
| `special_offsets` | object | Some special offset parameters for some specific GUIs |
| `title_x_offset` | integer | Screen title x offset |
| `title_y_offset` | integer | Screen title y offset |
| `label_x_offset` | integer | Screen label x offset |
| `label_y_offset` | integer | Screen label y offset |
| `title_color` | color (hex) | Title color |
| `label_color` | color (hex) | Label color |
| `sprites` | list | Extra images to render on the Screen |
| `texts` | list | Extra text strings to render |
| `condition` | expression | *(1.21.1+)* Only apply this modifier while the [Scripting Expression](Scripting-Expressions) is truthy |

### Target Type

The `target_type` is used to determine which GUI to target.

When it comes to GUI, the game uses two concepts:
* Screens: represent what a player actually sees.
* Menu: a server side abstraction that handles Slots and communicates them to its own Screen.

Different targeting strategies are thus required, as not all Screens have a Menu, and only Menus have a unique Registry ID associated with them. Both of them can have unique classes.

Here is what each of the target types are:

| `target_type` value | Required `target` Content | Can modify slots? |
|----|-----|---|
| `menu_class` | Obfuscated full class path of target Menu class | yes |
| `menu_id` | Registry name of the Menu you are targeting | yes |
| `screen_title` | Screen title's translation key | no |
| `screen_class` | Obfuscated full class path of target Screen class | no |

> [!NOTE]
> All the `_class` types can also work with non obfuscated / non fully qualified class paths in some circumstances.

Below is an example for each.

The `target` field defines which GUI is being targeted. When `menu_class` is the target type, you will need the obfuscated class path like shown below:
```json
    "target_type": "menu_class",
    "target": "net.minecraft.class_1723"
```

If the `target_type` is set to `menu_id`, you will need to use one of the predefined GUI names as the `target`. The full list can be found [further down](#vanilla-menu-registry-id-target-list).
```json
    "target_type": "menu_id",
    "target": "generic_9x6"
```

When using `screen_title` as your `target_type` you can either use translation strings or the screen name shown ingame as the `target`.
```json
    "target_type": "screen_title",
    "target": "container.enderchest"
```

The `target_type` `screen_class` refers to specific screen classes and needs the screen class name as the `target`.
```json
    "target_type": "screen_class",
    "target": "net.minecraft.client.gui.screen.inventory.SignEditScreen"
```

> [!NOTE]
> `screen_title` takes priority when layered with `menu_id`.

### Slot Modifiers
Slot modifiers can be used to tweak the position of the specified GUI's slots on screen.

> [!NOTE]
> The square brackets denote a list, meaning you can define multiple modifiers in the same `slot_modifiers` field.

Here is a list of all the parameters and their use:

| Field | Type | Description |
|---|---|---|
| `slots` | int / array / string | Slots (ids) to target |
| `target_x` | integer | Screen slot coordinate in X |
| `target_y` | integer | Screen slot coordinate in Y |
| `x_offset` | integer | Screen X pixel offset |
| `y_offset` | integer | Screen Y pixel offset |
| `color` | color (hex) | Slot highlight primary color (1.21.1 and below only) |
| `color2` | color (hex) | Slot highlight secondary color (1.21.1 and below only) |

Each slot has a unique number assigned to it. For figuring out which slot has which number, you can use [this website](https://web.archive.org/web/20241129034336/https://wiki.vg/Inventory).

They can be defined either as an integer,
```json
    "slot_modifiers": [
      {
        "slots": 0,
        "x_offset": -20,
        "y_offset": 22
      }
    ]
```

as an array of integers,
```json
      "slot_modifiers": [
        {
          "slots": [1,2,3,4],
          "x_offset": 27,
           "y_offset": -11
        }
      ]
```
or as a string formatted as "[from slot]->[to slot]".
```json
    "slot_modifiers": [
        {
          "slots": "5->8",
          "x_offset": 36,
          "y_offset": -1,
          "color": "#696969",
          "color2": "#tf67hj"
        }
      ]
```
Slots can also be moved and targeted with `target_x` and `target_y`. The integer is the coordinates of the top left pixel of the slot measured from screen center. Target X and Y might also be used to move slots without IDs, for example slots added by other mods (if their slots are anchored to the center of the screen, that is).
```json
    "slot_modifiers": [
        {
          "target_x": 134,
          "target_y": 68,
          "x_offset": 78,
          "y_offset": 15,
        }
      ]
```
The specified slots' locations on the screen can be modified using `x_offset` and `y_offset` with an integer representing the offset in screen pixels.

Their hover color can be changed using `color`, `color2` and the #hexcode as a string. This is also needed if your modified slots are outside of the normal GUI boundary and sit on other sprites.

The `special_offsets` currently only includes `player` (the survival inventory player model), which can be modified in the same way as slots (excluding color).
```json
    "special_offsets": {
      "player": {
        "x_offset": 35,
        "y_offset": 0
       }
    }
```

Special offset values are `x_offset`, `y_offset`, `z_offset` and `scale`. Not all might be used in a particular setting.

### Sprites
Sprites are useful for appending further textures in inventories. They use `x`, `y` and `z` to determine the position on screen.
```json
    "sprites": [
      {
        "x": -102,
        "y": -95,
        "z": -200,
        "width": 204,
        "height": 190,
         "texture": "minecraft:icon/accessibility"
      }
    ]
```
`z` (1.21.5 and below) determines the layer on which the texture is placed, ranging from -200 to 200. Use -200 if items should appear on top of the custom sprite.

`depth` (1.21.8+) is the depth position in the gui render stack. See the [Depth Target](#depth-target) section.

`width` and `height` determine the size of your sprite. It is recommended to use the actual size of your texture to get accurate pixel sizes.

The `texture` path is the same as in vanilla, so it's a relative path pointing to a .png in your `assets/textures/gui/sprites` folder.

> [!IMPORTANT]
> It **must** be in that folder or one of its subfolders.

### Widget Modifiers
Widget modifiers let you customize buttons such as the 'sign' button in the book and quill screen. They are split into target parameters and modifiers: the former are used to find the button that you want to modify, and the latter to modify the button.

These are used to target the button's upper left corner. The coordinates are measured in pixels, originating from the center of the screen.
```json
    "widget_modifiers": [
      {
        "target_x": 2,
        "target_y": 2,
        "target_message": "done",
        "target_width": 4,
        "target_class_name": "Button",
      }
    ]
```
`target_message` is used to select the specific Button with this label.
`target_width` is used to specify the size of the targeted button.
`target_class_name` specifies the targeted button via class names.

`x_offset` and `y_offset` are used to offset the targeted button like slots.
`width_increment` modifies the width of the targeted button.
```json
    [
      {
        "x_offset": 5,
        "y_offset": 4
        "width_increment": 4
      }
    ]
```

### Text Strings

Very similar to sprites. They have the following fields:
- `text`: a Component of text. As such it can contain stuff like styles, bold, and formatting
- `x`, `y`, `z`: position on screen. `z` is only on 1.21.5 and below
- `depth` (1.21.8+): depth position in gui render stack. See the [Depth Target](#depth-target) section
- `centered`: if it should be rendered centered on the given coords
- `color`: text color

### Condition

*(1.21.1+)* `condition` is a [Scripting Expression](Scripting-Expressions) that gates the whole modifier: it is only applied while the expression evaluates to a truthy (non-zero) value. It is evaluated when the screen opens.

The main use is **per-entity screen textures**. When a menu is opened by right-clicking an entity, `global.lastInteractedEntity` gives you that entity, so you can branch on its profession, type, biome and so on. Always guard the access with `global.hasInteracted()`, since dereferencing it when no entity is present makes the whole expression fail.

Here a custom background sprite is only drawn on a **Cleric** villager's trade screen:
```json
{
  "target_type": "menu_id",
  "target": "merchant",
  "condition": "global.hasInteracted() && global.lastInteractedEntity.profession() == 'minecraft:cleric'",
  "sprites": [
    {
      "x": -88,
      "y": -83,
      "width": 176,
      "height": 166,
      "texture": "my_pack:cleric_trades_bg"
    }
  ]
}
```

You can target the same GUI with several modifiers, each with its own `condition` (e.g. one per profession); every matching one is applied.

### Expression Values

*(1.21.1+)* The numeric fields of `sprites`, `texts`, `overlays` and blit modifiers accept **either a plain number (as before) or a [Scripting Expression](Scripting-Expressions) string**. Expression values are re-evaluated every frame, so they can animate or react to game state. This covers a sprite's `x`, `y`, `width`, `height`, `z`, a text's `x`, `y`, `z`, and the `x_inc`/`y_inc`/`z_inc`/`width_inc`/`height_inc`/`u0`/`v0`/`u1`/`v1` increments. (Colors stay plain hex.)

```json
    "sprites": [
      {
        "x": "-8 + 4*sin(global.time/5)",
        "y": -8,
        "width": 16,
        "height": 16,
        "texture": "minecraft:icon/accessibility"
      }
    ]
```

### Title Offset
`title_x_offset` and `title_y_offset` move the title text of the GUI/screen.
```json
      "title_x_offset": -14,
      "title_y_offset": 20
```

### Label Offset
`label_x_offset` and `label_y_offset` move the label text of the GUI/screen.
```json
      "label_x_offset": -14,
      "label_y_offset": 20
```

### Depth Target

This section explains how to specify the `depth` value of Text Strings and Sprites of a Gui Modifier.

This concept comes from 1.21.8+, due to the huge gui internal changes that the game went through. The game no longer renders GUIs in 3d, and hence a z coordinate doesn't make sense anymore. Instead we have to define a `strata` and a `node`. Here is an example:

```json
{
  "depth": {
    "strata": 1,
    "node": 0,
    "add_above": true
  }
}
```
The way this works is that the game creates a list of strata. Each strata has a list of nodes. All these represent the render order. It's a double layered hierarchical system essentially. With a depth target you target a specific node in a strata and have the option to add your stuff right below it or above it.

## Vanilla Menu Registry ID target list

* `generic_9x1`
* `generic_9x2`
* `generic_9x3`
* `generic_9x4`
* `generic_9x5`
* `generic_9x6`
* `generic_3x3`
* `anvil`
* `beacon`
* `blast_furnace`
* `brewing_stand`
* `crafting`
* `enchantment`
* `furnace`
* `grindstone`
* `hopper`
* `lectern`
* `loom`
* `merchant`
* `shulker_box`
* `smithing`
* `smoker`
* `cartography_table`
* `stonecutter`

## Cheatsheet

A list of the most commonly used GUI targets.

| GUI Name | Target Type | Target |
|---|---|----|
| Survival Inventory | menu_class | `net.minecraft.class_1723` or `InventoryMenu` (newer versions) |
| Creative Inventory | menu_class | `net.minecraft.class_481` or `ItemPickerMenu` (newer versions) |
| Chest | menu_id | `generic_9x3` |
| Double Chest | menu_id | `generic_9x6` |
| Horse Menu | menu_class | `net.minecraft.class_1724` or `HorseInventoryMenu` |
| Ender Chest (uses slot modifiers from `generic_9x3`) | screen_title | `container.enderchest` |

> [!TIP]
> Some screens use the name of the entity as their title. You can use that as a target to have stuff like per entity aware screen textures.

Also, for some class targets you might need to use their obfuscated fully qualified name. Get it here:

https://linkie.shedaniel.dev/mappings?namespace=mojang_srg&version=1.19.2&search=HorseInventoryMenu&allowClasses=false&allowFields=false&translateMode=none
