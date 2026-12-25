# Kiln 与 Harness

[日本語](HARNESS.ja.md) | 中文 | [English](HARNESS.md)

[Harness](https://github.com/liNoyn/Harness) 让 LeviLamina 客户端模组无需互相链接即可共享数据。同时安装后，Kiln 会告知其他模组正在使用哪些 Java 版资源包，并提供资源包中的方块图片，让地图或预览的外观与世界保持一致。

**玩家须知：** Harness 不是必需的。需要时与 Kiln 一起安装即可，无需设置。只安装 Harness 时画面不会有变化，对方模组也需要支持。

## Kiln 共享的内容

|名称|内容|
|---|---|
|`harness.block-textures.v1`|这是通用规格，不是 Kiln 的名称：资源包所替换的方块图片（PNG）。请求时才提供，可在任意线程读取|
|`kiln:active_packs`|JSON 列表，从上到下|
|`kiln:switching`|从切换开始到画面不再变化为止为 `"1"`|
|`kiln:packs.changed`|切换或重新加载结束时的事件|
|`kiln:api`（版本 1）|函数表；其中的 `requestReload` 可在任意线程调用|
|`kiln:open_packs`、`kiln:reload`|F6 和 F3+T：其他模组可以触发，但不能改键|
|`kiln:status`|一行 HUD 文字。Harness 不负责绘制，由 HUD 模组决定是否显示|

切换期间，在新的提供信息发布之前仍可取得先前的图片。即使 Java 资源包上方叠有基岩版资源包，得到的仍是 Java 资源包的图片。

## 示例

头文件位于 [Releases](https://github.com/liNoyn/Kiln/releases) 的 `Kiln-SDK-0.2.0-beta.zip` 中，其中还有完整的示例模组。你的模组无需链接 Kiln 或 Harness，没有它们时也能照常运行。

```cpp
#include "kiln_harness.h"
#include "harness/offers.hpp"

harness::Client      client;   // before the finder
harness::OfferFinder pictures;

void enable() {
    if (!client.connect("MyMod", "1.0.0")) return; // no Harness: go on without it
    pictures.start(client, HARNESS_CONTRACT_BLOCK_TEXTURES, [] {
        for (auto const& [item, resource] : pictures.resolve()) { // "textures/blocks/stone.png"
            auto const png = client.acquireResource(resource.c_str());
            if (png) { /* png.data(), png.size() */ }
        }
    }, /*onMainThread*/ true);
}

void disable() {
    pictures.stop(); // before close()
    client.close();
}
```

该函数会针对当前使用的资源包调用一次，之后每次切换都会再次调用。请按规格查找，而不是查找 Kiln：其他模组也可能提供方块图片。

如果只是偶尔查询正在使用的资源包，无需 Harness，使用 `Kiln.dll` 的函数即可，详见 SDK 说明。

## 已确认的范围

Kiln 0.2.0 测试版与 Harness 0.1.0 及一个测试用模组的组合，以及没有 Harness 的 Kiln。尚未与任何已发布的模组一起测试。

Harness 本身的用法见[其页面](https://github.com/liNoyn/Harness)。
