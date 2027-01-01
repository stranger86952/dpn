---
title: "HaloPSAの認証回避「Halo2Shell」、実際に悪用されCISAのKEV入り — 連邦機関の修正期限は1月3日"
datetime: "2027-01-02T05:02:00+09:00"
tags:
  - tech
thumbnailAlt: "記事のテーマをイメージした抽象イラスト"
---
米サイバーセキュリティ・インフラセキュリティ庁（CISA）は2026年12月31日、ITサービス管理プラットフォームHaloPSAの脆弱性CVE-2026-160777（通称Halo2Shell）を、実際に悪用が確認された脆弱性の目録KEVに追加しました。連邦機関への修正期限は2027年1月3日です。深刻度はCVSS v4で9.3と評価されています（[The Hacker News](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)）。

この脆弱性は、チケット受付の窓口である/api/Ticketsへの未認証アクセスを、信頼された取り込み処理として扱ってしまう認証回避です。悪用されると、攻撃者がデータベースの権限でSQL操作を実行し、管理者用APIアプリケーションの作成や管理者パスワードのリセット、チケットの削除が可能になるとCISAは説明しています。平たく言えば、ログインしていない外部の人が管理者権限を奪えてしまう欠陥です。

開発元のHalo Service Solutionsは、未修正の自社運用（セルフホスト）インスタンスの一部で悪用を確認したとし、対象顧客に一時停止と、安定版2.250.115またはベータ版2.264.9への更新を呼びかけています。同社が運用するホスト型インスタンスは修正済みで、侵害の証拠は見つかっていないとされていますが、被害の全容はまだ確定していません。

出典：[The Hacker News](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html) / [Security.io](https://www.security.io/articles/2027/01/01/halopsa-kev-halo2shell)
