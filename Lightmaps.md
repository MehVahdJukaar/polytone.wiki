Lightmaps will allow you to tweak the light color of light sources and sky light in the game.

As a brief introduction the game works by having two Light Values: Block Light and Sky Light.
Block light is emanated by blocks such as torches while skylight only depends on sky access. Certain dimensions have a constant skylight or no skylight at all.

Each of them can have an integer value between 0 and 15.
To get the actual light color at a certain position the game simply reads a 16x16 Light Texture pixel value at the coordinates `x = block light` and `y = sky light`

Here shown below is the vanilla minecraft lightmap.
This texure cannot be edited and the game darkens it/ brightens it as the time of day varies. It also applies some random variant to the torch light to simulate flicker, as well as other alterations due to effects such as Night Vision and Darkness.


Polytone lightmap feature allows to fully customize the lightmap behavior through the use of some Lightmap Textures