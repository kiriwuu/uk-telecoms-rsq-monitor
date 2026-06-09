# UK Telecoms Retail Service Quality Monitor

A regulatory analytics case study: turning Ofcom's quarterly telecoms complaints data into a clean, auditable dataset and a single-page Power BI monitoring dashboard.

This is a self-directed portfolio project. It is built to demonstrate analyst judgment, not tool output: how to recognise report-style messy data, clean it in an auditable way, interpret regulatory methodology footnotes correctly, and present the result with restraint.

## What this project demonstrates

- **Parsing report-style data.** The source is a single CSV with one summary block and four provider-level blocks nested inside it, every row padded to a fixed width, with a byte-order mark and mixed line endings. Parsing is driven by a block configuration rather than hard-coded row numbers, so it can be re-run against other reporting editions.
- **Auditable cleaning.** Every transformation is checked by assertions. The final notebook depends on no intermediate files and rebuilds all outputs from the raw CSV in a single Restart and Run All, leaving the raw file unchanged.
- **Treating missing data honestly.** Structural blanks are preserved and never imputed as zero. Real reported zeros are kept distinct from blanks. The complaint-rate field keeps its decimal precision and is never coerced to an integer, because genuine fractional values exist in the data.
- **Methodology-aware interpretation.** All 22 of Ofcom's footnotes are individually reviewed and classified into four types (comparability, historical revision, methodology or business event, presentation or precision). Distinct concepts that are easy to conflate are kept separate: when an event happened, which historical quarters it revised, and where a trend break falls.
- **Restrained regulatory visualisation.** A single-page Power BI dashboard uses one primary colour plus at most two semantic colours, native visuals, and a permanent methodology caveat. The provider league table excludes the industry average from ranking but retains it as a reference line.

## Data source

The data is published by Ofcom under the Open Government Licence. This repository does not redistribute the raw file; download it directly from the source below.

- Ofcom, "Latest telecoms and pay-TV complaints revealed - Q2 2025": https://www.ofcom.org.uk/phones-and-broadband/service-quality/latest-telecoms-and-pay-tv-complaints-revealed-q2-2025
- Edition used: Q2 (April to June) 2025, published 30 October 2025.
- Licence: Open Government Licence v3.0. Contains public sector information licensed under the OGL.

To reproduce the processed outputs, download the Q2 2025 summary CSV from the page above, place it under `data/raw/`, and run the notebooks in order.

## Repository structure

```
uk-telecoms-rsq-monitor/
├── README.md
├── data/
│   └── processed/
│       ├── sector_trend.csv            Industry-average complaint rate per service
│       ├── provider_complaints.csv     Provider-level complaint rate, with industry-average flag
│       └── methodology_notes.csv       22 footnotes, classified and annotated
├── notebooks/
│   ├── 01_profile_raw_structure.ipynb  Profiling only; no data is modified
│   └── 02_transform_report_csv.ipynb   Rebuilds all three CSVs from the raw file
└── dashboard/
    ├── uk_telecoms_rsq_monitor.pbix    Power BI single-page dashboard
    └── dashboard_preview.png           Static preview of the dashboard
```

## Processed datasets

| File | Rows | Description |
|---|---|---|
| `sector_trend.csv` | 282 | Industry-average complaint rate for five services, including Mobile PAYG |
| `provider_complaints.csv` | 1,644 | Provider-level rate for four services; PAYG has no provider breakdown |
| `methodology_notes.csv` | 22 | Footnotes classified into four types, with scope, timing, and review notes |

Notes on scope:

- Only four services have a provider-level breakdown. Mobile PAYG appears only in the sector-level trend, because Ofcom does not publish provider detail for it.
- In `provider_complaints.csv`, rows where `is_industry_average` is true are benchmark rows. They are excluded from provider rankings but retained as a reference.

## Dashboard

The single-page "Executive Monitor" presents, for a selected service and quarter: four KPI cards (industry average, quarter-on-quarter change, highest and lowest provider rate), an industry-average trend line, a provider league table, a short set of key observations, and a permanent methodology footnote. A light marker indicates the 2020 COVID-19 period without asserting a causal claim. When Mobile PAYG is selected, the provider breakdown is replaced by a note explaining that no provider-level data exists.

![Dashboard preview](dashboard/dashboard_preview.png)

## Tools

Python (pandas), Jupyter, Power BI Desktop (DAX, custom theme), Git.

## Note

This is an independent case study built with publicly available data. It is not client or employment work. It demonstrates the ability to handle data the way a regulator's analyst would, including the methodology discipline that regulatory reporting requires.
