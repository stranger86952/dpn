---
title: "Citrixの端末管理クラウドが侵害 — 全顧客に資格情報ローテーションを要請"
datetime: "2026-12-30T05:04:00+09:00"
tags:
  - tech
thumbnailAlt: "端末管理と鍵束をイメージした抽象イラスト"
---
Citrixは、12月24日にEndpoint Management（CEM）クラウド本番環境へ不正アクセスがあり、顧客データがコピーされたと公表しました。入口はApache Axisの脆弱性CVE-2026-90436で、サービス資格情報、顧客データベース、バックアップへ到達されたとされます（[BleepingComputer](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/)）。

露出した可能性のある情報には、氏名、メールアドレス、携帯番号、位置履歴を含む端末情報、資格情報、トークン、証明書、鍵が含まれます。Citrixは環境を新規サーバーで再構築し、自社管理の秘密情報をローテーションしましたが、全CEMクラウド顧客にもAPIキー／トークン、証明書、AD／Entra ID資格情報、Wi-Fi／VPNパスワード等の交換を求めています。影響顧客数は未公表です。

端末管理基盤は企業ネットワークへの鍵を大量に保持するため、二次侵入の起点になりうる重大侵害です。

出典：[BleepingComputer](https://www.bleepingcomputer.com/news/security/citrix-urges-customers-to-rotate-api-keys-access-tokens-after-cloud-breach/)
