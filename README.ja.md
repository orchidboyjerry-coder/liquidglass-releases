<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Codex、Grok Bot、Obsidian、Telegram を同じリキッドグラス風の外観にそろえる Windows 用ツール (<code>v3.3.49</code>)</strong><br/>
  作者 <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md"><strong>日本語</strong></a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ LiguidGlass.exe をダウンロード</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49">リリースページ v3.3.49</a>
</p>

> [!IMPORTANT]
> **BigBBoy · 個人利用に限り無料。あらゆる商用利用を禁止します。**
>
> [個人利用ライセンス](./LICENSE)では、企業内での利用、有料サービスへの組み込み、商用製品への同梱、転売など、直接・間接を問わず商用利用を禁止します。
>
> 新条件は本ライセンスで新たに公開される内容に適用されます。公開済みの v3.3.48 には引き続き[従来の MIT ライセンス](./notices/MIT-LiquidGlass.txt)が適用され、既存の権利は変わりません。

## v3.3.49 の変更点

- **グラフの描画負荷を軽減。** Codex のメイン画面と右側のビューアで、キャンバスの位置がそろい、ノードが強調表示されていないときに、グラフのレイヤー全体をコピーする回数を減らしました。
- **左右の表示位置を同期。** 両画面で同じノード座標を共有し、重複する通知を減らしました。グラフが動いた後、初めてポインターを右側のビューアに移すと、ノードが以前の位置に戻ることがある問題を修正しました。
- **見た目と操作はそのまま。** ノード、接続線、ホバー時の強調表示、ドラッグ、ライト・ダーク・システム連動の各モードを維持しました。検証環境では比較画像 72 枚がすべて一致しました。実際の動作は端末や負荷によって異なります。

<details>
<summary>v3.3.49 のダウンロードファイルを確認</summary>

- [このバージョンをダウンロード · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/LiguidGlass.exe) · 2,718,208 バイト
- SHA-256 `2EDB52D40D14E62DA2C94E7BB7864AC63ADCFF9CAC56A5FCC07C4A976553DFEC`
- [更新マニフェスト](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/latest.json)

</details>

<details>
<summary>v3.3.48 リリースノート</summary>

トレイから 4 アプリをまとめて起動するか、名前を選んで個別に開けます。Microsoft Store 版 Codex の起動と Grok Bot の接続競合の誤判定を修正しました。Obsidian は保管庫の選択前でも起動でき、Telegram はウィンドウ枠とチャットテーマの状態を別々に表示します。

</details>

<details>
<summary>v3.3.44 リリースノート</summary>

**BigBBoy Liquid Glass v3.3.44** は 4 つのアプリを透明感のあるリキッドグラス風にそろえ、ライトとダークをまとめて切り替えます。

### 主な変更点

1. **Grok Bot のチャットをすっきり**: 入力欄と返信プレビューを改善し、本文やサイドバーのプレビューに不要な吹き出しが付く問題と、長い文が枠からはみ出す問題を修正しました。
2. **Codex の表が見やすく**: 表が誤って着色される問題を修正しました。状態が変わると色も更新され、合格・一部合格・不合格がひと目で分かります。
3. **接続の安定化**: ページ検出ループの早すぎる再入による短時間接続の集中を修正しました。
4. **テーマ連動の改善**: ライトとダークの連動切り替えと、複数の Obsidian 保管庫間のグラフ切り替えを改善しました。
5. **更新の信頼性向上**: アプリ、ファイルのプロパティ、更新マニフェストのバージョン番号を統一し、更新失敗後の復旧を改善しました。

</details>

### スクリーンショット

下の Grok Bot と Codex の画面は、v3.3.44の実際のテーマスタイルとサンプル文で描画したものです。

<p align="center">
  <img src="./assets/demo-light.png" alt="ライトモード" width="780" /><br/>
  <sub><b>ライトモード</b> · 涼しげなシルバーグレーの透明なガラス</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="ダークモード" width="780" /><br/>
  <sub><b>ダークモード</b> · 落ち着いた暗い背景に繊細なガラスの層</sub>
</p>


### 注意事項

- 初回接続時に BigBBoy Liquid Glass が Codex と Grok Bot を再起動することがあります。先に作業を保存してください。
- トレイメニューは現在、簡体字中国語のみです。
- このリポジトリはビルド済みのプログラムのみを提供し、ソースコードは含みません。

---

## 機能と使い方

### 1. Codex と内蔵ブラウザ

Codex のメイン画面と内蔵ブラウザに統一したリキッドグラス風スタイルを適用し、背景に Obsidian のグラフを表示します。

### 2. Grok Bot

サイドバー、吹き出し、入力欄、タイトルバーを同じガラス調の配色にします。

### 3. Obsidian

許可した保管庫にガラス調の外観スタイルとグラフ連携プラグインを追加します。ノートの内容は変更しません。

### 4. Telegram

同じガラス調の配色の Telegram テーマを作成します。チャット背景はシンプルなままです。

### 5. ライトとダーク

トレイの外観メニューでライト、ダーク、Windows に合わせるのいずれかを選ぶと、各アプリがまとめて切り替わります。

### 6. ワンクリック更新

トレイで更新の確認を選び、承認するとダウンロード、検証、置き換え、再起動を自動で行います。

---

## 操作早見表

| やりたいこと | 操作 |
| --- | --- |
| 起動 | `LiguidGlass.exe` をダブルクリックすると、システムトレイに常駐します |
| 接続状態の確認 | トレイメニューを開きます。● は接続済み、○ は未接続 |
| ライト・ダークの切り替え | トレイメニュー → 外观（外観） |
| Telegram テーマファイルの場所 | トレイメニュー → Telegram |
| 新しいバージョンへの更新 | トレイメニュー → 检查更新（更新の確認） |
| 終了 | トレイメニュー → 退出（終了） |

---

## インストールと始め方

### 方法 1：ダウンロードしてすぐ使う

1. [GitHub Releases](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49) から `LiguidGlass.exe` をダウンロードします。
2. 決まったフォルダーに置き、ダブルクリックで起動します。
3. 接続するアプリを選択し、信頼できる Obsidian 保管庫だけを許可します。Telegram でチャットテーマを適用してから確認してください。

### 方法 2：利用中の方はワンクリック更新

すでに BigBBoy Liquid Glass を使っている場合は、トレイメニューの 检查更新（更新の確認）を選ぶだけです。

### 最初の 3 ステップ

1. **接続を確認**：トレイメニューを開き、各アプリの前が ● になっているか見ます。
2. **外観を選ぶ**：外観メニューでライト、ダーク、システム連動を選びます。
3. **Telegram テーマを適用**：トレイからテーマファイルの場所を開き、Telegram で開いて適用します。

---

## ライセンス

[BigBBoy Personal Non-Commercial License 1.0](./LICENSE)

Codex、Grok Bot、Obsidian、Telegram はそれぞれの所有者の製品であり、本ツールとは提携関係にありません。
