Using _Custom Block Properties_ you will be able to change many features of a specific block such as:
* Block Sound
* Block Offset
* Block Map Color
* Block Colormap

Doing so is very simple!

First you'll need to create a `.json` file in your resource pack folder in `[your pack name]/polytone/properties/[block mod id]/[block id].json`.
Say for example the block you want to edit is `create:deployer`, then the file will be `[your pack name]/polytone/properties/create/deployer.json`

Note that vanilla blocks dont _need _the `/minecraft` folder


Here we'll see what you can put in it to change each of those features.

## Block Sounds

To alter the sound of a block to an existing Sound Event simply add the string `"sound_event": "[sound event name]"`.
The resoulting file could look like this:
```
{
   "sound_event": "sculk"
}
```
