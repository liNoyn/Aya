<div align="center">

# Kiln

[![release](https://img.shields.io/badge/release-v0.2.0--beta-5596f6?style=flat-square)](https://github.com/liNoyn/Kiln/releases)
![Minecraft Bedrock](https://img.shields.io/badge/Minecraft%20Bedrock-Windows%20x64-62b47a?style=flat-square)
[![LeviLamina](https://img.shields.io/badge/LeviLamina-26.60-4f9db8?style=flat-square)](https://github.com/LiteLDev/LeviLamina)
[![license](https://img.shields.io/badge/license-freeware-3b82f6?style=flat-square)](LICENSE.txt)

[English](README.md) · [日本語](README.ja.md) · 简体中文

</div>

Kiln 让你在 Windows 版 Minecraft 基岩版中直接使用 **Java 版资源包**，下载的 ZIP 无需改动，游玩时即可切换。不需要拥有 Java 版。

## 效果展示

|无资源包|[Bare Bones](https://modrinth.com/resourcepack/bare-bones)|[Faithful 64x](https://modrinth.com/resourcepack/faithful-64x)|
|:---:|:---:|:---:|
|<img src="assets/none.jpg" width="270" alt="">|<img src="assets/bare-bones.jpg" width="270" alt="Bare Bones">|<img src="assets/faithful-64x.jpg" width="270" alt="Faithful 64x">|

使用 Kiln 加载 Bare Bones，并使用 [Arke](https://github.com/LiteLDev/Arke) 运行光影包 Complementary Unbound：

![Bare Bones + Complementary Unbound](assets/arke.jpg)

## 安装

需要 Minecraft 基岩版 **1.26.60.05** 和 [LeviLamina](https://github.com/LiteLDev/LeviLamina) 客户端 26.60.8 或 26.60.14。

1. 将 ZIP 中的 `Kiln` 文件夹放入游戏的 `mods` 文件夹。
2. 启动游戏并按 **F6**。
3. 点击 **打开 Java 资源包文件夹**，放入资源包的 ZIP。
4. 点击资源包的箭头，再点击 **完成**。

按 **F3+T** 可重新读取资源包。详见[说明](GUIDE.zh-CN.md)。

## 已知限制

- 这是测试版，并非所有资源包都与 Java 版完全一致。请备份你的世界。
- 不运行资源包内的着色器。
- 少数情况下，切换时游戏曾停顿 8 至 20 秒；还有一次，启用资源包的游戏在启动途中自行退出。原因均不清楚。
- 仅在一台使用 NVIDIA 显卡的电脑上测试过。

完整列表见[说明](GUIDE.zh-CN.md#已知限制)。

## 报告问题

请在[这里](https://github.com/liNoyn/Kiln/issues)说明游戏、LeviLamina 和 Kiln 的版本、显卡、资源包的名称和版本以及你的操作，并附上截图。

## 使用条件

可免费使用，源代码不公开。详见 [LICENSE.txt](LICENSE.txt) 和 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。截图中的资源包归各自作者所有，不随附。本产品不是 Minecraft 官方产品，未经 Mojang 或 Microsoft 认可，与其没有关联。
