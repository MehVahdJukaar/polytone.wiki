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
};

```

The available fields are:
- `PolyProjMat` - the world projection matrix
- `PolyModelViewMat` - the world model-view (camera) matrix
- `PolySunAngle` - the sun angle, offset so that 0 points at the horizon
- `PolyDayTime` - the current world day time (0-24000)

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
