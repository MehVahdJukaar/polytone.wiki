Many aspects of polytone can support _Math Expression Scripting_.
This allows you to add simple math expressions in your jsons to define more intricate behaviors.

All epression must be in a string format and can use some custom defined variables as well as some statically defined ones.

The return value of each expression must be a number between 0 and 1. If it is not it will be clamped to the nearest value.

Things that support these are
* Colormap `xGetter`
* Colormap `yGetter`
* Particle Parameters (all)

The language used is very simple and is powered by Exp4J library. 
You can read about it here on its official documentation: https://www.objecthunter.net/exp4j/#Usage

Here is an example of a simple expressions that returns the square of a block position with some added randomness.

```
"xGetter": "0.2 + POS_X * POS_X + random() * 0.2"
```