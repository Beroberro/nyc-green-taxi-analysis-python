# NYC Green Taxi Trip Analysis with Python

I analyzed January 2022 NYC Green Taxi trip records to find when pickups
were busiest, how pickup patterns differed between weekdays and weekends,
and how median fares varied by trip distance.

[View the analysis notebook](nyc_green_taxi_analysis.ipynb)

## Key Findings

- **Peak pickup hour:** 4:00–4:59 p.m. was the busiest hour on both
  weekdays and weekends. Across the month, 4,815 trips started in that hour.
- **Weekdays vs. weekends:** Weekdays averaged 2,257.7 pickups per day,
  49.7% more than the weekend average of 1,508.0.
- **Fares by distance:** Median fare increased across all five distance
  bands, from $5.50 for trips up to 1 mile to $42.50 for trips over 10 miles.
  The most common band was over 1 mile and up to 3 miles, with 29,180
  trips and a median fare of $9.00.

## Data and Method

The data comes from the [NYC Taxi and Limousine Commission](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).
I used pandas to filter pickup timestamps to January 2022 and compare
daily averages across 21 weekdays and 10 weekend days.

The fare analysis included 58,738 trips with positive distance and fare
values. I excluded 3,753 trips with a missing, zero, or negative value
in either field.

## How to Run

Download `nyc_green_taxi_analysis.ipynb`, open it in Google Colab, and run
the cells from top to bottom. The notebook loads the Parquet file directly
from the TLC download URL.

## Tools

Python, pandas, Matplotlib, and Google Colab.
