# Trajectory Security 応募PDF — 構成設計 v0.1
2026-12-03 / ユーザー承認済み / 未提出

## 基本仕様
- A4縦・全3ページ。A：GyroAuth応募資料と同じデザイン系列。
- Figure 1（Why）、Figure 2（How）、Figure 3（Evidence）を掲載。
- 白地、ネイビー #142D40、ティール #388B91、ブルー #5688B0、アンバー #C29640、リスクレッド #B96B60。
- PNGを高解像度で埋め込み。PDF内の図はベクターではない。

## ページ構成
1. **課題と着眼点**：個別操作の正当性と操作全体の許容性を区別。Figure 1「個別操作とTrajectory」を掲載。
2. **技術と研究成果**：Boundary / Negative Definition、Trajectory Detection、Stability Responseの三層モデル。Figure 2・3、合成ログPoCの独立3セッションの比較を掲載。
3. **社会実装と共同研究**：想定分野、ログ再構成→既存手法との比較→制御点への接続という共同検証3段階、Jxiv論文・GitHubリンク。

## 重要な説明上の境界
- PoCは合成ログによる操作列の再構成、Deviation・Stability評価、対応候補の出力を確認したもの。
- Figure 3は3つの独立したセッションの比較。一つのセッションの時系列推移ではない。
- 実際の隔離・遮断、実環境の検知精度・誤検知・処理負荷、既存製品に対する優位性は検証していない。
- Boundary / Negative Definition全体がPoC実装済みであるとは主張しない。
- 既存SIEM / UEBA等の操作列分析との差別化は未確証。三層をGyroAuthのTrajectory視点で整理した研究上の提案。

## 関連資料
- 応募概要: [proposal_v0.3.md](../proposal_v0.3.md)
- PDF本文（抽出を基に整形）: [pdf_content_jp.md](pdf_content_jp.md)
- 原稿PDF: trajectory_security_application_jp_v0.1.pdf （GitHubへのバイナリ追加待ち）
