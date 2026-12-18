<img src="mint.png" width="96" alt="MINT">

# MINT

**M**otion-flow **IN**terpolation **T**ensor

ゲームの映像のあいだに新しい絵を作り、なめらかに見せる Windows 用アプリです。[English](#english)

> **アルファ版です。** 不具合が残っています。速い視点移動では残像が、スクロールする文字ではぼやけが出ることがあります。

## ダウンロード

[最新版](../../releases/latest)の `MINT-Setup-….exe` を実行してください。管理者の権限は要りません。

まだコード署名がないため、Windows の警告（SmartScreen）が出ることがあります。必ずこのページから入手してください。

## 必要なもの

- Windows 10 2004 以降、または Windows 11（64 ビット）
- オプティカルフロー（OFA）を使える NVIDIA の GPU（GeForce RTX 20 以降、GTX 16 の一部）と、新しいドライバー

## 使い方

1. MINT を開いて「開始」を押します。
2. ゲームをボーダーレスの全画面で前に出すと始まります。
3. 止めるときは `Ctrl + Alt + M` を押します。

## オンラインゲームでの注意

HOOK は、ゲームの中に MINT の部品を入れて映像を受け取ります。規約違反やアカウント停止の原因になることがあるので、オンラインゲームでは使わず、キャプチャモードを AUTO のままにしてください。

## 不具合の報告

[Issues](../../issues) に、GPU、ゲーム名、キャプチャモード、起きたことを書いてください。

記録は MINT のフォルダーの `tfg_events_日付.log` です。自動では送られません。ゲームの名前やフォルダーの場所（Windows のユーザー名を含むことがあります）が入っているので、載せる前に中身を確かめてください。

## 使用条件

個人で、無料で使えます。ソースコードは公開していません。詳しくは [LICENSE.txt](LICENSE.txt) と [THIRD_PARTY.txt](THIRD_PARTY.txt) を見てください。

---

## English

MINT makes new pictures between the frames of a game, so that it looks smoother.

**This is an alpha version.** Expect bugs, ghosting in fast camera motion and blur on scrolling text.

- **Download:** run `MINT-Setup-….exe` from the [latest release](../../releases/latest). It is not code-signed yet, so Windows SmartScreen may warn you. Get it only from this page.
- **Needs:** Windows 10 2004 or later / Windows 11 (64-bit), and an NVIDIA GPU with optical flow hardware (GeForce RTX 20 series or later, some GTX 16) with a recent driver.
- **Use:** open MINT, press Start, then bring the game to the front in borderless full screen. `Ctrl + Alt + M` stops it.
- **Online games:** HOOK puts a part of MINT into the game. This can break the rules of the game and lead to a ban. Leave the capture mode on AUTO there.
- **Bugs:** open an [issue](../../issues) with your GPU, the game, the capture mode and what happened. Logs (`tfg_events_<date>.log`) are never sent by themselves; they can hold game names and folder paths, so look through them before you post one.
- **Terms:** free for personal use, closed source. See [LICENSE.txt](LICENSE.txt) and [THIRD_PARTY.txt](THIRD_PARTY.txt).
