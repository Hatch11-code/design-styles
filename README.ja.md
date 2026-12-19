# design-styles

[English](README.md) · 日本語

AI画像生成やWeb/UI制作で使える、3つのビジュアルスタイルの定義集です。
特定の作品を再現するためのものではなく、色・レイアウト・質感といった
一般的なデザイン要素を言語化した、汎用的な指示書として作られています。

## 使い方

1. 使いたいスタイルを選ぶ
2. 「プロンプト用キーワード」を画像生成AIやデザイン指示に組み込む
3. 題材・構図・文字は自分のものに置き換える

## 著作権についての注意

- 本書が扱うのは、配色の傾向、レイアウトの型、印刷技法などの一般的な要素です
- 特定の作家・作品の構図、キャラクター、ロゴ、文章を再現する用途には使わないでください
- 生成した画像を公開・販売する場合は、利用する生成AIサービスの規約も確認してください

---

## 01. Retro Pixel Scene（レトロドット絵シーン）

![Retro Pixel Scene sample](sample-01-retro-pixel.jpg)

16bitゲームの画面を思わせる、明るく親しみやすいドット絵スタイル。
被写体をスプライトのように単純化する。メニュー風のグリッド配置にも、見下ろし型のマップ風シーンにも応用できる。

- 背景: スカイブルー `#45C4F0`
- 文字: 白＋濃い青 `#0B5E83` の縁取り
- 被写体: パステル寄りの暖色で、影は1〜2階調に抑える
- 文字: 角の丸いビットマップ風フォント
- 要素: 星・肉球などの小さなドットアイコン、走査線のような質感

キーワード:
`retro 16-bit pixel art, bright cyan background, kawaii sprites, pastel shading, outlined white pixel text, nostalgic game scene, star and paw accents`

## 02. Engraved Monochrome（銅版画風モノクロ）

![Engraved Monochrome sample](sample-02-engraved.jpg)

白と黒だけで立体感と緊張感を出す、エッチング風のスタイル。
灰色は使わず、線の密度と間隔だけで明暗を作る。

- 背景: 純白 `#FFFFFF`
- 線: 黒 `#000000`、中間調は線密度で表現
- 技法: クロスハッチング、等高線状の平行線、放射状の直線
- 構図: 対角線の動き、放射状の広がり、同心円など、線の流れで緊張感を作る

キーワード:
`monochrome etching, intricate cross-hatching, contour lines, radial spikes, black ink on pure white, vintage engraving, surreal composition`

## 03. Halftone Poster（網点ポスター）

![Halftone Poster sample](sample-03-halftone.jpg)

リソグラフ印刷のような網点の粗さと、蛍光色に近い配色のポスタースタイル。
題材は風景・物体・人物など自由。大きなモチーフを網点で描き、文字は白抜きで大きく入れる。

- 背景: アシッドグリーン `#97E04F` / ピンク `#F28BB4` / 紫 `#B39DDB` のマーブル
- 網点: 黄 `#F9E04B` / 赤 `#E53935` / 青 `#1E88E5` の重ね合わせ
- 文字: 白 `#FFFFFF`、幅の広いサンセリフ
- 要素: 粗いハーフトーン、印刷のズレ、大胆なタイトル配置

キーワード:
`halftone poster, risograph print, acid green pink purple marble, CMYK dot matrix, bold wide white typography, bold poster layout`

---

## 推奨フォント（無料で使えるもの）

見本画像の文字はAI生成のため実在のフォントではありません。再現する場合は以下が近い組み合わせです。

- 見出し: Archivo / Inter（太字）
- 数字・ラベル: JetBrains Mono
- 日本語: Noto Sans JP（太字）

## ライセンス

CC BY 4.0（表示すれば自由に利用・改変できます）
