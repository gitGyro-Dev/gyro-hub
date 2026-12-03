# B：Trajectory Security 応募資料 v0.1

**2026-12-03 / ユーザー承認済み / 未提出**

応募概要：[v0.3](../proposal_v0.3.md)

## 保存済みファイル
- [Figure 1 — 個別操作の正当性と操作全体の許容性（SVG）](figures/fig01_event_trajectory.svg)
- [Figure 2 — 予防・検知・応答の三層モデル（SVG）](figures/fig02_three_layer_model.svg)
- [Figure 3 — PoC検証結果（SVG）](figures/fig03_trajectory_poc_results.svg)
- [PDF構成設計](pdf_design_v0.1.md)
- [PDF本文（抽出・整形）](pdf_content_jp.md)

## バイナリの保存状況（完了）
ユーザーがPDF・PNG原本を追加コミット済み。main上で全10ファイルの配置・名称・サイズ確認済み（ハッシュ照合未実施）。
- [PDF v0.1](trajectory_security_application_jp_v0.1.pdf)
- PNG: [Figure 1](figures/fig01_event_trajectory.png) / [Figure 2](figures/fig02_three_layer_model.png) / [Figure 3](figures/fig03_trajectory_poc_results.png)

## 根拠・注意点
- 保存済みPoC結果：https://github.com/gitGyro-Dev/gyroauth/blob/main/examples/trajectory_vulnerability_response/outputs/results.json
- 3ケースは合成・独立セッション。実際の遮断は行わず、対応候補のみ出力。
- PoCの再実行、既存製品との比較、実環境性能評価は未実施。
- Figure 1は模式図。Figure 2の三層すべてが実装済みであるとは主張しない。
- PDFと応募フォームの併用可否は、応募前に要確認。

次工程：C：GyroOS資料制作。PoC動画は別工程。
