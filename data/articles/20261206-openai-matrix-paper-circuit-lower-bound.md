---
title: "OpenAIの行列乗算論文に隠れていた50年来の問題の解法 — 研究者が発見"
datetime: "2026-12-06T05:05:00+09:00"
tags:
  - math
thumbnailAlt: "論理ゲートと配線が迷路のように絡み合う回路のイラスト"
---

OpenAIの未公開モデルが書いた行列乗算の論文の中に、1970年代初めから未解決だった理論計算機科学の問題の解法が、誰にも気づかれないまま含まれていたことが分かりました。発見したのはテルアビブ大学のオル・ザミール氏とMITのライアン・ウィリアムズ氏で、New Scientistが12月4日に報じました。

## リストの重複を見分けるのに、どれだけの回路が要るか

問題は「要素の重複判定（element distinctness）」と呼ばれるものです。数のリストが与えられたとき、同じ数が2つ以上あるかどうかを判定する、という素朴な問題です。これを論理ゲート（AND・ORなどの基本素子）をつないだ回路で解くとき、最低で何個のゲートが必要か。これが1970年代初めから問われてきました。

回路は「計算の最小の模型」です。シャノンが1949年に、ほとんどの関数は巨大な回路を必要とすることを示して以来、具体的な問題について「これだけは必要だ」と証明するのは極めて難しいとされてきました。これまで知られていた下限は線形、つまりリストの長さに比例する程度のものだけでした。1984年のブルムによる約3n個、2022年の約3.1n個が代表例です。

ところがOpenAIの論文は、行列乗算の計算量を論じる途中で、その重複判定には $n(\log n)^\sigma$（$\sigma$ は正の定数）個のゲートが必要だという、リストの長さより速く増える「超線形」の下限を導いていました。ザミール氏によれば、これは自明でない問題に対する初めての超線形のブール回路下限です。ウィリアムズ氏は、この問題を「1970年代初めから研究のブラックホールとみなされてきた」と評しています。

## 本人が気づいていなかった発見

面白いのは、OpenAI自身がこの成果に気づいていなかったらしいことです。論文の要旨は行列乗算の指数が9/4だという主張が中心で、回路下限はその途中の補題として使われているだけでした。OpenAIはNew Scientistの取材に回答していません。ザミール氏は論文について「下手に書かれていて、長く、分かりにくい」とも述べています。

なお、正確には、論文に印刷されている定理はテンソルネットワークの体積に関する下限で、ブール回路の下限は外部の研究者がそこから導いた解釈です。行列乗算の主張の一部はLeanで検証されていますが、回路下限の部分はLeanでは検証されておらず、査読もまだ受けていません。$\sigma$ の具体的な値も分かっておらず、増加の幅はごく小さい可能性もあります。それでも、40年以上ほとんど動かなかった下限の「線形の壁」を初めて破った点で、理論計算機科学の大きな話題になっています。

## 出典・参考

- [Zamir and Williams Find OpenAI Proof Hides 1970s Circuit Bound（AI Weekly）](https://aiweekly.co/alerts/zamir-and-williams-find-openai-proof-hides-1970s-circuit-bound)
- [OpenAI's element-distinctness proof, explained（NeoTeo）](https://www.neoteo.com/en/what-openais-element-distinctness-proof-claims)
- [OpenAI matrix preprint hides a circuit lower bound it never announced（Pasquale Pillitteri）](https://pasqualepillitteri.it/en/news/39219/openai-matrix-preprint-hidden-circuit-lower-bound)

（サムネイル：生成イラスト）
