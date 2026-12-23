# Highest-Grossing Mobile Games Global Revenue Dataset

> Top-grossing mobile games ranked by lifetime revenue, publishers, genres, and release dates — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-106-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`106` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/highest-grossing-mobile-games-revenue/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `highest_grossing_mobile_games.parquet` | 106 | 0.00 MB | [Download Parquet](https://github.com/everyinfra/highest-grossing-mobile-games-revenue/rel |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `highest_grossing_mobile_games.parquet` | 106 | 0.00 MB | Rank, Name, Platform, Year, Publisher |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/highest-grossing-mobile-games-revenue/releases/download/v2026.12/highest_grossing_mobile_games.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("highest_grossing_mobile_games.parquet")
```

## Schema Preview (`highest_grossing_mobile_games.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Rank` | `VARCHAR` |
| `Name` | `VARCHAR` |
| `Platform` | `VARCHAR` |
| `Year` | `VARCHAR` |
| `Publisher` | `VARCHAR` |
| `Global_Sales` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Track live mobile app rankings, revenue proxies, and store reviews across 156 platforms (1,595 APIs).

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-mgrev-a&utm_source=github&utm_medium=dataset&utm_campaign=highest-grossing-mobile-games-revenue
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset saadatkhalid/highest-grossing-mobile-games-dataset and original public platform records) and enriched with reproducible refresh tooling._
