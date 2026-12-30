# Uber Trips Data Analysis (Exploratory Data Analysis)

## Problem Statement

Ride-hailing platforms such as Uber, Lyft, Rapido and Ola need to understand demand, pricing, cancellations and driver performance. This project analyses 50,000 trip records (14 columns) and recommends actions.

## Approach

1. Data quality checks and feature engineering (duration, speed, cost per km, time features)
2. Univariate, bivariate and multivariate analysis
3. Temporal analysis
4. Hypothesis testing (chi-square, Kruskal-Wallis, Pearson correlation)
5. Business recommendations

## Summary of Findings

- **Ride status:** 85.1% completed, 10.0% cancelled and 5.0% no-show.
- **Fares and distance:** the median fare is 15.43 and the median distance 6.98 km. Only 25% of rides are under 5 km.
- **Pricing:** fare is about 2.98 + 1.85 per km (r = 0.87). Trips under 2 km cost about twice as much per km as trips over 10 km.
- **Cities and payments:** demand is evenly split, and fares are almost the same across payment methods.
- **Cancellations:** city, time of day and weekend show no significant effect on ride status.
- **Drivers:** earnings vary widely (median about 72, maximum 262).

## Recommendations

- Record cancellation reasons and target the main causes.
- Send arrival reminders and test a no-show fee.
- Review short-trip pricing.
- Improve matching so under-used drivers get more trips.
- Collect real drop times, GPS points and request timestamps.

## Data Limitations

- Every trip has a speed of exactly 20 km/h, so traffic congestion cannot be analysed.
- Pickups are exactly one minute apart, so real demand peaks cannot be measured.
- Coordinates do not match city names, so geographic hotspots are not reliable.
- The data appears synthetic and covers only 1 January to 4 February 2023.

## Repository Contents

| File | Description |
|---|---|
| `Uber_Trips_EDA.ipynb` | Analysis notebook |
| `uber_trips_dataset_50k.csv` | Original dataset |
| `README.md` | Project guide |
| Presentation (`.pptx` or `.pdf`) | Summary of findings |

## How to Run

```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
jupyter notebook Uber_Trips_EDA.ipynb
```

Keep the CSV file in the same folder as the notebook.
