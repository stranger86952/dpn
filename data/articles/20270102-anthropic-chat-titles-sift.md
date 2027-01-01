---
title: "Anthropic、Claudeのチャット題名を不正検知業者Siftへ誤送信していたと公表 — 2024年6月から約2年半、全プラン対象"
datetime: "2027-01-02T05:02:00+09:00"
tags:
  - tech
thumbnailAlt: "記事のテーマをイメージした抽象イラスト"
---
Anthropicは2027年1月1日、Claudeのチャット・プロジェクト・アーティファクトの題名を、不正アカウント検知を委託する業者Siftへ意図せず送っていたと公表しました。Web版とデスクトップ版の全プランが対象で、期間は2024年6月から2026年12月までです。題名は通常Claudeが要約して作りますが、入力文をそのまま引用する場合もあり、利用者が編集した題名も含まれます（[Cybersecurity News](https://cybersecuritynews.com/claude-shared-private-chat-titles/)）。

送られていたのは題名だけではありません。入力文が埋め込まれたリンクから開いた場合など、ページアドレスにプロンプトの一部が含まれていた可能性があり、モバイルアプリでは位置情報へのアクセスを許可していた利用者について、2025年9月から2026年7月に出た版で位置情報が収集された場合もあるとされています。一方、会話の全文やAPIの送受信は含まれていないとAnthropicは説明しています。

Anthropicによれば、Siftは題名データをモデル訓練に使っていないと保証し、削除作業を進めていますが、削除完了や影響を受けた利用者数は公表されていません。利用者にはモバイルアプリをバージョン1.260709以降へ更新し、開いているタブの再読み込みとデスクトップ版の再起動が案内されています。本記事はAnthropicの公表内容を伝える二次報道に基づくもので、調査は継続中とされています。

出典：[Cybersecurity News](https://cybersecuritynews.com/claude-shared-private-chat-titles/) / [Tested Intelligence](https://testedintelligence.com/anthropic-confirms-claude-titles-sift/)
