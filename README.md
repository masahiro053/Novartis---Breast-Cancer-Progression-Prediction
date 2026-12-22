# Novartis - Breast Cancer Progression Prediction

## Overview

* **Task**: 生存時間解析（ランドマーク予測：Day 99 までの初期臨床データから Day 100 以降の増悪リスク順位を予測）
* **Metric**: Domain-Stratified Harrell's C-index（`STUDYTYPE=1` 治験と `STUDYTYPE=2` レジストリの各群内 C-index の 1:1 平均）
* **Deadline**:
  * Entry / Team Merger: 2027-03-11 (UTC 23:59)
  * Final Submission: 2027-03-18 (UTC 23:59)
* **CV Strategy**: `PROGRESS` × `PROGRESSDAY` 分位で層別したマルチシード StratifiedKFold ＋ OOF 群内ランク正規化 ＋ テーブル欠損（ECOG 等）ストレステスト

## Dataset

* 学習データ（`train.csv`）：1,146名・295列（全員 `STUDYTYPE=2`、イベント `PROGRESS=1` 606名 / 打ち切り 540名、`PROGRESSDAY` 100〜2,515日）
* 補助テーブル（Day 99 以前）：`VS.csv`, `ECOG.csv`, `ECG.csv`, `QS1.csv`, `QS2.csv`, `PriorSUR.csv`, `PriorMED.csv`, `PriorRAD.csv`
* テストデータ（`test.csv`）：公開プレースホルダーは6名のみ。本番再実行時に隠れたテストセット（治験＋レジストリ）へ差し替わる前提
* 注意点：全体欠損約32.9%、定数/空列58列、`HISTGRAD==99` の欠損扱い、治験側で欠落しうる `ECG` 間隔列・来院回数依存列のドメインシフト

## Discussion / Paper

* 公開上位帯（LB 0.72）は 7系統ランカーの `STUDYTYPE` 別ランク統合が主流だが、LB分解プローブでは `Trial ≒ 0.76 / Registry ≒ 0.66` と推定され、Registry 側改善と Trial 外挿耐性の両立が鍵
* AFT 追加で Registry CV が改善しても LB が下がる事例があり、CV だけで重み調整しない方が安全
* 欠損耐性では `ECOG` マスク時の悪化や `Prior` 治療歴の寄与が注目されており、教師なしドメイン適応（UDA）や外部データ利用は規約・ホスト案内を確認してから採用する

## Ideas

* [ ] `novartis-breastcancer-agile-mvp.ipynb` を Kaggle にインポートし、動作確認後に `seeds=[42, 1024, 2026]` / `fast_mode=False` で初提出（CV/LB 記録）
* [ ] 擬似Trial欠損テストを `ECOG` 以外（`PriorMED` / `VS` / `ECG` 単体マスク）にも拡張し、落ち幅が大きい特徴群を隔離
* [ ] 臨床ドメイン特徴量（減衰特徴・肝転移交互作用・内分泌療法耐性）の追加と、特徴削減版（`invariant_cols`）の比較
* [ ] ペアワイズ／カーネル系ランキングや規約確認済みの事前学習生存モデル（SurvivalPFN / TabPFN v2 等）をダイバーシティ枠で検証
* [ ] UDA・外部データ利用に関するホスト回答の確認

## Log

## 20261223

### 💡 学び・気づき（わからなかったこと → わかったこと）

* **疑問・詰まりポイント**: 学習データが `STUDYTYPE=2` のみで評価が2ドメイン平均になる状況で、どうすれば上位定着とシェイクアップ耐性を両立できるか。また、ZIP形式のMVPを Kaggle にインポートしようとした際、拡張子・サイズ制限で弾かれた。
* **理解したこと**: 評価指標が群内ペア比較ベースであるため、予測値のスケール差を消す群内ランク正規化と、来院回数依存列・欠落列を削いだ不変コア特徴の分離が重要。Kaggle インポートは単一 `.ipynb` にまとめることで詰まりを回避できる。

### 🧪 実験ログ

* **exp000（MVP構築）**: 公開ブレンドの模倣ではなく不変特徴＋欠損耐性検証を初日から組み込む -> `src` 構成から単一ノートブック `novartis-breastcancer-agile-mvp.ipynb` へ統合（タイトル案：`Novartis | Day 99 Survival MVP (Cox + Shift Stress Test)`） -> 結果 CV: [要追記] / LB: [要追記]
  * **考察・次の一手**: 未実行のため、まずは Kaggle 上でベースラインCV・ECOGマスク落ち幅・提出フォーマット（`USUBJID, prediction`）を確定させる。

### 📝 作業メモ・調査（Discussion / Paper / EDA）

* 賞金総額 $55,000、提出上限 1日3回、実行上限 9時間（ネット無効）、チーム上限 5名、Public 35% / Private 65%。
* 2026-12-21 時点のLB分布は 0.71 帯（914チーム）・0.72 帯（9チーム）が密集しており、Private での大きなシェイクアップが警戒されている。

### 💭 Ideas（あとで試したいこと・未消化アイデア）

* [ ] 提出前後のLB差分メモ（`beat_old_best` 相当の記録）を実験ログに紐づける
* [ ] `domain_weights[1]`（Trial寄りの正則化・コンパクト重み）と `domain_weights[2]`（Registry寄りの重み）の感度分析