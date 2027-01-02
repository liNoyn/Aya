# Aya
<p align="center"><img src="../assets/aya-title.png" width="420" alt="Aya Resource Pack Loader"></p>

<div align="center">

[![release](https://img.shields.io/badge/release-v0.1.2--beta-5596f6?style=flat-square)](https://github.com/liNoyn/Aya/releases)
![Minecraft Bedrock](https://img.shields.io/badge/Minecraft%20Bedrock-Windows%20x64-62b47a?style=flat-square)
[![LeviLamina](https://img.shields.io/badge/LeviLamina-26.60-4f9db8?style=flat-square)](https://github.com/LiteLDev/LeviLamina)
[![license](https://img.shields.io/badge/license-freeware-3b82f6?style=flat-square)](../LICENSE.txt)

</div>

日本語 | [中文](README.zh-CN.md) | [English](../README.md)

Aya は Minecraft Bedrock Edition 向けの [LeviLamina](https://github.com/LiteLDev/LeviLamina) MOD です。Java 版リソースパックを ZIP のまま Windows 版 Bedrock で直接読み込み、**動的に切り替え**られます。

## 実際の画面

Aya の [Bare Bones](https://modrinth.com/resourcepack/bare-bones) と、[Arke](https://github.com/LiteLDev/Arke) のシェーダー Complementary Unbound を一緒に使ったところ:
![Bare Bones + Complementary Unbound, sunset](../assets/arke-sunset.jpg)
![Bare Bones + Complementary Unbound, day](../assets/arke-day.jpg)

[Redstone Tweaks](https://modrinth.com/resourcepack/redstone-tweaks) で、信号の強さやブロックの状態を数字で見たところ（Arke のシェーダー [Ray](https://github.com/kuwacom/ray) と一緒に）:
![Redstone Tweaks + Ray](../assets/redstone.jpg)

Aya で Bare Bones に [Cubic Sun & Moon](https://modrinth.com/resourcepack/cubic-sun-moon) を重ねたところ（シェーダーなし）:
![Cubic Sun & Moon + Bare Bones](../assets/cubic-moon.jpg)

## 既知の問題

- すべてのパックがJava版と同じ見た目になるわけではありません。ベータ版なので、ワールドはバックアップを取ってください。
- リソースパックの中のシェーダーは動きません。
- まれに、切り替え中にゲームが8〜20秒止まることがありました。パックを有効にした起動の途中で、1度だけゲームが終了したこともあります。どちらも原因は分かっていません。

ほかの限界は[説明書](GUIDE.ja.md#今の限界)にあります。

## 使い方

Minecraft Bedrock 1.26.60.05 と、LeviLamina クライアント版 26.60.8 か 26.60.14 が必要です。Java 版は不要です。`Aya` フォルダーを `mods` に、パックのZIPを `mods/Aya/packs` に入れます。

| キー | 動作 |
| --- | --- |
| `F6` | パックと順番を選ぶ |
| `F3+T` | パックを読み直す |

設定と詳しい説明は[説明書](GUIDE.ja.md)にあります。ほかのMODとの連携は [HARNESS.ja.md](HARNESS.ja.md) へ。

## 不具合の報告

[報告](https://github.com/liNoyn/Aya/issues)には、次のことを書いてください。

- Aya、ゲーム、LeviLamina のバージョン
- リソースパックの名前と版。重ねているときは順番も
- 再現の手順と画像
- `mods/Aya/data/packswitch.log`（PCのフォルダー名が入ることがあります）

## 使っている部品

| 部品 | ライセンス |
| --- | --- |
| LeviLamina（付属していません） | LGPL-3.0 |
| ModMenu, Harness | MIT |
| ModMenuBE (C API) | MIT |
| Dear ImGui | MIT |
| nlohmann/json | MIT |
| miniz | MIT |
| stb | MIT |
| Chunker のブロック状態の対応表 | MIT |
| LeviLamina 付属ヘッダーの一部 | MIT, BSL-1.0, BSD, Apache-2.0 |

全文は [THIRD-PARTY-NOTICES.txt](../THIRD-PARTY-NOTICES.txt) にあります。Aya は無料で使えます。ソースコードは公開していません（[LICENSE.txt](../LICENSE.txt)）。画像のパックは各作者のもので、付属していません。公式のMinecraft製品ではなく、MojangやMicrosoftの承認や関係はありません。
