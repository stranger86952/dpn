---
title: "River AI、2.66兆パラメータの基盤モデル「River-1-Base」の重みを公開 — ただし会話用ではなく、動かすには大規模設備が前提"
datetime: "2027-01-02T05:02:00+09:00"
tags:
  - tech
thumbnailAlt: "記事のテーマをイメージした抽象イラスト"
---
River AIは2026年12月31日、大規模言語モデル「River-1-Base」の重み（モデルの中身の数値データ）をHugging Faceで公開しました。総パラメータ数は2.66兆、1トークンあたり実際に働くのは528億で、文脈長は約100万トークン、15.42兆トークンで訓練されたとされています。Mixture of Expertsという、専門家の小ネットワークのうち一部だけを毎回使う方式のため、総量の大きさの割に計算は抑えられる設計です（[FreshSynapse](https://freshsynapse.com/articles/river-1-base-open-weights-2027-01-01/)）。

ただしこれは指示への応答を学ばせていない「基盤モデル」で、そのまま使えるチャットAIではありません。重みは約5.32TBあり、実行には多数のGPUを備えた設備が必要とみられます。ライセンスは商用利用や再配布を認める一方、派生モデル名に「River」を含めることなどを求める独自の条件付きで、一般的な意味でのオープンソースとは区別されます。

性能については、River AI自身の評価で、訓練量が2倍以上のDeepSeek-V4-Pro-Baseをいくつかのベンチマークで上回ったと主張されています。ただしこれらは開発元による自己評価であり、第三者による再現確認はまだ行われていません。数値を鵜呑みにせず、独立した検証を待つ必要があります。

出典：[FreshSynapse](https://freshsynapse.com/articles/river-1-base-open-weights-2027-01-01/) / [AgentsCamp](https://agentscamp.com/news/2027-01-01-river-ai-river-1-base-open-weight-moe)
