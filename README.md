# Aya
<p align="center"><img src="assets/aya-title.png" width="420" alt="Aya Resource Pack Loader"></p>

<div align="center">

[![release](https://img.shields.io/badge/release-v0.1.0--beta-5596f6?style=flat-square)](https://github.com/liNoyn/Aya/releases)
![Minecraft Bedrock](https://img.shields.io/badge/Minecraft%20Bedrock-Windows%20x64-62b47a?style=flat-square)
[![LeviLamina](https://img.shields.io/badge/LeviLamina-26.60-4f9db8?style=flat-square)](https://github.com/LiteLDev/LeviLamina)
[![license](https://img.shields.io/badge/license-freeware-3b82f6?style=flat-square)](LICENSE.txt)

</div>

[日本語](docs/README.ja.md) | [中文](docs/README.zh-CN.md) | English

Aya is a [LeviLamina](https://github.com/LiteLDev/LeviLamina) mod for Minecraft Bedrock Edition. It loads Java Edition resource packs directly from their ZIP archives on Bedrock for Windows with **dynamic switching**.

## Showcase

[Bare Bones](https://modrinth.com/resourcepack/bare-bones) runs on Aya, together with the Complementary Unbound shader on [Arke](https://github.com/LiteLDev/Arke):
![Bare Bones + Complementary Unbound, sunset](assets/arke-sunset.jpg)
![Bare Bones + Complementary Unbound, day](assets/arke-day.jpg)

[Redstone Tweaks](https://modrinth.com/resourcepack/redstone-tweaks) shows signal strength and the state of blocks (with the [Ray](https://github.com/kuwacom/ray) shader on Arke):
![Redstone Tweaks + Ray](assets/redstone.jpg)

[Cubic Sun & Moon](https://modrinth.com/resourcepack/cubic-sun-moon) on top of Bare Bones, without a shader:
![Cubic Sun & Moon + Bare Bones](assets/cubic-moon.jpg)

## Known Issues

- Not every pack looks exactly as in Java Edition. This is a beta: keep a backup of your worlds.
- Shaders inside a resource pack do not run.
- Rarely, the game stood still for 8 to 20 seconds during a switch, and once it closed while starting with a pack active. The causes are not known.

More in the [guide](docs/GUIDE.md#known-limits).

## Usage

Requires Minecraft Bedrock 1.26.60.05 and LeviLamina client 26.60.8 or 26.60.14. Java Edition is not needed. Put the `Aya` folder into `mods`, and your packs into `mods/Aya/packs`.

| Key | Action |
| --- | --- |
| `F6` | Choose packs and their order |
| `F3+T` | Read the packs again |

Settings and details are in the [guide](docs/GUIDE.md). For use with other mods see [HARNESS.md](docs/HARNESS.md).

## Reporting issues

Please [include](https://github.com/liNoyn/Aya/issues):

- Aya, game and LeviLamina versions
- Resource pack name and version, and the order if there are several
- Steps to reproduce and screenshots
- `mods/Aya/data/packswitch.log` (it can contain folder names of your PC)

## Third-party components

| Component | License |
| --- | --- |
| LeviLamina (not included) | LGPL-3.0 |
| ModMenu, Harness | MIT |
| ModMenuBE (C API) | MIT |
| Dear ImGui | MIT |
| nlohmann/json | MIT |
| miniz | MIT |
| stb | MIT |
| Chunker block state mappings | MIT |
| Parts of LeviLamina's bundled headers | MIT, BSL-1.0, BSD, Apache-2.0 |

Full texts: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Aya itself is free to use, without published source: [LICENSE.txt](LICENSE.txt). Packs in the screenshots belong to their authors and are not included. Not an official Minecraft product; not approved by or associated with Mojang or Microsoft.
