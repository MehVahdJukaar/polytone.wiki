# Polytone Configs

Configuration Entries allow you to define adjustable options for Polytone using JSON files. These options can be numeric sliders or string selections, and they are stored in the `config_entries` folder of your resource pack, for instance in `assets/[your namespace]/polytone/config_entries/[config name].json`.

To access the configs simply click the _Paintbrush Button_ on the **Resource Pack Screen** bottom right corner.

Configs can be used in _Scripting Expressions_, _Polytone Files Conditions_ and in _Pack Overlays_.

> [!NOTE]
> This feature is 1.21.11+ for now.

<img width="663" height="144" alt="image" src="https://github.com/user-attachments/assets/ff331b67-1c39-4922-b5d9-50ae3376428c" />

## Example Usage

Here is a quick example of how to _use_ a config in `pack.mcmeta`.
See the [Tweaks](Extra-Features-&-Tweaks) section for more info.

```json
{
  "pack": {
    "description": "some pack",
  },
  "overlays": {
   "entries": [
     {
       "polytone_condition": {
          "require_config": "my_pack:my_config"
       },
       "directory": "overlay_dir",
       "formats": [34, 34]
     }
    ]
  }
}

```

## JSON Format

Configuration entries come in four formats: **NumberConfig**, **StringConfig**, **BooleanConfig** and **ColorConfig**.

### Common Fields

These fields are shared by all config types:

| Field | Description |
|----------------|-------------|
| `value_translation` | Optional translation key for the UI label of the current value |
| `default_value` | The default value (type depends on the config type) |
| `presets` | Optional map of `preset name` to value. Feeds the **pack-wide** preset slider that sets many configs at once |
| `section_presets` | Optional map of `preset name` to value. Feeds this entry's **own section** preset slider |
| `section` | Optional grouping id. Entries sharing a section are listed together under a sub-header, titled by the `config.[namespace].section.[id]` lang key |
| `section_order` | Optional integer position of the whole section within the tab. A section sorts by the smallest `section_order` among its entries, otherwise alphabetically |
| `display_order` | Optional integer ordering of this entry among the others (default `0`) |
| `performance_impact` | Optional cost hint shown as a colored "Performance Impact" line in the tooltip. One of `low`, `medium`, `high`, `varies` |
| `wide` | Optional, default `false`. When `true` the option renders as a full-width row instead of a half-width paired button |
| `tooltip_images` | Optional map of `value string` to a preview image `{ "texture": id, "width": px, "height": px }`, drawn in the tooltip when that value is selected |

### Number Config

Renders as a slider. Adds:

| Field | Description |
|----------------|-------------|
| `min` | Optional minimum value (default `0`) |
| `max` | Optional maximum value (default `1`) |
| `step` | Optional increment step for sliders (default `0.1`) |

`presets`/`section_presets` values and `default_value` are numbers.

### String Config

Renders as a cycle button. Adds:

| Field | Description |
|----------------|-------------|
| `allowed_values` | List of allowed string options. i.e: `["big", "medium", "small"]` |

`presets`/`section_presets` values and `default_value` are strings.

### Boolean Config

Renders as an ON/OFF toggle. No extra fields beyond the common ones.

`presets`/`section_presets` values and `default_value` are booleans (`true`/`false`).

### Color Config

Renders as a button with a color swatch. Clicking it opens a color picker. Adds:

| Field | Description |
|----------------|-------------|
| `alpha` | Optional, default `false`. When `true` the color keeps its alpha and the picker shows an alpha bar |

`presets`/`section_presets` values and `default_value` are hex strings like `"#FF8800"` (or `"#80FF8800"` with alpha). Use strings here: a plain integer `default_value` would be read as a Number Config. In expressions `config(id)` returns the packed color int.

Example:

```json
{
   "default_value": 0.5,
   "min": 0.0,
   "max": 1.0,
   "step": 0.05,
   "section": "rendering",
   "section_order": 0,
   "performance_impact": "medium",
   "presets": {
     "performance": 0,
     "pretty": 0.9
   }
}

```

## Translation Keys

To have proper translation working you'll need to add the following lines to your language file
- `config.[your_namespace].[your_config_name]` for the config title
- `config.[your_namespace].[your_config_name].tooltip` for the config tooltip
- `config.[your_namespace].section.[section_id]` for the header of each `section` you use
- additionally whatever key you have added in in `value_translation`. This translation can for instance contain something like `%s blocks` as an example.

## General Usage

To use these configs inside your [Scripting Expressions](Scripting-Expressions), simply use the `config(id)` global function. This can be used as such

```json
{
  "some_exp_value": "5 + config('my_namespace:my_config')"
}
```

Additionally you can also use these configs DIRECTLY inside the pack overlay system `polytone_condition` extensions explained on the [Tweaks](Extra-Features-&-Tweaks) page or as shown in the example up top.
