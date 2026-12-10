# Yen–Dollar Forecast

**Can we model and predict how the Japanese yen to U.S. dollar exchange rate changes over time?**

A time series analysis of the monthly JPY/USD exchange rate from 2021 to 2025, using ARIMA models in R to produce a one-month-ahead forecast.

**[Read the full analysis with charts →](yen_dollar_forecast.md)**

## Data

- **Source:** [FRED, Federal Reserve Bank of St. Louis](https://fred.stlouisfed.org/series/DEXJPUS), series DEXJPUS (Japanese yen to one U.S. dollar)
- **Frequency:** monthly, January 2021 to December 2025 (60 observations)
- **File:** `DEXJPUS.csv`

## Approach

1. **Stationarity:** the original series has a changing mean, so it was differenced once. The differenced series has a constant mean and variance.
2. **Model specification:** the ACF and PACF of the differenced series both cut off after lag 1, pointing to AR(1), MA(1), or ARMA(1,1).
3. **Estimation:** the AR(1) and MA(1) coefficients were both significant. In ARMA(1,1), the AR coefficient was not (its 95% interval contained 0), so that model was dropped.
4. **Diagnostics:** for both AR(1) and MA(1), the residuals are centered on zero, have roughly constant variance, and are uncorrelated (Ljung-Box p = 0.23 and 0.37). Neither passes the Shapiro-Wilk normality test at α = 0.05, but MA(1) passes at α = 0.01 (p = 0.013) while AR(1) does not (p = 0.004).

## Results

**Final model:** MA(1) on the differenced series, ARIMA(0,1,1), with θ₁ = 0.4532 (95% CI 0.20 to 0.71).

| | Yen per dollar |
|---|---|
| Forecast | 155.78 |
| 95% prediction interval | 149.32 to 162.24 |
| Actual | 154.34 |

The actual rate fell inside the prediction interval, about 1.4 yen below the forecast.

## How to run it

1. Install [R](https://www.r-project.org/) and [RStudio](https://posit.co/download/rstudio-desktop/). The analysis uses base R only, so no extra packages are needed beyond `rmarkdown` for knitting.
2. Open `yen_dollar_forecast.Rmd` in RStudio with `DEXJPUS.csv` in the same folder.
3. Click **Knit** to run every step and rebuild `yen_dollar_forecast.md` with all charts.

## Files

| File | What it is |
|---|---|
| `yen_dollar_forecast.md` | The knitted report with every chart and output (view this on GitHub) |
| `yen_dollar_forecast.Rmd` | The R Markdown source: plots, model fitting, diagnostics, and the forecast |
| `yen_dollar_forecast_files/` | Chart images used by the report |
| `DEXJPUS.csv` | Monthly exchange rate data from FRED |

## Limitations

- Only five years of monthly data (60 points)
- A one-step forecast; uncertainty grows quickly further out
- The model uses only past exchange rates, not interest rates, trade, or policy news that move currencies

## Author

Ethan Stonecipher, University of Kansas (BSAN 415)

## License

The code is released under the MIT License (see LICENSE). The exchange rate data comes from FRED.
