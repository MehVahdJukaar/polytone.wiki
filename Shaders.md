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

Polytone adds new uniforms to your post shaders. These work on **any** post shader and can be added by adding the following block to your shader file.

Once added you can then use those parameters. They are very useful to construct extra effects using matrices that are usually only available in core shaders. For example you can use the world projection matrix, `PolyProjMat`:

```glsl

layout (std140) uniform PolyGlobals {
    mat4 PolyProjMat;
    mat4 PolyModelViewMat;
    float PolySunAngle;
    float PolyDayTime;
    float PolyDeltaTime;
    ivec3 PolyPlayerBlockPos;
    vec3 PolyPlayerOffset;
};

```

The available fields are:
- `PolyProjMat` - the world projection matrix
- `PolyModelViewMat` - the world model-view (camera) matrix
- `PolySunAngle` - the sun angle, offset so that 0 points at the horizon
- `PolyDayTime` - the time of day in ticks, wraps back to 0 at 24000. Use `g.dayTime` in an expression uniform if you need the day count
- `PolyDeltaTime` - the game-time delta advanced during the current frame, in ticks (0 while the game is paused)
- `PolyPlayerBlockPos` - the (lerped) player feet position, truncated to integer block coordinates
- `PolyPlayerOffset` - the fractional remainder of the player position

The player position is split into an integer block position and a float offset (the same trick vanilla uses for the camera) so that shaders keep full float precision at large world coordinates. Reconstruct the exact position with:

```glsl
vec3 playerPos = vec3(PolyPlayerBlockPos) - PolyPlayerOffset;
```

These are bound as a single std140 UBO, so they must be declared in this exact order. You may declare only the leading fields you actually use (e.g. just `PolyProjMat`), but never reorder or skip a field in the middle.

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

To request it, add `"use_shadow_map": true` to your Polytone post chain file (the same file where you set `post_chain` / `activation_condition`). While that chain is active Polytone renders the shadow map once per frame and binds these extras to the chain's passes:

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
  "update_interval": 0.0,
  "render_entities": true,
  "render_block_entities": true
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `coverage` | `64` | Half-width of the shadowed box around the camera, in blocks (so the shadowed area is `2 x coverage` on a side). Smaller values pack the same resolution into a smaller area, giving **sharper** shadows over a **shorter** range. |
| `depth_range` | `256` | Half-depth of the box along the light direction, in blocks - how far above/below the camera an occluder can be and still cast into the map. |
| `resolution` | `2048` | Shadow map texture size (square), in pixels. Higher is crisper but uses more VRAM (memory grows with the square). At the default `2048` over the default `64` coverage you get 16 shadow texels per block - a 1:1 match with 16px block textures. |
| `update_interval` | `0` | Minimum ticks between shadow-map re-renders (`0` = every frame). Between renders the map is reused and just re-aligned to camera movement, so raising this saves performance at the cost of update latency (moving objects and the sun's shadow lag a little). `1` ~= 20 updates/s, `2` ~= 10/s (a tick is 50 ms). |
| `render_entities` | `true` | Whether entities cast shadows. Their models are rebuilt on the CPU for every shadow render, so this is the biggest saving available to a pack that only wants terrain shadows. |
| `render_block_entities` | `true` | Whether block entities (chests, banners, signs) cast shadows. Same cost as entities, usually far less noticeable. |

> [!TIP]
> `coverage` and `resolution` together set shadow sharpness: texels-per-block = `resolution / (2 x coverage)`. Halving `coverage` doubles sharpness (but shadows fade out closer to you); doubling `resolution` doubles sharpness (but quadruples memory).

## Colored Light Volume

Polytone can keep a **colored block light volume** around the camera and hand it to your post chain: every block within range gets an RGB light value, spread the same way vanilla block light spreads, but in color. Use it for colored torch light, glowing fog, light shafts through stained glass and so on. It's opt-in and only computed while a post chain that asks for it is active.

> [!NOTE]
> This feature is new and might not be in version you are playing. It needs OpenGL 4.3, so it stays dark on macOS.

To request it, add `"use_light_volume": true` to your Polytone post chain file. While that chain is active these extras are bound to its passes:

| Binding | Type | Meaning |
|---------|------|---------|
| `InLightVolume` | `sampler2D` | the light values, packed as 2D tiles (see the sampling code below) |
| `PolyLightVolumeOrigin` | `vec3` | the volume's first corner, relative to the camera |
| `PolyLightVolumeOriginSlot` | `ivec3` (`"type": "int", "count": 3`) | where that corner sits inside the wrapped-around texture |
| `PolyLightVolumeSize` | `int` | blocks per side. `0` while the volume isn't available |
| `PolyLightVolumeTilesPerRow` | `int` | how the z layers are laid out in `InLightVolume` |

Light is in vanilla light levels, `0` to `15` per color channel. Pair it with `"use_depth_buffer": true` to rebuild each pixel's camera-relative position from depth (same as the shadow map example), then import Polytone's sampling helpers at the top of your shader:

```glsl
#moj_import <polytone_light_volume.glsl>
```

That declares the sampler and the four uniforms for you, so don't declare them again (they still go in your program json). It gives you two functions:

| Function | Returns |
|----------|---------|
| `polyBlockLight(vec3 pos, vec3 normal)` | smooth light at a camera-relative position. Pass the surface normal so it reads the air in front of a face instead of the inside of the block |
| `polyLightInCell(ivec3 local)` | the raw light of one block, `local` counted from the volume's first corner. `0` outside the volume |

For example: `vec3 light = polyBlockLight(worldRel, normal) / 15.0;`

#### In core shaders

Core shaders (`rendertype_solid`, `rendertype_entity_cutout`, etc.) can read the volume too, so a pack can light blocks and entities with it directly instead of tinting the finished frame. Declare `InLightVolume` in the shader json's `samplers` and the same four uniforms in its `uniforms`, add the same `#moj_import <polytone_light_volume.glsl>` line, and Polytone binds them whenever that shader is used. No post chain is needed for this: the volume runs as long as some shader asks for it.

In terrain shaders `Position + ChunkOffset` is the camera-relative position `polyBlockLight` expects. Sampling once per vertex in the `.vsh` and passing the result to the `.fsh` is much cheaper than sampling per pixel, and it looks like vanilla smooth lighting. Sodium replaces the terrain shaders, so block overrides don't apply with it installed (entities still do).

What each block does comes from vanilla, plus your [Colored Lights](Colored-Lights) block entries:
- **emission**: the block's vanilla light level, white. A `colored_lights` block entry sets its `color`, `radius` becomes the light level (0-15) and `brightness` scales the color. Expressions are evaluated once per block state, not per position.
- **opacity**: vanilla's light blocking. Solid blocks stop light, leaves and water dim it by one extra level.
- **tint**: stained glass and stained glass panes tint the light that passes through them with their dye color.

Light spreads a few blocks per frame, so a torch you place takes a moment to fully light up its surroundings.

### Tuning the light volume (`light_volume.json`)

Optional, at `[your namespace]/polytone/light_volume.json` (or `light_volume.properties`):

```json
{
  "size": 128,
  "spread_steps_per_frame": 3
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `size` | `128` | Blocks per side of the cube around the camera (32-256, rounded up to a multiple of 16). Memory grows with the cube: `128` uses about 35 MB of VRAM, `256` about 8 times that. |
| `spread_steps_per_frame` | `3` | How many blocks light travels per frame (1-15). Higher reacts faster to placed and broken lights but costs more GPU time. |
