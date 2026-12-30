---
title: "CISA、悪用確認済み脆弱性8件をKEVに追加 — VMware・Trellix・PaperCut、期限は1月2日"
datetime: "2026-12-31T05:10:00+09:00"
tags:
  - tech
thumbnailAlt: "記事のテーマをイメージした抽象イラスト"
---
米サイバーセキュリティ・インフラセキュリティ庁（CISA）は12月30日、実際に攻撃に使われていることが確認された脆弱性8件を、既知の悪用済み脆弱性（KEV）カタログに追加しました。対象はBroadcomのVMware vCenter、Trellix HX Console、PaperCut NG/MFです（[Neon on Security](https://neononsecurity.com/article/cisa-adds-eight-kev-vmware-vcenter-trellix-hx-papercut)、[The Bootline](https://thebootline.com/news/cisa-eight-exploited-flaws-trellix-vcenter-papercut/)）。

8件中6件は、米連邦機関に対して2027年1月2日までの修正が義務付けられました。Trellix HX Consoleの3件は認証回避やSSRFで、つなげて使うことで未認証の攻撃者がファイルアップロードやコマンド実行に至る可能性があります。PaperCutには未認証で有効な認証トークンを得られる弱い認証の問題が含まれます。KEV入りは「攻撃に使われている証拠がある」という意味なので、該当製品を使う組織は、パッチ適用だけでなく、すでに侵害されていないかの確認も必要です。

出典：[Neon on Security](https://neononsecurity.com/article/cisa-adds-eight-kev-vmware-vcenter-trellix-hx-papercut) / [The Bootline](https://thebootline.com/news/cisa-eight-exploited-flaws-trellix-vcenter-papercut/)
