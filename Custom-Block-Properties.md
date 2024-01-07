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

To alter the sound of a block to an existing Sound Type simply add the string `"sound_type": "[sound type name]"`.
The resoulting file could look like this:
```
{
   "sound_type": "sculk"
}
```

Here is a list of existing vanilla Sound Types:

| Sound Type Name |
|--------|
|empty|
|wood|
|gravel|
|grass|
|lily_pad|
|metal|

You can also define your own Sound Types. To do so you'll have to consult the minecraft wiki for a list of existing Sound Events or use the `playsound` command auto suggestion feature.

Once you have choosen your Sound Events you can add them to the block by adding a `break_sound`, `place_sound`, `hit_sound` and `step_sound` field as follows. 
You'll also be able to specify a `volume` and `pitch`, thought these two are optional

```
{
   "sound_type": {
      "break_sound": "block.wet_grass.break",
      "place_sound": "entity.witch.death",
      "hit_sound": "minecraft:wet_grass.break",
      "step_sound": "block.bamboo.step",
      "pitch": 1,
      "volume": 1
   } 
}
```

If you are feeling fancy and would like to not define a new sound event each time, you can also define that `sound_type` block in the `[your pack name]/polytone/sound_types/[your sound type name].json` folder.
The file you'll place there could be as follows:

```
{
   "break_sound": "block.wet_grass.break",
   "place_sound": "entity.witch.death",
   "hit_sound": "minecraft:wet_grass.break",
   "step_sound": "block.bamboo.step"
}
```

Then inside your _Custom Block Property_ file you'll be able to reference it using `"[your pack name]:[your sound type name]"`, as follows:

```
{
   "sound_type": "my_awesome_resource_pack:my_sound_event"
}
```