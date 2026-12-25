<div align="center">

# Kiln

[![release](https://img.shields.io/badge/release-v0.2.0--beta-5596f6?style=flat-square)](https://github.com/liNoyn/Kiln/releases)
![Minecraft Bedrock](https://img.shields.io/badge/Minecraft%20Bedrock-Windows%20x64-62b47a?style=flat-square)
[![LeviLamina](https://img.shields.io/badge/LeviLamina-26.60-4f9db8?style=flat-square)](https://github.com/LiteLDev/LeviLamina)
[![license](https://img.shields.io/badge/license-freeware-3b82f6?style=flat-square)](LICENSE.txt)

English · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

</div>

Kiln lets you use **Java Edition resource packs** in Minecraft Bedrock Edition for Windows, as the ZIP you downloaded. You choose, stack and remove them while you play: no conversion, no restart, no leaving the world. **You do not need Java Edition.**

## Showcase

The same place in Bedrock, changed while playing:

|Without a pack|[Bare Bones](https://modrinth.com/resourcepack/bare-bones)|[Faithful 64x](https://modrinth.com/resourcepack/faithful-64x)|
|:---:|:---:|:---:|
|<img src="assets/none.jpg" width="270" alt="">|<img src="assets/bare-bones.jpg" width="270" alt="Bare Bones">|<img src="assets/faithful-64x.jpg" width="270" alt="Faithful 64x">|

[Bare Bones](https://modrinth.com/resourcepack/bare-bones) with Kiln, and the shader pack Complementary Unbound with [Arke](https://github.com/LiteLDev/Arke):

![Bare Bones + Complementary Unbound](assets/arke.jpg)

The screen of Kiln (F6), before the first pack is put in:

![F6](assets/f6.en.jpg)

These are screenshots of the game. The packs belong to their authors and do not come with Kiln.

|||
|---|---|
|Version|0.2.0 (beta)|
|Game|Minecraft Bedrock for Windows, **1.26.60.05** only|
|Loader|[LeviLamina](https://github.com/LiteLDev/LeviLamina) client 26.60.8 or 26.60.14; with another one Kiln stays off|
|Packs|Java Edition 1.21 to 26.4, and older ones as far as Java itself would read them|

This is a beta. Keep a backup of worlds you care about, and try it in another one first.

## Install

1. Install LeviLamina for the game version above.
2. Unpack `Kiln-0.2.0-beta.zip` and put its `Kiln` folder into the `mods` folder of the game.
3. Start the game.

With any other version of the game Kiln stays off and says so. The game itself is not affected.

## Use

1. Press **F6**, in a world or on the title screen.
2. Press **Open Java Pack Folder** and put the ZIP of a Java pack there, as it is. It appears in the list within seconds. The folder is `mods/Kiln/packs`.
3. Press the arrow of a pack to use it. In the list on the right the **pack at the top wins**; its arrows change the order.
4. Press **Done**. A message at the top tells what happens. After a few seconds the world has the new look, and you can go on playing meanwhile. The terrain may blink once at the end.

To remove a pack, press its arrow on the right and then **Done**. With none left everything looks as before. **Cancel** and Esc change nothing.

**F3+T** reads the packs again, for example after you edited one.

The button at the top left chooses the language of this screen and of the messages: the same as Minecraft, English, 日本語, 简体中文 or 繁體中文. When Minecraft speaks another language, Kiln uses English.

Your ZIP files are never changed.

<details>
<summary><b>When something goes wrong</b></summary>

|What you see|What it means|
|---|---|
|Red text in the list|This ZIP cannot be used; the text says why. Downloading it again often helps|
|"Made for another version"|The pack is for another version of Java Edition. It works, but some blocks or items may stay as they are|
|"Shaders not used"|The pack has shaders for Java's renderer. Everything else of it is used|
|A pack or files were left out|Only those are missing, the rest is applied|
|The packs were not changed|The earlier look stays. Press F3+T to try again|
|"Kiln is off"|The version of the game does not fit|

A switch that is cut off, even by closing the game by force, leaves either the packs before or the new ones, never a mix.

</details>

### Remove

Close the game by its own button and delete `mods/Kiln`. If the game was ended by force before, some pictures of menus may look wrong afterwards: delete the folder `development_resource_packs/Kiln_Runtime` in the game's data as well.

## What works

- **Blocks**: models, block states, all connections, random variants, animated pictures, shining parts, connected textures (OptiFine format), colours of blocks and water
- **Items**: Java's item definitions with their conditions, older overrides, OptiFine CIT, 3D items in the hand, on the ground, in frames and on the head, bows, crossbows, shields and tridents, armour and armour trims
- **Mobs**: pictures, random pictures, shining eyes, OptiFine entity models with their movements
- **Screens and text**: containers, hotbar and status bars, boss bars, buttons, fonts, icons in names and tooltips, languages
- **World**: custom skies, sun and moon, rain and snow, water and lava, sounds
- **labPBR** textures are turned into the ones of Vibrant Visuals
- Several packs at once, overlays for versions, settings of [Respackopts](https://modrinth.com/mod/respackopts)

It was tried with 23 published and private packs. Most of them were compared with a real Java client in many scenes, though not in every detail, and others may behave differently: among them Faithful 32x and 64x, Bare Bones, Fresh Animations, Default Dark Mode, Redstone Tweaks, Better Leaves, Round Trees, Dramatic Skys, Visual Armor Trims, Enhanced Boss Bars and Enchant Icons.

## Known limits

- **Shaders do not run.** This includes the core shaders and post effects inside a resource pack. Two uses are read and imitated: the colour of labels on dark screens and shining pixels of items. For shader packs such as Complementary use [Arke](#together-with-arke).
- Rare: during development the game sometimes stood still for 8 to 20 seconds while packs were changed (3 of about 440 switches) and then went on. The cause is not known.
- Once during development the game ended by itself while it was starting with a pack active. It started normally afterwards and in the ten starts made to repeat it. The cause is not known.
- Not checked: other versions of the game, other graphics cards than one NVIDIA card, touch and controllers, and sessions of many hours.

<details>
<summary><b>Smaller differences and limits</b></summary>

- Bedrock keeps the arrangement of some of its own screens, for example the recipe book beside a furnace, and its own words where a pack has none for your language.
- Conditions on things Bedrock does not know are not used: data of other mods, NBT of mobs, the direction a mob looks at the viewer from. `custom_model_data` counts only where a server left it in the data of an item (`CustomModelData` or `minecraft:custom_model_data`).
- Close, but not the same: the colour of the fill of boss bars, the colour of the enchantment shimmer, glass panes in slots (painted on the grey of a slot, so a little lighter in the bar at the bottom).
- With a custom sky, the evening sky towards the sun is a little redder than it should be. Items on the ground float a little higher than in Java, as they always do in Bedrock.
- A sign breaks a line that is too long, as Bedrock does. Java cuts it off.
- Blocks and mob heads whose pictures or shapes a pack does not change keep Bedrock's look and pose, also in hands and item frames.
- A pack for Java 1.21.4 has no pictures for some newer things (young animals, cold and warm animals, spears). Those keep Bedrock's.
- Right after entering a world or changing the dimension a switch can take up to about eight seconds.

</details>

## Together with Arke

[Arke](https://github.com/LiteLDev/Arke) runs shader packs made for Iris and OptiFine. Put those ZIPs into Arke's folder and resource packs into Kiln's. Both can be changed while you play. Kiln does not need Arke and does not contain it.

## Together with other mods

With [Harness](https://github.com/liNoyn/Harness) installed, Kiln tells other mods which packs are in use and when they change, and hands them the block pictures of the packs (contract `harness.block-textures.v1`), so that a map or a preview can look like the world. Its keys F6 and F3+T appear there too, for mods that show clashing keys. Kiln does not need Harness and does not contain it; alone, Harness changes nothing you see. The connection was checked with Harness 0.1.0 and a mod made for the test; which other mods use it is up to them. For authors there is a separate SDK.

## Settings

|File|What for|
|---|---|
|`mods/Kiln/data/config.json`|`javaJar`: `-` (as delivered) uses Kiln's own description of Java and never opens a Java Edition. `auto` looks for an installed one and takes the version nearest to the packs; the path of a client `.jar` uses that one. An older jar can lack newer blocks. If a jar cannot be read, Kiln says so and goes on with its own description. Restart the game after a change.<br>`language`: `auto` (the same as Minecraft), `en_US`, `ja_JP`, `zh_CN` or `zh_TW`; the button in the F6 screen sets it|
|`mods/Kiln/packs/<name of the pack>.options.json`|Settings of a pack that uses Respackopts. Edit it, then press F3+T|

With [ModMenu](https://github.com/liNoyn/ModMenu) installed, Kiln is in its list and its button opens the same screen as F6.

## Problems

First see whether it is listed under "Known limits", and whether it is gone when all packs are off. Then tell:

1. the versions of Minecraft, LeviLamina and Kiln, and your graphics card
2. the name and version of the pack and where it comes from; with several, their order
3. what you did, what you saw and what you expected; a picture helps, best with one of Java Edition beside it
4. other mods you use, and whether it also happens without them

`mods/Kiln/data/packswitch.log` tells what a switch did, `switches.log` how long each part of it took. They hold names of packs and may hold folders of your PC: read them before you attach them. Do not attach packs or files of the game that others made.

The place for reports is <https://github.com/liNoyn/Kiln/issues>.

## Third-party components

|Component|License|
|---|---|
|LeviLamina (installed by you, not included)|LGPL-3.0|
|Dear ImGui|MIT|
|JSON for Modern C++|MIT|
|miniz|MIT|
|stb|MIT|
|ModMenuBE (C API)|MIT|
|ModMenu, Harness (liNoyn)|MIT|
|Block state mappings of Chunker|MIT|
|Small parts of the libraries LeviLamina brings|MIT, BSL-1.0, BSD, Apache-2.0|

What each is used for, and the full texts: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## License

Kiln is free to use; its source code is not published. See [LICENSE.txt](LICENSE.txt). The notices for the parts made by others are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Kiln contains no pictures, sounds, models or programs of Minecraft and no resource packs. It is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.
