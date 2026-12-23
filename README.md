# 2026 Web & Social Data API Benchmark Dataset (156 platforms × 1,142 Capabilities × 20+ Providers)

[![Rows](https://img.shields.io/badge/rows-138_Platforms-2563eb)](https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2026/releases/tag/v2026.12) [![Format](https://img.shields.io/badge/format-ZSTD_Parquet_%2B_CSV-16a34a)](https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2026/releases/tag/v2026.12) [![Hugging Face](https://img.shields.io/badge/Hugging_Face-Mirror-ffd21e)](https://huggingface.co/datasets/open-data-benchmarks/web-social-data-api-benchmark-2026) [![License](https://img.shields.io/badge/license-CC_BY_4.0-64748b)](https://creativecommons.org/licenses/by/4.0/) [![DOI](https://img.shields.io/badge/Zenodo_DOI-10.5281%2Fzenodo.25296259-0f766e)](https://doi.org/10.5281/zenodo.25296259)

> **2026 Web & Social Data API Price, Latency & Reliability Empirical Benchmark (ZSTD Parquet + 3 Permanent CERN Zenodo DOIs)**  
> Reproducible columnar Parquet tables covering 20 data API providers, 156 platforms, 1,142 USD-normalized capabilities endpoints, and 7.99M 30-day availability telemetry samples.  
> **DOIs**: [`10.5281/zenodo.25296259`](https://doi.org/10.5281/zenodo.25296259) (Price Index) · [`10.5281/zenodo.25315581`](https://doi.org/10.5281/zenodo.25315581) (Self-Healing MCP) · [`10.5281/zenodo.25315587`](https://doi.org/10.5281/zenodo.25315587) (Anti-Bot Telemetry).

## 1-Line Zero-Download Quickstart

```sql
-- Query remote Parquet directly with DuckDB (zero manual download)
SELECT * FROM read_parquet('https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2026/releases/download/v2026.12/providers_benchmark_2026.parquet') LIMIT 10;
```

```python
# Or load directly from Hugging Face Datasets
from datasets import load_dataset
ds = load_dataset("open-data-benchmarks/web-social-data-api-benchmark-2026")
```

## Live Data Preview (`data/sample_1k.csv`, first 5 rows)

| vendor_key | vendor_name | tier | hq | founded | entry_plan_usd_mo |
| --- | --- | --- | --- | --- | --- |
| bright_data | Bright Data | 1 | Israel | 2014 | 499 |
| apify | Apify | 1 | Czechia | 2015 | 49 |
| oxylabs | Oxylabs | 1 | Lithuania | 2015 | 499 |
| scraperapi | ScraperAPI | 1 | United States | 2018 | 49 |
| zyte | Zyte | 1 | Ireland | 2010 | 450 |

## Download Mirrors & Files

- **GitHub Release (`v2026.12` ZSTD Parquet)**: [`releases/tag/v2026.12`](https://github.com/open-data-benchmarks/web-social-data-api-benchmark-2026/releases/tag/v2026.12)
- **Hugging Face Datasets**: [open-data-benchmarks/web-social-data-api-benchmark-2026](https://huggingface.co/datasets/open-data-benchmarks/web-social-data-api-benchmark-2026)
- **1,000-Row Sanitized CSV Preview**: [`data/sample_1k.csv`](data/sample_1k.csv) · **Schema**: [`data/schema.json`](data/schema.json)
- **Full Open Datasets Catalog (100+ Vertical Repos)**: [bestdataapi.com/datasets/](https://bestdataapi.com/datasets/)

## Companion Empirical Studies & Open Benchmark Harness

- **Paper #1 — Price & Reliability Index (156 platforms / 1,142 Capabilities, Dec 2026 edition)**: [`doi:10.5281/zenodo.25296259`](https://doi.org/10.5281/zenodo.25296259)
- **Paper #2 — Self-Healing Tool Calls for Coding Agents (live production Calls & 10,644 MCP Invocations)**: [`doi:10.5281/zenodo.25315581`](https://doi.org/10.5281/zenodo.25315581)
- **Paper #3 — Cross-Platform Anti-Bot Latency & Availability Dynamics (7.99M Samples / 156 platforms)**: [`doi:10.5281/zenodo.25315587`](https://doi.org/10.5281/zenodo.25315587)
- **MIT Open Benchmark Runner**: [`open-data-benchmarks/data-api-benchmark-harness`](https://github.com/open-data-benchmarks/data-api-benchmark-harness)
- **Live Interactive Comparisons & CSVs**: [bestdataapi.com/datasets/](https://bestdataapi.com/datasets/)


---
*Published under CC BY 4.0. Upstream public source attribution preserved.*
