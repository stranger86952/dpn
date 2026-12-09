---
title: "Google、画像生成AI「Nano Banana 3」を公開 — 写真をレイヤーに分解し、部分だけを編集できる"
datetime: "2026-12-10T05:10:00+09:00"
tags:
  - tech
thumbnailAlt: "画像をレイヤーに分解して編集する様子を描いたイラスト"
---

Googleは12月8日、画像生成・編集AIの新モデル「Nano Banana 3」を発表しました。これまでで最も精密な画像モデルで、画像の中のモノを1つずつ切り分け、ほかの部分を壊さずに編集できるのが特徴です。GeminiアプリやGoogle検索、Gemini API、Google Flowなどで順次利用できます。

## 画像を「部品」に分けて扱う

Nano Banana 3の最大の変化は、画像を1枚の絵ではなく、部品の集まりとして理解することです。

- **タップや指示で1つのモノだけ切り取る**：画像の中のモノや人物、細部を空間的に認識し、タップや落書き、言葉による指示だけで輪郭を切り取ります。選んだモノだけを編集し、ほかの部分は完全にそのままにできます。
- **画像をレイヤーに分解する**：平らな画像を背景・モノ・文字のレイヤーに分けられます。隠れていた部分はモデルが補完して埋めるので、1つのレイヤーだけをいじってもほかが崩れません。
- **色と文字の指定**：モノの色を16進数カラーコードで正確に指定したり、文字のフォントを名前で指定して整えたりできます。
- **透明背景**：ステッカーやアイコン、ロゴを透明背景で作ったり、既存の画像から被写体だけを抜き出したりできます。
- **編集可能なSVG出力**：APIやGoogle Flowでは、文字がそのまま編集できるレイヤー付きSVGファイルとして出力でき、コピーの書き換えや配置変更が後からできます。

また、何度も編集を重ねても構図が崩れにくい「マルチターン consistency（一貫性）」が改善され、人物や商品の見た目を複数の画像にわたってそろえやすくなりました。Flowでは最大14枚の参照画像に対応します。生成は1Kと2Kで、4K・8Kへのアップスケールにも対応します。APIの価格は前モデルNano Banana 2.1と同じ1K画像あたり0.034ドルで据え置きです。

## Geminiアプリに没入型エディタも

Geminiアプリには、Nano Banana 3の機能を生かす新しい画像エディタも導入されます。サイドパネルから「Restyle（雰囲気の変更）」「Select（部分選択）」「Resize（サイズ変更）」「Erase（消去）」などのツールが使えます。一度に最大4枚の画像を作って見比べることもでき、Google AI Pro・Ultraの利用者は10枚まで作れます。

生成・編集されたすべての画像には、目に見えない電子透かし「SynthID」と、コンテンツの出所を示す「C2PA」の情報が付けられます。

画像生成AIは「絵を描く道具」から「絵を部品として編集できる道具」へと変わりつつあります。Nano Banana 3は、その変化を象徴するモデルといえます。

## 出典・参考

- [Introducing Nano Banana 3（Googleブログ）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- [Google's Nano Banana 3 adds layers to take on pro image editing（TechCrunch）](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/)
- [Nano Banana 3: Layers, Transparent PNGs, Editable SVG（Bright Coding）](https://www.blog.brightcoding.dev/2026/12/09/nano-banana-3-layers-transparent-pngs-editable-svg)

（サムネイル：生成イラスト）
