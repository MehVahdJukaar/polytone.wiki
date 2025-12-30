# Environment Attributes

Environment attributes are a very powerful Vanilla Minecraft concept added in 1.21.11 which allow to customize many of the game parameters (called `EnvironmentAttribute`) through a standardized an unified system.

Polytone makes uses of this system to allow arbitrary client-sided customization of the game `EnvironmentAttribute`s through designated fields in `BiomeModifiers` and `DimensionModifiers`.

This system is very intricate but understanding it will allow you to unlock a lot of customization option for your resource pack so bare with me.
Some example are allowing customization of:
- fog
- sun angle
- cloud height
- sunset color 


**BEFORE WE START**
You should first be aware that there is a dedicated page on official **Minecraft WIki** [HERE](https://minecraft.wiki/w/Environment_attribute). 
Many of the information here will relay you as the info provided will not be exhaustive and more explanatory in nature.


## Types

As mentioned previously the system core idea is to allow customization of various ingame attributes. 
These are called `EnvironmentAttribute`s.

Each attribute can represent a parameter the game uses and can be purely visual, like `visual/moon_angle` or have a gameplay function, like `gameplay/water_evaporates`.

While Polytone technically allows editing both, given the modification is client side (as opposed to what one can do by editing the `Biome` or `Dimension` .jsons definitions directly), it only makes sense to alter the client side ones.

Each attribute also has a `AttributeType`, this is merely the data type of the attribute, for instance `boolean`, `rgb_color`, `background_music`...

For a complete list of each Environment Attribute please consult the [Official Wiki](https://minecraft.wiki/w/Environment_attribute) page linked above.
