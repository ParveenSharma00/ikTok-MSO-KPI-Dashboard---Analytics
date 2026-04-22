# 📊 TikTok MSO KPI Dashboard & Analytics System
### Monetization Strategy & Operations — APAC & METAP Regions

![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter) ![pandas](https://img.shields.io/badge/pandas-2.0+-green?logo=pandas) ![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 🗂 Project Overview

A comprehensive analytics framework that tracks all **15 critical KPIs** for TikTok's Monetization Strategy & Operations role across **APAC** and **METAP** regions. This project demonstrates end-to-end data pipeline and analytics skills including synthetic data generation, KPI engineering, visualization, anomaly detection, and executive reporting.

**Scope:** FY2024 | 12 Markets | 50 Campaigns | 35,000+ daily records

---

## 📁 Repository Structure

```
tiktok-mso-dashboard/
├── tiktok_kpi_data.csv              # Synthetic dataset (35K+ rows)
├── TikTok_MSO_KPI_Dashboard.ipynb   # Full analysis notebook
├── README.md                        # This file
├── 00_kpi_overview.png              # KPI summary cards
├── 01_cpm_analysis.png              # CPM trend & heatmaps
├── 02_ctr_engagement.png            # CTR & engagement breakdown
├── 03_conversion_funnel.png         # CVR / CPA / ROAS funnel
├── 04_reach_frequency.png           # Reach & frequency distribution
├── 05_video_performance.png         # VCR & VTR analysis
├── 06_fill_attribution.png          # Fill rate & attribution
├── 07_regional_comparison.png       # APAC vs METAP comparison
├── 08_campaign_leaderboard.png      # Campaign ranking
└── 09_red_flags.png                 # Anomaly detection dashboard
```

---

## 🧮 KPIs Tracked

| # | KPI | Formula | Key Benchmark |
|---|-----|---------|---------------|
| 1 | **CPM** | (Spend / Impressions) × 1,000 | APAC: $5–15 \| METAP: $8–20 |
| 2 | **CTR** | (Clicks / Impressions) × 100% | In-Feed: 1.5–3% \| Spark: 2.5–5% |
| 3 | **CPC** | Spend / Clicks | APAC: $0.30–0.80 |
| 4 | **CVR** | (Conversions / Clicks) × 100% | E-comm: 2–5% \| App: 15–30% |
| 5 | **CPA** | Spend / Conversions | App: $2–10 \| E-comm: $15–50 |
| 6 | **ROAS** | Revenue / Spend | E-comm: 3:1 min \| 5:1 good |
| 7 | **Impressions** | Count of ad views | Budget-dependent |
| 8 | **Reach** | Unique users exposed | 60–80% of audience |
| 9 | **Frequency** | Impressions / Reach | Awareness: 3–5 \| Fatigue: >8 |
| 10 | **VCR** | Complete Views / Starts | 15s: 30–50% \| 6s: 60–80% |
| 11 | **Engagement Rate** | (L+C+S) / Impressions | Good: 3–6% \| Viral: 10%+ |
| 12 | **VTR** | Views / Impressions | In-Feed: 40–60% \| TopView: 80–90% |
| 13 | **eCPM** | (Spend / Impressions) × 1,000 | Campaign efficiency proxy |
| 14 | **Fill Rate** | Served / Requested | Good: 90%+ \| Alert: <80% |
| 15 | **Attribution Rate** | TikTok Conversions / Total | Model-dependent |

---

## 🌏 Dataset Schema

The file `tiktok_kpi_data.csv` contains **35,136 rows** with the following columns:

| Column | Type | Description |
|--------|------|-------------|
| `date` | date | Daily observation date (2024-01-01 to 2024-12-31) |
| `region` | string | APAC or METAP |
| `market` | string | AU, JP, KR, SG, IN, TH, AE, SA, NG, ZA, EG, PK |
| `ad_format` | string | In-Feed Ads, TopView, Spark Ads, Brand Takeover |
| `vertical` | string | E-commerce, App Install, Lead Gen, B2B, DTC Brand, Luxury |
| `campaign_id` | string | CMP_0001 to CMP_0050 |
| `impressions` | int | Total ad impressions |
| `clicks` | int | Total clicks |
| `conversions` | int | Total conversion events |
| `spend_usd` | float | Total ad spend in USD |
| `revenue_usd` | float | Attributed revenue in USD |
| `reach` | int | Unique users reached |
| `likes` | int | Like engagements |
| `comments` | int | Comment engagements |
| `shares` | int | Share engagements |
| `cpm` | float | Cost per mille ($) |
| `ctr_pct` | float | Click-through rate (%) |
| `cpc` | float | Cost per click ($) |
| `cvr_pct` | float | Conversion rate (%) |
| `cpa` | float | Cost per action ($) |
| `roas` | float | Return on ad spend (x) |
| `ecpm` | float | Effective CPM ($) |
| `frequency` | float | Average ad frequency |
| `vcr_pct` | float | Video completion rate (%) |
| `engagement_rate_pct` | float | Engagement rate (%) |
| `vtr_pct` | float | View-through rate (%) |
| `fill_rate_pct` | float | Ad fill rate (%) |
| `attribution_rate_pct` | float | TikTok attribution rate (%) |

---

## 📓 Notebook Sections

The notebook `TikTok_MSO_KPI_Dashboard.ipynb` is structured as follows:

1. **Setup & Data Loading** — Imports, dark-theme matplotlib config, data validation
2. **Data Overview & Quality Check** — Shape, types, null checks, summary stats, KPI summary cards
3. **CPM Analysis** — Weekly trend by region, boxplot by format, market×month heatmap, WoW spike detection
4. **CTR & Engagement Analysis** — Format comparison, regional heatmap, engagement type breakdown, trend analysis
5. **Conversion Funnel** — Impressions → Clicks → Conversions waterfall, ROAS by vertical, CPA trend
6. **Reach, Frequency & Saturation** — Cumulative reach curves, frequency distribution, frequency vs CTR scatter
7. **Video Performance (VCR & VTR)** — Format comparison, weekly trends, VTR vs VCR scatter
8. **Fill Rate & Attribution** — Market fill rates, attribution by vertical, simulated hourly heatmap
9. **Regional Deep-Dive** — 6-KPI side-by-side APAC vs METAP comparison with benchmarks
10. **Campaign Leaderboard** — Top/bottom 10 by ROAS, spend vs ROAS bubble chart
11. **Anomaly Detection** — Rule-based red flag engine for all 15 KPIs, flag frequency over time
12. **Executive Summary** — Automated insights and strategic recommendations

---

## 🚀 Quick Start

### Requirements

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run

```bash
# Clone / download the repo
cd tiktok-mso-dashboard

# Launch notebook
jupyter notebook TikTok_MSO_KPI_Dashboard.ipynb
```

The notebook is fully self-contained — all charts render with the included CSV.

---

## 🔴 Automated Red Flag Rules

The notebook implements rule-based anomaly detection matching TikTok MSO standards:

| KPI | Red Flag Condition | Business Meaning |
|-----|-------------------|------------------|
| CTR | < 0.8% | Poor creative or wrong targeting |
| CPC | > $2.00 | Inefficient bid strategy |
| ROAS | < 2.0x | Unprofitable campaign |
| Frequency | > 8x | Ad fatigue — creative refresh needed |
| VCR | < 20% | Hook not working, low video quality |
| Fill Rate | < 80% | Inventory shortage / demand mismatch |
| Engagement | < 0.5% | Content not resonating with audience |
| CPM WoW | > +30% | Auction competition spike or creative fatigue |

---

## 📊 Key Findings (FY2024 Simulation)

- **Spark Ads** consistently outperform other formats on CTR (avg 3.7%)
- **TopView** delivers highest VCR (avg 85%) but commands premium CPM
- **METAP** shows higher CPM than APAC on average but comparable ROAS
- **App Install** vertical achieves highest CVR (15–30%)
- **Fill rate dips** observed in off-peak hours (00:00–06:00) across all markets
- **Ad fatigue** is most prevalent in high-frequency awareness campaigns

---

## 🏗 Data Generation Methodology

The synthetic dataset was generated with:
- **Log-normal impressions** (realistic skew with high-volume outliers)
- **Seasonal multiplier** (sinusoidal pattern simulating Q4 peak and mid-year dip)
- **Format-specific CTR distributions** matching TikTok Ads Manager benchmarks
- **Vertical-specific CVR distributions** per industry performance data
- **Regional CPM spread** reflecting APAC vs METAP market dynamics
- **Random campaign assignment** across 50 campaigns for portfolio-level analysis

All benchmark ranges are sourced from publicly available TikTok advertising performance data.

---

## 📌 About This Project

Built to demonstrate analytics capabilities for the **TikTok Monetization Strategy & Operations** role. The system mirrors real-world MSO workflows:

- Daily KPI tracking and benchmarking
- Automated red-flag detection for account health monitoring
- Regional performance comparison for APAC and METAP strategy
- Campaign-level optimization recommendations
- Executive-ready visualization and reporting

---

## 📄 License

MIT License — free to use and adapt.
