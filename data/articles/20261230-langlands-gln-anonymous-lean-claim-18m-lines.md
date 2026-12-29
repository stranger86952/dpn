---
title: "「数学の大統一理論」に匿名の1,800万行 — ラングランズ対応GLnの証明主張と検証の現在地"
datetime: "2026-12-30T05:04:00+09:00"
tags:
  - math
  - tech
thumbnailAlt: "数論と波形の対応をイメージした抽象イラスト"
---
ラングランズ・プログラムは、素数や方程式の対称性を扱う数論と、波のような繰り返し構造を扱う保型形式の世界が、実は鏡写しに対応しているという1960年代からの壮大な予想群です。12月29日、匿名のGitHubアカウントが、すべての一般線形群GLn（n×n可逆行列の群）について数体上のラングランズ対応を証明したと主張するLeanコード約1,816万行・約12.9万ファイルを公開しました（[GitHubリポジトリ constantterm/gln](https://github.com/constantterm/gln/)、[Scientific American](https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/)）。

READMEには他にも大リーマン予想（grand Riemann）、ラマヌジャン予想、セルバーグ予想、アーベル多様体に対するフォンテーヌ・マズール予想などが並びます。論文はなく、著者名もありません。

## 検証の現在地

これは未検証の主張であり、査読もありません。MITのAndrew Sutherlandによる独立チェックは12月29日15:31 UTC時点で8件中5件通過、1件実行中、2件はエクスポート（約99.7GB）が大きすぎて判定なしで、棄却されたものはありません（[sysnote](https://sysnote.net/news/constantterm-gln-anonymous-18m-line-lean-library-claims-langlands-reciprocity-fo)）。

ただし機械チェックが保証するのは「著者が書いた命題を証明している」ことまでで、命題の定義37,779行が古典的な予想の意味と一致するかは専門家の監査待ちです。著者が誰か（AI関与の有無・程度含む）も未公表です。

真であれば、ワイルズのフェルマー最終定理証明が「小さな一本の糸」だったのに対し、GLn全体という幹そのものが解けたことになります。検証の進捗自体が続報価値を持つ、今月最大級の数学ニュースです。

出典：[Scientific American](https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/)／[GitHub constantterm/gln](https://github.com/constantterm/gln/)
