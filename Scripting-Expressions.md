# Scripting Expressions

Many of the mod systems can be customized with Expression values, allowing for arbitrary dynamic queries of game parameters.
This system is VERY powerful but at the same time it's an avanced concept.

Scripting Expressions are a 1.21.11+ concept (for now) which replace the old Math Expressions.


## Introduction

This system is powered by the [MVEL](https://github.com/mvel/mvel) library, a Java scripting library which allows to create expressive scripting-like curly braced styled expressions. These will have a syntax very similar to other curly brackets scripting languages such as JavaScript and allow you to have things such as dynamic method invocations, local variable declarations, if statements and multiple line statements.


### Player Object

Called `player` or shorthand `p`. Here is its complete API.
Remember that each function can either be called with its name (with or without brachets if it has no arguments) or with its getter.
Example for `age`, some of the valid syntaxes are.
- `player.age`
- `p.getAge()`
- `player.age()`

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