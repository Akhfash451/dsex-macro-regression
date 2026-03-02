# 📊 Modeling DSEX Annual Returns with Key Macroeconomic Drivers
### A Multivariate Linear Regression Study — Bangladesh Stock Exchange | 2019–2025

---

## 🗂️ Table of Contents

- [Project Overview](#-project-overview)
- [Research Objectives](#-research-objectives)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Hypotheses](#-hypotheses)
- [Regression Results](#-regression-results)
- [Key Findings & Interpretation](#-key-findings--interpretation)
- [Limitations](#-limitations)
- [Conclusion](#-conclusion)
- [File Structure](#-file-structure)
- [Tools Used](#-tools-used)

---

## 📌 Project Overview

This project investigates the relationship between the **Dhaka Stock Exchange Broad Index (DSEX) annual returns** and four key macroeconomic indicators in Bangladesh over the period **2019–2025**. Using **Ordinary Least Squares (OLS) multivariate linear regression**, the study quantifies how monetary policy, remittance flows, inflation, and currency dynamics collectively explain movements in Bangladesh's primary equity benchmark.

The analysis is structured as a three-step professional workflow:

| Step | Sheet | Description |
|------|-------|-------------|
| **Step 1** | `Hypothesis_&_Variables` | Theoretical framework and directional hypotheses |
| **Step 2** | `multivariate_lreg_an` | OLS regression output (Excel Data Analysis ToolPak) |
| **Step 3** | `Interpretation` | Coefficient interpretation, hypothesis verdicts & conclusions |

---

## 🎯 Research Objectives

1. Determine whether selected macroeconomic variables **collectively** explain a statistically significant portion of DSEX annual return variation.
2. Identify which individual variables are **statistically significant** predictors of DSEX performance.
3. Assess whether the **direction** of each predictor's effect aligns with financial theory and prior empirical evidence in emerging markets.
4. Derive **actionable insights** about how Bangladesh's macro environment drives equity market behaviour.

---

## 📋 Dataset

**Dependent Variable:**
- `Annual Return (%)` — DSEX yearly percentage return

**Independent Variables:**

| Variable | Description | Source Context |
|----------|-------------|----------------|
| `CPI & Inflation (%)` | Annual consumer price inflation rate | Bangladesh Bureau of Statistics |
| `Call Money Rate (%)` | Overnight interbank lending rate | Bangladesh Bank |
| `Remittances (USD bn)` | Annual inward remittance inflows | Bangladesh Bank |
| `Exch. Rate Dep. (%)` | Annual Taka/USD depreciation percentage | Bangladesh Bank |

**Observation Period:** 2019 – 2025 (n = 7 annual observations)

| Year | DSEX Return (%) | CPI (%) | Call Rate (%) | Remittances (USD bn) | Exch. Dep. (%) |
|------|:--------------:|:-------:|:-------------:|:-------------------:|:--------------:|
| 2019 | −11.64 | 5.47 | 5.00 | 18.0 | 0.1 |
| 2020 | +13.52 | 5.65 | 4.00 | 19.0 | 1.0 |
| 2021 | +30.49 | 5.65 | 3.50 | 24.8 | 1.0 |
| 2022 | −11.03 | 6.15 | 5.00 | 21.0 | 12.0 |
| 2023 | −0.07 | 9.02 | 6.00 | 21.6 | 10.0 |
| 2024 | −16.41 | 9.73 | 8.50 | 23.9 | 9.0 |
| 2025 | −5.24 | 10.00 | 10.00 | 32.0 | 9.0 |

---

## 🔬 Methodology

The study employs **Ordinary Least Squares (OLS) Multivariate Linear Regression**, executed via Microsoft Excel's Data Analysis ToolPak. The estimated regression equation takes the form:

$$\hat{Y} = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \beta_3 X_3 + \beta_4 X_4 + \varepsilon$$

Where:
- $\hat{Y}$ = Predicted DSEX Annual Return (%)
- $X_1$ = CPI & Inflation (%)
- $X_2$ = Call Money Rate (%)
- $X_3$ = Remittances (USD bn)
- $X_4$ = Exchange Rate Depreciation (%)
- $\varepsilon$ = Error term

**Fitted Equation:**

```
DSEX Return = −42.39 + 6.85×(CPI%) − 12.38×(Call Rate%) + 3.27×(Remittances) − 1.47×(Exch. Dep.%)
```

---

## 📐 Hypotheses

### Omnibus Hypothesis

| | Statement |
|--|-----------|
| **H₀** | Macroeconomic variables (inflation, call money rate, remittances, exchange rate depreciation) collectively have **no significant impact** on DSEX annual returns. |
| **H₁** | Macroeconomic variables collectively have a **significant impact** on DSEX annual returns. |

### Individual Directional Hypotheses

| # | Variable | Expected Sign | Theoretical Rationale |
|---|----------|:-------------:|----------------------|
| H₂ | CPI & Inflation (%) | **Negative (−)** | Higher inflation erodes real returns, increases uncertainty, and prompts tighter monetary policy — depressing equity valuations. |
| H₃ | Call Money Rate (%) | **Negative (−)** | Higher interest rates raise the cost of capital, compress corporate profit margins, and redirect investment toward fixed income instruments. |
| H₄ | Remittances (USD bn) | **Positive (+)** | Remittances (~6–10% of Bangladesh's GDP) boost household income, bank liquidity, and domestic consumption — supporting economic confidence and equity demand. |
| H₅ | Exchange Rate Dep. (%) | **Negative (−)** | Taka depreciation raises the cost of imported inputs (energy, raw materials), squeezes corporate margins, and fuels broader inflationary pressure. |

---

## 📈 Regression Results

### Model Fit Statistics

| Statistic | Value | Assessment |
|-----------|:-----:|-----------|
| Multiple R | **0.9830** | Very strong overall correlation |
| R² | **0.9663** | 96.6% of return variance explained |
| Adjusted R² | **0.8988** | High explanatory power after penalising for predictors |
| Standard Error | **5.302** | Average prediction error of ±5.3 percentage points |
| Observations (n) | **7** | ⚠️ Small sample — interpret with caution |

### ANOVA Table

| Source | df | SS | MS | F | Significance F |
|--------|:--:|------:|------:|------:|:-------------:|
| Regression | 4 | 1,609.88 | 402.47 | 14.316 | 0.0664 |
| Residual | 2 | 56.23 | 28.11 | — | — |
| Total | 6 | 1,666.11 | — | — | — |

> ⚠️ **ANOVA Note:** F = 14.32 with Significance F = 0.0664. The model falls just short of the conventional 5% significance threshold but is borderline significant at the 10% level. This is a direct consequence of the severely limited degrees of freedom (df_residual = 2) arising from only 7 observations. Results are best treated as **exploratory and directionally indicative**.

### Coefficient Table

| Variable | Coefficient | Std. Error | t-Stat | P-value | 95% Confidence Interval |
|----------|:-----------:|:----------:|:------:|:-------:|:-----------------------:|
| Intercept | −42.391 | 13.096 | −3.237 | 0.0836 | [−98.74, +13.96] |
| CPI & Inflation (%) | +6.848 | 2.737 | +2.502 | 0.1295 | [−4.93, +18.62] |
| Call Money Rate (%) | **−12.380** | 2.317 | **−5.344** | **0.0333** ✅ | [−22.35, −2.41] |
| Remittances (USD bn) | **+3.273** | 0.672 | **+4.868** | **0.0397** ✅ | [+0.38, +6.17] |
| Exch. Rate Dep. (%) | −1.475 | 0.581 | −2.540 | 0.1263 | [−3.97, +1.02] |

✅ Statistically significant at α = 0.05

---

## 🔍 Key Findings & Interpretation

### 1. Call Money Rate — Strongest & Most Significant Predictor ✅
The call money rate carries a coefficient of **−12.38** (p = 0.033), making it the only variable that is clearly significant at the 5% level. Each 1 percentage point rise in the overnight interbank lending rate is associated with a **12.4 percentage point decline** in DSEX annual returns, holding other variables constant. This finding is consistent with classical interest rate theory: tighter monetary conditions raise the cost of capital, compress corporate earnings, and shift investor preference toward fixed-income instruments — all of which weigh heavily on equity markets.

**→ H₃: SUPPORTED**

### 2. Remittances — Significant Positive Driver ✅
With a coefficient of **+3.27** (p = 0.040), remittance inflows are the second statistically significant predictor. Each additional USD 1 billion in annual remittances is associated with approximately **3.3 percentage points of additional DSEX return**. This reflects the critical role of diaspora inflows in Bangladesh's financial ecosystem: remittances inject liquidity into the banking system, sustain domestic consumption, and bolster investor confidence in the broader economy — all of which support equity market performance.

**→ H₄: SUPPORTED**

### 3. Exchange Rate Depreciation — Directionally Correct, Not Significant
The exchange rate depreciation coefficient is **−1.47** (p = 0.126) — negative as theoretically expected, but failing to achieve significance at the 5% level. The direction aligns with the hypothesis: Taka depreciation raises the cost of imported raw materials and energy, squeezes listed firms' profit margins, and contributes to inflationary pressure. However, the precision of this estimate is constrained by the small sample. With additional years of data, this variable would likely emerge as a significant predictor.

**→ H₅: PARTIALLY SUPPORTED (correct direction, insufficient significance)**

### 4. CPI & Inflation — Sign Anomaly ⚠️
The inflation coefficient of **+6.85** (p = 0.130) runs counter to the theoretical expectation of a negative relationship (H₂). While it is not statistically significant, the positive sign warrants attention. Three explanations are plausible:

- **Multicollinearity:** CPI and the call money rate are highly correlated (both rose sharply from 2022 onward), which can distort individual coefficient estimates.
- **Period-specific dynamics:** The 2020–2021 DSEX bull market (return of +30.5% in 2021) coincided with moderate inflation, potentially inflating the positive association.
- **Lagged transmission:** Inflation's negative effects on equities may materialise with a lag that is difficult to capture in annual data over a short window.

**→ H₂: NOT SUPPORTED (sign reversal — requires further investigation)**

---

## 📊 Hypothesis Testing Summary

| Hypothesis | Expected Sign | Actual Sign | Significant? | Result |
|------------|:-------------:|:-----------:|:------------:|--------|
| H₀ — Macro variables collectively have no effect | — | — | F p = 0.066 | ⚠️ Cannot reject at 5%; borderline at 10% |
| H₂ — Inflation negatively affects DSEX | − | **+** | No (p = 0.130) | ❌ Not Supported |
| H₃ — Call money rate negatively affects DSEX | − | − | **Yes (p = 0.033)** | ✅ Supported |
| H₄ — Remittances positively affect DSEX | + | + | **Yes (p = 0.040)** | ✅ Supported |
| H₅ — Exchange rate dep. negatively affects DSEX | − | − | No (p = 0.126) | ⚠️ Partially Supported |

---

## ⚠️ Limitations

1. **Small Sample Size (n = 7):** The most significant limitation of this study. The rule of thumb for OLS regression recommends a minimum of 10 observations per predictor variable — implying at least 40 observations for a four-variable model. With only 7 annual data points, degrees of freedom are severely limited (df_residual = 2), which constrains statistical power and inflates standard errors.

2. **Overall Model Significance:** The Significance F of 0.0664 means the null hypothesis (H₀) cannot be formally rejected at the 5% level. While the model's high R² and strong individual coefficients suggest meaningful relationships, the omnibus test falls short of conventional thresholds.

3. **Multicollinearity Risk:** CPI and the call money rate likely exhibit significant positive correlation, particularly from 2022 onward when Bangladesh Bank tightened monetary policy in response to rising inflation. This can distort individual coefficient estimates (as evidenced by the CPI sign anomaly).

4. **No Lagged Variables:** The model uses contemporaneous values only. Macroeconomic variables often affect equity markets with a lag, and the absence of lagged terms may obscure the true transmission mechanism.

5. **Annual Frequency:** Using annual data averages out significant within-year volatility. Quarterly or monthly data would provide more observations, better capture short-term dynamics, and substantially improve the statistical validity of the model.

---

## 🏁 Conclusion

This study demonstrates that four macroeconomic variables — CPI, call money rate, remittances, and exchange rate depreciation — collectively explain **96.6%** of the variation in DSEX annual returns between 2019 and 2025 (R² = 0.9663, Adjusted R² = 0.8988). The model is theoretically well-grounded and yields economically coherent results for most predictors.

**The call money rate** emerges as the dominant and most reliable driver (p = 0.033, β = −12.38), confirming that monetary policy tightening is the primary headwind for Dhaka's equity market. **Remittances** are the second significant positive driver (p = 0.040, β = +3.27), underscoring the macroeconomic centrality of diaspora inflows for Bangladesh.

Due to the small observation window, the overall model does not achieve formal statistical significance at the 5% level — a limitation that is transparently acknowledged throughout this analysis. As additional years of data become available (2026 onward), expanding the time series would substantially enhance the model's inferential power and allow for richer specifications including lagged effects and interaction terms.

This project serves as a structured, evidence-based exploration of what drives Bangladesh's equity benchmark, and provides a replicable analytical framework for emerging market equity research.

---

## 📁 File Structure

```
📦 dsex-macro-regression/
 ┣ 📊 multivariate_linear_regression.xlsx   ← Main analysis workbook
 ┃  ┣ 📋 Raw_Data                           ← Input data (2019–2025)
 ┃  ┣ 📋 Hypothesis_&_Variables             ← Step 1: Theoretical framework
 ┃  ┣ 📋 multivariate_lreg_an              ← Step 2: OLS regression output
 ┃  ┗ 📋 Interpretation                    ← Step 3: Interpretation & conclusions
 ┗ 📄 README.md                            ← This file
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Data organisation, OLS regression (Data Analysis ToolPak), output tables |
| **Excel Data Analysis ToolPak** | Multivariate linear regression computation |
| **OLS (Ordinary Least Squares)** | Estimation method |

---

<div align="center">

**Analysis Period:** 2019 – 2025 &nbsp;|&nbsp; **Method:** OLS Multivariate Linear Regression &nbsp;|&nbsp; **Significance Level:** α = 0.05

*This project is intended for academic and portfolio demonstration purposes.*

</div>
