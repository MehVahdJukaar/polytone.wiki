# Welcome to the Polytone Wiki!

Thanks for using Polytone. If you enjoy this mod, please remember to **add Polytone to your pack's Optional Dependency section** or use the provided banner.

Polytone is a **Forge, Fabric and NeoForge** client-side customization mod that lets you customize many additional game visuals through **Resource Packs**.

> [!IMPORTANT]
> ## 🐚 The easiest way to make a Polytone pack is [**Nautilus Studio**](https://modrinth.com/mod/packs-editor)
> A visual editor that lets you create any Resource Pack or Data Pack file.
>
> **[Get Nautilus Studio here](https://modrinth.com/mod/packs-editor)**, strongly recommended for both beginners and experienced pack makers.

> [!TIP]
> The mod can seem complex, but this wiki is in-depth and walks you through every aspect of it. If you have any questions, feel free to contact me on [Discord](https://discord.com/invite/qdKRTDf8Cv).

> [!IMPORTANT]
> **All the wiki pages are on the SIDEBAR to the right.** Don't forget to also click
> **_show more pages_** at the bottom of it.

## Introduction

Polytone lets you tweak many visual aspects of the game. It does this by **expanding** the game's **Resource Pack** system.

The mod not only offers backwards compatibility with old concepts originating from McPatcher (such as **Colormaps**, **Lightmaps** and **Custom Colors**), but also adds a bunch of its own, like Biome Variant Textures, Biome Properties, Block Sounds, Gui Modifiers, Particle Modifiers, file conditions and more.

## Example Pack

Having trouble following this wiki? Check out the mod's example pack [here](https://github.com/MehVahdJukaar/polytone/tree/26.1/resourcepacks/polytone_sample_pack), or download it [directly](https://raw.githubusercontent.com/MehVahdJukaar/polytone/26.1/resourcepacks/builds/polytone_sample_pack-v1.1.zip).

The example pack only contains examples of a few concepts; the wiki is far richer in information, but it should give you an idea of how things can be set up.

> [!TIP]
> When in doubt, take a look at the **Existing Packs** section on the CurseForge page to see how other people have done things.

## How it works

The mod works by having _Modifier_ objects defined in `.json` files. Each _Modifier_ acts on, or is applied to, an existing game object such as a Block, Item, Particle, Biome, Dimension and so on. There can be more than one per game object.

Each _Modifier_ is covered in detail on its own dedicated wiki page.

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

### JSON Files

The mod makes extensive use of JSON files. This is what the game already uses for its entire data and resource system, for example when adding models or recipes.

If you are not accustomed to datapacks or resource packs, be sure you are using a **text editor with JSON syntax highlighting**. Some options are:

- VSCode
- Notepad++ (with a JSON syntax plugin)
- Sublime Text
- Atom

JSON syntax is not something exclusive to Minecraft, and it's recommended you get comfortable with it (you can look it up online). For example, two important concepts to have clear are how lists are defined (enclosed by `[]` brackets) and how objects are defined (anything enclosed by `{}` brackets).

### NeoForge / Forge models

If you are using Forge or NeoForge, remember that the loader itself has a bunch of model customization of its own, so check out [their docs](https://docs.neoforged.net/docs/resources/client/models/) first.

</details>

## Resource Packs

Polytone is Resource Pack based. If you don't know what a resource pack is, or have never made one, it's highly recommended you try making a simple one first. You can read all about them on the [Official Minecraft Wiki](https://minecraft.wiki/w/Resource_pack).

If you don't want to do that, here's a quick reminder:

- Make a folder in the `resourcepacks` folder of your game directory.
- Add a `pack.mcmeta` file so it's recognized as a pack:

```json
{
  "pack": {
    "pack_format": 34,
    "description": "My new resource pack"
  }
}
```

> [!NOTE]
> `pack_format` must match your Minecraft version. The value above is just an example; look up the correct number for your version on the [Minecraft Wiki](https://minecraft.wiki/w/Pack_format).

- Add an `assets` folder there. Every resource will live inside it.
- Every file and folder name may only contain `a-z 0-9 / _ -` characters. **No capitals!**
- In game, load the pack from the resource packs screen. You can change pack content while in-game and reload with <kbd>F3</kbd>+<kbd>T</kbd>.

## Something not working?

See the [Debugging a pack](Shared-Concepts#debugging-a-pack) checklist on the Shared Concepts page. It walks you through checking whether a file is even being read, whether it's aimed at the right target, and whether another pack is overriding it.

## Cheat Sheet

Not familiar with resource packs? Start with the [Official Minecraft Wiki](https://minecraft.wiki/w/Resource_pack), then download and start editing the Polytone [Sample Pack](https://raw.githubusercontent.com/MehVahdJukaar/polytone/26.1/resourcepacks/builds/polytone_sample_pack-v1.1.zip).

Use the following chart for the most common things you might want to do with Polytone.

| I Want To Change... | Which Pages | TLDR |
|---|---|---|
| Water Color | [Colormaps](Colormaps), [Fluid Properties Modifiers](Fluid-Properties-Modifiers), [Biome Effect Modifiers](Biome-Effect-Modifiers) | Changing a single biome's color? Use Biome Effect Modifiers. Want a colormap? Add a `water.png` in `polytone/fluid_modifiers`. |
| A Block's Colormap | [Colormaps](Colormaps), [Block Properties Modifiers](Block-Properties-Modifiers) | Add a colormap `.png` in `polytone/block_modifiers` named like your block. |
| A GUI's Visuals | [Gui Modifiers](Gui-Modifiers) | Follow the instructions on the page (Slot Modifiers and Sprites sections). |
| A villager's (or any entity's) menu texture | [Gui Modifiers](Gui-Modifiers) | 1.21.1+. Target the `merchant` menu and add a `condition` like `global.hasInteracted() && global.lastInteractedEntity.profession() == 'minecraft:cleric'`, then draw a `sprites` background. |
| Lightmaps | [Lightmaps](Lightmaps) | Add a texture at `polytone/lightmaps/overworld.png`. |
| Block Sounds | [Block Properties Modifiers](Block-Properties-Modifiers), [Custom Sound Events](Custom-Sound-Events) | Use a block property JSON to specify a new Sound Type. |
| Particle Color | [Custom Colors](Custom-Colors), [Particle Modifiers](Particle-Modifiers) | Add a single line in `colors.json` for static colors, or use Particle Modifiers for more control. |
| Fog Color / Sky Color | [Biome Effect Modifiers](Biome-Effect-Modifiers), [Dimension Effects Modifiers](Dimension-Effects-Modifiers) | Use biome modifiers to change a biome's fog color, or Dimension Effects for a colormap that controls them. |
| Dye / Map Colors | [Custom Colors](Custom-Colors) | Add a line such as `dye.black = ff00ff00`. |
| Make Hotbar bigger | [Screen Sprite Modifiers](Screen-Sprite-Modifiers) | Follow the example there. |
| Add a new texture to a named item | [Custom Item Models](Custom-Item-Models-(CIM)) | Add a texture and JSON file in the `custom_item_models` folder. |
| Remove Items from a Creative Tab | [Creative Tab Modifiers](Creative-Tab-Modifiers) | Follow the first example there. |
| Add tooltip lines to an item | [Item Modifiers](Item-Modifiers) | Follow the example there. |
| A texture that changes when it rains | [Variant Textures](Variant-Textures) | Add `"mode": "weather"` to your `.mcmeta` file. |
| A Block Render Type to Translucent | [Block Properties Modifiers](Block-Properties-Modifiers) | Add a modifier with `"render_type": "translucent"`. |
| Make seasonal textures | [Variant Textures](Variant-Textures) | Add an animated texture that uses an expression with the season variable. |
| Turn off parts of my pack with a config button | [Polytone Configs](Polytone-Configs) | Add a config entries JSON file and use it in your `pack.mcmeta`. |
| Credit myself and add donation links | [Pack Info](Pack-Info) | Add a `polytone` section with a `title` and `content` component to your `pack.mcmeta`. |
| Brighten a dark dimension | [Dimension Effects Modifiers](Dimension-Effects-Modifiers) | Set `ambient_light` on the dimension. |
| Emit particles from a block | [Block Properties Modifiers](Block-Properties-Modifiers) | Add a particle emitter in the block modifier. |
| Emit particles from an entity | [Entity Modifiers](Entity-Modifiers) | 1.21.11+. Attach an emitter to a model bone. |
| Create a brand-new particle | [Custom Particle Types](Custom-Particle-Types) | Define a particle list JSON plus a `custom_particles` JSON. |
| Tens of thousands of weather or ambience particles without lag | [GPU Particles](GPU-Particles) | Spawn like normal particles, simulated and drawn entirely on the GPU. Custom shader hook. |
| Change an item's rarity or name color | [Item Modifiers](Item-Modifiers) | Set `rarity` (and tooltips) in an item modifier. |
| Put a cosmetic (worn) model on an item | [Item Modifiers](Item-Modifiers) | Use the `worn_model` field. |
| A different model in the GUI vs. in hand | [Models Improvements](Models-Improvements) | Use a separate-transforms model. |
| A model that changes by biome or position | [Models Improvements](Models-Improvements) | 1.21.1+. Use an expression-driven block model. |
| A custom post-processing shader | [Shaders](Shaders) | Add a post chain in `polytone/post_chains`. |
| Make a block, entity or dropped item cast colored light | [Colored Lights](Colored-Lights) | 1.21.1 + the Veil mod. Add a `colored_lights` JSON with a `colored_light` color. |
| Fine sky, sun, cloud or star control | [Environment Attributes](Environment-Attributes), [Dimension Effects Modifiers](Dimension-Effects-Modifiers) | 1.21.11+. Set them through `attributes_modifiers`. |
| Move or hide a HUD element | [Screen Sprite Modifiers](Screen-Sprite-Modifiers), [Gui Modifiers](Gui-Modifiers) | Target the sprite and adjust its position or size. |

## F.A.Q.

**Q: Does this work on servers and in multiplayer?**

Yes. Polytone is entirely **client-side**, so it works on any server (vanilla or modded) and only needs to be installed on your own client. The server does not need it.

**Q: Do I still need OptiFine?**

No. Polytone is an alternative to OptiFine's resource-pack features (and reads many of its formats). You don't need OptiFine installed, and mixing the two can actually cause conflicts.

**Q: My modded block, biome or item isn't working. Why?**

A file that references content from another mod **must** declare `require_mods`, otherwise it errors when that mod isn't present. See [Conditions](Shared-Concepts#conditions).

**Q: Can I change all biomes (or all blocks) at once?**

Yes, use a regex in the `targets` field, like `".*"` for everything or `"create:.*"` for a single mod. See [Targeting](Shared-Concepts#targeting).

**Q: Can one pack support multiple Minecraft versions?**

Yes, using load conditions and pack overlays. See [Conditions](Shared-Concepts#conditions) and [Extra Features & Tweaks](Extra-Features-&-Tweaks).

**Q: How do I reload my pack without restarting the game?**

Press <kbd>F3</kbd>+<kbd>T</kbd> in game. You can edit pack files and reload live.

**Q: Does this support old OptiFine packs?**

Yes, mostly. Concepts like Lightmaps and block colors work just the same.

**Q: Does this work with Sodium?**

Yes, but use its latest version. In case issues arise, report them to Sodium (and here).

**Q: Does this have a performance impact?**

No. The mod is designed to directly change the color value the game uses, with no lookup, so there are no downsides to using it. Experimental systems like Biome Variant Textures however do not follow this, which is why they are experimental.

**Q: Does this support the OptiFine grid biome colormap?**

Yes*. That system had terrible compatibility, since numerical IDs stopped being a thing back in 1.12, and they don't work at all in modded scenarios where you could exceed the count or have them assigned unpredictably as biomes are added. Use [Biome Effect Modifiers](Biome-Effect-Modifiers) instead! If you really want to use it, it's recommended you also add a `biome_id_mapper` to your colormap to specify the id mapping.

**Q: I get a "Resource Reload Failed" when using my texture pack. What do I do?**

This means something is wrong in your configuration JSONs. Check your `latest.log` (and Polytone's own `polytone.log`) in your `logs` folder; it will say exactly what.

**Q: I want to tweak sky boxes.**

If you want to do anything more than statically tweaking biome sky color, you should use a dedicated mod like `Celestial`.
