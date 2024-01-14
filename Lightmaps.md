Lightmaps will allow you to tweak the light color of light sources and sky light in the game.

As a brief introduction the game works by having two Light Values: Block Light and Sky Light.
Block light is emanated by blocks such as torches while skylight only depends on sky access. Certain dimensions have a constant skylight or no skylight at all.

Each of them can have an integer value between 0 and 15.
To get the actual light color at a certain position the game simply reads a 16x16 Light Texture pixel value at the coordinates `x = block light` and `y = sky light`

Here shown below is the vanilla minecraft lightmap.
This texure cannot be edited and the game darkens it/ brightens it as the time of day varies. It also applies some random variant to the torch light to simulate flicker, as well as other alterations due to effects such as Night Vision and Darkness.


Polytone lightmap feature allows to fully customize the lightmap behavior through the use of some Lightmap Textures

To create a Lightmap, just like Colormaps, you'll need a `.png` file and optionally a `.json` configuration file. These have to be at the location `assets/[target dimension namespace]/polytone/lightmaps/[target dimension name].png` (preferred) or `assets/[your mod namespace]/polytone/lightmaps/[target dimension namespace]/[target dimension name].png`
Once again both files will need to have the same name to be associated with eachother.

As you might have noticed Lightmaps are per dimension. They will work for both modded and vanilla ones.



## Rain and Thunder Lightmaps

By adding the string `_thunder` or `_rain` at the very end of your texture file you'll be able to define lightmaps specific for those events. Note that if you do the .json file will need its normal name. Obviously adding these extra textures is optional.
Note that if you dont the game will follow its normal logic, sampling the lightmap using lower skylight valye when its raining and thundering (say from 0 skylight to 10 instead of 15).

If you do however define them know that by default their sampling behavior will span the entire lightmap meaning you are likely want to darken them manually.

## Lightmap Configuration

In addition to adding one or more texture files you can also add a `.json` file to provide additional configuration. It can contain the following entries:


| Parameter | Default value | Function |
|---|----|----|
|`sky_getter`| `default` | determines how the game calculates which X axis pixel to choose from the Sky Lightmap (upper 16 pixels).|
|`torch_getter`| `default` | determines how the game calculates which X axis pixel to choose from the Torch Lightmap (lower 16 pixels).|
|`lightning_strike_columns`| true| true if last column should represent lightning strike colors.|
| `sky_lerp_factor`| 0.5 | affects sky colors iterpolation time. Set to 0 to have instant transitions. Set to a higher numbers to have smoother transition between colors.|
| `sorch_lerp_factor`| 0 | affects sky colors iterpolation time. Best to keep it low if you intend to use torch flicker.|

All parameters are optional.

Let's see an example first

```json
{
   "sky_getter": "smooth",
   "torch_getter": "rand()*rand()",
   "torch_lerp_factor": 0.001
}
```