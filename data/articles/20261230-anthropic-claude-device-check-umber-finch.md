---
title: "Anthropic、Claudeの未告知デバイスチェックを認め停止 — 収集データは削除へ"
datetime: "2026-12-30T05:04:00+09:00"
tags:
  - tech
thumbnailAlt: "パソコンと虫眼鏡をイメージした抽象イラスト"
---
Claude Desktopでは12月15〜27日、未告知の不正防止テスト「Umber Finch」が実行され、Free／Pro／Max／Ultraアカウントの10%未満が対象になっていたことが分かりました。Team／Enterpriseは対象外とされます（[MacRumors](https://www.macrumors.com/2026/12/29/anthropic-removes-claude-spyware/)）。

収集項目には、ハッシュ化されたマシンID、ハードウェア・シリアル番号、TPM公開鍵、CPU／GPU、ディスク暗号化状態、ウイルス対策状態、VPN／プロキシ使用などが含まれました。Anthropicは、会話・文書・入力内容は読んでいないとし、テスト停止、コード削除、収集データ削除を表明しました。一方で、コードがテストに必要な範囲より広かったことも認めています。

iOS／Android版にも類似コードがあり、無効化済みで今後の更新で削除予定とされます。安定版Desktopでは20.3155.2以降でコードが除去されました。

主要AI企業の製品が告知なしに広範な端末情報を収集していた問題で、プライバシーと信頼に関わります。利用者はバージョンを確認しておくとよいでしょう。

出典：[MacRumors](https://www.macrumors.com/2026/12/29/anthropic-removes-claude-spyware/)
