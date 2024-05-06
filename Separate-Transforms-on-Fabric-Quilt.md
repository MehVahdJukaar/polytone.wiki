With Polytone version 1.17.12 you can use Forge's 'separate_transforms' method in resource packs.

# Separate Transforms

On Forge/Neoforge you are able to easily specify an in-hand model and a GUI model for your item/any item, this method does not exist on Fabric/Quilt. This is where Polytone comes into play, Polytone can read and use the model files for Forge and implement the custom models on Fabric/Quilt.

## What files do I need?

To start you will need 3 files in ``assets/yourmodid/models/item``:

First you need the GUI file to specify what sprite to use. This file needs to have a different name than the original model file of the item you are trying to overwrite, you can just append ``_gui`` to the filename.

```
{
  "parent": "item/generated",
  "textures": {
    "layer0": "supplementaries:item/flute"
  }
}
```

The second file is the in-hand model. This file also needs a different name, just append ``_in_hand`` to the filename.
```
{
	"credit": "Made by MehVahdJukaar",
	"textures": {
		"spyglass": "supplementaries:item/flute_model",
			    "particles": "supplementaries:item/flute",
			    "particle": "supplementaries:item/flute"
	},
	"elements": [
		{
			"from": [7, 0, 7],
			"to": [9, 14, 9],
			"rotation": {"angle": 0, "axis": "y", "origin": [8, 8.5, 8]},
			"faces": {
				"north": {"uv": [2, 2, 4, 16], "texture": "#spyglass"},
				"east": {"uv": [0, 2, 2, 16], "texture": "#spyglass"},
				"south": {"uv": [6, 2, 8, 16], "texture": "#spyglass"},
				"west": {"uv": [4, 2, 6, 16], "texture": "#spyglass"},
				"up": {"uv": [2, 0, 4, 2], "texture": "#spyglass"},
				"down": {"uv": [4, 0, 6, 2], "texture": "#spyglass"}
			}
		}
	],
	"gui_light": "front",
	"display": {
		"thirdperson_righthand": {
			"translation": [0, -1, 0]
		},
		"thirdperson_lefthand": {
			"translation": [0, -1, 0]
		},
		"firstperson_lefthand": {
			"rotation": [0, 90, 0]
		},
		"ground": {
			"rotation": [90, 0, 0]
		},
		"gui": {
			"rotation": [-67.5, 0, 45],
			"scale": [1.5, 1.5, 1.5]
		},
		"head": {
			"rotation": [90, 0, 90],
			"translation": [5.5, 0, 0],
			"scale": [1.6, 1.6, 1.6]
		},
		"fixed": {
			"translation": [0, 0, -1.5],
			"scale": [1.5, 1.5, 1.5]
		}
	}
}
```

And lastly you will need the 'separate_transforms' model, this model has to be named the exact filename of the model you are trying to overwrite.
```
{
  "loader": "forge:separate_transforms",
  "base": {
    "parent": "supplementaries:item/flute_in_hand"
  },
  "perspectives": {
    "gui": {
      "parent": "supplementaries:item/flute_gui"
    },
    "ground": {
      "parent": "supplementaries:item/flute_gui"
    },
    "fixed": {
      "parent": "supplementaries:item/flute_gui"
    }
  },
  "textures": {
    "layer0": "supplementaries:item/flute",
    "particles": "supplementaries:item/flute",
    "particle": "supplementaries:item/flute"
  },
  "gui_light": "front",
  "display": {
    "thirdperson_righthand": {
      "rotation": [
        0,
        0,
        0
      ],
      "translation": [
        0,
        -1,
        0
      ],
      "scale": [
        1,
        1,
        1
      ]
    },
    "thirdperson_lefthand": {
      "rotation": [
        0,
        0,
        0
      ],
      "translation": [
        0,
        -1,
        0
      ],
      "scale": [
        1,
        1,
        1
      ]
    },
    "ground": {
      "rotation": [
        0,
        0,
        0
      ],
      "translation": [
        0,
        2,
        0
      ],
      "scale": [
        0.5,
        0.5,
        0.5
      ]
    },
    "head": {
      "rotation": [
        90,
        0,
        90
      ],
      "translation": [
        5.5,
        0,
        0
      ],
      "scale": [
        1.6,
        1.6,
        1.6
      ]
    },
    "firstperson_lefthand": {
      "rotation": [
        0,
        90,
        0
      ]
    }
  }
}
```