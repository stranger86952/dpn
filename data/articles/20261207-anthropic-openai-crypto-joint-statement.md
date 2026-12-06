---
title: "AnthropicとOpenAI、未公開モデルが見つけた暗号の弱点を認める 耐量子暗号への移行を前倒し"
datetime: "2026-12-07T05:09:00+09:00"
tags:
  - tech
thumbnailAlt: "格子模様でできた南京錠とネットワークのイラスト"
---

AnthropicとOpenAIは12月5日、未公開のAIモデルをテストしていた両社の研究者が、それぞれ独自に「インターネットを守る暗号の一部に弱点がある」ことを見つけたとする共同声明を発表しました。弱点は暗号の土台にある数学そのものに昔から存在していたもので、直ちに一般の利用者を脅かすものではなく、米国立標準技術研究所（NIST）の耐量子暗号の標準には影響しないとしています。

## 何が起きたのか

両社によれば、ここ数か月、未公開のモデルをテストする中で、研究者が別々に弱点を発見しました。両社は発見を速やかに米政府に報告し、政府は12月2日に米国家安全保障局（NSA）などを通じて耐量子暗号への移行を急ぐよう呼びかける勧告を出していました。共同声明は、その勧告の背景にこの発見があったことを認めたものです。

声明は、影響を受ける暗号の方式名や、発見の具体的な手法・時期を明らかにしていません。両社は「発見へのアクセスを制限し、最も高性能なモデルのセキュリティを強化し、手法や発見の正確な時期は公表しない」としています。なお、12月初めにAnthropicが発表した格子暗号の理論的な弱点に関する論文とは別件だとしています。

## 耐量子暗号への移行を前倒し

両社は、自社システムの耐量子暗号への移行を「数年先」から2027年上半期へ前倒しし、重要なシステムはさらに早く終えるとしました。耐量子暗号とは、将来の量子コンピュータでも破られにくいよう設計された新しい暗号の標準で、NISTが定めています。量子コンピュータが実用化されれば、現在広く使われている暗号の一部が破られるおそれがあるため、インターネット全体で切り替えが進められています。

今週はじめには、Amazon、Apple、Cloudflare、Google、Meta、Microsoft、Oracleを含む大手9社が、政府の呼びかけを支持し、耐量子暗号への移行を加速させるとする声明も出しています。

## 「暗号が破られた」という噂との違い

今回の発表をめぐっては、一部の暗号方式が「実質的に破られた」、あるいはAIが計算理論の大問題を解いたといった噂も流れましたが、両社の声明はそうした主張を裏づけるものではなく、影響を受ける方式も特定していません。OpenAI側も、計算理論に関する噂を否定しています。現時点で確認されているのは、「一部の暗号に弱点がある」という事実と、耐量子暗号への移行を急ぐべきだという呼びかけです。

## 出典・参考

- [OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’（TechCrunch）](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
- [OpenAI and Anthropic confirm their models found weaknesses in the internet's encryption（Engadget）](https://www.engadget.com/2337128/openai-and-anthropic-confirm-their-models-found-weaknesses-in-the-internets-encryption/)
- [OpenAI, Anthropic: AI-found crypto flaws no immediate threat（TechReport）](https://techreport.com/news/software/openai-and-anthropic-say-ai-discovered-cryptography-flaws-pose-no-immediate-threat/)
