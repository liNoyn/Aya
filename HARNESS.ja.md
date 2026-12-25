# Kiln と Harness

日本語 | [中文](HARNESS.zh-CN.md) | [English](HARNESS.md)

[Harness](https://github.com/liNoyn/Harness) は、LeviLamina クライアントMOD同士が、互いにリンクせずにデータを渡し合うためのMODです。一緒に入れると、Kiln は使用中のJava版リソースパックと、パックのブロックの絵をほかのMODへ渡します。地図やプレビューの見た目を世界に合わせられます。

**遊ぶ人へ:** Harness は必須ではありません。使うときは Kiln と並べて入れるだけで、設定は要りません。入れただけでは見た目は変わりません。相手のMODも対応している必要があります。

## Kiln が渡すもの

|名前|内容|
|---|---|
|`harness.block-textures.v1`|Kilnの名前ではなく共通の規格。パックが置き換えるブロックの絵（PNG）。求められた時に渡す。どのスレッドからでも読める|
|`kiln:active_packs`|使用中のパックのJSON。上から順|
|`kiln:switching`|切り替えの開始から、何も変わらなくなるまで `"1"`|
|`kiln:packs.changed`|切り替えや再読み込みが終わった知らせ|
|`kiln:api`（バージョン1）|関数の表。この `requestReload` はどのスレッドからでも呼べる|
|`kiln:open_packs`、`kiln:reload`|F6 と F3+T。ほかのMODから押せるが、割り当ては変えられない|
|`kiln:status`|HUDの1行。Harnessは描かない。表示するかはHUD側のMOD次第|

切り替え中は、新しい案内が出るまで前の絵を渡します。Java版パックの上に統合版のパックを重ねているときも、渡すのはJava版パックの絵です。

## 例

ヘッダーは [Releases](https://github.com/liNoyn/Kiln/releases) の `Kiln-SDK-0.2.0-beta.zip` に、サンプルMODと一緒に入っています。あなたのMODは Kiln にも Harness にもリンクせず、どちらもなくても動きます。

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

渡した関数は、使用中のパックについて1回、その後は切り替えのたびに呼ばれます。Kiln の名前ではなく規格で探してください。ほかのMODもブロックの絵を渡すことがあります。

使用中のパックを時々問い合わせるだけなら、Harness なしで `Kiln.dll` の関数が使えます。SDKの説明を見てください。

## 確かめた範囲

Kiln 0.2.0 ベータ版と Harness 0.1.0、確認用に作ったMODの組み合わせと、Harness なしの Kiln です。公開されているMODとの組み合わせは、まだ試していません。

Harness 自体の使い方は [Harness のページ](https://github.com/liNoyn/Harness) にあります。
