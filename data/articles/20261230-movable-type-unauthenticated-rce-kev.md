---
title: "Movable Typeの未認証コード実行脆弱性、悪用確認でCISA KEV入り — 修正版へ更新を"
datetime: "2026-12-30T05:04:00+09:00"
tags:
  - tech
thumbnailAlt: "ブログシステムと警告をイメージした抽象イラスト"
---
Six ApartのMovable TypeにあるCVE-2026-139968は、Listing Frameworkのコードインジェクションで、未認証の遠隔攻撃者が任意のPerlコードを実行できる脆弱性です。CVSS 3.0で9.8、CVSS 4.0で9.3と評価されています（[Linux Updates](https://linuxupdates.org/article/movable-type-rce-exploited-cve-2026-139968-update-9-3-3)）。

Six Apartは12月24日に本脆弱性を悪用する攻撃を観測したと更新し、CISAは28日にKnown Exploited Vulnerabilitiesカタログへ追加しました。連邦機関の対応期限は31日です。修正版は22日公開の9.3.3／9.0.13／8.8.9（Premiumは9.3.3／9.0.13／2.21）で、影響は5.1以降、サポート終了版も含むとされます。Cloud Editionは22日に修正済みで利用者対応は不要です（[TSN](https://tsnmedia.org/cisa-kev-movable-type-flaws/)）。

日本でも長く使われるCMSで、実際に悪用中の未認証RCEです。自己ホストしている場合は、まずバージョン確認と更新が急務です。

出典：[Linux Updates](https://linuxupdates.org/article/movable-type-rce-exploited-cve-2026-139968-update-9-3-3)
