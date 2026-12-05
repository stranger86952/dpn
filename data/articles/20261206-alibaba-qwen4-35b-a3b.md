---
title: "アリババ、オープンウェイトのQwen4-35B-A3Bを公開 100万トークン対応"
datetime: "2026-12-06T05:05:00+09:00"
tags:
  - tech
thumbnailAlt: "無数の小さな専門家ノードが光でつながる言語モデルのイラスト"
---

アリババのQwenチームは12月4日、次世代モデル「Qwen4」シリーズの最初のオープンウェイトモデル「Qwen4-35B-A3B」を公開しました。トークンごとに約30億パラメーターだけを動かす軽さと、100万トークンの文脈長を両立させたのが特徴です。Apache 2.0ライセンスで、商用利用も含め自由に使えます。

## 35Bのうち、1トークンで働くのは約3B

Qwen4-35B-A3Bは「Mixture-of-Experts（MoE、専門家の混合）」と呼ばれる設計です。モデル全体は約350億パラメーターを持ちますが、1つのトークンを処理するたびに、その内容に合った一部の「専門家」だけが働きます。働くのは約30億パラメーター分なので、計算の負担は小さく抑えられます。名前の「A3B」は「Active 3B（アクティブな30億）」を表します。

ただし、ダウンロードする重みの総量は約568億パラメーター分（約114GB）あります。これは、n-gram埋め込みと呼ばれる約205億パラメーター分の仕組みと、多トークン予測の仕組みが加わっているためです。Qwenチームによると、このn-gramの仕組みが100万トークンという長い文脈を効率よく扱う鍵になっています。

## 動画や画像も扱えるマルチモーダル

テキストだけでなく、画像や動画を入力として受け取れるネイティブなマルチモーダルモデルで、文脈長はネイティブで1,048,576トークンです。40層のハイブリッドアテンション構造を持ち、公開されたベンチマークでは、密な（MoEでない）Qwen3.8-27Bをほとんどのテストで上回り、Qwen3.8-Flash-Nextとほぼ同等の性能を約3分の1の規模で達成するとしています。

公開初日から、transformers、llama.cpp、vLLM、SGLang、MLXなど主要な実行環境に対応し、量子化版も用意されました。十分なメモリがあれば自分のパソコンやMacでも動かせるため、ローカルで動くオープンなAIモデルとして注目されています。

## 出典・参考

- [Welcome Qwen 4: Cutting-edge intelligence on-device（Hugging Face）](https://huggingface.co/blog/qwen4)
- [Alibaba opens Qwen4-35B-A3B with multimodal input and million-token context（TechNode）](https://technode.com/2026/12/04/alibaba-opens-qwen4-35b-a3b-with-multimodal-input-and-million-token-context/)
- [Qwen4-35B-A3B is here and it can run locally on your PC（Neowin）](https://www.neowin.net/news/qwen4-35b-a3b-is-here-and-it-can-run-locally-on-your-pc/)

（サムネイル：生成イラスト）
