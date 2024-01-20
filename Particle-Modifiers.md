Particle Modifiers are a simple way to customize any particle in the game

While changing the behavior of a partice during its lifetime is not possible, these allow to change some simple properties of them on creation such as:
* Color
* Size
* Speed
* Lifetime

## Json Format

To create one simply create a `.json` file in `assets/[particle id namespace]/polytone/particle_modifiers/[particle id name].json` will also work.

### Explicit targeting

Alternatively, if you want to manually specify your targets particles, you can place this json in `assets/[your pack namespace]/polytone/particle_modifiers/[some name].json` (Any path will work but this is recommended to avoid overwriting Implicit defined targets).
Useful if you want yo modify more than 1 target for the same json.

Then you can add the `targets` field containing a list of valid particle ids to the json as follows:

```json
{
   "targets": ["minecraft:poof", "minecraft:smoke"]
}
```


Inside this file you'll be able to place a list of _Math Expression_ (see [Scripting Page](https://github.com/MehVahdJukaar/polytone/wiki/Scripting)), one for each of the values you would like to modify. Here's an example

```json
{
   "color": "34353",
   "size": "SIZE * 2",
   "speed": "sin(rand()*2*pi)",
   "lifetime": "20 + rand()*20"
}
```

Here are all the particle properties you can use to modify:


|Field Name|Function|
|----|----|
|`color`|Particle Color|
|`red`|Particle Color Red Channel|
|`green`|Particle Color Green Channel|
|`blue`|Particle Color Blue Channel|
|`alpha`|Particle Color Alpha Channel|
|`life`|Particle Lifetime in Ticks|
|`speed`|Particle Initial Speed Magnitude|