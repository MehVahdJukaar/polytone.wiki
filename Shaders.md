# Custom Post Shaders & Custom Shader Uniforms

This feature lets you add custom post shaders to the game, plus extra and expression-driven uniforms for any shader.

> [!NOTE]
> This feature is 1.21.1+. On 1.21.1 make sure your shaders are in the correct 1.21.1 format (for instance, they should be in the `minecraft` folder).

> [!CAUTION]
> This feature is a work in progress, more will come in the future.

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/3d695650-a699-4578-afb2-73d6d5619e2f" />

Example image of a custom screen space godray shader added in the [Sample Pack](https://github.com/MehVahdJukaar/polytone/tree/1.21.11) as an example.
You can also try [this](https://legacy.curseforge.com/minecraft/texture-packs/sunbathing-godrays) texture pack I made here.

## Getting Started

To add a custom post shader you'll need 3 files:
- a polytone post chain file in `[your namespace]/polytone/post_chains`
- a post chain vanilla file in `[your namespace]/post_effect`
- additional shader files in `[your namespace]/shaders/post`

> [!IMPORTANT]
> This folder used to be called `post_shaders`. It was renamed to `post_chains`, so be sure to update older packs.

The Polytone file is super simple and can look like this:

```json
{
  "post_chain": "minecraft:creeper",
  "activation_condition": "g.dimensionType() == 'minecraft:overworld'"
}
```

This will simply apply the existing creeper post chain to the game. The `activation_condition` field is optional.

Multiple post chains can be applied by different packs, so be sure to make use of Polytone configs and Polytone priority fields (explained on the main page) to make sure the order in which they render is what you want.

Refer to the MC wiki for info on how to construct the other two files.

## Extra Shader Uniforms

Polytone adds new uniforms to your shaders. They work on **any** post or core shader. Import them at the top of your shader file:

```glsl
#moj_import <polytone_globals.glsl>
```

That declares all of them, so don't declare them again. On 1.21.1, also list the ones you use in the shader json's `uniforms`, like any other uniform. From 26.1 there is nothing to list.

> [!NOTE]
> The import lines and every `poly...` function are the same on all versions, so one shader source works everywhere. What differs is behind the import: from 26.1 these values come as uniform blocks, there are no shader jsons to add them to, and importing a file is what asks Polytone to provide it. Declaring the uniforms by hand instead of importing only works on 1.21.1. They are very useful to construct extra effects using matrices that are usually only available in core shaders.

> [!NOTE]
> 26.3 is the exception. It compiles shaders to SPIR-V for Vulkan, so `#moj_import` becomes `#include`, and every `in`/`out` needs a `layout(location = N)` plus `#extension GL_ARB_separate_shader_objects : require` under `#version`. Vanilla's own 26.3 shaders show the pattern. Put the 26.3 versions in a format 97 overlay so 26.2 and older keep the old files.

The available fields are:
- `PolyProjMat` - the world projection matrix
- `PolyModelViewMat` - the world model-view (camera) matrix
- `PolySunAngle` - the sun angle, offset so that 0 points at the horizon
- `PolyDayTime` - the time of day in ticks, wraps back to 0 at 24000. Use `g.dayTime` in an expression uniform if you need the day count
- `PolyDeltaTime` - the game-time delta advanced during the current frame, in ticks (0 while the game is paused)
- `PolyPlayerBlockPos` - the (lerped) player feet position, truncated to integer block coordinates
- `PolyPlayerOffset` - the fractional remainder of the player position

The player position is split into an integer block position and a float offset (the same trick vanilla uses for the camera) so that shaders keep full float precision at large world coordinates.

The same import has two helpers:

| Function | Returns |
|----------|---------|
| `polyPositionFromDepth(vec2 uv, float depth)` | the camera-relative position of a pixel, from its screen uv and the value read from the depth buffer. Needs `PolyProjMat` and `PolyModelViewMat` |
| `polyPlayerPos()` | the player position in world coordinates, `vec3(PolyPlayerBlockPos) - PolyPlayerOffset` |

## Expression-Driven Uniforms

You can define custom per-effect float uniforms driven by Polytone expressions directly in your Polytone post shader file. This gives you full control over shader parameters at runtime thanks to the use of scripting expressions (see the [Scripting Expressions](Scripting-Expressions) page).

Add an `expression_uniforms` map to your Polytone post shader JSON:

```json
{
  "post_chain": "my_namespace:my_effect",
  "expression_uniforms": {
    "MyIntensity": "sin(g.time * 0.05) * 0.5 + 0.5",
    "PlayerHealth": "p.health / p.maxHealth",
    "DayProgress": "g.dayTime / 24000.0"
  }
}
```

Each key is the name of a UBO block in your GLSL shader. Declare it like this:

```glsl
layout (std140) uniform MyIntensity {
    float value;
};
```

You can then use `value` anywhere in that shader. The expression is re-evaluated every frame, so the uniform updates continuously.

When declared on a post chain file, these uniforms are bound to every pass in the chain, and only while the chain is active (so a disabled `activation_condition` also stops the binds).

Expressions have access to all the standard Polytone variables: `g` (global), `p` (player), `c` (camera), `random`, math functions, and any global expressions you have defined.

> [!TIP]
> Uniform expressions are calculated **every** render tick. This makes them very expensive. Unless you need them to update in real time, consider using Global Expressions instead with possibly a low update rate, then reference those values here in your uniforms.

## Custom Texture Samplers

Alongside uniforms, you can bind arbitrary textures to your post shader passes with a `samplers` map (`sampler name` -> `texture id`):

```json
{
  "post_chain": "my_namespace:my_effect",
  "samplers": {
    "MySampler": "my_namespace:textures/effect/noise.png"
  }
}
```

The sampler is bound to every pass in the chain that declares it. The name **must** match a `sampler2D` declared in that pass pipeline's bind-group layout and actually used by the shader: Polytone only binds samplers the program declares, so an unused or undeclared name is silently skipped.

Textures are sampled with **linear filtering** and **repeat (tiling) wrap**.

## Persistent Render Targets

Post chains can only read and write the render targets that the game hands them (the vanilla "sorting" targets). Polytone lets you declare your own **persistent render targets** that survive across frames, so a pass can write data one frame and read it back the next (feedback buffers, temporal accumulation, motion trails, etc.).

Declare one by adding a file under `[your namespace]/polytone/post_targets/[name].json`. The file's resource id (namespace + path) becomes the target id you reference from your post chain passes.

```json
{
  "width": 512,
  "height": 512,
  "use_depth": false
}
```

| Field | Description |
|----------------|-------------|
| `width` | Optional width in pixels. If omitted, the target follows the window/frame size and is resized automatically. |
| `height` | Optional height in pixels. If omitted, the target follows the window/frame size. |
| `use_depth` | Optional, default `false`. When `true` the target also allocates a depth buffer. |

Every custom target is spliced into the target bundle of **every** Polytone post chain, so any of your passes can use its id as an `input` or `output` in the vanilla `post_effect` file, exactly like the built-in targets. Because the target keeps its contents between frames, a pass can read the previous frame's result while writing the new one.

> [!NOTE]
> Full-frame targets (no explicit `width`/`height`) follow the window size. They are resized when the window changes size, and resizing clears their contents.

## Expression Uniforms on Any Shader

The `expression_uniforms` shown above only target post chains. You can also inject the same kind of expression-driven uniforms into **any** shader (core shaders, rendertypes, etc.), not just post passes.

To do so add a file under `[your namespace]/polytone/shader_modifiers/`. The file PATH determines which shader it targets, following the standard Polytone path convention. For example:

```
assets/minecraft/polytone/shader_modifiers/core/rendertype_solid.json
```

targets the shader `minecraft:core/rendertype_solid`.

The file body is just the uniform map itself (no `expression_uniforms` wrapper, no `post_chain` field):

```json
{
  "MyIntensity": "sin(g.time * 0.05) * 0.5 + 0.5",
  "DayProgress": "g.dayTime / 24000.0"
}
```

Each key is a UBO block name, declared in the target shader exactly as before:

```glsl
layout (std140) uniform MyIntensity {
    float value;
};
```

The uniforms are bound whenever a pipeline using that shader (matched by either its fragment or vertex shader id) renders. The same tip applies: these evaluate every frame, so prefer Global Expressions for values that don't need per-frame updates.

## Directional Shadow Map

Polytone can render a **directional (sun/moon) shadow depth map** from the light's point of view and hand it to your post chain, so a resolve pass can darken pixels that the sun can't see. This is opt-in and only rendered while a post chain that asks for it is active.

> [!NOTE]
> This feature is new and might not be in version you are playing.

To request it, declare any of the `PolyShadow*` uniforms below in a pass of your post chain. While that chain is active Polytone renders the shadow map once per frame and binds these extras to the passes that ask for them:

| Binding | Type | Meaning |
|---------|------|---------|
| `InShadow` | `sampler2D` | the light-POV depth map (declare it in your pass's `samplers` and shader) |
| `PolyShadowMat` | `mat4` | light view-projection, in camera-relative space (project a camera-relative world position with this to look up `InShadow`) |
| `PolyShadowLightDir` | `vec3` | unit direction toward the light, camera-relative (for slope/normal-offset bias) |
| `PolyShadowCamFract` | `vec3` | `fract(cameraPos)` - anchors world-block-aligned snapping in camera-relative shaders |

Pair it with `"use_depth_buffer": true` so your resolve pass can reconstruct each pixel's world position from the scene depth, project it with `PolyShadowMat`, and compare against `InShadow`.

### Tuning the shadow map (`shadow_map.json`)

The shadow map's internals are overridable per pack with a single file at `[your namespace]/polytone/shadow_map.json` (a `shadow_map.properties` is also accepted). Every field is optional; omitted fields keep the defaults. If several packs ship one, the highest-priority pack wins.

```json
{
  "coverage": 64.0,
  "depth_range": 256.0,
  "resolution": 2048,
  "render_entities": true,
  "render_block_entities": true,
  "sky_shadow_strength": 0.0,
  "pixelation": 0.0,
  "far_coverage": 0.0
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `coverage` | `64` | Half-width of the shadowed box around the camera, in blocks (so the shadowed area is `2 x coverage` on a side). Smaller values pack the same resolution into a smaller area, giving **sharper** shadows over a **shorter** range. |
| `depth_range` | `256` | Half-depth of the box along the light direction, in blocks - how far above/below the camera an occluder can be and still cast into the map. |
| `resolution` | `2048` | Shadow map texture size (square), in pixels. Higher is crisper but uses more VRAM (memory grows with the square). At the default `2048` over the default `64` coverage you get 16 shadow texels per block - a 1:1 match with 16px block textures. |
| `render_entities` | `true` | Whether entities cast shadows. Their models are rebuilt on the CPU for every shadow render, so this is the biggest saving available to a pack that only wants terrain shadows. |
| `render_block_entities` | `true` | Whether block entities (chests, banners, signs) cast shadows. Same cost as entities, usually far less noticeable. |
| `sky_shadow_strength` | `0` | Built-in shadows, no post chain needed. Above `0`, terrain, entities and particles in the sun's shadow lose this share of their **sky** light (`0.5` = sky light 15 lights them like 7.5). Block light is left alone, so caves and torch-lit spots don't get darker. Overworld-like dimensions only, and players can turn it off with the `Pack Shadows` option. |
| `night_shadow_strength` | `0.35` | `sky_shadow_strength` only. Shadow strength at night, as a share of the daytime one. Fades in and out smoothly around dusk and dawn, and scales down further towards a new moon (full moon is the max). `0` removes night shadows, `1` keeps them as strong as day. |
| `pixelation` | `0` | `sky_shadow_strength` only. Snaps shadow edges to a world grid with this many cells per block. `16` matches block texels, `0` keeps them smooth. Cells get coarser with distance so far shadows don't shimmer. |
| `far_coverage` | `0` | `sky_shadow_strength` only. When larger than `coverage`, renders a second, coarser map (terrain only) reaching this far, which takes over where the main one fades out. Costs a second terrain draw, staggered on a different frame when the player's `Shadow Update Interval` option is above `0`. |

How often the map redraws isn't up to the pack: players pick it with the `Shadow Update Interval` option (ticks between redraws, `0` = every frame). Between redraws the map is reused and re-aligned to the camera, so moving shadows lag a little.

> [!TIP]
> `coverage` and `resolution` together set shadow sharpness: texels-per-block = `resolution / (2 x coverage)`. Halving `coverage` doubles sharpness (but shadows fade out closer to you); doubling `resolution` doubles sharpness (but quadruples memory).

## Voxel Volume

Polytone can keep a **voxel volume** around the camera and hand it to your shaders: a copy of every block within range, plus an RGB light value for each one, spread the same way vanilla block light spreads but in color. Use the light for colored torch light, glowing fog, light shafts through stained glass and so on, and the blocks to know what a pixel is (see [Voxel flags](#voxel-flags)). It's opt-in and only computed while a shader that asks for it is in use.

> [!NOTE]
> This feature is new and might not be in version you are playing. It needs OpenGL 4.3, so it stays dark on macOS.

To request it, declare any of the `PolyVoxelVolume*` uniforms below in a pass of your post chain. While that chain is active these extras are bound to the passes that ask for them:

| Binding | Type | Meaning |
|---------|------|---------|
| `InVoxelLight` | `sampler3D` | the light values, one texel per block, stored as level / 15. It wraps around, so read it through the helpers below |
| `PolyVoxelVolumeOrigin` | `vec3` | the volume's first corner, relative to the camera |
| `PolyVoxelVolumeOriginTexel` | `ivec3` (`"type": "int", "count": 3`) | where that corner sits inside the wrapped-around texture |
| `PolyVoxelVolumeWidth` | `int` | width in blocks, along x and z. `0` while the volume isn't available |
| `PolyVoxelVolumeHeight` | `int` | height in blocks, along y. Players can set width and height separately in the Polytone config |

Light is in vanilla light levels, `0` to `15` per color channel. Pair it with `"use_depth_buffer": true` and `polyPositionFromDepth` from `polytone_globals.glsl` to get each pixel's camera-relative position, then import Polytone's sampling helpers at the top of your shader:

```glsl
#moj_import <polytone_voxel_volume.glsl>
```

That declares the samplers and these uniforms for you, so don't declare them again. The uniforms still go in your program json. `InVoxelLight` and `InVoxelCells` are 3D textures that Polytone binds itself, so they don't need to be in the json's `samplers` list. For light it gives you:

| Function | Returns |
|----------|---------|
| `polyBlockLight(vec3 pos, vec3 normal)` | smooth light at a camera-relative position. Pass the surface normal so it reads the air in front of a face instead of the inside of the block, or `vec3(0.0)` if there is none. `0` outside the volume |
| `polyBlockLightInCell(ivec3 local)` | the raw light of one block, `local` counted from the volume's first corner. `0` outside the volume |
| `polyVoxelVolumeFade(vec3 pos)` | `1` near the camera, dropping to `0` at the edge of the volume. Multiply your light by it so it doesn't pop in as you move |
| `polyHasVoxelVolume()` | `false` while the volume isn't available |

For example: `vec3 light = polyBlockLight(pos, normal) * polyVoxelVolumeFade(pos) / 15.0;`

If you just want all the colored light at a point, import `polytone_colored_light.glsl` instead. It pulls in the volume and the moving point lights and gives you `polyColoredLight(vec3 pos, vec3 normal)`, already faded at the volume edge. It needs the point light uniforms in the json too.

#### In core shaders

Core shaders (`rendertype_solid`, `rendertype_entity_cutout`, etc.) can read the volume too, so a pack can light blocks and entities with it directly instead of tinting the finished frame. Declare the same three uniforms in the shader json's `uniforms` (plus `InVoxelPalette` in its `samplers` if you use [voxel flags](#voxel-flags)), add the same `#moj_import <polytone_voxel_volume.glsl>` line, and Polytone binds them whenever that shader is used. No post chain is needed for this: the volume runs as long as some shader asks for it.

For plain colored light you often don't need to do this yourself. See [Colored block light](#colored-block-light) below.

In terrain shaders `Position + ChunkOffset` is the camera-relative position `polyBlockLight` expects. Sampling once per vertex in the `.vsh` and passing the result to the `.fsh` is much cheaper than sampling per pixel, and it looks like vanilla smooth lighting. Sodium replaces the terrain shaders, so block overrides don't apply with it installed (entities still do).

What each block does comes from vanilla, plus your [Colored Lights](Colored-Lights) block entries:
- **emission**: the block's vanilla light level, white. A `colored_lights` block entry sets its `color`, `radius` becomes the light level (0-15) and `brightness` scales the color. Expressions are evaluated once per block state, not per position.
- **opacity**: vanilla's light blocking. Light loses one level per block, or the block's light blocking if that's higher, so leaves and water (light blocking 1) act like air and solid blocks stop it.
- **filter color**: stained glass and stained glass panes tint the light that passes through them with their dye color.

Mods can also change these per block entity, for example a lamp whose color is set in its data.

Light spreads a few blocks per frame, so a torch you place takes a moment to fully light up its surroundings.

#### Colored block light

Polytone also uses the volume to color vanilla's own block light, with no shader work from your pack. Blocks, entities, block entities and particles take the color of the light around them, so a [Colored Lights](Colored-Lights) entry is all you need for a red torch to light the room red. Without any colored light entries everything stays white and looks like vanilla. This is the `Built-in` and `Hybrid` choice of the player's `Colored Lights` setting. With `Off` or `Veil`, vanilla shaders are left as they are, while your own shaders can still read the volume.

It works by rewriting the lightmap lookup in every core vertex shader that reads it the way vanilla does: `minecraft_sample_lightmap(Sampler2, UV2)` or `texelFetch(Sampler2, UV2 / 16, 0)`. Overrides of vanilla shaders in your pack get it too as long as they keep that line. If your shader does its own lighting or reads the lightmap any other way, Polytone leaves it alone.

- Brightness is unchanged: vanilla's light level is kept, only its color comes from the volume. Light the volume doesn't explain, like entities that glow on their own, stays white.
- Light is sampled per vertex, like vanilla smooth lighting.
- `entity`, `item` and `particle` colored lights are added on top as moving point lights, the 64 closest to the camera. They don't stop at walls. Your own shaders can read them with `#moj_import <polytone_point_lights.glsl>` and `polyPointLight(pos)`, where `pos` is camera relative.
- Items in the GUI and in your hand keep vanilla light.
- Sodium draws terrain with its own shaders, so with Sodium installed blocks keep vanilla light. Entities and particles still get the color.

#### Voxel flags

Advanced

Block modifiers can give blocks [`voxel_flags`](Block-Properties-Modifiers#voxel-flags), and shaders can check them for any block in the volume. This tells a post shader what each pixel is (water, foliage...), which vanilla never does.

The same `#moj_import <polytone_voxel_volume.glsl>` has the flag helpers. Declare the `InVoxelPalette` sampler, and one `int` uniform per flag you want named `PolyVoxelFlag_<name>`, with a default value of `0`:

```json
{ "name": "PolyVoxelFlag_foliage", "type": "int", "count": 1, "values": [ 0 ] }
```

Polytone fills it in. A flag no block uses stays `0` and never matches, so your shader still works when the pack that sets it is missing. Then:

| Function | Returns |
|----------|---------|
| `polyHasVoxelFlag(ivec3 local, int flag)` | if the block has that flag, e.g. `polyHasVoxelFlag(cell, PolyVoxelFlag_foliage)` |
| `polyVoxelCellAt(vec3 pos)` | the block a camera-relative position is in, to pass to the others |
| `polyVoxelLocalPos(vec3 pos)` | the same position before rounding, so `fract` of it is where you are inside the block |

The palette also tells you what vanilla knows about each block. Get a block's entry once and ask it:

| Function | Returns |
|----------|---------|
| `polyVoxelEntryInCell(ivec3 local)` | the block's palette entry. Air outside the volume |
| `polyVoxelEmission(uvec4 entry)` | the light level it gives off, `0` to `15` |
| `polyVoxelColor(uvec4 entry)` | the color of that light, or the color it tints light passing through when it emits none |
| `polyVoxelOpacity(uvec4 entry)` | light levels lost crossing it, `15` stops light |
| `polyVoxelHasSolidFace(uvec4 entry, int direction)` | if that face blocks light. Directions are `0` down, `1` up, `2` north, `3` south, `4` west, `5` east |
| `polyHasVoxelFlag(uvec4 entry, int flag)` | same as above, for when you already have the entry |
| `polyVoxelIndexInCell(ivec3 local)` | the block's palette index. `0` is air |

Up to 64 different flag names can be used at once across all packs.

### Tuning the voxel volume

The cube size and how fast light spreads are user settings, not pack files: they sit in Polytone's own tab of the config screen (the paintbrush button on the resource pack screen) as `Light Range` (32-384 blocks along x and z, default 128), `Light Range Height` (64-256 blocks, default 128) and `Light Spread` (1-15 blocks per frame, default 3). 128 by 128 takes about 13 MB of VRAM. Changing them reloads the volume.
