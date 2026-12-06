---
title: "DeepMind、1984年のコーエン＝レンストラ予想「5」の場合の証明を主張 Gemini 4のエージェントが導出"
datetime: "2026-12-07T05:09:00+09:00"
tags:
  - math
thumbnailAlt: "格子と渦巻きで表した数論のイラスト"
---

Google DeepMindは12月2日、1984年から未解決だったコーエン＝レンストラ予想のうち、素数5の場合を証明したとする2本のプレプリント（査読前の論文）をGitHub上のリポジトリに公開しました。証明は、社内のGemini 4モデルで動くマルチエージェント・システム「Cogentic」が、数論学者のカルロ・パガーノ氏（DeepMind／コンコルディア大学）の指導のもとで導いたとされています。ただし、まだ査読を受けておらず、証明を機械的に検証するLeanのコードも未公開のため、現時点では「主張」の段階です。

## コーエン＝レンストラ予想とは

コーエン＝レンストラ予想は、1984年にアンリ・コーエンとヘンドリック・レンストラが提唱した、数論の統計的な予想です。扱うのは「虚二次体」という数の世界と、その「類群」という構造です。

類群をざっくり説明すると、数の世界で素因数分解がどれだけ「乱れるか」を測るものです。ふつうの整数では、例えば12は2×2×3と一通りに分解できますが、虚二次体のような広い数の世界では、分解の仕方が一通りでなくなることがあります。その「乱れ具合」を集めたものが類群です。

類群の中には、5回繰り返すと元に戻る要素（5-torsion）があります。予想は、虚二次体を無数にわたって平均すると、この5-torsionの要素の個数の平均がちょうど2になる、というものです。素数3の場合は1971年にダベンポートとハイルブロンが証明しましたが、5以上の素数については、平均が有限であることすら示せておらず、専門家から「手に負えない問題」とみなされてきました。

## 今回の主張と、残る検証

中心となる論文は191ページで、5-torsionの平均が2であることの証明を主張しています。もう1本の論文（70ページ）は、3-torsionに関する別の量が有限であることを示したとしています。DeepMindによれば、主定理は証明支援ソフト「Lean 4」で形式化済みで、標準的な公理以外は使っていないとされていますが、Leanのコードはまだ公開されておらず、「まもなく追加する」とされています。

そのため、外部の数学者は現時点では証明を機械的に再現できず、論文の内容の査読もこれからです。DeepMindは論文をarXivにもまだ投稿しておらず、査読前のプレプリントとしてGitHubに置いています。主張が正しいかどうかは、今後の検証を待つ必要があります。

## 出典・参考

- [Google DeepMind claims proof of Cohen-Lenstra 5-torsion conjecture using Gemini 4 models（TradingView / Crypto Briefing）](https://www.tradingview.com/news/cryptobriefing:deb271bab094b:0-google-deepmind-claims-proof-of-cohen-lenstra-5-torsion-conjecture-using-gemini-4-models/)
- [Cohen–Lenstra Conjecture: What DeepMind Says Gemini 4 Did（explainx.ai）](https://explainx.ai/blog/google-deepmind-gemini-4-cohen-lenstra-cogentic-december-2026)
- [google-deepmind/superhuman（GitHub、プレプリントの公開先）](https://github.com/google-deepmind/superhuman)
