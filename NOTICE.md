# NOTICE

本リポジトリと配布物（`.nvda-addon`）は、NVDA日本語チームおよびNV Accessの公式リリースではない、非公式・派生ビルドです。原作者・原プロジェクトの推奨を示すものではありません。無保証です。

## 本ビルドの変更点

- 公式のJTalkアドオン `nvdajp-jtalk-2026.3.1jp` を土台に、Takumi 4種（V5〜V8）とMei感情音声4種（V9〜V12）を追加しました。
- 全12声の音量を測定し、声ごとの音量ゲインを調整してノーマライズしました（目標-20.0 LUFS、真ピーク天井-2.0 dBTP）。
- 音声モデル（`.htsvoice`）自体は変更していません。調整はドライバー側の声ごとのゲイン設定によるものです。

## 構成要素とライセンス

### GPL v2 が適用される部分

- NVDA日本語版およびJTalkアドオンのドライバー（土台部分）と、本リポジトリ収録の改変ドライバー `source/jtalkDriver.py`、`source/jtalkCore.py`。
- ライセンス：GNU General Public License version 2（GPL v2）。本文は [LICENSE](LICENSE) をご覧ください。
- GPL v2 の適用は上記のソフトウェア部分に限ります。下記の音声モデルやクレジット文書等には、それぞれのライセンスが適用されます。

### Open JTalk / HTS Engine

- Open JTalk および hts_engine API：Copyright (c) 2008-2010 / 2001-2010 Nagoya Institute of Technology, Department of Computer Science（hts_engine APIは2001-2008 Tokyo Institute of Technologyを含む）。
- ライセンス：Modified BSD License。配布物内の `COPYING-libopenjtalk.txt`、`COPYING-HTS_engine_API.txt` をご覧ください。

### MeCab

- 配布物内の `COPYING-libmecab.txt`、`AUTHORS-libmecab.txt`、`BSD-libmecab.txt`、`GPL-libmecab.txt`、`LGPL-libmecab.txt` をご覧ください。

### 音声モデル

いずれも音量ゲイン調整の対象ですが、モデル自体は未変更です。

- V1 m001（NIT ATR503 M001）：Copyright (c) 2003-2012 Nagoya Institute of Technology, Department of Computer Science および 2003-2008 Tokyo Institute of Technology, Interdisciplinary Graduate School of Science and Engineering。Creative Commons Attribution 3.0（CC BY 3.0）。配布物内 `m001/COPYING` 参照。
- V2 mei（通常）：Copyright (c) 2009-2015 Nagoya Institute of Technology, Department of Computer Science。CC BY 3.0。配布物内 `mei/COPYRIGHT.txt` 参照。
- V3 lite：Copyright (c) 2003-2010 Nagoya Institute of Technology, Department of Computer Science および 2003-2008 Tokyo Institute of Technology, Interdisciplinary Graduate School of Science and Engineering。CC BY 3.0。配布物内 `lite/COPYING` 参照。
- V4 tohoku-f01：Copyright (c) 2015 Intelligent Communication Network (Ito-Nose) Laboratory, Tohoku University。Creative Commons Attribution 4.0（CC BY 4.0）。配布物内 `tohokuf01/COPYRIGHT.txt` 参照。
- V5〜V8 Takumi：Copyright (c) 2017-2018 Nagoya Institute of Technology, Department of Computer Science。CC BY 3.0。配布物内 `takumi/COPYRIGHT.txt`、`CREDIT-takumi.txt` 参照。
- V9〜V12 Mei感情音声：Copyright (c) 2009-2018 Nagoya Institute of Technology, Department of Computer Science。CC BY 3.0。配布物内 `mei_emotions/COPYRIGHT.txt`、`CREDIT-mei-emotions.txt` 参照。

## 帰属表示について

上記の著作権表示とライセンス表示は、配布物内の各ファイルの表記に基づきます。本ビルドは各原作者の推奨を示すものではありません。
