# Welcome to the Polytone Wiki!

Thanks for using Polytone. If you enjoy this mod, please remember to **add Polytone to your pack Optional Dependency section** or use the provided banner.

Polytone is a Forge, Fabric and Neoforge client side customization mod that allows you to customize many additional game visuals via Resource Packs.


**Keep Calm**
The mod can seem complex but this wiki is VERY in depth and will walk you through every aspect of it.

If you have any questions feel free to contact ME [HERE](https://discord.com/invite/qdKRTDf8Cv)


> [!IMPORTANT]
> **All the wiki pages are on the SIDEBAR to the right.** Don't forget to also click
> **_show more pages_** at the bottom of it.

## Introduction

Polytone is a Mod that allows you to tweak many visual aspects of the game.

To do so it **expands** the game **Resource Pack** system.

The mod not only offers backwards compatibility with old concepts originating from McPatcher such as Colormaps, Lightmaps and Custom Colors but also adds a bunch of its owns like Biome Variant Textures, Biome Properties, Block Sounds, Gui Modifiers, Particle Modifiers, File conditions and more!

## Example Pack
Having trouble following this wiki? Check out the mod example pack [HERE](https://github.com/MehVahdJukaar/polytone/tree/1.21/polytone_sample_pack).

Direct Download [HERE](https://raw.githubusercontent.com/MehVahdJukaar/polytone/1.21/polytone_sample_pack.zip)

Note that example pack just contains examples on a few concept. The wki is more rich in information. Still it should give you an idea of how stuff can be setup.

Finally, when in doubt, I suggest taking a look at the Existing Packs section on the curseforge page to see how other people have been doing stuff.

## How it works

The mod works by having _Modifier_ objects defined in .json files.
Each _Modifier_ will act on/be applied to an existing game obect such as Block, Item, Particle, Biome, Dimension and so on.
There can be more than one of these per game oblect.

Each _Modifier_ will be covered in detail in a dedicated wiki page.

## Core Concepts

Before diving into any single feature, read **[Shared Concepts](Shared-Concepts)**. Almost every
Polytone file is built from the same pieces, and that page covers them once so the feature pages
don't have to repeat them:

- [Identifiers](Shared-Concepts#resource-locations-identifiers): how you name things
- [Targeting](Shared-Concepts#targeting): how a file picks the block/biome/item it affects
- [Conditions](Shared-Concepts#conditions): loading only with certain mods, configs or versions
- [Priority](Shared-Concepts#priority): who wins when two files overlap
- [Modularity](Shared-Concepts#modularity-inline-vs-extract): writing a snippet inline vs. reusing it
- [Debugging a pack](Shared-Concepts#debugging-a-pack): a checklist for when nothing shows up

> [!IMPORTANT]
> Targeting, conditions and priority are used on **every** feature page. If a feature page tells you
> to "target" something, this is what it means.

<details>
  <summary>Working with JSON and resource packs (click me)</summary>

### Json Files

The mod makes extensive use of Json files. These is what the game already uses for the entire data and resource system, for example when adding models or recipes. 

If you are however not accustomed to datapacks or resource packs be sure you are using a **TEXT EDITOR** with **JSON SYNTAX HIGHLIGHT**.

Some of these are:
- Atom
- VsCode
- Notepad++ with Json syntax plugin
- Sublime Text

Json syntax is not something exclusive to MC and its is recommened you get comfortable with it (you can look it up online).

For example, some important concepts to have clear are how lists are defined (enclosed by `[]` brackets) or how objects are defined (anything inclused by `{}` brackets)

### Neoforge/Forge models

If you are using forge or neoforge remember that IT itself has a bunch of customization of its own so check out this page first.
https://docs.neoforged.net/docs/resources/client/models/

</details>


### Resource Packs

Polytone is Resource Pack based. If you dont know what a resource pack is or never made one you it's highly reccommended you try making a simple one first. You can read about all about them on the [Official Minecraft Wiki](https://minecraft.wiki/w/Resource_pack).

If you dont want to do that here's a quick reminer here:
- Make a folder in your `/resourcepacks` folder in your game directory
- Add a `pack.mcmeta` so its recognized as a pack. Use the following content:
```json
{
  "pack": {
    "pack_format": 24,
    "description": "My new resource pack"
  }
}
```
- Add an `/assets` folder there. Every resource will always be in this very folder.
- Every time you add a file or create a folder remember that their file name can only contain [a-z,0-9,/-] characters. This means no capitals!
- When in game, actually load the pack with the resource packs screen. You can change the pack content while ingame and reload the packs by pressing <kbd>F3</kbd>+<kbd>T</kbd>

## Something not working?

See the [Debugging a pack](Shared-Concepts#debugging-a-pack) checklist on the Shared Concepts page.
It walks you through checking whether a file is even being read, whether it's aimed at the right
target, and whether another pack is overriding it.

## Cheat Sheet

TL/DR? Just two steps:
Not familiar with resource packs? See the [Official Minecraft Wiki](https://minecraft.wiki/w/Resource_pack).
Then download and start editing the Polytone [Sample Pack](https://raw.githubusercontent.com/MehVahdJukaar/polytone/1.21/polytone_sample_pack.zip).


Use the following chart to add the most common things you might want to do with Polytone to your resource pack.

|I Want To Change...| Which Pages| TLDR on What To Do|
|---|---|----|
|Water Color|Colormaps, Fluid Properties Modifiers & Biome Effects| Want to change single biome Color? Go to Biome Effects Modifiers. Want to use colormap? Add a file named water.png in `polytone/fluid_modifiers`. More info in Fluid Properties Modifiers page|
|A Block's Colormap|Colormaps, Block Properties Modifiers| Add a colormap png in `polytone/block_modifiers` named like your block|
|A GUI's Visuals|Gui Modifiers| Follow the instructions on the page (Sprites and Slot Modifiers section)|
|Lightmaps|Lightmaps|Add a texture in `polytone/lightmaps/overworld.png`|
|Block Sounds| Block Properties Modifiers, Custom Sound Events| Use a block property json to specify a new Sound Type|
|Particle Color|Custom Colors, Particle Modifiers|Add a single line in color.properties for static colors or use Particle Modifiers for more control|
|Fog Color / Sky Color|Biome Effects Modifiers, Dimension Effects Modifiers| Use biome modifiers to change a biome fog color or Dimension Effects to have a colormap that controls them|
|Dye/Map Colors|Custom Colors|Add a line in there such as `dye.black = ff00ff00`
|Make Hotbar bigger|Overlay Modifiers| Follow the example there.|
|Add a new texture to a named item| Custom Item Models | Add a texture and json file in `custom_item_models` folder
|Remove Items from a Creative Tab| Creative Tab Modifiers | Follow the first example there.|
|Add some tooltip lines to an item| Item Modifiers | Follow the example there. |
|Add a texture that changes when it rains | Variant Textures | Add `"mode": "weather"` to your .mcmeta file.|
|Change a Block Render Type to Translucent| Block Modifiers| Add a modifier with "render_type": "translucent" |
|Make seasonal textures | Variant Textures | Add an animated texture which uses an expression that uses the season variable |
|Turn off certain parts of my pack with a config button | Config Entries | Add a config entries json file and use it your pack.mcmeta |

## F.A.Q.

**Q**: Does this support old Optifine packs?

**A**: Yes, mostly. Concepts like Lightmaps, Block colors will work just the same.


**Q**: Does this work with Sodium?

**A**: Yes but use its latest version! Incase isseus arises tho report to Sodium (and here)



**Q**: Does this have performance impact?

**A**: No, the mod is designed to directly change the color value the game ises, no lookup used! This means theres no downsides in using it. Experimental systems like Biome Variant Textures however do not follow this hence why they are experimental.



**Q**: Does this support Optifine grid biome colormap?

**A**: Yes*. That system had terrible compatibility as numerical IDs are not only no loner a thing since 1.12 but also dont work at all in the modded scenarios where one could exceed the number or have them in a non predictable manner when biomes are added. Use Biome Effects instead!
If you really want to use it you can but its recommended you also add a `biome_id_mapper` to your colormap to specify the id mapping.


**Q**: I get a Resource Reload Failed when using my texture pack. What do I do?

**A**: This means you did something wrong with the configuration jsons. Check your `latest.log`, in your `/log/` folder it will say exactly what.


**Q**: I want to tweak Sky boxes.

**A**: If you want to do anything more than statically tweaking biome sky color, you should use a dedicated mod like `Celestial`
