---
title: "Ansible Galaxy侵害の詳細判明 — GitHub OAuthトークン等が標的に、停止続く"
datetime: "2026-12-30T05:04:00+09:00"
tags:
  - tech
thumbnailAlt: "ソフトウェアレジストリと鍵をイメージした抽象イラスト"
---
Ansibleの公開レジストリGalaxyは12月7日に侵害され、26日に発見・報告されてオフラインになりました。29日時点でも停止中と報じられています。攻撃者は14件のcollectionをアップロードし、インポートワーカーが実行する`ansible-doc`経由でPythonコードを本番環境で実行させ、エラー出力経由で結果を読み取ったとされます（[The Hacker News](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html)）。

Lava Securityの29日公表によれば、AWSアクセスキー、本番DBパスワード、Django秘密鍵、Redisパスワード、GitHub OAuthアプリのクライアントシークレット、Galaxy APIトークン31件（うち管理者12件）、ユーザーのGitHub OAuthトークン62件、管理者パスワードハッシュ4件が露出したとされます（[Corgea](https://corgea.com/research/ansible-galaxy-registry-breach-zero-day-december-2026)）。

一方、12月7〜26日に公開された1,026バージョン（318 collection）の調査では、悪意ある改変は見つかっていません。ただし全利用者への配布物が無事だったことの証明ではありません。

ソフトウェア供給網の要であるレジストリ自体の侵害で、GitHub連携した利用者には資格情報のローテーションが求められます。

出典：[The Hacker News](https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html)
