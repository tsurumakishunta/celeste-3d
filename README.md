# Celeste | 銀髪姫の3Dギャラリー

**[顔から見る](https://tsurumakishunta.github.io/celeste-3d/Celeste_Lite.html)　·　[全身から見る](https://tsurumakishunta.github.io/celeste-3d/Celeste_Lite.html#full)**　·　[English](#english)

銀髪の姫 Celeste をブラウザで鑑賞できます。顔のアップで表情を変えたり、全身を回して後ろ髪の編み込みやドレスの刺繍を眺めたりできます。

## 見どころ

- **表情は12種類。** 通常、微笑み、笑顔、満面の笑顔、閉眼、半目、驚き、悲しみ、怒り、照れ、左右のウインクを選べます。
- **6.4秒のループモーション。** 表情を選んでも、振り向きや髪の揺れは続きます。「自動」に戻すとまばたきや微笑みも動きに合わせて変化します。
- **顔・胸上・全身の3つの画角。** 「全身」で「一時停止」してから「自動回転」を押すと、同じポーズで衣装を一周見渡せます。

## 開き方と動作環境

上のリンクから直接開けます。インストールやログインは不要です。JavaScript、WebGL 2、DecompressionStream に対応したブラウザを使用してください。

オフラインで見るには [Celeste_Lite.html](https://github.com/tsurumakishunta/celeste-3d/raw/refs/heads/main/Celeste_Lite.html) を保存し、ブラウザで開きます。モデルとテクスチャを含む約100 MBのファイルです。初回の読み込みには時間がかかる場合があります。

## 操作方法

| やりたいこと | 操作 |
| --- | --- |
| 表情を変える | 画面上部の「表情」から選択 |
| 向きを変える | ドラッグ、または画面をタッチして上下左右に動かす |
| 拡大・縮小する | ホイール、ピンチ、または「＋」「−」 |
| 体の動きを止める・再開する | 「一時停止」「動きを再生」 |
| 周囲を一周する | 「自動回転」。モデルに触れると回転が停止 |
| キーボードで見る | モデルにフォーカスし、矢印キーで回転、プラス・マイナスで拡大縮小 |
| 正面に戻す | 「初期位置」で顔の正面に戻り、表情は自動、再生と回転は停止 |

## 表示に困ったとき

- 端末で動きを減らす設定が有効な場合は、静止状態で開きます。「動きを再生」を押してください。
- 表示が遅いときは、自動回転とモーションを止めてみてください。画面が開かない場合はブラウザの WebGL 2 対応とハードウェアアクセラレーションの設定を確認してください。

## 使用技術と利用条件

[Three.js](https://threejs.org/) と GLTFLoader で glTF 2.0 のモデルを描画し、GitHub Pages で配信しています。Three.js の MIT ライセンス表記は HTML に収録しています。

本リポジトリでは、キャラクター、3Dモデル、テクスチャ、独自コードの再配布・改変・商用利用について追加の許諾を付与していません。第三者ライブラリにはそれぞれのライセンスが適用されます。

## 変更履歴

- [表情と自動再生](https://github.com/tsurumakishunta/celeste-3d/commit/a35937fdc78d91307fc0ea0306e7e793f96c06d8) — 12種類の表情とモーションの自動再生を追加。
- [初版](https://github.com/tsurumakishunta/celeste-3d/commit/fee7fa60a6c8ced2e42f039410f66544d9c76407) — 回転・拡大縮小・モーション再生に対応したビューアを公開。

---

## English

### Celeste | The Silver-Haired Princess

**[Open portrait view](https://tsurumakishunta.github.io/celeste-3d/Celeste_Lite.html) · [Open full-body view](https://tsurumakishunta.github.io/celeste-3d/Celeste_Lite.html#full)**

Explore Celeste in your browser. Try different expressions up close, then turn the model around to see the braids and embroidery on the back of her dress. The viewer controls are in Japanese.

### Highlights

- **12 expressions.** Choose neutral, gentle smile, smile, broad smile, closed eyes, half-closed eyes, surprise, sadness, anger, blush, or a left or right wink.
- **A 6.4-second motion loop.** Choosing an expression keeps the head turn and hair movement going. Select 自動 (Auto) to bring back animated blinks and smiles.
- **Three camera views.** Choose 顔 (Face), 胸上 (Bust), or 全身 (Full body). Pause the motion and switch on auto-rotate to inspect the outfit from every angle in the same pose.

### Getting started and requirements

Open either link above. No installation or account is required. Use a browser that supports JavaScript, WebGL 2, and DecompressionStream.

For offline viewing, save [Celeste_Lite.html](https://github.com/tsurumakishunta/celeste-3d/raw/refs/heads/main/Celeste_Lite.html) and open it in your browser. The file includes the model and textures and is about 100 MB. Allow time for the initial load.

### Controls

| Action | Control |
| --- | --- |
| Change expression | Use the 表情 menu at the top |
| Turn or tilt | Drag with a mouse or finger |
| Zoom | Scroll, pinch, or press ＋ or − |
| Pause or resume motion | Press 一時停止 or 動きを再生 |
| Rotate continuously | Press 自動回転. Touch the model to stop rotating |
| Use the keyboard | Focus the model, then use arrow keys to rotate and plus or minus to zoom |
| Reset | 初期位置 returns to the front portrait, selects Auto, and stops motion and rotation |

### Troubleshooting

- If your device requests reduced motion, the viewer starts paused. Press 動きを再生 to play.
- If rendering is slow, stop auto-rotation and pause the motion. If the model fails to load, check WebGL 2 support and browser hardware acceleration.

### Technology and terms of use

[Three.js](https://threejs.org/) and GLTFLoader render the glTF 2.0 model. GitHub Pages serves the viewer. The HTML includes the Three.js MIT license notice.

This repository grants no additional permission to redistribute, modify, or commercially use the character, 3D model, textures, or original code. Third-party libraries retain their respective licenses.

### Viewer history

- [Expressions and autoplay](https://github.com/tsurumakishunta/celeste-3d/commit/a35937fdc78d91307fc0ea0306e7e793f96c06d8) — Added 12 expressions and automatic motion playback.
- [Initial release](https://github.com/tsurumakishunta/celeste-3d/commit/fee7fa60a6c8ced2e42f039410f66544d9c76407) — Published the viewer with rotation, zoom, and motion playback.
