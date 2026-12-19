# mortgage-rate-reit-event-study
Event-study regression of 30-year mortgage rate changes on EQR intraday returns (Python, Statsmodels)
# Mortgage Rate Changes and REIT Stock Returns

Do weekly 30-year mortgage rate changes move Equity Residential (EQR) in the hours after release?

## Data
- EQR 30-minute bars from the Alpaca API (Jan 2024 – May 2026)
- Weekly 30-year mortgage rate (MORTGAGE30US) from FRED

## Method
1. `1_data_acquisition.ipynb`: download intraday prices
2. `2_stock_processing.ipynb`: keep the Thursday 12:00 PM ET bar, compute the return to 2:00 PM
3. `3_regression.ipynb`: merge with mortgage rates and run OLS (HC3 robust standard errors), n = 118

## Result
| Coefficient | p-value | R² |
|---|---|---|
| -0.0747 | 0.004 | 0.049 |

A 1% relative increase in the mortgage rate is associated with a 0.075% lower EQR return over the next 2 hours.

![Scatter plot](mortgage_eqr_scatter.png)

## Limitations
Small effect (R² ≈ 5%), single stock, no market control, window chosen after testing several.

## Setup
Set `ALPACA_KEY`, `ALPACA_SECRET` and `FRED_KEY` as environment variables.
