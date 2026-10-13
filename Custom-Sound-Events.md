# Custom Sound Events

Polytone lets you register custom Sound Events via Resource Pack.

This will be handy if you intend to use them in your _SoundTypes_ via [Block Properties Modifiers](Block-Properties-Modifiers).

Sound Types represent a new Sound that the game can play and are associated to one or more `.ogg` file.

> [!NOTE]
> Normally sound events are a server and client concept, with Polytone you can add them to the client too.
>
> If you have need them on server side or they canse issues and you access to mods like KubeJS, it is recommended to register your Sound Types there instead.

## Registering Sound Events

To add new sound events it's super simple: add a list of comma separated sound event names in `assets/[your namespace]/polytone/sound_events.csv`.
Here's an example:

```csv
sound.lead.place,
sound.lead.break,
sound.zinc.hit
```

This will register those 3 sound events under YOUR PACK namespace. This means that to reference them you'll need to call them with their fully qualified id `[your namespace]:[name]`.
Say for example that your pack is called `my_pack`, then the events registry names will be something like `my_pack:sound.lead.place`.

## Setting up `sounds.json`

Once you have done this the only remaining thing is to tell the game which Sound Files to use when a Sound Event plays.
To do so you'll need to edit the `sounds.json` file in your resource pack at the location `assets/[your namespace]/sounds.json`

This is a vanilla concept and as such you can reference the [Official Minecraft Wiki](https://minecraft.fandom.com/wiki/Sounds.json) for more info about this but here's a quick example:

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

## Sounds Load Conditions

Entries in any `sounds.json` accept the same `polytone_condition` field as pack overlays (see [Tweaks](Extra-Features-&-Tweaks)). If it is false the entry is ignored.
Use this to easily add conditional sounds without cluky overlaus.
```json
{
  "block.anvil.land": {
    "replace": true,
    "polytone_condition": { "require_config": "my_pack:quiet_anvils" },
    "sounds": ["my_pack:anvil/soft_land"]
  }
}
```
