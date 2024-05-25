# Extra Features & Tweaks

This section contains some extra customization features that polytone adds, usually not involving json files

# Custom HUD Heart Textures

This is a feautre that allows you to customize health bar by adding empty heart texture that change depending on your current heart style.

To do so you can add a texture at the following path

`assets/minecraft/textures/gui/sprites/polytone/heart/container_" + name + "_full.png`
and
`assets/minecraft/textures/gui/sprites/polytone/heart/container_" + name + "_half.png`

name can be one of the following: "poisoned", "withered", "absorbing", "frozen"

You can also add ones for blinking hearths or hardcoded ones such as "container_withered_full_blinking" or "container_withered_hardcode_half_blinking"