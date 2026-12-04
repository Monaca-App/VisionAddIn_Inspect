<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_Inspect - 部品有無・外観差分検査アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Planned%20(Phase%201)-yellow.svg)]()

## 📖 概要

**VisionAddIn_Inspect** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **部品有無・極性判定および良品マスター差分検査アドオン（`VisionAnalysis.Inspect.dll`）** です。

コネクタ嵌合状態・実装部品の有無・逆挿し極性・印字欠け・異物混入といった外観目視検査項目を、`OpenCvSharp4` に基づくテンプレートマッチングおよび輝度正規化差分比較で自動合否判定し、スコアと NG 箇所ハイライト付きエビデンス画像を標準 `.xlsx` 成績書へ自動記録します。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは現在設計・開発中（Phase 1 / MVP 予定）の公開予定製品です。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作する選択購入型アドオン（対応ライセンスファイル：`VisionAddIn_Inspect.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作予定）として提供されます。詳細マニュアルは **[Inspect 取扱説明書](./Manual/Inspect/Inspect取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## ✨ 主な機能・特徴

1. **テンプレートマッチングによる部品有無・極性・嵌合判定（`Vis_CheckPresence`）**
   * 良品テンプレート画像との正規化相互相関（`TM_CCOEFF_NORMED`）スコア（0.0〜1.0）およびエッジ密度を算出し、しきい値以上で `OK`、未満で `NG` を返却します。
2. **良品マスター差分比較による欠損・異物・位置ズレ検出（`Vis_DiffCheck`）**
   * マスター画像と現在フレームの輝度正規化差分を算出し、変化画素面積比が許容値を超えた場合に `NG` として自動検出します。
3. **x86 / x64 両対応 `OpenCvSharp4` をアドオン内へ完全隔離同梱**
   * Excel 32bit / 64bit の双方で動作するネイティブランタイムを本アドオン内へ完結同梱し、他アドインへの依存影響を与えません。

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_CheckPresence`** | `P1`: ROI 名<br>`P2`: テンプレート画像パス<br>`P3`: 一致しきい値（0.0〜1.0、既定 `0.80`） | `OK:0.94` ／ `NG:0.41` | 部品有無・極性・コネクタ嵌合・印字有無の自動判定 |
| **`Vis_DiffCheck`** | `P1`: ROI 名<br>`P2`: 良品マスター画像パス<br>`P3`: 許容差分率%（既定 `3.0`） | `OK:0.8%` ／ `NG:12.4%` | 良品マスターとの差分比較による欠損・異物・傷検出 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **同梱エンジン** | `OpenCvSharp4`（x86 / x64 同梱・別途インストール不要） |
| **対応ライセンス** | `VisionAddIn_Inspect.License`（未配置時は 10 分間試用モード予定） |

---

## 🔗 VisionAddIn 機能別アドオン・ラインナップ

| フェーズ | アドオン名 | 提供コマンド | ページ |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **`VisionAddIn_Barcode`** | `Vis_ReadBarcode`（QR / 1D・2D 読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Barcode) |
| **Phase 1** | **`VisionAddIn_Color`** | `Vis_CheckColor`（LED 点灯色・点滅判定） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Color) |
| **Phase 1** | **`VisionAddIn_Inspect`** *(本ページ)* | `Vis_CheckPresence` / `Vis_DiffCheck`（部品有無・差分） | 本ページ |
| **Phase 2** | **`VisionAddIn_7Seg`** | `Vis_Read7Seg`（7 セグ数値読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_7Seg) |
| **Phase 2** | **`VisionAddIn_Ocr`** | `Vis_Ocr`（液晶・銘板 OCR） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Ocr) |
| **Phase 2** | **`VisionAddIn_Measure`** | `Vis_MeasureDim`（寸法・角度計測） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Measure) |
| **Phase 3** | **`VisionAddIn_AI`** | `Vis_OnnxInfer`（ONNX 外観 AI 推論） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_AI) |

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
