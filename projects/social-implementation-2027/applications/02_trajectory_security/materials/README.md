# B：Trajectory Security 応募資料 v0.1

**2026-12-03 / ユーザー承認済み / 未提出**

応募概要：[v0.3](../proposal_v0.3.md)

## 保存済みファイル
- [Figure 1 — 個別操作の正当性と操作全体の許容性（SVG）](figures/fig01_event_trajectory.svg)
- [Figure 2 — 予防・検知・応答の三層モデル（SVG）](figures/fig02_three_layer_model.svg)
- [Figure 3 — PoC検証結果（SVG）](figures/fig03_trajectory_poc_results.svg)
- [PDF構成設計](pdf_design_v0.1.md)
- [PDF本文（抽出・整形）](pdf_content_jp.md)

## バイナリの保存状況（未完了）
ユーザー確認済みのPDFとPNG原本については、GitHub連携のバイナリ直接送信制約により、今回のコミットには含まれていない。ローカルから下記のパスに追加アップロードする必要がある。

| ファイル | このREADMEからの相対パス |
|---|---|
| 応募用PDF（A4縦・全3ページ） | `trajectory_security_application_jp_v0.1.pdf` |
| Figure 1 PNG | `figures/fig01_event_trajectory.png` |
| Figure 2 PNG | `figures/fig02_three_layer_model.png` |
| Figure 3 PNG | `figures/fig03_trajectory_poc_results.png` |

バイナリ追加後は、このREADMEと上位の `applications/README.md` を更新する。

## 根拠・注意点
- 保存済みPoC結果：https://github.com/gitGyro-Dev/gyroauth/blob/main/examples/trajectory_vulnerability_response/outputs/results.json
- 3ケースは合成・独立セッション。実際の遮断は行わず、対応候補のみ出力。
- PoCの再実行、既存製品との比較、実環境性能評価は未実施。
- Figure 1は模式図。Figure 2の三層すべてが実装済みであるとは主張しない。
- PDFと応募フォームの併用可否は、応募前に要確認。

次工程：PDF・PNG原本の追加 → 保存確認 → C：GyroOS資料制作。
