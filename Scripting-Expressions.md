# Scripting Expressions

Many of the mod systems can be customized with Expression values, allowing for arbitrary dynamic queries of game parameters.
This system is VERY powerful but at the same time it's an avanced concept.

Scripting Expressions are a 1.21.11+ concept (for now) which replace the old Math Expressions.


## Introduction

This system is powered by the [MVEL](https://github.com/mvel/mvel) library, a Java scripting library which allows to create expressive scripting-like curly braced styled expressions. These will have a syntax very similar to other curly brackets scripting languages such as JavaScript and allow you to have things such as dynamic method invocations, local variable declarations, if statements and multiple line statements.


### Player Object

Called `player` or shorthand `p`, Here is its complete API.
Remember that each function can either be called with its name (with or without brachets) or with its getter.
Example for `age`, some of the valid syntaxes are 
- `player.age`
- `p.getAge()`
- `player.age()`