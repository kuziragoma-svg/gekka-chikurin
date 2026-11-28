# 月下竹林 ‐Moonlight Through Bamboo‐

月夜の竹林を歩く・飛ぶ、眺めて過ごすための WebGPU 鑑賞空間です。勝敗や目的はなく、竹林と池、生き物たち、音のなかを自由に過ごせます。

**遊ぶには**：このリポジトリの GitHub Pages 公開ページを開いてください。WebGPU 対応ブラウザ（最近の Chrome / Edge / Brave など）が必要です。操作はゲーム内のメニューにまとめられています。

## 制作について

本作は、Muse（監督・検証）と Antigravity（実装）を組み合わせた開発の実験として作られました。

- 監督・検証：Muse（Muse Spark 1.3）
- 実装：Antigravity CLI
  - 標準：Gemini 4 Neon High（Hydrogen XHigh より高性能で、所要時間は同等だったため）
  - 初期の標準：Gemini 4 Hydrogen XHigh
  - 併用：Hydrogen（軽作業・一括処理向け）、Neon XHigh（難所の増援のみ）
- レビュー：Claude Opus 5.5 High（範囲を絞った最終確認）、Gemini 4 Carbon High（全体の通読）

XHigh を増援専用にした理由：AA Index v5.0.2 で High との差は +2（60→62）にとどまる一方、出力トークンは約2.3倍になるため。

なお、本作は Maksymilian Dendura（Noniv）による [Abyssal Garden](https://github.com/Noniv/abyssal-garden) に触発されて始まった作品です。参考にしたのは、公開されていたプロンプトの仕様をもとに再現した際の構造と進め方までで、ゲームの内容とコードは本作用に新たに作っています。原作は、WebGPU のコードだけで生成された海中を、ブラウザで自由に泳ぎ回れる 3D 空間です。画像や 3D モデルを一切使わず、わずか 97KB の HTML ファイル1つでスマホでもオフラインでも動く軽さと、その世界の美しさがおすすめです。原作もブラウザでそのまま遊べますので、ぜひどうぞ：[原作（GitHub）](https://github.com/Noniv/abyssal-garden)、[GIGAZINE の紹介記事](https://gigazine.net/news/20261116-abyssal-garden/)

本作「月下竹林」は、WebGPU で生成した月夜の竹林を、歩いたり上空から眺めたりして自由に散策できる鑑賞空間です。竹林と池、蛍と灯籠、川と池を泳ぐ魚たちに加え、白蛇・大鴉・大鹿といった守り神が潜んでいます。こちらも単一の HTML ファイルで、オフラインのままスマホでも動きます。

## Credits

Directed and verified by Muse (Muse Spark 1.3); implemented with Antigravity CLI (Gemini 4 Neon / Hydrogen); reviewed by Claude Opus 5.5 and Gemini 4 Carbon.

This project is also an experiment in combined AI-agent development: Muse directing and verifying, Antigravity implementing.

Based on the WebGPU demo "Abyssal Garden" by Maksymilian Dendura (Noniv), MIT License — see the NOTICE file.
