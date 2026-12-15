# nvdajp-jtalk-takumi

> **非公式・派生ビルドです。** 本リポジトリと配布物は、NVDA日本語チームおよびNV Accessの公式リリースではありません。公式のJTalkアドオンを土台に、個人が声の追加と音量調整を行ったものです。manifest名は公式と同じ `nvdajp_jtalk` のため、インストールすると公式アドオンを置き換える形になります。公式版へ戻す場合は、公式のJTalkアドオンを再インストールしてください（同一ID上書き後に完全に戻るかは実機未確認です）。manifestのauthor・summary・urlは土台の公式表記のままです。

NVDA日本語版のJTalkアドオンに、フリーの男性音声「Takumi」（4種）と既存音声「Mei」の感情音声（4種）の計8音声を追加したカスタムビルドです。

## English summary

Unofficial derivative build of the NVDA Japanese JTalk add-on. It adds four Takumi voices and four Mei emotion voices to the official four voices (12 voices in total), and normalizes the loudness of all 12 voices based on measurements (target -20.0 LUFS, true-peak ceiling -2.0 dBTP). This is not an official release of the NVDA Japanese team or NV Access. The manifest name is the same as the official add-on (`nvdajp_jtalk`), so installing it replaces the official add-on. In the normalized build, the four Takumi voices (V5-V8) have been verified on the developer's real device (2026-12-15, no audio abnormality); the other voices (V1-V4 and the Mei emotion voices V9-V12) have not yet been verified on a real device in this build. Feedback is welcome via GitHub Issues.

公式の `nvdajp-jtalk-2026.3.1jp` アドオンを土台に、音声を8つ追加しました。2026-12-15の更新で、全12声の音量を測定して揃えるノーマライズを行いました（既存の声V1〜V4の音量も調整しています。デフォルトの声はV4のままです（V4の音量自体は少し小さくなります））。

## 追加される声

| ID | 声 | 内容 |
|----|----|------|
| V5 | takumi | Takumi（通常） |
| V6 | takumi_happy | Takumi（嬉しい） |
| V7 | takumi_angry | Takumi（怒った） |
| V8 | takumi_sad | Takumi（悲しい） |
| V9 | mei_happy | Mei（嬉しい） |
| V10 | mei_angry | Mei（怒った） |
| V11 | mei_sad | Mei（悲しい） |
| V12 | mei_bashful | Mei（照れ） |

既存の声（V1: m001、V2: mei、V3: lite、V4: tohoku-f01）もそのまま残ります。デフォルトはV4（tohoku-f01）のままです。

## 対応環境と検証状況

- 対象はNVDA日本語版（Windows）です。土台は公式の `nvdajp-jtalk-2026.3.1jp` アドオンです。
- 2026-12-15のノーマライズ版は、Takumi全4種（V5〜V8）について開発者の実機で確認済みです（2026-12-15確認、音の異常なし）。既存声V1〜V4とMei感情音声V9〜V12は、この版では実機未確認です（ゲインが効くか、声切替で音量が残留しないか、聴感バランス）。試用は自己責任でお願いします。
- 公式アドオンを置き換える形になるため、試す前に公式版の入手先を確認しておくことをおすすめします。

## ダウンロードとインストール

1. GitHub Releases から `nvdajp-jtalk-2026.3.1jp.1-takumi-mei-normalized.nvda-addon` をダウンロードします。

https://github.com/kzsanpei-a11y/nvdajp-jtalk-takumi/releases/tag/v2026.3.1jp.1

版表記 `2026.3.1jp.1` は、土台の公式版 `2026.3.1jp` と区別するための本カスタムビルド独自の表記で、公式版の版体系とは異なります。

2. NVDAのアドオンストア、または「ツール」→「アドオンをインストール」から、そのファイルを開いてインストールします。
3. NVDAの設定で音声合成エンジンにJTalkを選び、声の一覧から takumi 系の声を選びます。

## 動作確認の状況

- takumi 全4種（V5〜V8）と mei の感情4種（V9〜V12）は、ノーマライズ前の初回版で、作者の実機環境（NVDA日本語版ポータブル版）で動作を確認しています（2026-11-16）。動作は軽快です。
- 2026-12-15のノーマライズ版は、同一文を全12声で合成してラウドネスを測定し、声ごとの音量を調整したものです。追加声は従来より約6.5〜11.1 LU大きくなり、V1は約1.5 LU大きくなります。V2・V3・V4は1.2〜2.7 LU小さくなります（V2・V3は従来版で起きていたクリッピングの解消のためです）。このノーマライズ版については、Takumi全4種（V5〜V8）を開発者の実機で確認済みです（2026-12-15確認、音の異常なし）。既存声V1〜V4とMei感情音声V9〜V12の実機確認（ゲインが効くか、声切替で音量が残留しないか、聴感バランス）はこれからです。声を切り替えた際、音量バランスがおかしくなる場合は報告をお願いします。
- 英語音声SLTも実験的に組み込んで試しましたが、実機では超高速の喋りと「バリバリ」という雑音になるだけで音声として成立しなかったため、公開版には含めていません。英語のラベルで学習された音声を日本語のラベルで駆動することの限界とみられます。

## フィードバック

不具合や音量バランスの感想は [GitHub Issues](https://github.com/kzsanpei-a11y/nvdajp-jtalk-takumi/issues) へお願いします。報告の際は次の情報を添えていただけると助かります。

- NVDAの版（日本語版の版数）
- Windowsの版
- 声のID（V1〜V12）と声名
- 再現手順
- 音量の異常（大きすぎる／小さすぎる／声切替で残留する等）の有無

## ライセンスとクレジット

- このアドオンの土台であるNVDA日本語版およびJTalkアドオンは、GNU General Public License version 2（GPL v2）のもとで配布されているソフトウェアです。本リポジトリには、改変したドライバー（`source/jtalkDriver.py`、`source/jtalkCore.py`）を収録しています。GPL v2の本文は [LICENSE](LICENSE) に、構成要素ごとの適用範囲は [NOTICE.md](NOTICE.md) に示しています。
- 追加した音声「Takumi」と「Mei」は、名古屋工業大学（MMDAgentプロジェクトチーム）の著作物で、Creative Commons 表示 3.0（CC BY 3.0）で提供されています。クレジット表記はアドオン内および `source/` フォルダに収録しています。
- 各音声ファイルは、MMDAgent公式配布物（MMDAgent_Example-1.8）から取得しました。
- 既存音声（m001、mei、lite、tohoku-f01）を含む全構成要素のクレジットは [NOTICE.md](NOTICE.md) をご覧ください。

## 変更点

詳しくは [CHANGES.md](CHANGES.md) と [RELEASE_NOTES.md](RELEASE_NOTES.md) をご覧ください。

## 作者

星野和寿 (Kazuhisa Hoshino / kzsanpei-a11y)／つどいグループ
