# Electricity Price Baselines

Simple baselines for electricity trading: which hours of the day are usually cheapest, and which are usually most expensive? They give a reference point for judging more complex forecasting or trading models.

## How it works

Each script averages historical prices by hour of day, then picks the **five lowest** and **four highest** hours. This is repeated for the day-ahead, 15-minute and 5-minute markets.

| File | Contents |
| --- | --- |
| `static_baseline.py` | Hourly ranking from the 2021 price history and the day-ahead file |
| `human_baseline.py` | The same ranking for a single pricing location, with time zone handling |
| `static_baseline.csv` | 5-minute, 15-minute and day-ahead prices for 2021 |
| `da_1hr_lmp.csv` | Hourly day-ahead prices |
| `rt_15_lmp.csv` | 15-minute real-time prices |

Prices are locational marginal prices (LMP) in $/MWh.

## Running it

File paths are hardcoded, so update the `read_csv` lines first. `human_baseline.py` also needs `BLYTHE_110.csv`, which is not included. The scripts build the rankings as DataFrames and do not print or save them.

**Stack:** Python, pandas
