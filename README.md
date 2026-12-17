<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_Inspect - 部品有無・外観差分検査アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

> [!TIP]
> **良品画像を 1 枚撮るだけ！「部品の付け忘れ・逆挿し・異物・キズ」を Excel で即座に自動検出！**  
> **VisionAddIn_Inspect** を使えば、「部品が正しく付いているか（テンプレートマッチング）」と「良品と比べて違いがないか（外観差分チェック）」の 2 大外観検査を、専用画像処理装置やプログラミングなしで Excel から自動実行できます。  
> 大量の AI 学習データは不要で、 **良品 1 枚があれば数分で自動検査を立ち上げられる** のが最大の強みです。

**VisionAddIn_Inspect** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **部品有無・極性判定および良品マスター差分検査アドオン（`VisionAnalysis.Inspect.dll`）** です。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_Inspect.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳しい手順・使い分け・チューニング方法は **[Inspect 取扱説明書](./Manual/Inspect/Inspect取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## 🌟 導入メリット（Before / After）

| 比較項目 | 導入前（目視による外観チェック） | 導入後（VisionAddIn_Inspect 導入） |
| :--- | :--- | :--- |
| **うっかり見落とし** | 疲労や慣れで「ネジ 1 本抜け」「コネクタ半挿し」を見逃す | 一致スコア（`0.94`）や差分率（`0.8%`）で毎回確実に機械判定 |
| **立ち上げスピード** | 専用検査機のプログラミングに数日〜数週間かかる | 良品画像を 1 枚保存して Excel に 1 行書くだけで数分で稼働 |
| **不良の見える化** | NG 発生時の状態が後から確認できない | 合否スコア＋撮像画像を Excel 成績書へ自動貼付して完全保全 |
| **環境構築の手軽さ** | OpenCV などの複雑なセットアップでつまずきやすい | `OpenCvSharp4` 動的連携＋純 C# 内蔵フォールバックで環境問わず動作 |

---

## 🏭 こんな現場・業務におすすめ（活用シーン）

| 現場・業務 | 推奨コマンド | 検出できる不良の例 |
| :--- | :--- | :--- |
| **電子基板・ハーネス組立検査** | `Vis_CheckPresence` | コネクタ未嵌合、ジャンパピン抜け、コンデンサ逆挿し |
| **ネジ締め・シール貼付確認** | `Vis_CheckPresence` | ネジ締め忘れ、ワッシャ欠品、銘板シールの貼り忘れ |
| **出荷前の外観汚れ・異物チェック** | `Vis_DiffCheck` | 筐体表面の汚れ・異物付着、保護フィルム剥がし忘れ、欠損 |
| **梱包・付属品の入れ忘れ防止** | `Vis_CheckPresence` / `Vis_DiffCheck` | 説明書・AC アダプタ・ケーブルの同梱漏れ |

---

## ✨ 主な機能・特徴

1. **テンプレートマッチングによる部品有無・極性・嵌合判定（`Vis_CheckPresence`）**
   * 良品テンプレート画像との正規化相互相関（NCC）スコア（`0.00〜1.00`）を算出し、しきい値（既定 `0.80`）以上で `OK`、未満で `NG` を返却します。多少の明るさ変化にも強い安定判定が可能です。
2. **良品マスター差分比較による欠損・異物・位置ズレ検出（`Vis_DiffCheck`）**
   * マスター画像と現在フレームの画素ごとの輝度差（既定 `25` 以上を変化画素）を算出し、変化画素面積比が許容値（既定 `3.0%`）を超えた場合に `NG` として自動検出します。
3. **`OpenCvSharp4` 動的解決 ＋ 純 C# 内蔵フォールバック（`AppearanceInspector`）**
   * `ExternalVisionSdkResolver` により配置済みの `OpenCvSharp4` を自動活用しつつ、外部 SDK 未配置環境でも内蔵の純 C# グレースケール NCC / 輝度差分エンジンへ自動フォールバックするため安心して導入できます。

---

## 🚀 最短 3 ステップ導入イメージ ＆ マクロ記述例

1. **良品ワークを 1 枚撮像してテンプレート／マスター画像（`.png`）を保存する**
2. **検査したい部品・領域に ROI を登録する**
3. **Excel シートから `Vis_CheckPresence` / `Vis_DiffCheck` を実行するだけ！**

```csv
,SEQUENCE, 010, Cam_Open, "FILE:.\TestImages"
,SEQUENCE, 020, Cam_SetROI, "ROI_CONN", "0.20,0.30,0.25,0.25"
,SEQUENCE, 025, Cam_SetROI, "ROI_AREA", "0.10,0.10,0.80,0.80"
,SEQUENCE, 030, Cam_Capture
,SEQUENCE, 040, Vis_CheckPresence, "ROI_CONN", ".\master_conn.png", "0.80"
,SEQUENCE, 045, Vis_DiffCheck, "ROI_AREA", ".\master_good.png", "3.0"
,SEQUENCE, 050, Cam_PasteToCell, "B12", "320,240"
,SEQUENCE, 060, Cam_Close
```

* **`Vis_CheckPresence` の出力例**: `OK:0.94`（良品一致） ／ `NG:0.41`（部品欠品・ズレ）
* **`Vis_DiffCheck` の出力例**: `OK:0.8%`（異常なし） ／ `NG:12.4%`（異物・欠損検出）

---

## 🔌 提供コマンド仕様

| コマンド名（別名） | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_CheckPresence`**<br>（別名：`Vis_MatchTemplate`） | `P1`: ROI 名<br>`P2`: テンプレート画像パス<br>`P3`: 一致しきい値（0.0〜1.0、既定 `0.80`） | `OK:0.94` ／ `NG:0.41` | 部品有無・極性・コネクタ嵌合・印字有無の自動判定 |
| **`Vis_DiffCheck`**<br>（別名：`Vis_DetectDefect`） | `P1`: ROI 名<br>`P2`: 良品マスター画像パス<br>`P3`: 許容差分率%（既定 `3.0`） | `OK:0.8%` ／ `NG:12.4%` | 良品マスターとの差分比較による欠損・異物・傷検出 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **使用エンジン** | `OpenCvSharp4`（`ExternalVisionSdkResolver` による動的解決）＋ 内蔵 NCC / 差分フォールバック（`AppearanceInspector`） |
| **対応ライセンス** | `VisionAddIn_Inspect.License`（未配置時は 10 分間試用モード対応） |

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

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/VisionAddIn_Inspect/raw/main/Setup/VisionAddIn_Inspect_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisionAddIn_Inspect_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_Inspect/raw/main/Setup/VisionAddIn_Inspect_Setup.zip)）が直接ダウンロードされます。展開後、`VisionAnalysis.Inspect\setup.exe`（または `VisionAnalysis.Inspect.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn)** （`Vision.Setup` および `VisionAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/VisionAddIn_Inspect_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_Inspect/raw/main/Setup/VisionAddIn_Inspect_Setup.zip)（収録内容: `VisionAnalysis.Inspect/setup.exe`, `VisionAnalysis.Inspect/VisionAnalysis.Inspect.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Vision** をすべて終了します。
2. ダウンロードした **`VisionAddIn_Inspect_Setup.zip`** を展開し、 **`VisionAnalysis.Inspect/`** フォルダ内の **`setup.exe`** （または **`VisionAnalysis.Inspect.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\` へ、サンプル資材は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\VisionAddIn\Inspect\Inspect\` へ配置されます。
3. インストール完了後、Excel（または `Vision.exe`）を起動し、`Vis_CheckPresence` / `Vis_DiffCheck` コマンドが利用可能であることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca VisionAnalysis.Inspect`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（VisionAddIn_Inspect）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`VisionAddIn`）・`Vision.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥98,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_inspect) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥8,800** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_inspect) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥3,000** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_inspect) |

* ※ **ライセンスファイル名**: `VisionAddIn_Inspect.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\VisionAddIn_Inspect.License`（または `%USERPROFILE%\Desktop\Monaca\VisionAddIn_Inspect.License`、`VisionEmulator` と共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [VisionAddIn 本体 README](https://github.com/Monaca-App/VisionAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **詳細マニュアル**: [Inspect 取扱説明書](./Manual/Inspect/Inspect取扱説明書.Md)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
