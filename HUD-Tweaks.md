# HUD Tweaks

This is a WIP featurethat currently only woks in 1.20.4 version.

Hud tweaks allows you to add new texture to do the following
- Customize health bar by adding empty heart texture that change depending on your current heart style.


To do so you can add a texture at the following path

`assets/minecraft/textures/gui/sprites/polytone/heart/container_" + name + "_full.png`
and
`assets/minecraft/textures/gui/sprites/polytone/heart/container_" + name + "_half.png`

name can be one of the following: "poisoned", "withered", "absorbing", "frozen"

You can also add ones for blinking hearths or hardcoded ones such as "container_withered_full_blinking" or "container_withered_hardcode_half_blinking"

