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
