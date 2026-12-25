<div align="center">

# Kiln

[![release](https://img.shields.io/badge/release-v0.2.0--beta-5596f6?style=flat-square)](https://github.com/liNoyn/Kiln/releases)
![Minecraft Bedrock](https://img.shields.io/badge/Minecraft%20Bedrock-Windows%20x64-62b47a?style=flat-square)
[![LeviLamina](https://img.shields.io/badge/LeviLamina-26.60-4f9db8?style=flat-square)](https://github.com/LiteLDev/LeviLamina)
[![license](https://img.shields.io/badge/license-freeware-3b82f6?style=flat-square)](LICENSE.txt)

[English](README.md) · [日本語](README.ja.md) · 简体中文

</div>

Kiln 让你在 Windows 版 Minecraft 基岩版中直接使用 **Java 版资源包**，下载的 ZIP 无需改动。可以一边游玩一边选择、叠加和移除：无需转换，无需重启，也不用退出世界。**不需要拥有 Java 版。**

## 效果展示

基岩版中的同一地点，在游玩时切换：

|无资源包|[Bare Bones](https://modrinth.com/resourcepack/bare-bones)|[Faithful 64x](https://modrinth.com/resourcepack/faithful-64x)|
|:---:|:---:|:---:|
|<img src="assets/none.jpg" width="270" alt="">|<img src="assets/bare-bones.jpg" width="270" alt="Bare Bones">|<img src="assets/faithful-64x.jpg" width="270" alt="Faithful 64x">|

使用 Kiln 加载 [Bare Bones](https://modrinth.com/resourcepack/bare-bones)，并使用 [Arke](https://github.com/LiteLDev/Arke) 运行光影包 Complementary Unbound：

![Bare Bones + Complementary Unbound](assets/arke.jpg)

Kiln 的界面（F6），尚未放入资源包时：

![F6](assets/f6.zh-CN.jpg)

以上均为游戏截图。资源包归各自作者所有，不随 Kiln 附带。

|||
|---|---|
|版本|0.2.0（测试版）|
|游戏|仅支持 Windows 版 Minecraft 基岩版 **1.26.60.05**|
|加载器|[LeviLamina](https://github.com/LiteLDev/LeviLamina) 客户端 26.60.8 或 26.60.14；其他版本下 Kiln 不会启用|
|资源包|面向 Java 版 1.21 至 26.4 的资源包；更旧的资源包，在 Java 版自身能读取的范围内也可使用|

这是测试版。请备份重要的世界，并先在其他世界中试用。

## 安装

1. 为上述版本的游戏安装 LeviLamina。
2. 解压 `Kiln-0.2.0-beta.zip`，把其中的 `Kiln` 文件夹放入游戏的 `mods` 文件夹。
3. 启动游戏。

在其他版本的游戏中，Kiln 会保持停用并给出提示，不影响游戏本身。

## 使用

1. 在世界中或标题画面按 **F6**。
2. 点击 **打开 Java 资源包文件夹**，将 Java 版资源包的 ZIP 原样放入（`mods/Kiln/packs`）。几秒内就会出现在列表中。
3. 点击资源包的箭头即可启用。右侧列表中**上面的资源包优先**，可用箭头调整顺序。
4. 点击 **完成**。画面上方会显示进度，几秒后世界就会换上新的外观，期间可以继续游玩。最后地形可能会闪烁一下。

要移除资源包，点击右侧资源包的箭头，再点击 **完成**。全部移除后会恢复原来的外观。**取消** 和 Esc 不会做任何更改。

按 **F3+T** 可重新读取资源包，例如在编辑资源包之后。

左上角的按钮用于选择此界面和提示信息的语言：与 Minecraft 相同、English、日本語、简体中文或繁體中文。如果 Minecraft 使用其他语言，Kiln 会显示英语。

你的 ZIP 文件不会被修改。

<details>
<summary><b>遇到问题时</b></summary>

|画面显示|含义|
|---|---|
|列表中的红色文字|无法使用该 ZIP，文字说明了原因。重新下载通常可以解决|
|“适用于其他版本”|该资源包面向其他 Java 版本。可以使用，但部分方块或物品可能不变|
|“不使用着色器”|资源包含有 Java 版渲染用的着色器，其余部分都会使用|
|“未能使用”“已跳过资源包中损坏的文件”|只排除这些部分，其余已经应用|
|“未能切换，保持之前的画面”|外观保持不变，可按 F3+T 重试|
|“Kiln 已停用”|游戏版本不符|

即使在切换途中强制关闭游戏，下次启动时也只会是之前的或新的资源包，不会混在一起。

</details>

### 移除

正常关闭游戏后删除 `mods/Kiln`。如果此前曾强制结束游戏，菜单中的部分图片可能显示异常：请同时删除游戏数据中的 `development_resource_packs/Kiln_Runtime` 文件夹。

## 支持的内容

- **方块**：模型、方块状态、各种连接、随机外观、动态图片、发光部分、连接纹理（OptiFine 格式）、方块与水的颜色
- **物品**：Java 版的物品定义及其条件、旧式 overrides、OptiFine CIT、立体物品（手持、地面、物品展示框、头部）、弓、弩、盾牌、三叉戟、盔甲与盔甲纹饰
- **生物**：图片、随机图片、发光的眼睛、OptiFine 格式的模型及其动作
- **界面与文字**：容器界面、快捷栏与状态栏、Boss 栏、按钮、字体、名称和说明中的图标、语言
- **世界**：自定义天空、太阳与月亮、雨雪、水与熔岩、声音
- **labPBR** 材质会转换为 Vibrant Visuals 使用的形式
- 同时使用多个资源包、按版本替换（overlays）、[Respackopts](https://modrinth.com/mod/respackopts) 的设置

我们用 23 个公开和自有的资源包进行了测试。其中大多数在许多场景中与真实的 Java 版画面作过比较，但并非每个细节都已比较，其他资源包的结果也可能不同。测试过的包括 Faithful 32x 和 64x、Bare Bones、Fresh Animations、Default Dark Mode、Redstone Tweaks、Better Leaves、Round Trees、Dramatic Skys、Visual Armor Trims、Enhanced Boss Bars 和 Enchant Icons。

## 已知限制

- **不运行着色器。** 资源包内的核心着色器和画面效果同样如此。只有两种用途会读取数值并加以模仿：深色界面的标题颜色，以及物品的发光像素。Complementary 等光影包请使用 [Arke](#与-arke-一起使用)。
- 少见：开发期间，切换资源包时游戏曾停顿 8 至 20 秒，随后恢复（约 440 次中有 3 次）。原因尚不清楚。
- 开发期间曾有一次，启用资源包的游戏在启动途中自行退出。之后可以正常启动，在相同条件下重试十次也没有再次发生。原因尚不清楚。
- 未经测试：其他版本的游戏、一块 NVIDIA 显卡以外的显卡、触控与手柄，以及连续数小时的游玩。

<details>
<summary><b>其他细微差异与限制</b></summary>

- 部分界面仍保留基岩版的布局，例如熔炉旁的配方书；资源包没有你所用语言的文字时，会使用基岩版的文字。
- 无法使用依赖基岩版所没有的信息的条件：其他模组的数据、生物的 NBT、观察者的方向等。`custom_model_data` 仅在服务器将其保留在物品数据中时有效（`CustomModelData` 或 `minecraft:custom_model_data`）。
- 接近但不完全相同：Boss 栏填充的颜色、附魔光效的颜色、物品栏中的玻璃板（以格子的灰色为底绘制，因此在画面下方的快捷栏中略亮）。
- 使用自定义天空时，傍晚朝向太阳一侧的天空会略微偏红。掉落在地上的物品在基岩版中本来就比 Java 版浮得稍高。
- 告示牌上过长的行会像基岩版那样换行，而 Java 版会将其截断。
- 资源包没有更改图片或形状的方块和生物头颅，在手中和物品展示框中也保持基岩版的外观和朝向。
- 面向 Java 1.21.4 的资源包没有某些较新内容的图片（幼年动物、寒带与热带动物、矛等），这些部分保持基岩版的外观。
- 刚进入世界或切换维度后，切换资源包最长可能需要约八秒。

</details>

## 与 Arke 一起使用

[Arke](https://github.com/LiteLDev/Arke) 用于运行为 Iris 和 OptiFine 制作的光影包。请将光影包的 ZIP 放入 Arke 的文件夹，将资源包放入 Kiln 的文件夹。两者都可以在游玩时更换。Kiln 不依赖 Arke，也不附带 Arke。

## 与其他模组联动

同时安装 [Harness](https://github.com/liNoyn/Harness) 时，Kiln 会告知其他模组正在使用哪些资源包以及何时切换，并提供资源包中的方块图片（规格 `harness.block-textures.v1`），让地图或预览的外观与世界保持一致。F6 和 F3+T 也会登记在其中，供检查按键冲突的模组使用。Kiln 不依赖 Harness，也不附带 Harness；只安装 Harness 时画面不会有变化。目前只用 Harness 0.1.0 和一个测试用模组确认过；其他模组是否支持，请查看该模组的说明。面向模组作者另有 SDK。

## 设置

|文件|用途|
|---|---|
|`mods/Kiln/data/config.json`|`javaJar`：`-`（默认）使用 Kiln 自带的描述，不会打开 Java 版。`auto` 会查找已安装的 Java 版并选用与资源包最接近的版本；也可填写客户端 `.jar` 的路径。较旧的 jar 可能缺少较新的方块。无法读取 jar 时，Kiln 会给出提示并使用自带的描述。更改后请重启游戏。<br>`language`：`auto`（与 Minecraft 相同）、`en_US`、`ja_JP`、`zh_CN` 或 `zh_TW`，可用 F6 界面中的按钮更改|
|`mods/Kiln/packs/<资源包名称>.options.json`|使用 Respackopts 的资源包的设置。编辑后按 F3+T|

安装 [ModMenu](https://github.com/liNoyn/ModMenu) 后，也可以从其列表中打开同一界面。

## 报告问题

请先查看“已知限制”中是否已列出，以及移除所有资源包后问题是否仍然存在。然后请说明：

1. Minecraft、LeviLamina 和 Kiln 的版本，以及显卡型号
2. 资源包的名称、版本和来源；叠加多个时请写明顺序
3. 你做了什么、看到了什么、期望的结果是什么；最好附上图片，并与 Java 版的画面并列
4. 使用的其他模组，以及不使用它们时是否仍会发生

切换记录在 `mods/Kiln/data/packswitch.log`，各阶段的用时在 `switches.log`。其中含有资源包的名称，也可能含有电脑上的文件夹名称，请在附上之前先查看内容。请不要附上他人制作的资源包或游戏文件。

报告地址：<https://github.com/liNoyn/Kiln/issues>。

## 第三方组件

|组件|许可证|
|---|---|
|LeviLamina（需自行安装，不附带）|LGPL-3.0|
|Dear ImGui|MIT|
|JSON for Modern C++|MIT|
|miniz|MIT|
|stb|MIT|
|ModMenuBE (C API)|MIT|
|ModMenu, Harness (liNoyn)|MIT|
|Chunker 的方块状态对应表|MIT|
|LeviLamina 所带各库的少量内容|MIT、BSL-1.0、BSD、Apache-2.0|

各组件的用途和许可证全文见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。

## 使用条件

Kiln 可免费使用，源代码不公开。详见 [LICENSE.txt](LICENSE.txt)（英文）。其他人制作的部分的声明见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。

Kiln 不包含 Minecraft 的图片、声音、模型或程序，也不包含任何资源包。它不是 Minecraft 官方产品，未经 Mojang 或 Microsoft 认可，与其没有关联。
