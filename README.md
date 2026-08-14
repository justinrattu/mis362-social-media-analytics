# Electric Vehicle Social Media Engagement Analysis: BYD Seal vs. Tesla Model 3

A social media analytics case study comparing the YouTube audience engagement of two competing electric vehicles — the BYD Seal and Tesla Model 3 — using data collected directly from the YouTube Data API. The analysis translates engagement patterns into concrete, evidence-based product innovation recommendations for BYD.

## Overview

This project applies the **Social Media for Open Innovation Implementation Framework** (Mount & Martinez, 2014) to the "Ideation" stage of new product development: using organic social media discussion as a low-cost signal of customer sentiment and unmet needs, rather than treating social media purely as a marketing channel.

Two datasets of up to 400 YouTube videos each (searches for "BYD Seal" and "Tesla Model 3", English-language, Australia region) were collected via the YouTube Data API v3 and compared across:

- **Reach** — total and per-channel view counts
- **Discussion volume** — comment counts per video and over time
- **Engagement quality** — like-to-view ratio, including distribution and year-over-year trend
- **Content themes** — keyword frequency and topic categories mined from video titles (interior/build, tech/autonomy, comparison, safety/reliability, price/value, range/charging)

The headline finding: BYD Seal's YouTube presence trails Tesla Model 3 by roughly **20x in reach** but only **3.7x in discussion volume**, and the gap is driven largely by a handful of high-view Tesla channels and two viral spikes rather than a broad engagement deficit — indicating BYD Seal's content performs comparably once viewed, with its real challenge being distribution and market maturity rather than content or product quality. This insight is translated into three innovation recommendations for BYD (driver-monitoring system updates, interface modernisation, and continued investment in charging/range technology), each mapped to the ideation framework and prioritised by discussion volume as a proxy for customer priority.

## Methodology & Tools

- **Data collection:** Python (Google Colab) + `googleapiclient` (YouTube Data API v3) — paginated search requests retrieving title, channel, publish date, views, likes, and comment counts for each video, with results exported to CSV for reproducibility.
- **Analysis:** `pandas` for aggregation (groupby channel, time-series resampling by month/year) and `matplotlib` for all visualisations — bar charts, donut charts, box plots, and time-series line charts.
- **Metrics engineered:** like-to-view engagement ratio, average/median comments per video, yearly engagement trend decomposition, and normalised title-keyword/theme frequency (mentions per 100 videos, to allow fair comparison between the two differently-sized datasets).
- **Framework:** Mount & Martinez's (2014) Social Media for Open Innovation Implementation Framework, used to align each data-driven finding to an ideation-stage innovation opportunity, with supporting innovation-type classification (routine vs. radical) from Pisano (2015).

## Key Findings

- Tesla Model 3's leading channel alone (Tesla Flex, ~340M views) draws ~20x the views of BYD Seal's leading channel (Abuucars, ~17M), but this reach gap is concentrated in a few large channels and two viral monthly spikes rather than a uniform advantage.
- Average comments per video are 886 (Tesla) vs. 237 (BYD Seal) — a ~3.7x gap, far smaller than the ~20x reach gap — and converge almost exactly on shared reference channels (e.g. both score near-identical comment volume on "carwow"), suggesting the discussion-volume gap is driven by channel composition rather than product interest.
- Like-to-view engagement ratio is consistently higher for Tesla (2.10% vs. 1.44% overall), and the gap widened from 2025 to 2026 (0.27pp to 0.77pp) even as BYD's own ratio rose, pointing to Tesla's more established, English-language audience base as a contributing factor alongside genuine engagement differences.
- Title/theme analysis shows BYD Seal content still concentrates on category fundamentals (interior/build, safety/reliability), while Tesla's titles skew toward trim/variant comparisons (Performance, RWD, Long Range) — consistent with Tesla's four-year market head start versus BYD Seal as a newer entrant.
- These findings were translated into three BYD Seal innovation recommendations: (1) driver-monitoring system refinement, (2) interface modernisation, and (3) continued charging/range technology investment — each grounded in discussion-volume evidence and classified by innovation type and cost/risk profile.

## Repository Structure

```
├── analysis/
│   ├── MIS362_A1_EV_Social_Media_Analysis.pdf          # Final written report (10 pages + appendices)
│   └── MIS362_A1_data_collection_and_analysis.ipynb    # Full data collection + analysis notebook
├── assets/
│   ├── views_by_channel_byd_vs_tesla.png               # Fig. 1 — top channels by total views
│   └── comment_volume_over_time.png                    # Fig. 5 — comment volume trend, 2023–2026
├── LICENSE
└── README.md
```

> **Note on API keys:** the original notebook contained a hardcoded YouTube Data API key. It has been replaced with a placeholder (`YOUR_YOUTUBE_API_KEY`) in this repository — if that key is still active, revoke/regenerate it in the Google Cloud Console, then supply your own key via an environment variable or Colab secret to re-run the data collection step.

## Author

Rafael Justin Rattu — Business Analytics, Deakin University
