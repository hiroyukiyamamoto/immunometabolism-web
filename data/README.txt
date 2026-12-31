全96研究への拡張 (2026-12-31)
元の Immune Cell Metabolomics Explorer の全データZIPから、96研究、138測定行列（8,037サンプル行）、2,554比較定義、327,442変動結果行を収録しました。80比較は元エクスポートに変動結果行がないためヘッダのみのCSVです。
データの保存形式：bulk/<analysis_id>.json.gz は行列CSV・サンプル情報CSV・比較ID別の変動結果CSVを格納。行列の先頭2列は sample_id,class に統一。bulk-metadata.json.gz は全研究・比較メタデータ、bulk-source-metadata.json.gz は元ZIPのメタデータ9ファイルとREADMEを保存。catalog-all.json.gz / profiles-all.json.gz は画面用。初期の5比較は既存CSV・手動対応・原著解説を維持。新規比較は標準名・別名の完全一致による暫定対応、複数項目一致は除外し、個別論文照合は未実施。下記は初期5比較の説明です。

Immune Metabolism Catalog: 収録データの説明

静的取得日: 2026-12-22 (JST)
公開メタボロームデータの再解析サービスから一度だけ出力したCSVスナップショットです。サイトの表示・ダウンロード時に再解析サービスにはアクセスしません。元データの権利・利用条件は各リポジトリと原著の記載に従ってください。原著・アクセッションを引用してください。

各比較に3ファイルを収録:
- *_matrix.csv: 解析IDの全サンプル×代謝物の収録強度値。sample_id, class を含む。生の機器データとは異なります。
- *_differential.csv: 指定の2群間比較の再解析結果（log2_fold_change, p_value, fdr_bh 等）。
- *_samples.csv: 解析IDに対応するサンプル属性・群ラベル。

検証: サンプル数・群ラベル・サンプルID、およびカタログ表示の対応代謝物のlog2FC・p値・q値を、丸め誤差の範囲内で照合しました。

出典と比較条件:
ST001283 (AN002127, contrast 180)
  元データ: https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?StudyID=ST001283
  関連資料: https://doi.org/10.1038/s41467-020-14433-7
  対応: 関連原著（論文はプロジェクトPR000867を記載）
  対照: Hours:24 | LPS (ng/mL):- (n=10)
  比較: Hours:24 | LPS (ng/mL):100 (n=10)
  ファイル: ST001283_180_matrix.csv, ST001283_180_differential.csv, ST001283_180_samples.csv

MTBLS570 (MTBLS570_01, contrast 2433)
  元データ: https://www.ebi.ac.uk/metabolights/MTBLS570
  関連資料: https://doi.org/10.1371/journal.pone.0194126
  対応: 原著のデータ公開欄とアクセッション一致
  対照: Dataset: Dataset 2 | Inflammation: M0 (n=4)
  比較: Dataset: Dataset 2 | Inflammation: M1 (primed and activated) (n=4)
  ファイル: MTBLS570_2433_matrix.csv, MTBLS570_2433_differential.csv, MTBLS570_2433_samples.csv

ST001835 (AN002977, contrast 665)
  元データ: https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?StudyID=ST001835
  関連資料: https://doi.org/10.1002/JLB.6A1120-744R
  対応: 原著のデータ公開欄とアクセッション一致
  対照: hours:72 | treatment:NT (n=3)
  比較: hours:24 | treatment:LPS_IFNG (n=3)
  ファイル: ST001835_665_matrix.csv, ST001835_665_differential.csv, ST001835_665_samples.csv

MTBLS15973 (MTBLS15973_01, contrast 2132)
  元データ: https://www.ebi.ac.uk/metabolights/MTBLS15973
  関連資料: https://www.omicsdi.org/dataset/metabolights_dataset/MTBLS15973
  対応: 論文未照合
  対照: Group: UI (n=6)
  比較: Group: CPXV24h (n=6)
  ファイル: MTBLS15973_2132_matrix.csv, MTBLS15973_2132_differential.csv, MTBLS15973_2132_samples.csv

ST002322 (AN003789, contrast 691)
  元データ: https://www.metabolomicsworkbench.org/data/DRCCMetadata.php?StudyID=ST002322
  関連資料: https://doi.org/10.1038/s41590-022-01376-y
  対応: 関連原著（実験条件・研究主題一致、アクセッション未照合）
  対照: Genotype:SCAP KO | TREATMENT:Freshly isolated (No treatment) | TIME_POINT:0hr (n=4)
  比較: Genotype:SCAP KO | TREATMENT:LPS | TIME_POINT:48hr (n=4)
  ファイル: ST002322_691_matrix.csv, ST002322_691_differential.csv, ST002322_691_samples.csv


今後の研究追加（静的JSON構成）
- data/catalog.json: 研究・比較条件の一覧、原著やデータ出典、詳細JSONへの相対パス。idは一意。
- data/profiles.json: 比較IDをキーにしたマップ表示・研究横断検索用の features と data。未対応値は省略、FC算出不能の行は features に残す。
- data/studies/<id>.json: 原著の学習用解説（result, interpretation, caution, section）、詳しい解説HTML（guideHtml）、印刷用のポイント（printPoint）。必要時に読み込み、ブラウザ内でキャッシュする。guideHtml はサイト開発者が管理する信頼できるHTMLのみ。
- data/glossary.json: 用語集（表示名、別名一覧、説明）。
- data/<accession>_<id>_matrix.csv, _differential.csv, _samples.csv: 実習用の静的データ。

研究追加時は、既存のJSONを例に一覧・プロファイル・詳細と3つのCSVを追加し、id、サンプル群名、代謝物の対応、fold change・統計量を照合してください。通常はindex.htmlを編集する必要はありません。JSONとCSVはGitHub Pagesから配信される静的ファイルであり、Cloud RunやデータベースAPIへの依存はありません。

