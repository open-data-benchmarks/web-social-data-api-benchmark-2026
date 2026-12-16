# 2026 Web & Social Data API Benchmark Dataset (121 Platforms × 871 Endpoints × 20+ Providers)

> Reproducible, weekly-updated Parquet & CSV benchmark of web, social, and e-commerce data APIs — normalized USD/1k pricing, entry minimums, 121-platform endpoint coverage, and 8-axis provider scores aligned 1:1 with BestDataAPI.com.

[![Rows](https://img.shields.io/badge/rows-1,013-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,013` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2026/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `providers_20_benchmark_scores_2026.parquet` | 20 | 0.00 MB | [Download Parquet](https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2 |
| `platforms_121_live_catalog_2026.parquet` | 121 | 0.00 MB | [Download Parquet](https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2 |
| `endpoints_871_usd_pricing_2026.parquet` | 871 | 0.01 MB | [Download Parquet](https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2 |
| `empirical_price_index_39_providers_2026q4.parquet` | 1 | 0.00 MB | [Download Parquet](https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2 |

## 20 Data & Scraping API Providers Ranked by Normalized USD / 1,000 Records

| Provider | Tier | Entry Plan (USD/mo) | USD / 1,000 Calls | Price Score | Coverage | AI/MCP Ready |
| --- | --- | --- | --- | --- | --- | --- |
| EveryInfra | 3 | $0 | $0.50 | 5.0 | 5.0 | 4.9 |
| EnsembleData | 3 | $50 | $0.80 | 4.2 | 3.9 | 3.6 |
| Firecrawl | 2 | $16 | $0.90 | 4.1 | 3.4 | 4.7 |
| SociaVault | 3 | $0 | $0.90 | 4.1 | 3.7 | 3.5 |
| Lobstr.io | 3 | $50 | $0.95 | 4.1 | 3.8 | 3.2 |
| Social Fetch | 3 | $0 | $0.95 | 4.0 | 3.6 | 4.0 |
| ScraperAPI | 1 | $49 | $0.99 | 4.0 | 3.8 | 3.3 |
| ZenRows | 2 | $69 | $1.00 | 3.9 | 3.5 | 3.5 |
| Crawlbase | 2 | $29 | $1.00 | 4.0 | 3.5 | 3.1 |
| ScrapeCreators | 3 | $0 | $1.00 | 3.9 | 3.6 | 3.6 |
| Scrapfly | 2 | $30 | $1.05 | 4.0 | 3.7 | 3.8 |
| ScrapingBee | 1 | $49 | $1.10 | 3.8 | 3.6 | 3.6 |
| Apify | 1 | $49 | $1.20 | 3.7 | 4.2 | 4.4 |
| Decodo (Smartproxy) | 2 | $50 | $1.30 | 3.9 | 4.0 | 3.2 |
| Data365 | 3 | $0 | $1.50 | 3.4 | 4.0 | 3.5 |
| PhantomBuster | 2 | $56 | $2.00 | 3.2 | 3.4 | 3.0 |
| Zyte | 1 | $450 | $2.20 | 2.6 | 4.3 | 3.7 |
| Bright Data | 1 | $499 | $2.50 | 2.4 | 4.8 | 3.6 |
| Phyllo | 3 | $0 | $2.50 | 2.8 | 3.3 | 3.4 |
| Oxylabs | 1 | $499 | $2.60 | 2.3 | 4.7 | 3.5 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2026/releases/download/v2026.12/providers_20_benchmark_scores_2026.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("providers_20_benchmark_scores_2026.parquet")
```

## Schema Preview (`providers_20_benchmark_scores_2026.parquet`)

| Column | Parquet Type |
| --- | --- |
| `vendor_key` | `VARCHAR` |
| `vendor_name` | `VARCHAR` |
| `tier` | `BIGINT` |
| `hq` | `VARCHAR` |
| `founded` | `BIGINT` |
| `entry_plan_usd_mo` | `BIGINT` |
| `price_per_1k_usd` | `DOUBLE` |
| `url` | `VARCHAR` |
| `score_price` | `DOUBLE` |
| `score_coverage` | `DOUBLE` |
| `score_ease` | `DOUBLE` |
| `score_speed` | `DOUBLE` |
| `score_reliability` | `DOUBLE` |
| `score_docs` | `DOUBLE` |
| `score_support` | `DOUBLE` |
| `score_ai_ready` | `DOUBLE` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-bench-d&utm_source=github&utm_medium=dataset&utm_campaign=web-social-data-api-benchmark-2026) for structured `unified-121` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including BestDataAPI.com reproducible benchmarks, live 121-platform API catalog snapshots, and public provider pricing audits (DOI: 10.5281/zenodo.24453414)) and enriched with reproducible refresh tooling._
