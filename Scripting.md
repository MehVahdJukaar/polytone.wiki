Many aspects of polytone can support _Math Expression Scripting_.
This allows you to add simple math expressions in your jsons to define more intricate behaviors.

All epression must be in a string format and can use some custom defined variables as well as some statically defined ones.

The return value of each expression must be a number between 0 and 1. If it is not it will be clamped to the nearest value.

Things that support these are
* Colormap `xGetter`
* Colormap `yGetter`
* Particle Parameters (all)

The language used is very simple and is powered by **Exp4J** library. 
You can read about it here on its official documentation: https://www.objecthunter.net/exp4j/#Usage

Here is an example of a simple expressions that returns the abslolute value of a block position with some added randomness.

```
"xGetter": "0.2 + abs(POS_X) + random() * 0.2"
```

The functions and variables accesible to each expression changes depending on the object the expression belongs to.

Here is a list of all globally available Variables and Expressions. Note that whats' in parentesys is the name of the argument. 

All functions follow their standard definition, basically they are what you would expect.


| Globbal Variables |
|---|
|pi |
|π|
|e|
|φ|

|Global Functions|
|---|
|abs(val)|
|acos(val)|
|asin(val|
|atan(val)|
|atan2(y, x)|
|cbrt(val)|
|ceil(val)|
|cos(val)|
|cosh(val)|
|exp(val)|
|floor(val)|
|log(val)|
|log10(val)|
|log2(val)|
|sin(val)|
|sinh(val)|
|sqrt(val)|
|tan(val)|
|tanh(val)|
|signum(val)|
|rand()|
|step(val, threshold)|
|smoothstep(val, edge0, edge1)|


|Operators| Explanation|
|-----|----|
|a == b| equals|
|a + b| addition|
|a - b| subtraction|
|a * b| multiplication|
|!a| factorial|
|a>b| greater|
|a<b|less than|
|a>=b| greter of or equal|
|a<=b| less than or equal|
|a ^ b| power|
|a / b| division| 

Here will be a list of function and variables specific to certain scopes:


### Colormaps
|Functions| Explanation |
|---|---|
|state_prop(index)| Gets the blockstate property of the block with the given index and returns the index of the value it has. For example