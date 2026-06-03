# World Happiness: Exploratory Analysis & Model Validation Framework

An end-to-end data science project that goes beyond exploratory analysis and treats a
predictive model as if it were entering production under a regulated **model-risk
framework**. Built on the World Happiness Report (2015–2019), the notebook first explores
what drives national happiness, then builds a regression model and subjects it to the same
three-component validation discipline used to review models in banking and other regulated
industries: **conceptual soundness, outcome analysis, and ongoing monitoring**.

> **TL;DR for reviewers:** Part 1 is a clean, insight-driven EDA. Part 2 is the differentiator —
> a structured validation of the model covering data quality, feature selection (VIF),
> benchmarking, explainability (permutation importance, partial dependence), conformal
> prediction intervals, noise-robustness testing, and data-drift monitoring (PSI / KS).

---

## Table of Contents
- [Project Overview](#project-overview)
- [Key Results](#key-results)
- [Visual Highlights](#visual-highlights)
- [Skills Demonstrated](#skills-demonstrated)
- [Methodology](#methodology)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Tech Stack](#tech-stack)

---

## Project Overview

**Dataset:** [World Happiness Report 2015–2019](https://www.kaggle.com/datasets/unsdsn/world-happiness)
(Kaggle, `unsdsn/world-happiness`) — five annual CSVs unified into **774 country-year
observations** across **164 countries** and **10 regions**.

**Target:** `Happiness Score` (0–10 life-evaluation score from the Gallup World Poll).

**Drivers:** GDP per Capita, Social Support, Healthy Life Expectancy, Freedom, and
Perceptions of Corruption.

The project answers two questions:

1. **What explains national happiness?** (Part 1 — Exploratory Data Analysis)
2. **Can we trust a model that predicts it?** (Part 2 — Model Validation Framework)

---

## Key Results

### Part 1 — What drives happiness
- **Economic output matters, but it is not the whole story.** GDP per capita is the strongest
  single correlate of happiness (*r* ≈ 0.80), but Social Support (≈ 0.77) and Healthy Life
  Expectancy (≈ 0.76) are nearly as strong.
- **Regional disparities are large and persistent.** Western Europe and North America/ANZ
  average above 7.0; Sub-Saharan Africa averages below 4.5.
- **Some countries over-perform their wealth.** Costa Rica scores above 7.0 on a modest GDP,
  powered by high social support and freedom.

### Part 2 — Is the model valid? **→ Approved for use, with findings**

| Component | Verdict | Headline evidence |
|---|---|---|
| **Conceptual soundness** | Satisfactory | Data quality checks clean; complexity justified (linear Test R² **0.722** vs gradient boosting **0.731** — marginal gain) |
| **Outcome analysis** | Satisfactory, with findings | Robust to 5% input noise (≤0.04 shift); conformal intervals slightly under-cover (**84%** vs 90% target) |
| **Ongoing monitoring** | Satisfactory, with findings | **4 of 5 drivers drift** 2015→2019 (Social Support PSI 0.97), yet model **revalidates forward** (R² 0.70 on held-out 2019) |

The validation surfaces three concrete, *documented* limitations (segment weakness in
South/Southeast Asia, conformal under-coverage, and input drift from report re-scaling) — each
logged with a remediation action rather than hand-waved away. **Demonstrating that you can
find and articulate a model's weaknesses is the point.**

---

## Visual Highlights

| Correlation of drivers | Happiness by region |
|---|---|
| ![Correlation heatmap](03_correlation_heatmap.png) | ![Regional boxplot](04_region_boxplot.png) |

| Explainability (linear coefficients vs permutation importance) | Conformal prediction intervals |
|---|---|
| ![Explainability](10_explainability.png) | ![Conformal intervals](13_conformal_intervals.png) |

<details>
<summary><b>More figures</b> (distributions, top/bottom countries, trends, partial dependence, residuals, outliers, missingness)</summary>

| | |
|---|---|
| ![Distributions](01_distributions.png) | ![Top & bottom countries](02_top_bottom_countries.png) |
| ![Trends over time](05_trends_over_time.png) | ![Scatter relationships](06_scatter_plots.png) |
| ![Bubble chart](07_bubble_chart.png) | ![Partial dependence](11_partial_dependence.png) |
| ![Residual diagnostics](12_residuals.png) | ![Outlier detection](09_outliers.png) |
| ![Missingness map](08_missingness.png) | |

</details>

---

## Skills Demonstrated

**Data wrangling & cleaning**
- Unified five heterogeneous yearly CSVs with inconsistent schemas into one tidy frame
  (column harmonisation, region back-fill, key de-duplication).
- Programmatic data-quality assertions: completeness, accuracy (range/validity rules),
  consistency (dtypes, duplicate primary keys).

**Exploratory data analysis & storytelling**
- Distribution, correlation, regional, and temporal analysis with clear, annotated
  `matplotlib`/`seaborn` visuals and a written insight after every step.

**Statistical modelling & ML**
- Linear regression vs gradient boosting (`HistGradientBoostingRegressor`) with K-fold CV.
- Feature engineering (interactions, binning) and multicollinearity screening via **VIF**.
- Outlier detection: univariate **IQR** + multivariate **Isolation Forest**.

**Model validation & risk (the standout)**
- **Benchmarking** complex vs interpretable models — justifying complexity, not assuming it.
- **Explainability:** signed coefficients, **permutation importance**, **partial dependence plots**.
- **Uncertainty quantification:** distribution-free **split conformal prediction intervals** with
  empirical coverage checks.
- **Robustness:** input-noise perturbation testing to rule out benign overfitting.
- **Drift monitoring:** **Population Stability Index (PSI)** + **Kolmogorov–Smirnov** test, plus
  **time-based revalidation** (train on past years, test on the latest).

**Communication**
- A written validation report with component-level verdicts, logged findings, and remediation
  actions — the format a model-risk or analytics function actually consumes.

---

## Methodology

The validation in Part 2 is organised around a structured three-component framework of the
kind used to review predictive models in regulated settings:

1. **Conceptual Soundness** — Is the data suitable, and is the model well-specified and
   interpretable? *(data quality → input design/feature selection → benchmarking → explainability)*
2. **Outcome Analysis** — Does the model perform reliably, with quantified uncertainty and
   robustness? *(error decomposition → conformal intervals → noise sensitivity)*
3. **Ongoing Monitoring** — Does the model stay valid over time under data and concept drift?
   *(PSI / KS drift detection → time-based revalidation)*

---

## Repository Structure

```
World-happiness/
├── README.md
├── world_happiness_eda.ipynb        # main analysis + validation notebook
├── 01_distributions.png             # generated figures (01–13)
├── 02_top_bottom_countries.png
├── 03_correlation_heatmap.png
├── 04_region_boxplot.png
├── 05_trends_over_time.png
├── 06_scatter_plots.png
├── 07_bubble_chart.png
├── 08_missingness.png
├── 09_outliers.png
├── 10_explainability.png
├── 11_partial_dependence.png
├── 12_residuals.png
└── 13_conformal_intervals.png
```

> Note: the notebook currently ships as `world_happiness_eda (2).ipynb`. Rename it to
> `world_happiness_eda.ipynb` to match the link above (and keep the repo clean).

---

## How to Run

```bash
# 1. Clone
git clone <your-repo-url>
cd World-happiness

# 2. Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn scipy kagglehub

# 3. Launch
jupyter notebook "world_happiness_eda.ipynb"
```

The notebook pulls the dataset directly from Kaggle via `kagglehub`. Configure
[Kaggle API credentials](https://www.kaggle.com/docs/api) (`~/.kaggle/kaggle.json`) on first
run. Then **Run All** to reproduce every figure and result.

---

## Tech Stack

`Python` · `pandas` · `NumPy` · `scikit-learn` · `SciPy` · `matplotlib` · `seaborn` · `Jupyter`

---

*Built to demonstrate not just that a model can be trained, but that it can be **validated,
explained, and trusted** — the difference between a notebook and a production-ready analysis.*
