<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img src="images/logo-light.png" width="420" alt="Kururi">
  </picture>
</p>

<h1 align="center">Kururi - Switcher for Mac</h1>

<p align="center">
  開いているウィンドウを、キーボードだけですばやく切り替える Mac アプリです。<br>
  アプリごとではなく、ウィンドウごとに選べます。
</p>

<p align="center">
  <b><a href="https://github.com/jantyran/kururi-switcher-for-mac/raw/main/Kururi.dmg">Kururi をダウンロード</a></b><br>
  macOS 14 以降 ・ Apple シリコン（M1 以降）の Mac
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/switcher-grid-dark.png">
    <img src="images/switcher-grid-light.png" width="760" alt="開いているウィンドウが縮小画像で並び、2 番目の Safari が選ばれている Kururi の画面">
  </picture>
</p>

[できること](#できること) ・ [入れ方](#入れ方) ・ [使い方](#使い方) ・ [権限とプライバシー](#権限とプライバシー) ・ [よくある質問](#よくある質問) ・ [更新履歴](CHANGELOG.md)

## できること

- **直前のウィンドウにすぐ戻る**: `⌥`（Option）+ `Tab` をすばやく押して離すだけです。
- **見て選ぶ**: 縮小画像が並ぶサムネイル表示と、1 行ずつ並ぶリスト表示があります。
- **文字で探す**: ウィンドウのタイトルとアプリ名で絞り込めます。日本語はローマ字のままで見つかります（`kaimono` で「買い物リスト」）。
- **別のデスクトップやフルスクリーンにも切り替える**: 最小化したウィンドウや、隠したアプリのウィンドウも一覧に出ます。
- **一覧から片付ける**: ウィンドウを閉じる、最小化する、アプリを終了するといった操作が、切り替えずにできます。
- **自分に合わせる**: キーの割り当て、見た目（ライト／ダーク、大きさ）、一覧に出さないアプリを設定で変えられます。

| リスト表示 | 検索（`re` で「カレンダー」も見つかる） |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="images/switcher-list-dark.png"><img src="images/switcher-list-light.png" alt="アイコンとタイトルが 1 行ずつ並ぶリスト表示"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="images/switcher-search-dark.png"><img src="images/switcher-search-light.png" alt="re と入力して 3 件に絞り込んだ検索画面"></picture> |

画像は見本のデータで撮ったものです。

## 入れ方

1. [Kururi.dmg をダウンロード](https://github.com/jantyran/kururi-switcher-for-mac/raw/main/Kururi.dmg)して開き、Kururi を「アプリケーション」フォルダへドラッグします。
2. 「アプリケーション」の Kururi を開きます。**初回だけ警告が出る**ので、次の手順で開きます。
3. ようこそ画面の案内に沿って、アクセシビリティを許可します。画面収録は、縮小画像を出したいときだけ許可します。

### 警告が出たときの開き方

Kururi は Apple の公証（配布前の自動検査）を受けていません。そのため初回は「マルウェアが含まれていないことを検証できませんでした」という内容の警告が出ます。マルウェアが見つかったという意味ではなく、Apple が確認していないという意味です。

1. 警告を「**完了**」で閉じます（「ゴミ箱に入れる」は押さないでください）。
2. **システム設定 → プライバシーとセキュリティ** を開き、下のほうにある Kururi の「**このまま開く**」を押します。
3. もう一度確認が出たら「**開く**」（または「このまま開く」）を押します。

次からは普通に開けます。[Apple の案内](https://support.apple.com/ja-jp/102445)にも同じ手順があります。

## 使い方

`⌥` を押したまま `Tab` を押すと一覧が開きます。`Tab` を押すたびに次へ進み、`⌥` を離すと選んだウィンドウに切り替わります。Kururi は Dock には出ず、メニューバーに常駐します。

| キー | 動作 |
|---|---|
| `⌥` + `Tab` | すべてのウィンドウを表示（続けて `Tab` で次へ） |
| `⌥` + `` ` `` | 使用中のアプリのウィンドウだけを表示 |
| `⇧`（`⌥` を押したまま） | 前のウィンドウへ |
| `←` `→` `↑` `↓` | 選択を移動 |
| `⌥` を離す / `Return` | 選んだウィンドウに切り替え |
| `S` | 検索を始める（`Esc` で検索を終える） |
| `W` | ウィンドウを閉じる |
| `M` | 最小化する / 元に戻す |
| `F` | フルスクリーンを切り替える |
| `Q` | アプリを終了する |
| `H` | アプリを隠す / 表示する |
| `Esc` | 切り替えずに閉じる |

下のほうの `S` `W` `M` `F` `Q` `H` は、一覧が開いている間だけ働きます。どのキーも **設定 → ショートカット** で変更できます。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/settings-shortcut-dark.png">
    <img src="images/settings-shortcut-light.png" width="620" alt="キーの割り当てを変更する設定画面">
  </picture>
</p>

## 権限とプライバシー

| 権限 | 何に使うか | 許可しないと |
|---|---|---|
| アクセシビリティ（必須） | ショートカットを受け取る。開いているウィンドウを調べ、選んだものを前に出す。閉じる、最小化などの操作をする | 切り替えが使えません |
| 画面収録（任意） | 一覧にウィンドウの縮小画像を出す。別のデスクトップのウィンドウのタイトルを読む | 切り替えは使えます。縮小画像の代わりにアプリのアイコンが出ます |

**「画面収録」という名前ですが、録画も録音もしません。** macOS では、ほかのアプリのウィンドウを画像にするだけでもこの許可が必要です。

- **画像**: 撮るのは、一覧を開いたときの静止画だけです。ファイルには保存せず、Kururi を終了すると消えます。
- **キー入力**: 押されたキーがショートカットかどうかを調べるだけで、入力した文字は記録しません。
- **通信**: 新しいバージョンの確認とダウンロードのときだけ、GitHub と通信します。画像、ウィンドウの情報、キー入力は送りません。確認は起動時と 1 日 1 回で、設定でオフにできます。通信に必要な IP アドレスなどは GitHub に伝わります。

許可は、システム設定 → プライバシーとセキュリティ からいつでも取り消せます。

## アップデート

**設定 → 一般** で新しいバージョンを確認し、「アップデートして再起動」を押すと入れ替わります。設定は残ります。押すまで勝手に入れ替わることはありません。変わった点は[更新履歴](CHANGELOG.md)にあります。

## よくある質問

<details>
<summary><b>「このまま開く」が見つかりません</b></summary>

一度 Kururi を開こうとした後でないと表示されません。「アプリケーション」の Kururi をダブルクリックし、警告を「完了」で閉じてから、もう一度システム設定を見てください。

</details>

<details>
<summary><b><code>⌘</code> + <code>Tab</code> で使えますか？</b></summary>

使えます。設定 → ショートカット の「よく使う組み合わせ」から `⌘ Tab` を選んでください。macOS 標準のアプリ切り替えの代わりに Kururi が開きます。

</details>

<details>
<summary><b>縮小画像が出ません</b></summary>

画面収録の許可が必要です。設定 → 権限 から許可してください。許可した後も出ないときは、同じ画面の「再起動」を押してください。

</details>

<details>
<summary><b>ショートカットが反応しません</b></summary>

システム設定 → プライバシーとセキュリティ → アクセシビリティ で、Kururi がオンになっているか確かめてください。オンなのに反応しないときは、Kururi を開き直してください。

</details>

<details>
<summary><b>特定のアプリを一覧に出したくありません</b></summary>

設定 → 除外するアプリ で追加できます。

</details>

<details>
<summary><b>Intel の Mac で使えますか？</b></summary>

今の配布版は Apple シリコン（M1 以降）専用で、Intel の Mac では動きません。

</details>

<details>
<summary><b>使うのをやめるには？</b></summary>

メニューバーのアイコンから「Kururi を終了」を選び、「アプリケーション」の Kururi をゴミ箱に入れてください。

</details>

### 知っておいてほしいこと

- 別のデスクトップへの切り替えには macOS の非公開の仕組みを使っているため、今後の macOS で動かなくなる可能性があります。
- 別のデスクトップにあるウィンドウは、切り替えるまで閉じたり最小化したりできません。
- 検索では日本語入力を使えません。ローマ字のまま入力してください。

## 不具合や要望

[Issues](https://github.com/jantyran/kururi-switcher-for-mac/issues) に書いてください（GitHub のアカウントが必要です）。不具合のときは、次の 3 つがあると助かります。

- macOS のバージョンと、Kururi のバージョン（設定 → Kururi について）
- 何をしたら、どうなったか
- いつも起きるか、ときどき起きるか

Issues は誰でも読めます。画像を付けるときは、人に見せたくないウィンドウが写っていないか確かめてください。
