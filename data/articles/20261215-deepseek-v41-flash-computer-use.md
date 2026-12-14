---
title: "DeepSeek、PCを操作できる「V4.1-Flash-1214」を公開 — 価格据え置き、重みはMITライセンス"
datetime: "2026-12-15T05:03:06+09:00"
tags:
  - tech
thumbnailAlt: "AIがパソコンを操作するイメージ"
---
DeepSeekは14日、モデルの更新版「DeepSeek-V4.1-Flash-1214」をウェブ・アプリ・APIで公開した。API名 `deepseek-flash` の中身が置き換わり、呼び出し方法と価格は変わらない。重みはMITライセンスで公開されている（[AItamer](https://aitamer.news/posts/deepseek-v4-1-flash-1214-computer-use-open-weights/)、[AI with Rajesh](https://aiwithrahish.com/blog/deepseek-v4-1-flash-1214-computer-use.html)）。

目玉は「コンピュータ使用」だ。画面を読み取り、クリックやキー入力、スクロールを選び、長時間の作業を自律的に進める。DeepSeekのモデルでこの用途向けに訓練されたのは初めてで、旧版やV4-Proは推奨されていない。DeepSeek自身のハーネスのほかCodex、Claude Code、OpenCodeで動き、操作できるアプリはユーザーが1つずつ承認する。macOS 14以降とWindows 11に対応する。

性能数値はDeepSeek自身の公表で、PC操作のベンチマークOSWorld V2.1で83.3（前版74.9）、ターミナル作業のTerminal-Bench 4.1で61.1（前版39.2）とされる。ただしOSWorldの数値は82タスクの非公開サブセットでの測定で、独立した検証はまだない。訓練はNVIDIA製GPUとHuawei Ascend 950DTの両方で行われたと明記された点も注目される。
