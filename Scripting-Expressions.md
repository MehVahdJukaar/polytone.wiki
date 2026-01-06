# Scripting Expressions

Many of the mod systems can be customized with Expression values, allowing for arbitrary dynamic queries of game parameters.
This system is VERY powerful but at the same time it's an avanced concept.

Scripting Expressions are a 1.21.11+ concept (for now) which replace the old Math Expressions.


## Introduction

This system is powered by the [MVEL](https://github.com/mvel/mvel) library, a Java scripting library which allows to create expressive scripting-like curly braced styled expressions. These will have a syntax very similar to other curly brackets scripting languages such as JavaScript and allow you to have things such as dynamic method invocations, local variable declarations, if statements and multiple line statements.

## Example

Here is a simple example that uses the expression system to do something complex:

```

```

## Context Functions

Expression scripting exposes a number of context object, each varying depending on the current expression that you are using.
Each object can be accessed with the `.` operator to invoke one of its functions.
Here is an example invoking the `getArmor` function on the `player` context object and returns 1 if the helmet is iron helmet.

```JavaScript
player.getArmor('head') == 'minecraft:iron_helmet' ? 1 : 0
```

Each function can either be called with its name (with or without brachets if it has no arguments) or with its getter.
Example for `age`, some of the valid syntaxes are.
- `player.age`
- `p.getAge()`
- `player.age()`

### Positional Context

This one is not found on its own and is shared between Player Object, Particle Object, Camera Object and more.
Its simply reported here for brevity not to duplicate its content into each of those sections below.
The section itself contains a lot of functions that query the world for attributes that are relevant at a particular block position.

| Method                        | Return Type | Description / Notes |
|-------------------------------|------------|-------------------|
| block()                        | String     | Registered name of the block at the cached position |
| blockState()                   | String     | Full string representation of the block state |
| blockStateValue(input: Object) | String / number      | Value of a specific block state property |
| biome()                        | String     | Name of the biome at the cached position |
| biomeIndex()                    | double | Legacy biome mapper |
| biomeIndex(biomeMapper: String)| double | Biome index using a specific mapper |
| temperature()                   | double     | Climate temperature of the biome |
| downfall()                      | double     | Climate rainfall of the biome |
| skyLight()                       | int        | Sky light level at the block position |
| blockLight()                     | int        | Block light level at the block position |
| canSeeSky()                      | boolean    | True if the position can see the sky |
| hasEntitiesWithin()              | boolean    | True if any entities intersect the object's bounds |
| hasBlockTag(tag: String)         | boolean    | True if the block matches the given tag |
| hasAirAt()                          | boolean    | True if the position is air |
| hasFluid()                        | boolean    | True if the positon contains fluid |
| fluid()                           | String | Name of the fluid at the current position |
| hasBlockEntity()                  | boolean    | True if the position has a block entity |
| blockEntity()                     | String     | Name of the block entity, or "null" |
| environmentAttribute(attributeName: String) | String - number| Value of a named environment attribute |

### Player Context

Called `player` or shorthand `p`.
Can be used in any expressions.
Here is its complete API.
The functions from Positional Context are also included in this but wont be reported below.


| Function | Return Type | Description / Notes |
|------------------------|------------|-------------------|
| x()                    | double     | Player X position |
| y()                    | double     | Player Y position |
| z()                    | double     | Player Z position |
| xd()                   | double     | Player X velocity |
| yd()                   | double     | Player Y velocity |
| zd()                   | double     | Player Z velocity |
| inWater()              | boolean    | True if player is in water |
| swimming()             | boolean    | True if player is swimming |
| flying()               | boolean    | True if player is fall flying |
| crouching()            | boolean    | True if player is crouching |
| sleeping()             | boolean    | True if player is sleeping |
| onGround()             | boolean    | True if player is on the ground |
| health()               | double     | Current player health |
| maxHealth()            | double     | Maximum player health |
| hurtTime()             | double     | Time since last damage |
| age()                  | int        | Player tick count (age) |
| speed()                | double     | Player movement speed |
| walkAnimation()        | double     | Walk animation position |
| walkAnimationSpeed()   | double     | Walk animation speed |
| mainHandItem()         | String     | Registered name of main hand item |
| offHandItem()          | String     | Registered name of offhand item |
| armor(slot: String)    | String     | Registered name of armor in the given slot (feet, legs, chest, head) |

### Particle Object

This one is used in _Particle Modifiers_ or _Custom particles_. You will be able to reference it with they keyworld `object` or `o`.
The functions from Positional Context are also included in this but wont be reported below.
Here is its complete API.

| Method / Field        | Return Type | Description / Notes |
|-----------------------|------------|-------------------|
| x()                   | double     | Particle X position |
| y()                   | double     | Particle Y position |
| z()                   | double     | Particle Z position |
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
| hasEntitiesWithin()   | boolean    | True if any entities intersect particle bounding box |
