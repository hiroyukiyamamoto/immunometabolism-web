# Immunometabolism Web

## Website

https://hiroyukiyamamoto.github.io/immunometabolism-web/

## Catalog

Static snapshot of the original Immune Cell Metabolomics Explorer: 96 studies, 138 analysis matrices, 8,037 sample rows, 2,554 contrast definitions and 327,442 differential rows. 80 contrasts have no differential rows in the source export. All 138 analysis matrices, sample annotations and differential CSVs are stored once per analysis in `data/bulk/*.json.gz`; the browser decompresses them and provides selected CSV downloads without an API. The initial five curated comparisons retain their manually reviewed pathway mappings and article explanations.

Expanded contrasts use conservative exact metabolite-name/synonym matching; ambiguous matches are excluded. Individual paper/condition verification is pending; eight reference articles are shown in the interpretation tab without claiming mechanistic validation. Source repository and study links are provided for each comparison.

Full metadata: `data/bulk-metadata.json.gz`; all original metadata files are preserved in `data/bulk-source-metadata.json.gz`. Source: https://immune-cell-metabolomics-web-121643671058.asia-northeast1.run.app/ (bulk export 2026-12-31 JST).

Follow the original repositories' data use and citation requirements.
