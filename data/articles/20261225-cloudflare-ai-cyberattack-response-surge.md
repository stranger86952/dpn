---
title: "Cloudflare、AI攻撃への対応要請が12月に3,000％増と報告——狙われるのは非本番環境"
datetime: "2026-12-25T08:07:29+09:00"
tags:
  - tech
thumbnailAlt: "AIエージェントによるサイバー攻撃と防御をイメージした抽象イラスト"
---
Cloudflareは12月22日の公式ブログで、同社のREACT Incident Response Unitへのインシデント対応要請が12月1日以降3,000％増加したと報告しました。複数の脅威アクターが自律的AI攻撃フレームワークを使い、国家主体も政府標的への侵入に使っていると観測したといいます（[Cloudflare公式ブログ](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks)、[TechCrunch](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/)）。

攻撃の重点は本番環境そのものより、ステージング・開発・テスト・QAなど非本番環境です。監視・パッチ・アクセス制御が弱い一方、本番コード・認証情報・複製データを含む場合があるためです。匿名化された実例では、正面の防御は破られなかったものの連番のプレビューURLが列挙され、4,200件超の圧縮テストレポート（約200MB）と内部SDK文書が取得されました。読み取り専用トークン1つで約10時間に28GB超が持ち出された事例も挙げられています。

AIエージェントがHTTPエラーやデバッグ情報を次の攻撃手順として利用し、数秒〜数分で経路やペイロードを修正する様子も観測されたとされ、攻撃手法はSQLインジェクション中心から、ビジネスロジックの欠陥、CSRF、トークン検証不備、MFA回避へ移りつつあると主張しています。

注意点として、3,000％という数字は絶対件数や比較基準の分母が示されておらず、「世界全体で攻撃が30倍になった」とは言えません。ベンダー自身の観測・自己申告であり、記事末尾では自社製品の紹介も行われています。それでも「本番は守れているのに、プレビュー環境や忘れられたAPIから入られる」という教訓は具体的です。

出典：[Cloudflare公式ブログ](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks)、[TechCrunch](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/)
