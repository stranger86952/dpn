---
title: "Debianのanacronパッケージに1年間潜んでいたバックドアが公表——特定の4KBファイルをrootで実行、修正版は配布済み"
datetime: "2026-12-26T05:05:00+09:00"
tags:
  - tech
thumbnailAlt: "時計と鍵穴、隠れたコードをイメージしたイラスト"
---
Linuxのスケジューラ「anacron」のDebianパッケージに、特定のSHA-256ハッシュに一致する4KBのプログラムをroot権限で実行できるバックドアが仕込まれていたことが、12月24日にGoogle Securityによって公表されました。CVE-2026-159651、CVSS 7.0（High）と評価されています（[Ostorlabの解説](https://blog.ostorlab.co/anacron-backdoor-root-payload.html)）。

anacronは、常時電源が入っていないマシンでも、実行し損ねた定期ジョブを後から実行するための道具です。攻撃にはローカルアクセス（マシン上でファイルを作れること）が必要で、単独でリモート侵入を許すものではありません。ただし、条件を満たすファイルを用意できれば管理者権限で実行できてしまう点が問題です。

## どう仕込まれたか

悪意のあるコードは上流のanacron 2.3本体ではなく、Debian側のパッチに入っていました。2025年11月に「ジョブスクリプトが変更されたことを検知したい」という要望（Debian bug #1120956）が出され、同じ投稿者がハッシュ照合機能を追加する大きなコミットを提出。その中にバックドアが隠され、2025年12月18日にanacron 2.3-46としてDebian unstableに入りました。約1年間気づかれず、Ubuntu 26.10（2.3-50ubuntu1）にも取り込まれました。

## 影響範囲と対処

- 影響あり：Debian unstable/testingの2.3-46〜2.3-53、Ubuntu 26.10の2.3-50ubuntu1。
- 影響なし：Debian 13（trixie、2.3-43）と12（bookworm、2.3-36）、Ubuntu 26.04 LTS以前。いずれもバックドア導入前の版です。
- 修正版：Debianは2.3-53.1（12月24日にセキュリティチームが当該機能ごと差し戻し、25日にtestingへ到達）、Ubuntu 26.10は2.3-50ubuntu1.1（USN-9926-1、12月25日）。

該当する環境では、通常のアップデートで修正版へ上げることが対処になります。著名なxz Utilsのバックドア事件（2024年）と同様、「便利な機能追加の大きなパッチ」に悪意が紛れ込む手口で、ディストリビューション側パッチのレビューの難しさを改めて示した事例です。

出典：[Ostorlab](https://blog.ostorlab.co/anacron-backdoor-root-payload.html)、[AW Dev Rethought](https://awdevrethought.com/learning/MTc5ODIwMjQzNzkwOA/)
