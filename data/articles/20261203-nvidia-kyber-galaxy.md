---
title: "NVIDIAとSpaceX、軌道上のAIデータセンター「Kyber Galaxy」を発表 — 宇宙で衛星データを処理する時代へ"
datetime: "2026-12-03T05:05:00+09:00"
tags:
  - tech
thumbnailAlt: "地球の上空を飛ぶ人工衛星とデータセンターを描いたイラスト"
---

NVIDIAは12月1日、ワシントンD.C.で開催中の「GTC Washington, D.C.」で、SpaceXと共同設計した宇宙向けAIインフラ「Kyber Galaxy（カイバー・ギャラクシー）」を発表しました。データセンター級の計算能力を人工衛星に載せ、軌道上でAIを動かす「軌道データセンター」の本格的な始動です。

## 地上の最強ラックを宇宙仕様に

Kyber Galaxyは、NVIDIAの最新AIプラットフォーム「Vera Rubin NVL72」を宇宙向けに作り直したものです。72基のRubin GPUと36基のVera CPUをNVLinkで1つのシステムとして接続し、地上版と同じ計算密度を保ちながら、サイズは約3分の1に圧縮されています。

宇宙では、地上のデータセンターとはまったく違う条件が求められます。Kyber Galaxyは放射線への耐性や、放射線による誤動作からの回復機能、ガスを出しにくい素材の採用、ケーブルを使わない設計など、宇宙空間での運用を前提とした作りになっています。

## 何のために宇宙で計算するのか

衛星が撮影する地球観測データは膨大で、すべてを地上に送って処理するのには限界があります。軌道上でデータを処理できれば、災害対応や気候モニタリング、地理空間データの分析を、データが生まれた場所のすぐそばで行えます。太陽光発電と宇宙空間への放熱（放射冷却）を利用できるのも、宇宙の利点です。

Kyber Galaxyは、SpaceXの太陽光発電衛星「Starmind」に搭載される予定で、2027年の打ち上げが報じられています。ただし、NVIDIA自身は打ち上げ時期を発表しておらず、2027年という時期は報道によるものです。

NVIDIAは今回、Kyber Galaxyを中核とする「NVIDIA Space Computing」というプラットフォーム全体も発表しました。軌道インフラと、CUDAベースの開発ツールやAIモデルを組み合わせ、他の宇宙企業もNVIDIAの技術をもとに宇宙向けシステムを作れる「リファレンスアーキテクチャ（設計のひな型）」にすることが狙いです。

## 出典・参考

- [NVIDIA Launches Vera Rubin NVL72 Space Computing Platform in Partnership With SpaceX（NVIDIA / GlobeNewswire）](https://www.morningstar.com/news/globe-newswire/9887521/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)
- [NVIDIA shrinks 108-chip Vera Rubin system for SpaceX satellites（Interesting Engineering）](https://interestingengineering.com/ai-robotics/nvidia-spacex-kyber-galaxy-orbital-data-centers)
- [Nvidia Partners With SpaceX To Launch Datacenters Into Space（The Next Platform）](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880)

（サムネイル：生成イラスト）
