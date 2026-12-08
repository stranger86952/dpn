---
title: "アルプーゲ氏、abc予想・ヴォイタ予想などの証明を主張 — ただし公開されたのは定理の主張のみ"
datetime: "2026-12-09T05:10:00+09:00"
tags:
  - math
thumbnailAlt: "a + b = c の式と素数が浮かぶイラスト"
---

Anthropicの数学者レヴェント・アルプーゲ氏は12月7日、AI「Claude」を使って、abc予想やヴォイタ予想など数論の大きな未解決問題を複数解決したと、自身のX（旧Twitter）で発表しました。ただし現時点で公開されているのは定理の主張だけで、証明そのものは伏せられており、独立した検証はまだありません。あくまで「主張」の段階であることに注意が必要です。

## 何が主張されたのか

アルプーゲ氏によれば、匿名の共同研究者とともに、Claudeを「heavily heavily using（非常によく使って）」得たとする結果のリストは次の通りです。

1. **abc予想**（数体上、一様、1次まで最適、スピロ予想を含む）
2. **実効的ロス定理**（部分空間定理を含む）
3. **実効的モーデル予想**（シャファレヴィチ予想を含む）
4. **ヴォイタ予想**（ボンビエリ＝ラング予想を含む）
5. 混合志村多様体に対する実効的ジルバー＝ピンク予想
6. 「絶対シュトゥーカ」という概念の候補
7. 拡張リーマン予想・アルティン予想・デデキント予想の新しい証明

同氏は「鍵となったのは正しい定義を探し当てたことで、定義が見つかればあとはすべて準備が整っていた」と述べ、全文は「近日中に公開する」としています。なお、11月20日には同じくClaudeとともにリーマン予想の証明を発見したと発表し、その証明はLeanコミュニティによって認証されました（[11月22日の記事](https://stranger86952.github.io/dpn/article.html?id=20261122-riemann-hypothesis-lean-verified)）。

## 公開されたものは「主張のみ」

今回の発表で公開されたのは、41のLeanファイル・計7,424行で、定理の主張だけが書かれ、証明はすべてLeanのプレースホルダー「sorry」で置き換えられています。つまり、ファイルは「何を証明すると主張するか」を示す目次であって、証明が正しいことを機械が確認できる状態ではありません。鍵となる新しい定義も、競合他社がトップモデルで証明を再構成するのを恐れて伏せられていると報じられています。

これが、11月のリーマン予想の主張と大きく違う点です。あのときは約1,700万行のLeanによる証明が公開され、LeanとMathlibのコミュニティが「証明は正しい」と認証しました。今回は証明の公開も、第三者による検証もまだありません。Anthropicからの公式声明も出ていません。

## abc予想とは何か

abc予想は1985年にジョゼフ・オステルレ氏とデイヴィッド・マッサー氏が提唱した予想で、足し算と掛け算の関係をめぐるものです。互いに素な自然数 $a$、$b$、$c$ が $a + b = c$ を満たすとき、$c$ の素因数を重複を除いて掛け合わせた数（「根基」と呼ばれます）が、$c$ に比べて小さくなりすぎることはない、という主張です。

素朴に聞こえますが、この予想が正しければ、フェルマーの最終定理をはじめとする多くの定理が簡単に導かれ、数論の多くの問題が一挙に解決するとされています。2012年に望月新一氏が証明を主張しましたが、その証明は大多数の数論研究者に受け入れられていません。検証可能な証明が得られれば、数学史上の大事件となります。

ヴォイタ予想はさらに広い予想で、abc予想はその特別な場合に当たります。つまり、ヴォイタ予想の証明が正しければ、abc予想も自動的に従います。「実効的」と付くのは、解の存在だけでなく「解が具体的にどれくらいの大きさまでしかないか」を数値で限定できる、という強い形の主張です。

## どう受け止めるべきか

現時点での評価は「主張」であって「証明された定理」ではありません。判断の分かれ目は、伏せられている定義と証明の全文が公開され、他の数学者やLeanによる検証が進むかどうかです。アルプーゲ氏の11月のリーマン予想の主張は、証明の公開とコミュニティによる検証を経て強い信頼を得ました。今回も同じ道筋をたどるのか、注目されます。

## 出典・参考

- [Anthropic Mathematician Claims New Breakthrough with Claude（ForkLog）](https://forklog.com/en/anthropic-mathematician-claims-new-breakthrough-with-claude/)
- [abc Conjecture Proof Claim: What Alpöge Posted vs Verified（explainx.ai）](https://explainx.ai/blog/levent-alpoge-abc-conjecture-vojta-claude-lean-statements-only-claimed-vs-verified-december-2026)
- [Anthropic's Levent Alpöge claims Claude-aided proofs of abc and Vojta（MLQ.ai）](https://mlq.ai/news/anthropics-levent-alpoge-claims-claude-aided-proofs-of-abc-and-vojta/)
- [Claude Reportedly Aids abc Conjecture Proof Claims（Emergent）](https://emergent.sh/news/claude-reportedly-aids-abc-conjecture-proof)

（サムネイル：生成イラスト）
