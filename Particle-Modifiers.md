Particle Modifiers are a simple way to customize any particle in the game

While changing the behavior of a partice during its lifetime is not possible, these allow to change some simple properties of them on creation such as:
* Color
* Size
* Speed
* Lifetime

To create one simply create a `.json` file in `assets/[your pack name]/polytone/particle_modifiers/[particle id namespace]/[particle id name].json`. 
Using the path `assets/[particle id namespace]/polytone/particle_modifiers/[particle id name].json` will also work.

Inside this file you'll be able to place a list of _Math Expression_, one for each of the values you would like to modify. Here's an example

```json
{
   "color": "34353",
   "size": "SIZE * 2",
   "speed": "sin(rand()*2*pi)",
   "lifetime": "20 + rand()*20"
}
```