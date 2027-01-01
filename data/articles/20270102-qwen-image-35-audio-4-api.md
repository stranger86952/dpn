---
title: "Alibaba、画像モデルQwen-Image-3.5と音声モデル群Qwen-Audio-4をAPIで提供開始 — 重みの公開はなし"
datetime: "2027-01-02T05:02:00+09:00"
tags:
  - tech
thumbnailAlt: "記事のテーマをイメージした抽象イラスト"
---
AlibabaのQwenチームは2026年12月30日、画像生成・編集モデル「Qwen-Image-3.5」と、音声モデル群「Qwen-Audio-4」を発表し、いずれもAPI経由で提供を始めました。Qwen-Image-3.5は文章からの生成と画像の編集を1モデルで担い、参照画像を最大10枚まで受け付け、透明背景のPNG出力にも対応するとされています（[LogicFoundry](https://logicfoundry.app/2026/12/31/alibaba-opens-qwen-apis-for-full-duplex-voice-and-image-editing-with-transparent-png-output/)）。

Qwen-Audio-4は3モデル構成です。Liveは聞きながら話せる全二重の音声対話、TTSは138言語・24方言に対応する音声合成、ASRは153言語の音声認識で、複数話者の区別にも対応すると説明されています。価格は国際APIでQwen-Image-3.5が入力画像1枚0.008ドル、1K出力1枚0.012ドルなど、Liveは1分0.18人民元からと報じられています。

注意点として、どちらのモデル群も重みは公開されておらず、自分のサーバーで動かすことはできません。また「100回以上の編集でも触れていない部分が変わらない」といった性能の主張はAlibaba側の説明によるもので、独立した検証は限られています。音声APIは地域によって提供状況が異なるという報道もあり、利用前に提供地域の確認が必要です。

出典：[LogicFoundry](https://logicfoundry.app/2026/12/31/alibaba-opens-qwen-apis-for-full-duplex-voice-and-image-editing-with-transparent-png-output/) / [AI Seeker](https://aiseeker.dev/en/models/qwen-image-3-5-qwen-audio-4-zhenwu/)
