---
title: "「境界機器の週」— F5にCVSS 9.8の未認証RCE、Citrixに14件、Palo Altoは悪用試行を確認"
datetime: "2026-12-12T05:04:41+09:00"
tags:
  - tech
thumbnailAlt: "ネットワーク境界のファイアウォール機器と警告のイラスト"
---

インターネットと社内ネットワークの境界に置かれる認証・リモートアクセス機器で、深刻な脆弱性の公表が相次いでいる。

最も深刻なのはF5のBIG-IP APMだ。CVE-2026-145717はCVSS 9.8で、APM有効化とVDIプロファイル設定時に、未認証の遠隔攻撃者が任意コードを実行できる。F5は実攻撃での悪用を確認して侵害指標を公開し、CISAは12月9日に既知の悪用脆弱性カタログへ追加、連邦機関の対応期限を12月12日に設定した。通常より大幅に短い期限である（[CISA](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog)、[The Hacker News](https://thehackernews.com/2026/12/f5-warns-of-two-actively-exploited.html)）。

Citrix NetScalerでは12月10日、ADC、Gateway、SVMとConsoleを合わせて14件の脆弱性が修正された。うち6件がCriticalで最大CVSS 9.4。未認証でリモートコード実行の可能性があるものも含まれ、回避策はなくアップグレードのみが対策だ。11月にも28件の修正があり、2か月連続の大規模パッチとなった（[Beazley Security Labs](https://labs.beazley.security/advisories/BSL-A1262)）。

Palo Alto NetworksのPAN-OSでは、SAML署名検証の欠陥（CVE-2026-0342、CVSS 8.3）が12月9日に公表された。細工したSAML応答によりサービス妨害や内部サービスへの不正リクエストを誘発でき、未パッチ機器への悪用試行をベンダーが確認している。一部ブランチのホットフィックスは12月16日予定で、それまではSAML以外の認証方式への切替が推奨されている（[The Hacker News](https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html)）。

境界機器は攻撃者にとって「入口」そのものであり、認証基盤の欠陥は内部ネットワーク全体への侵入に直結する。該当機器を使っている組織は、パッチ適用を最優先にすべき週だ。
