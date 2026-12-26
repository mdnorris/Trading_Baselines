# Electricity Price Baselines

Simple baselines for electricity trading: which hours of the day are usually cheapest, and which are usually most expensive? They give a reference point for judging more complex forecasting or trading models.

## How it works

Each script averages historical prices by hour of day, then picks the **five lowest** and **four highest** hours. This is repeated for the day-ahead, 15-minute and 5-minute markets.

| File | Contents |
| --- | --- |
| `static_baseline.py` | Hourly ranking from the 2021 price history and the day-ahead file |
| `human_baseline.py` | The same ranking for a single pricing location, with time zone handling |
| `static_baseline.csv` | 5-minute, 15-minute and day-ahead prices for January to November 2021 |
| `da_1hr_lmp.csv` | Hourly day-ahead prices, November 2022 to June 2023 |
| `rt_15_lmp.csv` | 15-minute real-time prices, November 2022 to April 2023 |

Prices are locational marginal prices (LMP) in $/MWh.

## Results

Average prices by hour from `static_baseline.csv`, which covers January 1 to December 1, 2021:

| Market | Five cheapest hours | Four most expensive hours | Cheapest hour | Most expensive hour |
| --- | --- | --- | --- | --- |
| Day-ahead | 10–14 | 18–21 | $36.11 (hour 12) | $92.89 (hour 20) |
| 15-minute | 10–14 | 18–21 | $35.70 (hour 12) | $87.16 (hour 19) |
| 5-minute | 10–14 | 18–21 | $33.50 (hour 11) | $62.46 (hour 19) |

All three markets pick the same hours: cheapest around midday and most expensive in the evening. Hours are numbered by when they end, in local time, so hour 12 runs from 11 a.m. to noon.

## Running it

The timestamps in `da_1hr_lmp.csv` and `rt_15_lmp.csv` are in UTC, so their hours do not line up with the local hours in the table above.

File paths are hardcoded, so update the `read_csv` lines first. `human_baseline.py` also needs `BLYTHE_110.csv`, which is not included. The scripts build the rankings as DataFrames and do not print or save them.

**Stack:** Python, pandas
