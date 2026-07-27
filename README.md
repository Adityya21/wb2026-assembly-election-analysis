<p align="center">
  <strong>West Bengal 2026 Assembly Election</strong><br>
  <em>A Data-Engineering &amp; Statistical Analytics Portfolio Project</em>
</p>

<p align="center">
  <a href="#headline-results"><img src="https://img.shields.io/badge/Constituencies-293-D16A32?style=flat-square" alt="293 Constituencies"></a>
  <a href="#analysis-catalog"><img src="https://img.shields.io/badge/Analyses-12-2E845A?style=flat-square" alt="12 Analyses"></a>
  <a href="#five-cycle-panel"><img src="https://img.shields.io/badge/Election%20Cycles-5-2B6FA0?style=flat-square" alt="5 Cycles"></a>
  <a href="#reproduce"><img src="https://img.shields.io/badge/Reproducible-100%25-B8872E?style=flat-square" alt="Fully Reproducible"></a>
  <a href="#license"><img src="https://img.shields.io/badge/License-MIT-555?style=flat-square" alt="MIT License"></a>
</p>

---

**Author:** Aditya Yashovardhan  
**Live Dashboard:** [https://wb2026-election-analytics.vercel.app](https://Adityya21.github.io/wb-election-2026) · **Carousel PDF:** [`bengal_2026_analysis.pdf`](data/outputs/linkedin_carousel/bengal_2026_analysis.pdf) · **Master Dataset:** [`data/processed/master.csv`](data/processed/master.csv)

---

> [!IMPORTANT]
> **Disclaimer** — This is a **portfolio data-engineering and statistics exercise** on publicly available election data.
> It is not partisan commentary, journalism, or a definitive account of the 2026 West Bengal Assembly Election outcome.
> Every finding is an illustration of methodology applied to public sources and is conditional on those sources plus the documented data caveats below.
> Headline state-level numbers (45.4 %, 40.8 %, 92.93 %) are the published ECI values; per-constituency numbers are computed from Wikipedia AC tables and may differ by 1–2 pp from official tallies.
> Anyone is welcome to replicate, dispute, or extend any number by running the script that produced it.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Headline Results](#headline-results)
- [Analysis Catalog](#analysis-catalog)
- [Architecture & Pipeline](#architecture--pipeline)
- [Interactive Dashboard](#interactive-dashboard)
- [Reproduce](#reproduce)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Methodology & Caveats](#methodology--caveats)
- [Data Sources & Provenance](#data-sources--provenance)
- [License](#license)

---

## Project Overview

This project delivers a **full-stack electoral analytics pipeline** — from raw data ingestion through statistical modelling to interactive visualisation — covering the 2026 West Bengal Legislative Assembly Election and four preceding cycles (2006–2021).

### What makes this project stand out

| Dimension | Detail |
|---|---|
| **Scope** | 293 constituencies × 5 election cycles × 12 distinct analyses |
| **End-to-end pipeline** | Scraping → Parsing → Cleaning → Joining → Analysis → Visualisation → Deployment |
| **Statistical rigour** | OLS regression, Difference-in-Differences, Moran's I spatial autocorrelation, Random Forest + SHAP, K-Means clustering with PCA |
| **Reproducibility** | Single command (`./run_all.sh`) regenerates every output from raw data |
| **Interactive delivery** | GitHub Pages dashboard with Plotly choropleths, scatter plots, constituency lookup, and real-time filtering |
| **Publication-ready outputs** | 12-slide LinkedIn carousel PDF auto-generated from findings |

---

## Headline Results

*Real numbers from the published ECI tally and computed per-AC data.*

| Metric | Value | Context |
|---|---|---|
| **BJP seats** | 207 | +130 vs 2021 (was 77) |
| **AITC seats** | 80 | −135 vs 2021 (was 215) |
| **BJP vote-share swing** | +7.3 pp | 38.2 % → 45.4 % |
| **AITC vote-share swing** | −7.1 pp | 47.9 % → 40.8 % |
| **Statewide turnout** | 92.93 % | Highest ever recorded |
| **SIR voter deletions** | ~91 lakh | 11.88 % of pre-SIR electoral roll |

---

## Analysis Catalog

Each analysis is implemented as a standalone Python module in [`notebooks/`](notebooks/). Outputs are written to [`data/outputs/figures/`](data/outputs/figures/) and key statistics are persisted to [`data/processed/findings.json`](data/processed/findings.json) for downstream consumption by the dashboard and carousel builder.

| # | Module | Analysis | Key Finding | Output |
|---|---|---|---|---|
| A | [`A_swing_transition.py`](notebooks/A_swing_transition.py) | District-level vote-share swing | BJP gained share in **23 of 24 districts**. Three swung over 30 pp (Purulia, Bankura, Purba Bardhaman). | `swing_by_district.png` · `swing_scatter_bjp_vs_tmc.png` |
| B | [`B_sir_impact.py`](notebooks/B_sir_impact.py) | SIR deletion impact on margins | In **27 of 207 BJP wins**, estimated voter deletions exceed the BJP margin. Spearman ρ = +0.39, p < 0.001. | `sir_margin_scatter.png` |
| C | [`C_split_vote.py`](notebooks/C_split_vote.py) | Opposition fragmentation | In **68 of 207 BJP wins** (33 %), 3rd-place-onward votes alone exceed the BJP margin. | `split_vote_top30.png` |
| D | [`D_turnout_regression.py`](notebooks/D_turnout_regression.py) | OLS turnout regression | Slope +0.53, R² = 0.34, p < 0.001 — where turnout fell, TMC fell harder. | `turnout_regression.png` |
| E | [`E_morans_i_lisa.py`](notebooks/E_morans_i_lisa.py) | Spatial autocorrelation (Moran's I) | **Moran's I = 0.46, p = 0.001.** BJP wave clustered in Jangalmahal; cold spot in Murshidabad–Malda. | `morans_scatter.png` · `lisa_cluster_map.png` |
| F | [`F_choropleths.py`](notebooks/F_choropleths.py) | Static choropleths | Publication-ready maps of swing, margin, deletion %, and demographics. | Multiple PNGs in `maps/` |
| G | [`G_random_forest_shap.py`](notebooks/G_random_forest_shap.py) | Random Forest + SHAP | **88 % 5-fold CV accuracy.** 2021 baseline vote shares dominate predictions. | `rf_feature_importance.png` · `shap_summary.png` |
| H | [`H_kmeans_pca_typology.py`](notebooks/H_kmeans_pca_typology.py) | K-Means typology (k = 5) | Five archetypes: Jangalmahal Sweep, Minority Fortress, SIR Battlegrounds, Urban Flippers, Mixed. | `kmeans_pca_scatter.png` · `kmeans_elbow.png` |
| I | [`I_ols_margin_model.py`](notebooks/I_ols_margin_model.py) | OLS margin model | Full coefficient table, residual diagnostics, adjusted R². | `ols_residuals_vs_fitted.png` |
| J | [`J_panel_2006_2026.py`](notebooks/J_panel_2006_2026.py) | 5-cycle panel (2006–2026) | **85 ACs** voted Left → TMC → BJP across the three transition cycles. | `panel_state_voteshare.png` |
| K | [`K_defection_network.py`](notebooks/K_defection_network.py) | Defection network analysis | Welch's t-test p = 0.33 — defections did not independently predict where the wave broke. | `defection_network.png` · `defection_swing_ttest.png` |
| L | [`L_did_sir_causal.py`](notebooks/L_did_sir_causal.py) | DiD on SIR exposure | +9.2 pp gap; parallel-trends assumption fails (5.02 pp/yr pre-trend gap), so **descriptive, not causal.** | `did_pre_trends.png` |

> [!NOTE]
> A booth-level Form-20 + Benford's Law analysis is deferred until CEO West Bengal publishes Form-20 data (expected June 2026). The parser scaffold is at [`scripts/07_parse_form20.py`](scripts/07_parse_form20.py).

---

## Architecture & Pipeline

The pipeline is orchestrated by [`run_all.sh`](run_all.sh) and executes in five phases:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         run_all.sh                                     │
├─────────────┬──────────────┬──────────────┬──────────────┬─────────────┤
│  Phase 1    │   Phase 2    │   Phase 3    │   Phase 4    │  Phase 5    │
│  INGEST     │   CLEAN      │   ANALYSE    │   VISUALISE  │  PUBLISH    │
├─────────────┼──────────────┼──────────────┼──────────────┼─────────────┤
│ Wikipedia   │              │ A-L analysis │ Choropleths  │ 12-slide    │
│ scraping    │ 06_clean_and │ notebooks    │ & figures    │ carousel    │
│ (01b–03b)   │ _join.py     │ (12 modules) │ (built into  │ PDF         │
│ SIR PDF     │ ──────►      │ ──────►      │  notebooks)  │ ──────►     │
│ parsing (04)│ master.csv   │ findings.json│              │ LinkedIn    │
│ Census (04b)│ master_geo   │ 20 figures   │              │ post        │
│ Defections  │ .geojson     │              │              │             │
│ (05)        │              │              │              │             │
└─────────────┴──────────────┴──────────────┴──────────────┴─────────────┘
                                    │
                                    ▼
                        ┌───────────────────────┐
                        │   Interactive          │
                        │   Dashboard            │
                        │   (GitHub Pages)       │
                        │   ─ Plotly choropleth   │
                        │   ─ Swing scatter      │
                        │   ─ SIR explorer       │
                        │   ─ RF predictors      │
                        │   ─ Typology PCA       │
                        │   ─ Constituency lookup │
                        └───────────────────────┘
```

### Data Flow

```
Wikipedia HTML   ──┐
CEO WB SIR PDF   ──┤
2011 Census      ──┼──► raw CSVs ──► master.csv ──► 12 analyses ──► figures/
Datameet shapefiles┤                      │                            │
Defection clippings┘                      │                        findings.json
                                          ▼                            │
                                   master_geo.geojson            carousel PDF
                                          │                            │
                                          ▼                            ▼
                                    dashboard/                    LINKEDIN_POST.md
                                   (GitHub Pages)
```

---

## Interactive Dashboard

The dashboard is a **zero-dependency static site** (HTML + JS + CSS) powered by Plotly.js and served via GitHub Pages.

### Features

| Tab | Functionality |
|---|---|
| **Map** | Choropleth of all 293 ACs. Switch between BJP swing, TMC swing, margin, SIR deletion %, turnout swing, Muslim %, and winner party. District filter. |
| **Swing** | Interactive scatter of BJP gain vs TMC loss per AC. Adjustable swing threshold slider. Color by winner, reservation status, or K-Means archetype. |
| **SIR Impact** | UA-deletion estimates vs BJP winning margin for BJP-won seats. Adjustable criticality threshold. |
| **Predictors** | Random Forest feature importance bar chart, five-cycle state vote-share trends, OLS turnout regression scatter. |
| **Typology** | K-Means PCA projection. Toggle individual archetypes on/off. |
| **Constituency Lookup** | Searchable, sortable table of all 293 ACs. Click any row for the full data record. |

**Run locally:**
```bash
cd dashboard && python -m http.server 8765
# Open http://localhost:8765
```

---

## Reproduce

### Prerequisites

- Python ≥ 3.10
- `pip` and `venv`
- Bash (Git Bash on Windows, or WSL)

### Setup & Run

```bash
# 1. Clone the repository
git clone https://github.com/Adityya21/wb-election-2026.git
cd wb-election-2026

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows (cmd)

# 3. Install dependencies
pip install -r requirements.txt

# 4. (Optional) Install Playwright for future scrapers
playwright install chromium

# 5. Run the full pipeline
./run_all.sh
```

### Pipeline Outputs

| Output | Path |
|---|---|
| Master CSV (293 ACs × 60+ columns) | `data/processed/master.csv` |
| Master GeoJSON (with shapefile geometries) | `data/processed/master_geo.geojson` |
| Clustered CSV (with K-Means labels + PCA) | `data/processed/master_with_clusters.csv` |
| Five-cycle panel (2006–2026) | `data/processed/panel_2006_2026.csv` |
| Headline findings (JSON) | `data/processed/findings.json` |
| Figures (20 PNGs + 2 TXTs) | `data/outputs/figures/` |
| Static maps | `data/outputs/maps/` |
| LinkedIn carousel PDF | `data/outputs/linkedin_carousel/bengal_2026_analysis.pdf` |

---

## Project Structure

```
wb-election-2026/
│
├── .github/
│   └── workflows/
│       └── pages.yml                 # GitHub Pages auto-deploy on push
│
├── scripts/                          # Data ingestion & cleaning
│   ├── _utils.py                     # Shared helpers: paths, palettes, save_fig, load_master
│   ├── 00_seed_synthetic_data.py     # Bootstrap synthetic data for development
│   ├── 01_scrape_eci_2026.py         # ECI portal scraper (Akamai-blocked)
│   ├── 01b_parse_wikipedia_2026.py   # Wikipedia fallback — 2026 AC tables
│   ├── 02_scrape_eci_2021.py         # ECI portal scraper — 2021
│   ├── 02b_parse_wikipedia_2021.py   # Wikipedia fallback — 2021 AC tables
│   ├── 03_scrape_eci_historical.py   # Historical ECI scraper (2006/2011/2016)
│   ├── 03b_parse_wikipedia_historical.py  # Wikipedia fallback — historical
│   ├── 04_parse_sir_pdfs.py          # CEO West Bengal SIR PDF parser
│   ├── 04b_build_demographics.py     # 2011 Census demographic features
│   ├── 05_curate_defections.py       # TMC/BJP defection list curation
│   ├── 06_clean_and_join.py          # Master join: 2026 + 2021 + SIR + Census + shapefile
│   ├── 07_parse_form20.py            # (Scaffold) Booth-level Form-20 parser
│   └── 99_build_carousel.py          # 12-slide LinkedIn carousel PDF builder
│
├── notebooks/                        # Analysis modules (A–L)
│   ├── A_swing_transition.py         # District-level vote-share swing
│   ├── B_sir_impact.py               # SIR deletion impact analysis
│   ├── C_split_vote.py               # Opposition fragmentation
│   ├── D_turnout_regression.py       # OLS turnout regression
│   ├── E_morans_i_lisa.py            # Spatial autocorrelation
│   ├── F_choropleths.py              # Static choropleth maps
│   ├── G_random_forest_shap.py       # Random Forest + SHAP
│   ├── H_kmeans_pca_typology.py      # K-Means clustering + PCA
│   ├── I_ols_margin_model.py         # OLS margin model
│   ├── J_panel_2006_2026.py          # Five-cycle panel analysis
│   ├── K_defection_network.py        # Defection network graph
│   └── L_did_sir_causal.py           # Difference-in-Differences
│
├── dashboard/                        # Interactive web dashboard
│   ├── index.html                    # Single-page app (HTML + CSS + JS)
│   ├── data.js                       # Pre-baked constituency data array
│   ├── findings.js                   # Headline findings for KPIs
│   └── wb_acs.geojson                # Assembly constituency boundaries
│
├── data/
│   ├── raw/                          # Source data (scraped / parsed / manual)
│   │   ├── eci_2026/                 # 2026 candidate-level CSVs
│   │   ├── eci_2021/                 # 2021 candidate-level CSVs
│   │   ├── eci_historical/           # 2006 / 2011 / 2016 data
│   │   ├── sir_deletions/            # SIR AC-level deletion estimates
│   │   ├── census/                   # 2011 District Census demographics
│   │   ├── defections/               # Hand-curated defection seed list
│   │   └── shapefiles/               # Datameet AC boundary files
│   ├── processed/                    # Pipeline outputs
│   │   ├── master.csv                # 293 ACs × 60+ feature columns
│   │   ├── master_geo.geojson        # master.csv joined with AC geometries
│   │   ├── master_with_clusters.csv  # + K-Means labels + PCA coordinates
│   │   └── panel_2006_2026.csv       # Five-cycle longitudinal panel
│   └── outputs/
│       ├── figures/                  # 20 analysis figures
│       ├── maps/                     # Static choropleth maps
│       └── linkedin_carousel/        # Auto-generated PDF carousel
│
├── run_all.sh                        # One-command pipeline orchestrator
├── requirements.txt                  # Python dependencies (31 packages)
├── .gitignore                        # Excludes caches, scrape artefacts, planning docs
└── README.md                         # ← You are here
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Data Ingestion** | `requests`, `beautifulsoup4`, `lxml`, `playwright`, `pdfplumber`, `camelot-py` |
| **Data Processing** | `pandas`, `numpy`, `geopandas`, `shapely`, `fiona` |
| **Statistical Modelling** | `scipy`, `statsmodels`, `linearmodels`, `scikit-learn` |
| **Machine Learning** | `scikit-learn` (Random Forest, K-Means, PCA), `shap` |
| **Spatial Analysis** | `geopandas`, `libpysal`, `esda`, `splot`, `mapclassify` |
| **Visualisation** | `matplotlib`, `seaborn`, `plotly`, `folium`, `kaleido` |
| **Network Analysis** | `networkx` |
| **Publishing** | `fpdf2` (carousel PDF), Plotly.js (dashboard), GitHub Pages (deployment) |
| **CI/CD** | GitHub Actions (auto-deploy `dashboard/` to Pages on push) |

---

## Methodology & Caveats

### Data Integrity

| Item | Detail |
|---|---|
| **Headline state numbers** | 45.4 % / 40.8 % / 92.93 % are the published ECI values, used as-is. |
| **Per-AC vote shares** | Sourced from Wikipedia AC tables, which expose only the top two candidates per seat. Per-AC totals therefore under-attribute votes to 3rd-place candidates by 1–2 pp on average. The *relative* pattern (correlation, regression, clustering) is unaffected. |
| **SIR deletion estimates** | AC-level totals are estimated by allocating the published state aggregate proportionally to polling-station counts. The voter-level deletion lists are captcha-gated on the ECI portal. |
| **Falta (AC 144)** | Excluded — repoll held on 21 May 2026, results declared 24 May. |
| **DiD estimate** | The +9.2 pp DiD estimate is reported as **descriptive, not causal**, because the parallel-trends assumption fails on the 2006–2021 panel (5.02 pp/yr pre-trend gap). |
| **Demographics** | Drawn from the 2011 District Census Handbook — the most recent sub-district data available. Ward/AC-level estimates involve linear interpolation. |

### Statistical Methods

| Analysis | Method | Assumptions Tested |
|---|---|---|
| Turnout regression | OLS | Linearity, homoscedasticity, normality of residuals |
| Spatial clustering | Moran's I (Queen contiguity) | Stationarity; significance via 999 random permutations |
| Outcome prediction | Random Forest (n=400, 5-fold stratified CV) | Feature independence not assumed; SHAP for post-hoc attribution |
| Constituency typology | K-Means (k=5, elbow method) | Features standardised; PCA for 2D projection |
| Margin model | Multivariate OLS | VIF < 5 for all regressors; residual diagnostics reported |
| SIR causal estimate | Difference-in-Differences | Parallel trends — **fails**, result reported as descriptive |
| Defection impact | Welch's t-test | Unequal variances accounted for |

---

## Data Sources & Provenance

| Source | URL | License / Terms |
|---|---|---|
| ECI 2026 results (Wikipedia mirror) | [Wikipedia — 2026 WB election](https://en.wikipedia.org/wiki/2026_West_Bengal_Legislative_Assembly_election) | CC-BY-SA 4.0 |
| ECI 2006 / 2011 / 2016 / 2021 (Wikipedia) | Same domain, year-based URLs | CC-BY-SA 4.0 |
| CEO West Bengal SIR draft electorate PDF | [ceowestbengal.wb.gov.in/SIR](https://ceowestbengal.wb.gov.in/SIR) | Public record |
| Datameet AC shapefile | [github.com/datameet/maps](https://github.com/datameet/maps/tree/master/assembly-constituencies) | CC-BY 4.0 |
| 2011 District Census Handbook | Census of India | Public release |
| TMC / BJP defection list | Hand-curated from news clippings | [`data/raw/defections/defections_seed.csv`](data/raw/defections/defections_seed.csv) |

---

## License

**Code** is released under the [MIT License](LICENSE).  
**Data** is governed by the licenses of the underlying sources: Datameet (CC-BY 4.0), Wikipedia (CC-BY-SA 4.0), ECI public-record tabulations, and Census of India public releases.

## This project was developed with assistance from:
- Claude (Anthropic)
- Antigravity AI

---

<p align="center">
  <sub>Built with rigour, shipped with transparency.</sub><br>
  <sub>© 2026 Aditya Yashovardhan</sub>
</p>
