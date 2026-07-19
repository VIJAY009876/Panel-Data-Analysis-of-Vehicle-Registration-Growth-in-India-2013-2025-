# Macroeconomic Indicators vs. Vehicle Registration Growth
### A Panel-Data Econometric Analysis of Indian States (2013–2025)

## Objective
This project investigates whether state-level macroeconomic conditions — **GDP growth**
and **inflation** — help explain **vehicle registration growth** across Indian states
over a 13-year period (2013–2025). Because the same states are observed repeatedly over
time, the dataset has a **panel structure**, which motivates the use of panel-data
econometric methods (Fixed Effects / Random Effects) rather than a single pooled
regression.

## Dataset
`macro_economicdata_vs_vehicle_regestration.csv` — a state-year panel containing:

| Variable | Description |
|---|---|
| `Year` | Calendar year (2013–2025) |
| `State` | Indian state / union territory |
| `State_GDP_Growth` | Year-on-year state GDP growth (%) |
| `Inflation` | Year-on-year inflation rate (%) |
| `Vehicle_Registration_Growth` | Year-on-year growth in vehicle registrations (%) |

States with only a single year of data are dropped, since they cannot support
panel/time-series comparisons and would distort fixed-effects estimation.

> **Note on filename:** the notebook reads the file as
> `macro_economicdata_vs_vehicle_regestration.csv` (matching the original project).
> If your file is named differently (e.g. `..._registrations.csv`), either rename it
> to match or update the `pd.read_csv(...)` call in the first code cell.

## Methodology
1. **Data Validation** — structure checks, dropping states with insufficient time
   coverage, duplicate checks.
2. **Descriptive Statistics & EDA** — distributions, skewness/kurtosis, outlier
   detection (IQR method), time trends, state-wise comparisons, volatility analysis.
3. **Regression Assumption Checks** — linearity (scatter + fitted line), multicollinearity
   (VIF).
4. **Baseline OLS Regression** — pooled linear model plus residual diagnostics:
   - Normality of residuals (histogram, Q-Q plot, Shapiro–Wilk test)
   - Homoscedasticity (residuals vs. fitted, Breusch–Pagan test)
   - Autocorrelation (Durbin–Watson statistic)
   - Influential observations
5. **Panel Data Econometrics**:
   - Pooled OLS
   - Fixed Effects (entity effects)
   - Random Effects
   - Hausman test (Fixed Effects vs. Random Effects)
   - Cluster-robust standard errors at the state level
6. **State-Level Regressions** — individual OLS models per state to identify where
   GDP growth or inflation are significant predictors, even if the pooled/panel result
   is weak.

## Key Findings (Verified — notebook executed end-to-end with the source data)
- Bivariate correlations between the macro indicators and vehicle registration growth
  are essentially zero (GDP growth: r ≈ -0.0005; Inflation: r ≈ 0.074).
- The pooled OLS baseline and the panel models (Fixed Effects, Random Effects) all find
  GDP growth and inflation to be **statistically insignificant** predictors of vehicle
  registration growth.
- **Hausman test: Random Effects is preferred** (statistic = 3.4561, df = 2,
  p-value = 0.1776 → fail to reject H₀).
- Cluster-robust standard errors leave coefficients unchanged and do not alter the
  significance conclusion — i.e., the non-significant result is robust to
  heteroskedasticity and within-state correlation, not an artifact of naive standard
  errors.
- **8 of 18 states show a statistically significant coefficient** in state-level
  regressions, even though the pooled/panel relationship is weak: Bihar, Gujarat,
  Himachal Pradesh, Jammu & Kashmir, Maharashtra, Odisha, Tripura, and Uttar Pradesh.
- After the pandemic period, vehicle registration growth and state GDP growth both
  declined while inflation rose; 2021–2022 account for a disproportionate share of
  outliers in all three variables.
- Manipur, West Bengal, and Meghalaya show the most volatile vehicle registration
  growth; Karnataka, Bihar, Uttar Pradesh, and Odisha are comparatively stable.
- Final balanced panel: **18 states × 13 years = 234 observations** (10 states/UTs
  dropped for having only 1 year of data).

Full details, statistical output, and the complete discussion (including limitations)
are in the notebook's concluding **"Key Findings & Limitations"** section.

## Repository Structure
```
.
├── analysis.ipynb                              # Main analysis notebook (cleaned, restructured, executed)
├── macro_economicdata_vs_vehicle_regestration.csv  # Source dataset
├── README.md                                       # This file
├── requirements.txt                                # Python dependencies
├── .gitignore
└── LICENSE
```

## How to Run
1. Clone the repository (the dataset CSV is included in the project root).
2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter and run the notebook top to bottom:
   ```bash
   jupyter notebook part1_clean.ipynb
   ```

## Limitations
- Only two explanatory variables (GDP growth, inflation) are used; other plausible
  drivers (fuel prices, interest rates, urbanization, EV incentives, supply-chain
  constraints) are not modeled.
- Several states/UTs were dropped due to insufficient time coverage (Andaman & Nicobar
  Islands, Chhattisgarh, Delhi, Goa, Jharkhand, Mizoram, Puducherry, Sikkim, Telangana,
  Uttarakhand), reducing generalizability to all of India.
- The 2013–2025 window spans the COVID-19 pandemic, a structural shock that likely
  dominates the 2021–2022 outliers and may bias simple linear estimates.
- Only a linear specification is tested; lagged or nonlinear effects are not explored.

## License
This project is released under the MIT License — see [LICENSE](LICENSE).
