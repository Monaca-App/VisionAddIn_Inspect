# 拡張サンプルガイド：VisionAnalysis.Inspect

## 概要
部品有無・外観テンプレート比較・差分検査サンプル です。同梱の `TestImages/` を使用することで、実機カメラ不要で動作検証できます。

## 同梱ファイル
* `Vision_Inspect.csv`: `VisionAnalysis.Inspect` 向けシーケンス定義
* `Vision_Inspect.vemu.xml`: `VisionEmulator` 読込用 2 ステップ回帰パック（ポート `18102`）
* `TestImages/`: 良品（`01_ok.png`）・不良（`02_ng.png`）合成テスト画像

## 実行手順
1. `Vision.exe` の「フォルダを開く」から `TestImages` フォルダを選択して撮像・判定を確認します。
2. `VisionEmulator.exe` を使用する場合は `Vision_Inspect.vemu.xml` を読み込んで配信を開始します。