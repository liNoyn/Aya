<div align="center">

# Kiln

[![release](https://img.shields.io/badge/release-v0.2.0--beta-5596f6?style=flat-square)](https://github.com/liNoyn/Kiln/releases)
![Minecraft Bedrock](https://img.shields.io/badge/Minecraft%20Bedrock-Windows%20x64-62b47a?style=flat-square)
[![LeviLamina](https://img.shields.io/badge/LeviLamina-26.60-4f9db8?style=flat-square)](https://github.com/LiteLDev/LeviLamina)
[![license](https://img.shields.io/badge/license-freeware-3b82f6?style=flat-square)](LICENSE.txt)

[English](README.md) · 日本語 · [简体中文](README.zh-CN.md)

</div>

Java版のリソースパックを、ダウンロードしたZIPのまま統合版（Bedrock、Windows）で使うためのMODです。ワールドで遊びながら、選ぶ・重ねる・外すができます。変換も、再起動も、ワールドの入り直しも要りません。**Java版を持っていなくても使えます。**

## 実際の画面

統合版の同じ場所を、遊びながら切り替えたところです。

|パックなし|[Bare Bones](https://modrinth.com/resourcepack/bare-bones)|[Faithful 64x](https://modrinth.com/resourcepack/faithful-64x)|
|:---:|:---:|:---:|
|<img src="assets/none.jpg" width="270" alt="">|<img src="assets/bare-bones.jpg" width="270" alt="Bare Bones">|<img src="assets/faithful-64x.jpg" width="270" alt="Faithful 64x">|

Kilnで [Bare Bones](https://modrinth.com/resourcepack/bare-bones)、[Arke](https://github.com/LiteLDev/Arke) で影MODの Complementary Unbound を使ったところです。

![Bare Bones + Complementary Unbound](assets/arke.jpg)

Kilnの画面（F6）。最初のパックを入れる前です。

![F6](assets/f6.ja.jpg)

どれもゲームの画面を写したものです。パックはそれぞれの作者のもので、Kilnには付属していません。

|||
|---|---|
|版|0.2.0（ベータ版）|
|対応するゲーム|Windows版 Minecraft Bedrock **1.26.60.05** のみ|
|必要なもの|[LeviLamina](https://github.com/LiteLDev/LeviLamina) クライアント版 26.60.8 か 26.60.14（ほかの版ではKilnは動作を止めます）|
|対応するパック|Java版 1.21〜26.4向け。それより古いパックも、Java版が読める範囲で使えます|

ベータ版です。大切なワールドはバックアップを取り、まずは別のワールドで試してください。

## 入れ方

1. 上のバージョンのゲームに LeviLamina を入れます。
2. `Kiln-0.2.0-beta.zip` を解凍し、中の `Kiln` フォルダーをゲームの `mods` フォルダーに入れます。
3. ゲームを起動します。

違うバージョンのゲームでは、Kilnは動かずにその旨を表示します。ゲームはそのまま遊べます。

## 使い方

1. **F6** を押します。ワールドでもタイトル画面でも開きます。
2. 「**Javaパックのフォルダーを開く**」を押し、開いたフォルダー（`mods/Kiln/packs`）にJava版パックのZIPを**そのまま**入れます。数秒で一覧に出ます。
3. パックの ▶ を押すと右側に入ります。右側では**上にあるパックが優先**です。▲▼で順番を変えられます。
4. 「**完了**」を押します。画面の上に進み具合が出て、数秒で見た目が変わります。その間も遊べます。最後に地形が一瞬またたくことがあります。

外すときは、右側のパックの ◀ を押して「完了」です。全部外すと元の見た目に戻ります。「キャンセル」やEscなら何も変わりません。

**F3+T** を押すと、パックを読み直します。自分でパックを直したときに使います。

左上のボタンで、この画面と通知の言語を選べます。Minecraftと同じ、English、日本語、简体中文、繁體中文の5つです。Minecraftがそれ以外の言語のときは、英語で表示します。

元のZIPは書き換えません。

<details>
<summary><b>うまくいかないとき</b></summary>

|画面に出ること|意味と、すること|
|---|---|
|一覧の赤い文字|そのZIPは使えません。理由が書いてあります。多くは、ダウンロードし直すと直ります|
|「別バージョン向け」|ほかのJava版向けのパックです。使えますが、一部のブロックや品物は変わらないことがあります|
|「シェーダーは未使用」|Java版の描画用シェーダーが入ったパックです。シェーダー以外は使えます|
|「使えなかったパック」「壊れたファイルを飛ばしました」|その分だけ除いて、残りは適用済みです|
|「切り替えられませんでした」|前の見た目のままです。F3+Tでもう一度試せます|
|「Kilnは動いていません」|ゲームのバージョンが合っていません|

切り替えの途中でゲームを強制終了しても、次の起動では「前のパック」か「新しいパック」のどちらかになり、混ざった状態にはなりません。

</details>

### やめるとき

ゲームを普通に終了してから `mods/Kiln` を消してください。その前に強制終了していた場合は、メニューの絵の一部が崩れることがあります。そのときは、ゲームのデータにある `development_resource_packs/Kiln_Runtime` フォルダーも消してください。

## できること

- **ブロック**: 形、状態、つながり、ランダムな見た目、動く絵、光る部分、つながるテクスチャ（OptiFine形式）、ブロックと水の色
- **アイテム**: Java版のアイテム定義とその条件、以前の形式の overrides、OptiFineのCIT、立体のアイテム（手持ち、地面、額縁、頭）、弓、クロスボウ、盾、トライデント、防具と防具の装飾
- **モブ**: 絵、ランダムな絵、光る目、OptiFine形式の形と動き
- **画面と文字**: 入れ物の画面、ホットバー、体力など、ボスバー、ボタン、フォント、名前や説明の中のアイコン、言語
- **世界**: カスタムの空、太陽と月、雨と雪、水と溶岩、音
- **labPBR** の素材は、Vibrant Visuals用に変えて使います
- 複数のパックの重ね合わせ、版ごとの差し替え（overlays）、[Respackopts](https://modrinth.com/mod/respackopts) の設定

公開パックと手持ちのパック、合わせて23個で試しました。その多くは、たくさんの場面を実際のJava版の画面と比べています。ただし、細かい所まですべてではなく、ほかのパックでは違う結果になることもあります。試したのは、Faithful 32x・64x、Bare Bones、Fresh Animations、Default Dark Mode、Redstone Tweaks、Better Leaves、Round Trees、Dramatic Skys、Visual Armor Trims、Enhanced Boss Bars、Enchant Icons などです。

## 今の限界

- **シェーダーは動かしません。** リソースパックの中のコアシェーダーや画面効果も同じです。ただし、暗い画面の見出しの色と、アイテムの光る画素の2つは、書かれた値を読み取って再現します。Complementaryなどの影MODは [Arke](#影modといっしょに使う) を使ってください。
- まれに、切り替え中にゲームが8〜20秒止まり、その後は続くことがありました（開発中の約440回で3回）。原因はまだ分かっていません。
- 開発中に1度、パックを有効にしたゲームが起動の途中で終了しました。次からは普通に起動し、同じ条件で10回試しても起きませんでした。原因は分かっていません。
- 確かめていないもの: ほかのバージョンのゲーム、NVIDIA以外のグラフィックボード、タッチとコントローラー、何時間も続けた遊び。

<details>
<summary><b>そのほかの細かい違いと限界</b></summary>

- かまどの横のレシピ本など、統合版の画面の並びが残る所があります。パックに自分の言語の文がない所は、統合版の言葉のままです。
- 統合版にない値を使う条件は使えません。ほかのMODのデータ、モブのNBT、見る人の方向などです。`custom_model_data` は、サーバーが品物のデータに残している場合（`CustomModelData` か `minecraft:custom_model_data`）だけ使います。
- 近いけれど同じではないもの: ボスバーの中身の色、エンチャントの光沢の色、持ち物欄の板ガラス（枠の灰色に重ねた絵なので、画面の下の欄では少し明るく見えます）。
- カスタムの空を使うと、夕方の太陽の側の空が少し赤めになります。地面に落ちたアイテムは、統合版ではいつもJava版より少し高く浮きます。
- 看板の長すぎる行は、統合版と同じく次の行へ折り返します。Java版では切り落とされます。
- パックが絵や形を変えていないブロックやモブの頭は、手に持ったときや額縁の中でも、統合版の見た目と向きのままです。
- Java 1.21.4向けのパックには、新しいもの（子どもの動物、寒い所と暖かい所の動物、槍など）の絵がないことがあります。その部分は統合版の絵のままです。
- ワールドに入った直後や、ネザーなどへ移った直後の切り替えは、最大8秒ほどかかることがあります。

</details>

## 影MODといっしょに使う

Iris／OptiFine用の影MODは [Arke](https://github.com/LiteLDev/Arke) が担当します。影MODのZIPはArkeのフォルダーへ、リソースパックのZIPはKilnのフォルダーへ入れてください。どちらも遊びながら切り替えられます。Kilnだけでも動きます。Arkeは付属していません。

## ほかのMODとの連携

[Harness](https://github.com/liNoyn/Harness) を一緒に入れると、使っているパックとその切り替わり、パックのブロックの絵（規格 `harness.block-textures.v1`）を、対応するほかのMODへ渡します。地図やプレビューの見た目を世界に合わせられます。F6 と F3+T も知らせるので、キーの重なりを調べるMODに出ます。Harnessがなくても動きます。付属はしていません。Harnessだけを入れても見た目は変わりません。確かめたのは Harness 0.1.0 と確認用のMODの組み合わせだけです。ほかのMODが対応しているかは、そのMODの説明を見てください。MODの作者向けには、別にSDKがあります。

## 設定

|ファイル|内容|
|---|---|
|`mods/Kiln/data/config.json`|`javaJar`: `-`（最初の設定）ならKiln自身の説明を使い、Java版は開きません。`auto` なら入っているJava版を探し、パックに近い版を使います。クライアントの `.jar` の場所を書けば、それを使います。古いjarには新しいブロックがないことがあります。jarが読めないときは、その旨を表示して自身の説明で続けます。変えたらゲームを再起動してください。<br>`language`: `auto`（Minecraftと同じ）、`en_US`、`ja_JP`、`zh_CN`、`zh_TW`。F6画面のボタンで変えられます|
|`mods/Kiln/packs/<パックの名前>.options.json`|Respackoptsを使うパックの設定。直したら F3+T を押します|

[ModMenu](https://github.com/liNoyn/ModMenu) を入れると、その一覧からも同じ画面を開けます。

## 不具合の報告

まず「今の限界」に書かれていないか、パックをすべて外しても起きるかを見てください。そのうえで、次のことを書いてください。

1. Minecraft、LeviLamina、Kilnのバージョンと、グラフィックボード
2. パックの名前、版、入手先。重ねているときは順番も
3. したこと、起きたこと、こうなるはずだと思ったこと。画像があると助かります。Java版の画像と並べたものが一番です
4. ほかに入れているMODと、それを外しても起きるか

切り替えの記録は `mods/Kiln/data/packswitch.log`、段階ごとの時間は `switches.log` にあります。パックの名前や、PCのフォルダー名が入ることがあります。中を見てから添付してください。他人が作ったパックやゲームのファイルは添付しないでください。

報告先は <https://github.com/liNoyn/Kiln/issues> です。

## 使っている部品

|部品|ライセンス|
|---|---|
|LeviLamina（別に入れるもの。付属していません）|LGPL-3.0|
|Dear ImGui|MIT|
|JSON for Modern C++|MIT|
|miniz|MIT|
|stb|MIT|
|ModMenuBE (C API)|MIT|
|ModMenu, Harness (liNoyn)|MIT|
|Chunker のブロック状態の対応表|MIT|
|LeviLamina に付いてくるライブラリの小さな一部|MIT、BSL-1.0、BSD、Apache-2.0|

それぞれの用途とライセンスの全文は [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) にあります。

## 利用条件

無料で使えます。ソースコードは公開していません。くわしくは [LICENSE.txt](LICENSE.txt)（英語）を見てください。ほかの人が作った部品の表示は [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) にあります。

Minecraftの絵、音、モデル、プログラムも、リソースパックも含んでいません。公式のMinecraft製品ではなく、MojangやMicrosoftの承認や関係はありません。
