# Changelog

[日本語](CHANGELOG.ja.md) · [简体中文](CHANGELOG.zh-CN.md)

## 0.1.2 (beta)

- Removed progress and success banners during gameplay. Warnings and errors now slide in at the top right with shorter messages and pixel icons.

## 0.1.1 (beta)

- Fixed redstone dust drawing across signal strength numbers in Redstone Tweaks.
- Fixed: beside another mod that brings a resource pack of its own (JavaChat, for one), only the pictures of a Java pack changed. The shapes of blocks and connected textures stayed those of Bedrock, as if the reload had done nothing. Aya now sees the order of the packs from where the game's own packs lie, whatever other mods add.

## 0.1.0 (beta)

Aya reads resource packs of Java Edition as they are, inside a world.

- Packs are chosen, stacked, reordered and removed with F6 and read again with F3+T, in a world and without a restart. A message tells how far a switch is, what was left out and why.
- Java Edition is not needed: Aya has its own description of Java's block states, models, item definitions, font sheets and names of texts, and takes pictures a pack does not have from the installed Bedrock game.
- Blocks: models, states Bedrock does not have, connected textures, random variants, animated and shining textures, ambient occlusion and shading as the models ask for, colours of blocks, water and lava.
- Slots show blocks, heads, plain banners and glass panes the way Java draws them.
- Items: item definitions of Java 1.21.4 and later, older overrides, OptiFine CIT, 3D items everywhere they can be seen, armour, trims, shimmer on 3D items, shining pixels.
- Mobs: textures, random and shining textures, OptiFine entity models with their animations.
- Screens, HUD, boss bars, fonts, icons and large pictures in titles and tooltips, languages.
- Custom skies, sun and moon, rain and snow, sounds, labPBR textures for Vibrant Visuals.
- Overlays, filters, nested ZIPs, Respackopts settings.
- Damaged packs and files are left out and named; limits protect from archives that unpack to too much and from fonts, patterns, formulas and pictures that ask for too much. A switch that is cut off leaves the packs before or the new ones.
- Aya stays off when the version of the game is not the one it was made for.
- Works beside Arke 0.1.9 for shader packs.
- Connects to Harness when it is installed: other mods can see the packs in use and take their block pictures.
- The F6 screen and the messages speak English, Japanese, Simplified and Traditional Chinese: the language of Minecraft or one chosen there. Settings of earlier versions are taken over.

What is not possible or only close to Java is listed in the README under "Known limits".

### Before this release

Aya was called Kiln until this release, and JavaPackBridge at first. Remove the folder `mods/Kiln` when you change to Aya: until then Aya stays off and says so. Packs, settings and the packs in use are taken over.

Versions up to 0.1 converted packs into Bedrock packs. If one of those converted packs is still active, remove it in the game's settings before you use this version.
