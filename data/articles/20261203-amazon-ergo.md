---
title: "Amazon、1.1兆パラメータのオープンウェイトモデル「Ergo」を公開 — コーディング特化で1ドル/100万トークンの低価格を狙う"
datetime: "2026-12-03T05:05:00+09:00"
tags:
  - tech
thumbnailAlt: "多数の小さな専門家モジュールで構成されるニューラルネットワークを描いたイラスト"
---

Amazonは12月1日、ラスベガスで開催中の年次イベント「AWS re:Invent 2026」で、自社開発の大規模言語モデル「Ergo（エルゴ）」を発表しました。パラメータ数1.1兆の巨大モデルでありながら、重み（ウェイト）を無料で公開する「オープンウェイト」モデルで、コーディングやAIエージェントの用途に特化しています。米国企業による最大級のオープンウェイトモデルとして注目されています。

## 1.1兆パラメータのうち、実際に使うのは550億だけ

Ergoは「Mixture-of-Experts（MoE、専門家の混合）」と呼ばれる構造のモデルです。1つの巨大なネットワークを毎回すべて動かすのではなく、256人の「専門家」ネットワークに分け、1つの単語を処理するたびにそのうち8人だけ（＋共有の専門家1人）を使います。総パラメータ数は1.1兆ですが、1トークンあたりに働くのは550億パラメータです。

一度に扱える文脈（コンテキストウィンドウ）は100万トークンで、千ページを超える文書も一度に読み込めます。最大出力は12万8,000トークンです。

## 「オープンウェイト」とは何か

AIモデルの本体は「重み」と呼ばれる膨大な数字の集まりです。Ergoではこの重みが無料で公開され、誰でも自分のサーバーで動かしたり、改良したり、商用製品に組み込んだりできます。重みはHugging Faceで公開され、BedrockやSageMaker AIからも利用できます。

ただし、学習データや学習方法のコードは公開されていないため、厳密には「オープンソース」ではなく「オープンウェイト」と呼ばれます。ライセンスには利用条件があり、年間売上2,000万ドルを超えるような大規模事業者には別途の契約が必要とされるなど、注意点もあります。

## 価格と速さで勝負する設計

Ergoの狙いは、性能の高さそのものよりも「エージェントを大量に動かすときの経済性」です。Bedrockでの料金は、入力が100万トークンあたり1ドル、出力が同3ドル。Amazonの自社チップTrainium3上では毎秒400トークン以上の出力が可能だとされます。

また、推論の「生成」段階に特化した新チップ「Trainium3SR」も限定プレビューとして発表されました。モデル・チップ・ソフトを一体で設計し、コーディングエージェントの大量実行を安く・速く回すのが、AWSの戦略です。

ベンチマークでは、Amazonによれば米国製のオープンウェイトモデルとして7項目すべてで首位、全世界のオープンウェイトモデルと比べても4項目で首位とされています。ただし、これはAmazon自身の発表による数字で、独立した検証はまだありません。

Ergoを開発したのは、AWS内のAmazon Frontier Model Research（FMR）チーム。事前学習はGPUクラスタで行われ、事後学習の一部にTrainiumが使われたと報じられています。

## 出典・参考

- [Amazon Ergo: Inside the 1.1-Trillion-Parameter Open Model and Amazon's Foundation Model Bet（HackerNoon）](https://hackernoon.com/amazon-ergo-inside-the-11-trillion-parameter-open-model-and-amazons-foundation-model-bet)
- [Amazon Just Gave Away a 1.1-Trillion-Parameter AI Model. Here's What Ergo Is（Medium）](https://medium.com/@furqan_30984/amazon-just-gave-away-a-1-1-trillion-parameter-93f286a2bd6a)
- [AWS re:Invent 2026: Ergo, AI Agent Guardrails and Entra ID Integration（Windows Forum）](https://windowsforum.com/news/aws-re-invent-2026-ergo-ai-agent-guardrails-and-entra-id-integration.454969/)

（サムネイル：生成イラスト）
