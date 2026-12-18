# Monetary Policy Transmission & Indonesia's Automotive Market (2017–2026)
### *Episode-Based Econometric & Granger Causality Analysis of BI Rate, Consumer Lending Rates, and Retail Car Sales*

![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?logo=python&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Econometrics-4051B5)
![Time Series](https://img.shields.io/badge/Time%20Series-Monthly%20Analysis-00897B)

> **Project Overview:**  
> *An empirical macroeconomic study examining how benchmark interest rate hikes (BI Rate) transmit through private bank consumer lending rates to impact national retail car sales in Indonesia (Jan 2017 – Apr 2026)—combining ADF stationarity tests, Granger causality, and lagged cross-correlation with comparative episode case studies (2018 vs. 2022 tightening cycles).*

---

## 1. Executive Summary & Synthesis of Findings

Because **70–80%** of new cars in Indonesia are purchased via credit—and **66.25%** of auto financing is held by National Private Banks—benchmark policy rate hikes (**BI Rate**) are widely assumed to directly suppress retail car sales. 

Testing across 111 monthly observations shows that **a BI Rate hike acts as an upstream macroeconomic signal rather than an immediate standalone demand shock**:

### A. BI Rate → Consumer Lending Rate: *Partial Monetary Transmission Confirmed*
* Granger causality confirms that BI Rate changes hold statistically significant predictive power over Private Bank Consumer Lending Rates at **Lag +4 (`p = 0.0402`)** and **Lag +8 (`p = 0.0049`)**.
* Commercial banks do not reprice consumer loans instantaneously or at a 1:1 ratio; instead, pass-through occurs gradually over several months.

### B. Consumer Lending Rate → Retail Car Sales: *Macroeconomic Co-Movement, Not Direct Causality*
* Direct Granger causality from Consumer Lending Rates to Retail Car Sales is **not statistically confirmed (`p > 0.05` across lags 1–24)**.
* Rather than acting solely as a contractionary cost shock, Consumer Lending Rates show a mild-to-moderate **positive correlation** with future deseasonalized car sales across **Lags +1 to +16 (`r = 0.21` to `0.26`)**, peaking at **Lag +10 (`r = 0.2584`, `p = 0.009`)**—indicating co-movement with broader economic expansion and credit demand.

### C. BI Rate → Retail Car Sales: *Delayed Association, Not Direct Causality*
* Direct Granger causality from BI Rate to Car Sales is **not statistically confirmed (`p > 0.05` across lags 1–24)**.
* However, lagged cross-correlation reveals a significant **delayed negative association** starting at **Lag +8 (`r = -0.2340`, `p = 0.0173`)** and peaking at **Lag +19 (`r = -0.6263`, `p < 0.0001`)**, reflecting medium-term demand softening following sustained high-rate regimes.

### D. Identical Policy Shocks, Divergent Market Outcomes (2018 vs. 2022)
* **2018 Tightening Cycle:** BI Rate rose from `4.25%` to `6.00%`, yet private bank consumer lending rates *continued declining* (`12.13% → 11.41%`)—cushioning borrowers and keeping car sales stable.
* **2022–2023 Tightening Cycle:** BI Rate hikes (`3.50% → 6.00%`) were actively passed through to consumer lending rates (`~4-month` lag), coinciding with a **-20.1%** softening in 3-month moving average car sales over a 20-month window.

---

## 2. Visual Highlights

### Policy Pass-Through During the 2022–2023 Tightening Episode
![2022 Policy Transmission](assets/episode_2022_transmission.png)

### Delayed Association: Lagged Correlation Profile (`+1` to `+24` Months)
![Lagged Correlation Profile](assets/lagged_correlation_profile.png)

---

## 3. Econometric Validation Summary

### Stationarity Verification (Augmented Dickey-Fuller Test)

| Variable | Level (`p-value`) | 1st Difference (`p-value`) | 2nd Difference (`p-value`) | Integration Order |
| :--- | :---: | :---: | :---: | :---: |
| **BI Rate** | `0.2101` | `0.0000` | **`0.0000`** | I(1) / I(2) |
| **Consumer Lending Rate** | `0.5129` | `0.3567` | **`0.0001`** | I(2) |
| **Retail Car Sales** | `0.1332` | `0.0229` | **`0.0000`** | I(1) / I(2) |

### Granger Causality Test Results (`2017–2026`, `maxlag = 24`)

| Causal Direction Tested | Statistically Significant? | Significant Lags (`p-value`) | Econometric Interpretation |
| :--- | :---: | :---: | :--- |
| **BI Rate → Consumer Lending Rate** | **Yes** | **Lag +4 (`0.0402`)**, **Lag +8 (`0.0049`)** | Partial pass-through confirmed; banks reprice lending rates 4–8 months post-hike |
| **Consumer Lending Rate → Car Sales** | **No** | None (`p > 0.05` across lags 1–24) | Direct linear predictive causality not confirmed |
| **BI Rate → Car Sales** | **No** | None (`p > 0.05` across lags 1–24) | Direct predictive causality not confirmed; seasonality & macro factors dominate |

---

## 4. Data Sources
* **Benchmark Policy Rate:** Bank Indonesia (BI-Rate / BI 7-Day Reverse Repo Rate).
* **Consumer Lending Rate:** Badan Pusat Statistik (BPS) — *Suku Bunga Kredit Rupiah Bank Swasta Nasional (Konsumsi)*.
* **Automotive Retail Sales:** GAIKINDO — Monthly National Retail Car Sales (`2017–2026`).

