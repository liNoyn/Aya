# Aya
<p align="center"><img src="../assets/aya-title.png" width="420" alt="Aya Resource Pack Loader"></p>

<div align="center">

[![release](https://img.shields.io/badge/release-v0.1.0--beta-5596f6?style=flat-square)](https://github.com/liNoyn/Aya/releases)
![Minecraft Bedrock](https://img.shields.io/badge/Minecraft%20Bedrock-Windows%20x64-62b47a?style=flat-square)
[![LeviLamina](https://img.shields.io/badge/LeviLamina-26.60-4f9db8?style=flat-square)](https://github.com/LiteLDev/LeviLamina)
[![license](https://img.shields.io/badge/license-freeware-3b82f6?style=flat-square)](../LICENSE.txt)

</div>

[日本語](README.ja.md) | 中文 | [English](../README.md)

Aya 是面向 Minecraft 基岩版的 [LeviLamina](https://github.com/LiteLDev/LeviLamina) 模组。它可直接从 ZIP 压缩包在 Windows 基岩版中加载 Java 版资源包，并支持**动态切换**。

## 效果展示

使用 Aya 加载 [Bare Bones](https://modrinth.com/resourcepack/bare-bones)，同时使用 [Arke](https://github.com/LiteLDev/Arke) 运行 Complementary Unbound 光影：
![Bare Bones + Complementary Unbound, sunset](../assets/arke-sunset.jpg)
![Bare Bones + Complementary Unbound, day](../assets/arke-day.jpg)

使用 [Redstone Tweaks](https://modrinth.com/resourcepack/redstone-tweaks) 显示信号强度和方块状态（同时使用 Arke 的 [Ray](https://github.com/kuwacom/ray) 光影）：
![Redstone Tweaks + Ray](../assets/redstone.jpg)

使用 Aya 在 Bare Bones 上叠加 [Cubic Sun & Moon](https://modrinth.com/resourcepack/cubic-sun-moon)（无光影）：
![Cubic Sun & Moon + Bare Bones](../assets/cubic-moon.jpg)

## 已知问题

- 并非所有资源包都与 Java 版完全一致。这是测试版，请备份你的世界。
- 不运行资源包内的着色器。
- 少数情况下，切换时游戏曾停顿 8 至 20 秒；还有一次，启用资源包的游戏在启动途中自行退出。原因均不清楚。

其他限制见[说明](GUIDE.zh-CN.md#已知限制)。

## 使用

需要 Minecraft 基岩版 1.26.60.05 和 LeviLamina 客户端 26.60.8 或 26.60.14。不需要拥有 Java 版。将 `Aya` 文件夹放入 `mods`，将资源包放入 `mods/Aya/packs`。

| 按键 | 作用 |
| --- | --- |
| `F6` | 选择资源包及其顺序 |
| `F3+T` | 重新读取资源包 |

设置和详细说明见[说明](GUIDE.zh-CN.md)。与其他模组联动见 [HARNESS.zh-CN.md](HARNESS.zh-CN.md)。

## 报告问题

[报告](https://github.com/liNoyn/Aya/issues)时请包含：

- Aya、游戏和 LeviLamina 的版本
- 资源包的名称和版本；叠加多个时请写明顺序
- 复现步骤和截图
- `mods/Aya/data/packswitch.log`（其中可能含有电脑上的文件夹名称）

## 第三方组件

| 组件 | 许可证 |
| --- | --- |
| LeviLamina（不附带） | LGPL-3.0 |
| ModMenu, Harness | MIT |
| ModMenuBE (C API) | MIT |
| Dear ImGui | MIT |
| nlohmann/json | MIT |
| miniz | MIT |
| stb | MIT |
| Chunker 的方块状态对应表 | MIT |
| LeviLamina 附带头文件的少量内容 | MIT, BSL-1.0, BSD, Apache-2.0 |

全文见 [THIRD-PARTY-NOTICES.txt](../THIRD-PARTY-NOTICES.txt)。Aya 可免费使用，源代码不公开（[LICENSE.txt](../LICENSE.txt)）。截图中的资源包归各自作者所有，不随附。本产品不是 Minecraft 官方产品，未经 Mojang 或 Microsoft 认可，与其没有关联。
