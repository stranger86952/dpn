---
title: "Anthropic、Claudeでの暗号解読研究を禁止 — 数論の誤検出の懸念も認める"
datetime: "2026-12-10T05:10:00+09:00"
tags:
  - tech
thumbnailAlt: "鍵と暗号をモチーフにしたイラスト"
---

Anthropicは12月8日、AIモデル「Claude」の利用規約を改定し、広く使われている暗号を破るための研究にClaudeを使うことを禁止しました。AIの数学的能力の向上を受け、暗号の安全性を守るための措置です。

## 何が禁止されたのか

利用規約に新設された「Do Not Develop Cryptographic Attacks（暗号攻撃を開発してはならない）」の項目は、次の2つを禁じています。

- 現実のシステムで広く使われている暗号（古い方式や廃止された方式を含む）を破るための、新しい、あるいは改良された手法の開発
- その暗号の安全性のよりどころとなっている難しい数学問題を解くための、新しい、あるいは改良された手法の開発

対象は現行の暗号アルゴリズムだけでなく、そのポスト量子暗号（量子コンピュータにも耐える次世代暗号）による置き換えや、安全な通信プロトコルの設計も含まれます。新しい安全対策はClaude Opus 5.5、Fable 5.2、Mythos 5.2で稼働しており、影響を受けるセッションはOpus全体の0.006%未満と見込まれています。該当する要求は「cryptanalysis（暗号解読）」として表示されます。審査済みのセキュリティ研究者が参加する「Cyber Verification Program」の利用者にも適用されます。

## 禁止されないもの

一方、次のような活動は禁止されません。

- 公表済みの研究について学ぶ、教える、説明すること
- 暗号を使うこと、実装すること
- 新しい暗号方式を設計すること
- アプリに暗号化を追加すること、暗号コードの不具合を見つけて直すこと
- 暗号と関係のない量子アルゴリズムの開発

Anthropicは、誤って正当な研究を止めてしまう可能性も認めています。「安全対策は、数論や計算複雑性理論など、暗号と重なる数学研究の一部を含め、違反していない作業をブロックする可能性があります」としています。誤ってブロックされた開発者は、Claude Codeのフィードバック機能から報告できます。

## 背景：AIによる暗号研究をめぐる1週間

今回の措置は、ここ1週間の急速な動きを受けたものです。11月30日、Anthropicは格子暗号に関する論文を公開し、その中にはポスト量子暗号の標準の背後にある数学問題を理論上解くアルゴリズムを述べたものもありました。12月3日には、NSA（米国家安全保障局）とCISA（米サイバーセキュリティ・インフラセキュリティ庁）の呼びかけに応じ、AnthropicやOpenAIなど複数の大手がポスト量子暗号への移行を支持する共同声明に署名しました。12月5日には、AnthropicとOpenAIが、自社のAIモデルが暗号の弱点を見つけたことを確認しました。対象は楕円曲線暗号の弱い変種だと報じられています。

こうした流れを受け、Anthropicは自社のモデルが暗号攻撃の開発に使われることを契約上の禁止事項にまで引き上げました。なお、OpenAIやGoogle、オープンウェイトのモデルにはこの禁止は及びません。

## 英AI安全研究所：KimiがClaudeに匹敵と評価

同じ時期、イギリスのAI Security Institute（AI安全研究所）は、サイバー攻撃の評価用に用意した3つの模擬ネットワークで、中国Moonshot AIのオープンウェイトモデル「Kimi K3.1 Pro」とAnthropicの「Claude Mythos 5」を比較しました。結果は、KimiがClaudeに匹敵する成績だったといいます。オープンウェイトのモデルが最先端のクローズドモデルに並ぶ水準に達していることが、改めて示されました。

また、マイクロソフトのブラッド・スミス副会長兼社長は12月8日、AIの安全性に関する包括的な法整備を2027年前半までに連邦議会が行うよう求める文書を公開しました。AIエージェント同士が「ニューラリーズ（神経言語）」で会話するようになり、安全性の議論が追いついていないと指摘しています。

AIの能力が暗号の安全性に直接関わる段階に入り、企業も政府も、研究の自由と安全のバランスを急いで取り直しています。

## 出典・参考

- [Anthropic updates usage policy to ban breaking of cryptography（Computerworld）](https://www.computerworld.com/article/4258157/anthropic-updates-usage-policy-to-ban-breaking-of-cryptography.html)
- [Anthropic forbids Claude from being used to conjure hostile math（The Register）](https://www.theregister.com/ai-and-ml/2026/12/08/anthropic-forbids-claude-from-being-used-to-conjure-hostile-math/5315434)
- [Anthropic bans using Claude to break widely used cryptography（Engadget）](https://www.engadget.com/2340314/anthropic-bans-using-claude-to-break-widely-used-cryptography/)
- [Daily AI News Dec 9: The Ban Became a Contract and the Discount Expired（Medium）](https://medium.com/@abdulhadijunaidahmedkhan/daily-ai-news-dec-9-the-ban-became-a-contract-and-the-discount-expired-0347e8abe4c1)

（サムネイル：生成イラスト）
