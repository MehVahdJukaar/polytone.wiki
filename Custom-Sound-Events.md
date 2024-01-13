This feature is **EXPERIMENTAL **and could break at any time. Use with care.

Polytone lets you register custom Sount Events via Resource Pack.

This will be handy if you intend to use them in your SoundTypes via Custom Block Properties.


**Registering only works if your resource pack is loaded when the game boots!**

This means that you'll have to reboot your game every time you change these

To add new sound events its super simple, simply add a list of comma separated sound event names in `assets/[your pack name]/polytone/sound_events.csv`
Here's an example:

```properties
sound.lead.place,
sound.lead.break,
sound.zinc.hit
```

This will register those 3 sound events under YOUR PACK namespace. This means that to reference them you'll need to call them with their fully classified id `[your pack name]:[your sound event name]`.
Say for example that your pack is called `_my_pack_`, then the events registry names will be something like `my_pack:sound.lead.place`.


Once you have done this the only remaining thing is to tell the game which Sound Files to use when a Sound Event plays.
To do so you'll need to edit the `sounds.json` file in your resource pack at the location `assets/[your pack name]/sounds.json`

You can reference the [Official Minecraft Wiki](https://minecraft.fandom.com/wiki/Sounds.json) for more info about this but here's a quick example:

```json
{
  "sound.zinc.hit": {
    "sounds": [
      {
        "name": "my_pack:zinc/hit_0",
        "stream": true
      }
    ],
    "subtitle": "subtitle.my_pack.zinc.hit"
  }
}

```

Note that the content of the `"sounds"` object is a list contaning the path of the actual `.ogg` files that will be played. 
Also remember to add a translation string in your lang file.
