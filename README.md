# ✈️ IndiGo Revenue Forecasting, Pricing Analytics & DCF Valuation

> **End-to-end data science + finance project for Pricing / Revenue Management roles**
> Built from scratch — every cell typed, every number understood.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![Jupyter](https://img.shields.io/badge/Colab-Notebook-orange) ![ML](https://img.shields.io/badge/ML-RandomForest%20%7C%20XGBoost%20%7C%20LR-purple) ![Finance](https://img.shields.io/badge/Finance-DCF%20%7C%20WACC%20%7C%20EV-green)

---

## Business Question
*What drives IndiGo's revenue, how elastic is its demand, and what is the airline worth?*

---

## Project Structure
```
indigo-pricing-ml-dcf/
├── IndiGo_ML_Pricing_DCF.ipynb   ← Main Google Colab notebook
├── indigo_extended_data.xlsx      ← Dataset: 48 quarters FY2015–FY2026
├── INTERVIEW_GUIDE.md             ← Full interview prep
└── README.md
```

---

## Dataset
- **Coverage:** Q1 FY2015 – Q4 FY2026 (48 quarters)
- **Clean quarters (non-COVID):** 42 used for ML training
- **COVID periods:** Flagged (`covid_flag=1`), excluded from ML
- **Geo disruptions:** Flagged separately (`geo_disruption=1`)
- **Source:** IndiGo quarterly filings, DGCA, CAPA, Bloomberg proxies

---

## What the Notebook Covers

### 1. Exploratory Data Analysis
- Revenue & profit trends across FY15–FY26 (COVID flagged in red)
- Correlation matrix: fleet (0.946), passengers (0.932), fare (0.925) vs revenue
- Scatter plots, distribution analysis, feature correlation heatmap

### 2. Feature Engineering
12 features across demand, cost, macro, and competitive dimensions:

| Feature | Type | Description |
|---|---|---|
| `Revenue_Lag1` | Engineered | Previous quarter revenue — AR(1) anchor |
| `Fuel_Intensity` | Engineered | ATF price / ASK — cost efficiency ratio |
| `Fare_Gap` | Engineered | IndiGo fare − competitor fare |
| `Revenue_per_Pax` | Engineered | Yield proxy |
| `passengers_mn` | Operational | Demand volume |
| `load_factor` | Operational | Seat utilisation |
| `fleet` | Capacity | Aircraft count |
| `average_fare_rs` | Pricing | IndiGo average fare |
| `competitor_fare_rs` | Competitive | Market fare benchmark |
| `atf_price_inr_kl` | Cost | Aviation turbine fuel price |
| `usdinr` | Macro | Exchange rate (cost & trend proxy) |
| `gdp_growth_pct` | Macro | Demand environment |

### 3. Machine Learning — Revenue Forecasting

**Model:** Linear Regression with AR(1) structure (`Revenue_Lag1` as primary feature)

| Metric | Value |
|---|---|
| In-sample R² | **0.923** |
| In-sample MAPE | 12.8% |
| Key coefficient | Revenue(t) = 1.045 × Revenue(t−1) + ₹293 Cr |

**Why not XGBoost/Random Forest for forecasting?**
With 42 clean quarters spanning 5 economic regimes (pre-COVID growth, COVID crash, recovery, normalisation, geo-disruption), tree models overfit badly on held-out data. The AR(1) linear model is honest and interpretable. Random Forest is used for feature importance only.

**Honest limitation:** Test set (FY25–FY26) has revenues up to ₹24,541 Cr vs training max of ₹19,452 Cr — extrapolation beyond training range. Real-world fix: monthly route-level data (200+ observations).

### 4. Feature Importance — SHAP Values

Top revenue drivers by SHAP importance:

| Rank | Feature | Business Meaning |
|---|---|---|
| 1 | `usdinr` | Aircraft leases & fuel are USD-denominated — rupee depreciation forces fare rises |
| 2 | `average_fare_rs` | Revenue = Passengers × Fare — direct lever |
| 3 | `passengers_mn` | Capacity utilisation — demand volume |
| 4 | `competitor_fare_rs` | IndiGo prices relative to market — competitive signal |
| 5 | `fleet` | Growth engine — more aircraft = more revenue |
| 6 | `atf_price_inr_kl` | Fuel cost passthrough |
| 7 | `Revenue_Lag1` | Momentum — previous quarter anchors current |

### 5. Price Elasticity of Demand

**Method:** Log-log regression on quarter-over-quarter % changes (levels regression produces spurious positive elasticity due to time trend)

| Parameter | Value |
|---|---|
| Price Elasticity | **−0.029** |
| Interpretation | 10% fare increase → 0.3% passenger decline |
| Business meaning | Near-perfectly inelastic demand |

**Why so inelastic?** IndiGo holds ~57% domestic market share. On many routes it is the only operator. Business travellers are time-sensitive. Passengers have no substitute — classic inelastic market.

### 6. Scenario Analysis

Base revenue: ₹22,438 Cr (latest quarter)

| Scenario | Assumption | Revenue Impact |
|---|---|---|
| Base Case | No change | — |
| Oil Shock | ATF +20%, fares +8%, pax −3% | **+4.8%** (fares absorb cost) |
| Demand Surge | Fares +5%, pax +10% | **+15.5%** |
| Price War | Fares −10%, pax +4% | **−6.4%** (volume ≠ fare cut) |

### 7. DCF Valuation

```
Annual Revenue (FY26E) → × EBIT Margin → NOPAT → + D&A → − CapEx
→ FCFF → PV(FCFF) × 5 years → + Terminal Value → Enterprise Value
→ − Net Debt → Equity Value → ÷ Shares → Intrinsic Value/Share
```

| DCF Parameter | Value | Justification |
|---|---|---|
| WACC | 12.5% | CAPM + debt blend, Indian aviation risk |
| Revenue Growth | 12% | Base case 5-year CAGR |
| EBIT Margin | 8.0% | IndiGo historical avg (ex-COVID) |
| Terminal Growth | 5.0% | Below nominal GDP — conservative |
| D&A % Revenue | 6.5% | Lease depreciation (IFRS 16 lessee) |
| Tax Rate | 25.17% | Indian new tax regime |

**Results:**

| Output | Value |
|---|---|
| FY27E Revenue | ₹1,00,522 Cr |
| Enterprise Value | **₹1,41,864 Cr** |
| Equity Value | ₹1,38,364 Cr |
| **Intrinsic Value/Share** | **₹3,575** |

**Sensitivity — Intrinsic Value/Share (₹):**

|  | g=8% | g=10% | g=12% | g=14% | g=16% |
|---|---|---|---|---|---|
| WACC=10.5% | ₹4,180 | ₹4,553 | ₹4,954 | ₹5,383 | ₹5,841 |
| WACC=11.5% | ₹3,515 | ₹3,826 | ₹4,158 | ₹4,514 | ₹4,894 |
| **WACC=12.5%** | ₹3,028 | ₹3,292 | **₹3,575** | ₹3,878 | ₹4,201 |
| WACC=13.5% | ₹2,656 | ₹2,885 | ₹3,130 | ₹3,392 | ₹3,672 |
| WACC=14.5% | ₹2,362 | ₹2,564 | ₹2,779 | ₹3,009 | ₹3,255 |

**Conclusion:** At ~₹4,300 market price, the market is pricing in ~14% revenue growth at 12.5% WACC — achievable but requires continued execution. Bear case (₹2,362) implies 45% downside under an oil shock + high WACC environment.

---

## Quick Start (Google Colab)

1. Upload `indigo_extended_data.xlsx` to Colab files panel
2. Open `IndiGo_ML_Pricing_DCF.ipynb`
3. Runtime → Run All
4. Runtime: ~2–3 minutes

---

## Key Insight for Interviewers

The most important finding is not the R² — it is the **SHAP hierarchy**: USD/INR is the #1 revenue driver, ahead of fare and passengers. This tells you IndiGo's revenue is fundamentally a macro/FX story as much as a pricing story. A pricing strategy that ignores rupee depreciation is incomplete.

---

## Skills Demonstrated
`Machine Learning` `Feature Engineering` `SHAP Explainability` `Price Elasticity` `DCF Valuation` `WACC` `Sensitivity Analysis` `Scenario Analysis` `Revenue Forecasting` `Airline Pricing` `Random Forest` `Linear Regression` `Time-Series` `Pandas` `Matplotlib` `Seaborn`

---

## Author
Anz — Portfolio project for Pricing Assistant Manager application.
Built with Python · Scikit-Learn · XGBoost · SHAP · Matplotlib · Seaborn

GitHub: [anzaf18/indigo-pricing-ml-dcf](https://github.com/anzaf18/indigo-pricing-ml-dcf)
