# Scripting Expressions

Many of the mod systems can be customized with Expression values, allowing for arbitrary dynamic queries of game parameters.
This system is **very** powerful, but at the same time it is an advanced concept.

> [!NOTE]
> Scripting Expressions are a 1.21.1+ concept, and they replace the old [Math Expressions](Math-Expressions).

> [!TIP]
> Struggling with scripting? AI is just right for tasks like this. You can try copying this wiki and the relevant modifier sections (for example particle modifiers) into an AI chatbot and ask it what to write.

Struggling with Expressions? Try [Nautilus Studio IDE](https://www.curseforge.com/minecraft/mc-mods/packs-editor).

<img width="896" height="581" alt="image" src="https://github.com/user-attachments/assets/19bc1c4f-a409-4ca5-a147-33fe9ef0e038" />


## Introduction

This system is powered by nexp, a small scripting language written for this mod. Syntax is very similar to other curly brackets scripting languages such as JavaScript and allows you to have things such as method invocations, local variable declarations, if statements and multiple line statements. Scripts are compiled when your pack loads, so a typo or an unknown name shows up as a pack error instead of failing silently in game.

## Example

Here is an example that uses the expression system to do something complex:

> [!IMPORTANT]
> This wiki page has **newline characters** just for visibility. You **have to remove them** for it
> to be valid JSON syntax, unfortunately.

```JavaScript
{
 "some_expression_in_modifiers": "

    t = global.getTime();

    r = 0.5;
    g = 0.5;
    b = 0.5;

    if (player.speed() > 0.3) {
        r = 1.0;
    } else if (player.speed > 0.1) {
        r = 0.7;
    }

    if (object.canSeeSky()) {
        g = clamp(object.skyLight / 15, 0, 1);
    } else {
        g = 0.2;
    }

    if (t % 2 < 1) {
        b = 0.5 + 0.5 * sin(t);
    } else {
        b = 0.3 + 0.3 * cos(global.time());
    }

    if (p.inWater) {
        g += 0.2;
    }

    color(r, g, b, 1.0);
"
}
```

## Context Functions

Expression scripting exposes a number of context object, each varying depending on the current expression that you are using.
Each object can be accessed with the `.` operator to invoke one of its functions.
Here is an example invoking the `getArmor` function on the `player` context object and returns 1 if the helmet is iron helmet.

```JavaScript
player.getArmor('head') == 'minecraft:iron_helmet' ? 1 : 0
```

Each function can either be called with its name (with or without brackets if it has no arguments) or with its getter.
Example for `age`, some of the valid syntaxes are.
- `player.age`
- `p.getAge()`
- `player.age()`

### Contexts Availability

Block Modifiers, Expression Models & Attribute Modifiers:
- `object` / `o`: Positional Context
- `player` / `p`: Player Context
- `camera` / `c`: Camera Context
- `global` / `g`: Global Context
- `random` / `r`: Random Context
- `value` / `v`: a plain number the feature hands in. In Block Modifiers it is `0`. In [Expression Models](Models-Improvements) it is the `selector` result, in Biome and Dimension Modifiers `attributes_modifiers` it is the attribute value computed by the layers before yours

Colormap Expressions:
- `object` / `o`: Positional Context
- `player` / `p`: Player Context
- `camera` / `c`: Camera Context
- `global` / `g`: Global Context
- `random` / `r`: Random Context

Particle Modifiers Expressions:
- `object` / `o`: Particle Context
- `player` / `p`: Player Context
- `camera` / `c`: Camera Context
- `global` / `g`: Global Context
- `random` / `r`: Random Context

Variant Animated Textures & Global Expressions Expressions:
- `player` / `p`: Player Context
- `camera` / `c`: Camera Context
- `global` / `g`: Global Context
- `random` / `r`: Random Context

Gui Modifier Conditions & Values:
- `player` / `p`: Player Context
- `camera` / `c`: Camera Context
- `global` / `g`: Global Context (tip, use `global.lastInteractedEntity` to reach the entity that opened the menu)
- `random` / `r`: Random Context

Entity Modifiers Expressions:
- `object` / `o`: Entity Context
- `player` / `p`: Entity Context
- `camera` / `c`: Camera Context
- `global` / `g`: Global Context
- `random` / `r`: Random Context

### Global Context
This one can be accessed with `global` or `g`.
Available on all expressions.

| Method / Field         | Return Type | Description / Notes |
|------------------------|------------|-------------------|
| time()                 | double     | Current game time in ticks |
| dayTime() | double | Current day time in ticks. Keeps counting past 24000, use `g.dayTime() % 24000` for the time of day |
| moonPhase() | int | Moon phase, 0 to 7. 0 is full moon, 4 is new moon (1.21.1) |
| moonBrightness() | double | How bright the current moon phase is. 1 at full moon, 0 at new moon (1.21.1) |
| season()               | String     | Current season name, if a season mod is present |
| seasonNumber()         | double      | Current season number. 0-1 |
| skyType() | int | Sky type of current dimension. 1 for overworld, 2 for end, 0 for none|
| dimensionType() | String | Name of current dimension |
| seaLevel() | double | Sea level (Y coordinate) of the current dimension |
| renderDistance() | double | Render distance from game options, in chunks |
| rain()                 | double     | Current rain + thunder value. 0-1 |
| difficulty() | double | World difficulty. 0 peaceful, 1 easy, 2 normal, 3 hard |
| environmentAttribute(attributeName: String) | String - number| Value of a global named environment attribute |
| lastInteractedEntity() | Entity Context / null | The last entity the player right-clicked (e.g. the villager whose trade screen is open). Null if none or it despawned, so guard with `hasInteracted()` |
| hasInteracted()        | boolean    | True if `lastInteractedEntity()` is currently available |

### Positional Context

This one is shared between Player Object, Particle Object, Camera Object and more. It's also found alone in Colormap Expressions or Block Modifiers under the name `object` or `o`
Its simply reported here for brevity not to duplicate its content into each of those sections below.
The section itself contains a lot of functions that query the world for attributes that are relevant at a particular block position.

| Method                        | Return Type | Description / Notes |
|-------------------------------|------------|-------------------|
| x()                          | double     | Object X position |
| y()                          | double     | Object Y position |
| z()                          | double     | Object Z position |
| distSq(other: Object)        | double     | Squared distance to another positional object, like `o.distSq(p)`. Faster than calling dist |
| dist(other: Object)          | double     | Distance to another positional object |
| block()                        | String     | Registered name of the block at the current position |
| blockState()                   | String     | Full string representation of the block state |
| blockStateValue(input: Object) | String / number      | Value of a specific block state property |
| biome()                        | String     | Name of the biome at the current position |
| biomeIndex()                    | double | Legacy biome mapper |
| biomeIndex(biomeMapper: String)| double | Biome index using a specific mapper |
| temperature()                   | double     | Climate temperature of the biome |
| downfall()                      | double     | Climate rainfall of the biome |
| skyLight()                       | int        | Sky light level at the current position position |
| blockLight()                     | int        | Block light level at the current position position |
| canSeeSky()                      | boolean    | True if the position can see the sky |
| hasEntitiesWithin()              | boolean    | True if any entities intersect the object's bounds |
| hasBlockTag(tag: String)         | boolean    | True if the block matches the given tag |
| hasBiomeTag(tag: String)         | boolean    | True if the biome at this position is in the given tag, like `o.hasBiomeTag('minecraft:is_forest')` |
| hasAirAt()                          | boolean    | True if the position is air |
| hasFluid()                        | boolean    | True if the position contains fluid |
| fluid()                           | String | Name of the fluid at the current position |
| hasBlockEntity()                  | boolean    | True if the position has a block entity |
| blockEntity()                     | String     | Name of the block entity, or "null" |
| environmentAttribute(attributeName: String) | String - number| Value of a named environment attribute at the current position |

#### Neighbor Navigation

When the object is a **Block Context or Player Context** (Colormap Expressions and Block Modifiers), you can hop to a neighboring block position and query it with the exact same functions listed above. Each accessor returns a new block object, so they chain: `north.up.block`, `down.hasFluid`, `relative(1, 0, -1).skyLight`.

| Method                        | Return Type | Description / Notes |
|-------------------------------|-------------|---------------------|
| relative(dx, dy, dz)          | Block object | Block at the given offset from the current position |
| north()                       | Block object | Block one step to the north (−Z) |
| south()                       | Block object | Block one step to the south (+Z) |
| west()                        | Block object | Block one step to the west (−X) |
| east()                        | Block object | Block one step to the east (+X) |
| up()                          | Block object | Block one step up (+Y) |
| down()                        | Block object | Block one step down (−Y) |

> [!NOTE]
> Neighbor queries are capped at **8 blocks per axis from the source block**. The cap is measured from where the expression started, not per hop, so chaining more steps (e.g. `north.north.north...`) can never reach past that box; offsets beyond it are clamped back to the boundary. This keeps expressions from scanning arbitrarily far into the world every frame.

### Entity Context

This type is used for Entity Context, called `object`or `o`, just available in Entity Modifiers Expressions.
Here is its complete API.
The functions from Positional Context are also included in this but wont be reported below.

| Function             | Return Type | Description / Notes                                                                                                               |
|----------------------|------------|-----------------------------------------------------------------------------------------------------------------------------------|
| xd()                 | double     | Player X velocity                                                                                                                 |
| yd()                 | double     | Player Y velocity                                                                                                                 |
| zd()                 | double     | Player Z velocity                                                                                                                 |
| inWater()            | boolean    | True if player is in water                                                                                                        |
| onFire()             | boolean    | True if player is on fire                                                                                                         |
| swimming()           | boolean    | True if player is swimming                                                                                                        |
| flying()             | boolean    | True if player is fall flying                                                                                                     |
| crouching()          | boolean    | True if player is crouching                                                                                                       |
| sleeping()           | boolean    | True if player is sleeping                                                                                                        |
| onGround()           | boolean    | True if player is on the ground                                                                                                   |
| health()             | double     | Current player health                                                                                                             |
| maxHealth()          | double     | Maximum player health                                                                                                             |
| hurtTime()           | double     | Time since last damage                                                                                                            |
| age()                | int        | Player tick count (age)                                                                                                           |
| speed()              | double     | Player movement speed                                                                                                             |
| speedSq()            | double     | Player movement speed squared. Faster than calling speed                                                                          |
| walkAnimation()      | double     | Walk animation position                                                                                                           |
| walkAnimationSpeed() | double     | Walk animation speed                                                                                                              |
| mainHandItem()       | String     | Registered name of main hand item                                                                                                 |
| offHandItem()        | String     | Registered name of offhand item                                                                                                   |
| armor(slot: String)  | String     | Registered name of armor in the given slot (feet, legs, chest, head)                                                              |
| hasEffect(id: String) | boolean   | True if the entity has the given mob effect (e.g. `minecraft:speed`)                                                              |
| height()             | double | Bounding box height                                                                                                               |
| width()              | double| Bounding box width                                                                                                                |
| eyeHeight()          | double | eye height                                                                                                                        |
| owner()              | Entity Context / null | Another entity context of the entity that owns this entity, used for pets and projectiles. Can be null so you must check for that |
| entityType()         | String | Registered id of the entity type (e.g. `minecraft:villager`)                                                                      |
| profession()         | String | Villager profession id (e.g. `minecraft:cleric`), or `""` if the entity is not a villager                                         |

### Player Context
Called `player` or shorthand `p`; available in every expression type.

It can use EVERYTHING described in Entity Context PLUS these:

| Function | Return Type | Description / Notes |
|------------------------|------------|-------------------|
| itemUseTicks()                   | double     | Item use ticks |
| itemUsed() | string | Item used |
| gameMode() | string | Game mode of the player: `survival`, `creative`, `adventure` or `spectator` |

### Particle Context

This one is used in _Particle Modifiers_ or _Custom particles_. You will be able to reference it with the keyword `object` or `o`.
The functions from Positional Context are also included in this but wont be reported below.
Here is its complete API.

| Method / Field        | Return Type | Description / Notes |
|-----------------------|------------|-------------------|
| xd()                  | double     | Particle X velocity |
| yd()                  | double     | Particle Y velocity |
| zd()                  | double     | Particle Z velocity |
| red()                 | double     | Red color component (1.0 if not a quad particle) |
| green()               | double     | Green color component (1.0 if not a quad particle) |
| blue()                | double     | Blue color component (1.0 if not a quad particle) |
| alpha()               | double     | Alpha transparency (1.0 if not a quad particle) |
| roll()                | double     | Particle roll (0.0 if not a quad particle) |
| size()                | double     | Particle size (default 0.15F if not a quad particle) |
| age()                 | int        | Current particle age |
| life()                | int        | Total particle lifetime |
| color() | int | rgb color|
| custom() | double | Particle Custom variable. You just have 1 of these |
| custom(name: String) | double | A _named_ custom variable, declared under the particle's `customs`, or set with `custom(name, value)`. Case insensitive, unset ones read 0 |

> [!TIP]
> **Advanced:** Particle context also allows you to SET values directly. This is useful as it lets
> you run LESS expressions per particle and hence may give a performance boost. The syntax is
> simple: the variable names are the same as the getters above, but can be prefixed by a `set`
> keyword. Additionally the `setRemoved` / `removed` and `setColorFrom(colormapName: String)` /
> `colorFrom(colormapName: String)` functions are available.

These can also be used in a `ticker` or `initializer` (not supported yet) custom particle object
without the need to have nested expressions; the ticker itself WILL BE an expression that does
everything.

This might or might **not** improve performance.

```javascript
{
  "ticker": "
     if(o.age>4){
       o.setRemoved();
     };
     o.roll = 2 + o.roll;
     o.alpha = 0.4;
     o.setBlue(1.0);
     o.setColorFrom('my_pack:my_colormap');
  "
}
```

### Camera Context

This one can be accessed with `camera` or `c` in all expressions.
It includes all the functions from Positional Context.

| Method / Field               | Return Type | Description / Notes |
|-------------------------------|------------|-------------------|
| yaw()                        | double| Camera yaw rotation |
| pitch()                      | double| Camera pitch rotation |
| roll()                       | double| Camera roll rotation |
| detatched()                  | boolean    | True if camera is detached |
| viewDistance()       | int        | Current render distance from game options |
| fov() | double | Fov angle in degrees |
| firstPerson() | bool | Helper. Similar to checking above or below |
| type() | string | one of the 3 camera types: "first_person", "third_person_back" , "third_person_front"|
| lookingToward(x: double, y: double, z: double) | boolean | Helper function that checks if a position is infront of the camera and within its FOV|

### Random Context

Contrary to math functions, random math functions are accessed by a `random` or `r` object. This is done since random invocations could be seeded and deterministic and hence isn't a global property. For instance a random call in a block colormap will always result in the same value at a particular position.
Accessible in all expressions.

| Method / Field                  | Return Type | Description / Notes |
|---------------------------------|------------|-------------------|
| randInt()                        | int        | Returns a random integer |
| randInt(bound: int)              | int        | Returns a random integer between 0 (inclusive) and bound (exclusive) |
| randInt(origin: int, bound: int)| int        | Returns a random integer between origin (inclusive) and bound (exclusive) |
| rand()                            | double     | Returns a random double between 0.0 and 1.0 |
| rand(bound: double)               | double     | Returns a random double between 0.0 and bound |
| rand(origin: double, bound: double)| double   | Returns a random double between origin and bound |
| gaussian()                        | double     | Returns a random number following standard Gaussian distribution |
| gaussian(mean: double, deviation: double) | double | Returns a random Gaussian with given mean and standard deviation |
| noise(name: String, x: double, y: double) | double | Returns the value of a registered noise at (x, y). See [Custom Noises](#custom-noises) |
| noise(x: double, y: double)       | double     | Returns the value of the default Perlin simplex noise at (x, y) |

### Math Functions

These dont need a context and can be called directly. Also listed are some constant values you can use.

| Method / Field           | Return Type | Description / Notes |
|---------------------------|------------|-------------------|
| PI                        | double     | Constant π |
| TAU                       | double     | Constant 2π |
| E                         | double     | Constant e |
| PSI                       | double     | Golden ratio|
| sin(x: double)            | double     | Sine of x (radians) |
| cos(x: double)            | double     | Cosine of x (radians) |
| tan(x: double)            | double     | Tangent of x (radians) |
| atan2(y: double, x: double)| double   | Arc tangent of y/x |
| sqrt(x: double)           | double     | Square root of x |
| abs(x: double)            | double     | Absolute value of x |
| log(x: double)            | double     | Natural logarithm of x |
| exp(x: double)            | double     | Exponential e^x |
| pow(a: double, b: double) | double     | a raised to the power of b |
| floor(x: double)          | double     | Largest integer ≤ x |
| ceil(x: double)           | double     | Smallest integer ≥ x |
| round(x: double)          | double     | Closest integer to x |
| fract(x: double)          | double     | Fractional part of x |
| sign(x: double)           | double     | Sign of x (-1, 0, 1) |
| radians(degrees: double)  | double     | Convert degrees to radians |
| degrees(radians: double)  | double     | Convert radians to degrees |
| mod(x: double, y: double) | double     | Positive modulo of x by y |
| min(a: double, b: double) | double     | Minimum of a and b |
| max(a: double, b: double) | double     | Maximum of a and b |
| clamp(val: double, min: double, max: double) | double | Clamp val between min and max |
| square(x: double)         | double     | x squared |
| cube(x: double)           | double     | x cubed |
| lerp(a: double, b: double, t: double) | double | Linear interpolation between a and b |
| inverseLerp(a: double, b: double, v: double) | double | Normalized position of v between a and b |
| smoothstep(edge0: double, edge1: double, x: double) | double | Smoothstep interpolation between edges |
| distSquare(x1: double, y1: double, x2: double, y2: double) | double | Squared distance between two points |
| distSquare(p1: Vec3i, p2: Vec3i) | double | Squared distance between two Vec3i points |
| dist(x1: double, y1: double, x2: double, y2: double) | double | Distance between two points |
| dist(p1: Vec3i, p2: Vec3i) | double | Distance between two Vec3i points |
| red(color: double)        | double     | Red component of ARGB color (0 to 1) |
| green(color: double)      | double     | Green component of ARGB color (0 to 1) |
| blue(color: double)       | double     | Blue component of ARGB color (0 to 1) |
| alpha(color: double)      | double     | Alpha component of ARGB color (0 to 1) |
| color(r: double, g: double, b: double, ?a: double) | int | Packs RGBA floats into ARGB int. Values are clamped to 0-1, alpha defaults to 1 |
| withAlpha(color: double, a: double) | int | Same color with a different alpha (0 to 1) |
| lerpColor(from: double, to: double, t: double) | int | Blends two colors, t = 0 gives `from` and t = 1 gives `to` |
| lerpHsb(from: double, to: double, t: double) | int | Like lerpColor but blends hue, saturation and brightness, going around the hue wheel the short way. Colors in between stay vivid: red to blue passes through bright magenta instead of a dark purple |
| hsb(h: double, s: double, b: double) | int | Color from hue, saturation and brightness, all 0 to 1. Hue wraps around, so 1.2 is the same as 0.2 |
| hue(color: double)        | double     | Hue of the color (0 to 1) |
| saturation(color: double) | double     | Saturation of the color (0 to 1) |
| brightness(color: double) | double     | Brightness of the color (0 to 1) |

Colors are plain numbers, so hex works too: `0xFF8800` is orange with 0 alpha, `0xFFFF8800` the opaque one. For example `hsb(hue(c) + 0.1, saturation(c) * 0.5, brightness(c))` shifts the hue of `c` and halves its saturation, and `hsb(o.age / o.life, 1, 1)` cycles a particle through the rainbow over its life.

### Global Functions

These are accessible anywhere just like math ones

| Method / Field                  | Return Type | Description / Notes |
|---------------------------------|------------|-------------------|
| colormap(colormapName: String, ?x: int, ?y: int, ?z: int, ?tintIndex: int) | int | Samples a custom colormap at the specific position. The tint index picks the entry of an indexed colormap, without it the untinted one is used. Last 4 parameters are optional |
| config(configId : string) | string / number| Config value of the custom [Polytone Config](Polytone-Configs) |
| modOn(modId : string, ?modVersionrange : string) | boolean | Returns if a mod is loaded. Version range is optional. Can be single version or range |
| dateYear() | int | Current system year |
| dateMonth() | int | Current system month |
| dateDay() | int | Current system day |
| dateHour() | int | Current system hour |
| dateMinute() | int | Current system minute |
| dateTime() | int | Current system time |
| dateDayOfYear() | int | Current system day of year |
| modLoader() | string | Current Mod Loader. Can be `Fabric` or `NeoForge` |

### Global Expressions

This is an advanced concept that allows you to run certain expressions every tick to set certain global variables that you can then reference in your Script Expressions.

To do so you'll have to place json files in the `global_expressions` folder. Syntax is very simple and fields are as in the following example.

```json
{
  "update_interval": 1,
  "default_value": 0,
  "expression": "g.time + p.age/2 + g.rain"
}
```

Given the name of the json file, a variable with the name `[file namespace]_[file name]` will be assigned every `update_interval` ticks according to your expression. You can then reference it in your other Scripting Expressions.
For instance imagine your pack namespace is `my_pack` and the json file is called `some_calculation`, then you can reference it like such:

```
{
 "some_example_expression_field": "sin(my_pack_some_calculation + 3) / 2.0"

}
```

> [!NOTE]
> If you need more functions added to the API, contact me.

## Custom Noises

`r.noise(x, y)` samples a built-in simplex perlin noise with one octave of 1 and seed 0.

You can define your own Perlin noises in `polytone/noises`. A noise has a `seed` and a list of `octaves`:

```json
{
  "seed": 42,
  "octaves": [
    -5, 1, 2
  ]
}
```

Reference it by its id. For a noise at `mypack:mynoise`:

```json
{
  "some_expression": "r.noise('mypack:mynoise', g.time, 0)"
}
```

## Legacy Math Expressions

Before scripting, expressions were plain exp4j math with uppercase variables, like `"0.2 + abs(POS_X) + rand() * 0.2"`. Fields that existed back then still accept that syntax so old packs keep loading, but it is deprecated. Write new packs with scripting.

Two fields are still legacy only: the `expression` field of [Custom Item Models](Custom-Item-Models-(CIM)) and particle colors in [Custom Colors](Custom-Colors#particle-colors).

To update an old expression, swap the variables and functions like this:

| Legacy | Scripting |
|---|---|
| `POS_X`, `POS_Y`, `POS_Z` | `o.x`, `o.y`, `o.z` |
| `TEMPERATURE`, `DOWNFALL` | `o.temperature`, `o.downfall` |
| `SKY_LIGHT`, `BLOCK_LIGHT` | `o.skyLight`, `o.blockLight` |
| `TIME` | `g.time` |
| `DAY_TIME` | `g.dayTime` |
| `RAIN` | `g.rain` |
| `SEASON` | `g.seasonNumber` |
| `PLAYER_X`, `PLAYER_Y`, `PLAYER_Z` | `p.x`, `p.y`, `p.z` |
| `PLAYER_SPEED_SQUARED` | `p.speedSq` |
| `RENDER_DISTANCE` | `g.renderDistance` (in chunks, `c.viewDistance` is the same in blocks) |
| `DISTANCE_SQUARED` | `o.distSq(p)` |
| `state_prop(i)` | `o.blockStateValue('propName')` (takes the property name and returns the raw value, not a 0-1 one) |
| particle `AGE`, `LIFETIME`, `SIZE`, `ROLL`, `CUSTOM`, `COLOR` | `o.age`, `o.life`, `o.size`, `o.roll`, `o.custom`, `o.color` |
| particle `SPEED` | `sqrt(square(o.xd) + square(o.yd) + square(o.zd))` |
| particle `X`, `Y`, `Z`, `DX`, `DY`, `DZ` | `o.x`, `o.y`, `o.z`, `o.xd`, `o.yd`, `o.zd` |
| particle `RED`, `GREEN`, `BLUE`, `ALPHA` | `o.red`, `o.green`, `o.blue`, `o.alpha` |
| `rand()`, `gaussian()`, `noise(a, b)` | `r.rand()`, `r.gaussian()`, `r.noise(a, b)` |
| `noise_mypack_mynoise(a, b)` | `r.noise('mypack:mynoise', a, b)` |
| `pi`, `e` | `PI`, `E` |
| `a ^ b` | `pow(a, b)` |

`SUN_TIME` has no scripting equivalent yet.

So `"4*RENDER_DISTANCE - (min(RAIN * 2, 1) * 144)"` becomes `"4 * g.renderDistance - min(g.rain * 2, 1) * 144"`.
