# Data acquisition and provenance

This project uses the UCI Machine Learning Repository's Bank Marketing dataset (dataset 222), specifically `bank-additional-full.csv` from the [Bank Marketing dataset page](https://archive.ics.uci.edu/dataset/222/bank+marketing) (Moro, Rita, and Cortez; CC BY 4.0).

## Download

Review and accept the dataset provider's terms, then run this command from the repository root:

```bash
python scripts/acquire_data.py
```

The script downloads the UCI archive, extracts `bank-additional-full.csv` to `data/raw/bank-additional-full.csv`, and prints the file size and SHA-256 checksum. If automatic download fails, download the dataset from the UCI page and place the CSV at that same path. Raw data is intentionally excluded from Git by `.gitignore` and is not distributed with this project.

## Expected file and provenance

- 41,188 data rows and 21 columns (20 input fields plus target `y`), separated by semicolons.
- 4,640 rows have `y == "yes"`.
- The checksum recorded for the experiment is `74adfc578bf77a7ff4bb1ba4a9f8709d9e3c6907342959c2c8416847e0afb4d8` (access recorded 2026-11-07). The run log contains the SHA-256 of the file actually used; if your downloaded file has a different checksum, investigate the source/version before comparing results.

## Preparation and exclusions

The experiment pipeline reads the raw file and prepares the positional 60/20/20 train/validation/test split. To write processed splits locally, run:

```bash
python scripts/prepare_data.py
```

This writes `data/processed/{train,val,test}.csv` and group denominator summaries. Both raw and processed data directories are Git-ignored. The analysis uses the configuration in [`configs/data.yaml`](../configs/data.yaml): decisions are defined as occurring before the call, `duration` is excluded as post-contact information, and fixed discretisation and age-band choices are applied. See the [data card](../docs/data_card.md) and [protocol](../docs/protocol.md) for details.

Processed files are derived from the source dataset. Do not redistribute them without checking the dataset license and applicable privacy or institutional requirements.
