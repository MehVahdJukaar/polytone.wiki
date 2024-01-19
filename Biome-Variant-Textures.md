# Biome Variant Textures

Biome Variant Texture features allows users to define specific textures for a specific Block to have Variants based off the biome.

### Disclaimer

This section is considered **EXPERIMENTAL** and could cause issues / not work with other mods or even slow the game down. Use with care and provide feedback as needed please.

As on now this feature only works on **FORGE**.

## Json Format

To start you'll need to define a `.json` in `assets/[target block namespace]/polytone/variant_textures/[target block name].json`.

### Explicit targeting

Alternatively, if you want to manually specify your target blocks, you can place this json in `assets/[your pack namespace]/polytone/variant_textures/[some name].json` (Any path will work but this is recommended to avoid overwriting Implicit defined targets).
Useful if you want yo modify more than 1 target for the same json.

Then you can add the `targets` field containing a list of valid block ids to the json as follows:

```json
{
   "targets": ["minecraft:dirt", "minecraft:grass_block"]
}
```


Inside this file you'll have to define a Map of Texture locations to a Map of Biome ids to Texture locations.

This will be the format used:

```json
{
   "textures": {
      "[origin texture path]": {
         "[target biome id]": "[target texture path]"
      }
   }
}
```

Let's see an example:

```json
{
   "textures": {
      "minecraft:block/bamboo_block_top": {
         "minecraft:forest": "block/dirt",
         "plains": "minecraft:block/bedrock"
      }
   }
}
```

In this example we are giving the Bamboo Block's `block/bamboo_block_top`Texture two variants when in the Forest and Plains biome, each being the Dirt texture and the Bedrock texture.