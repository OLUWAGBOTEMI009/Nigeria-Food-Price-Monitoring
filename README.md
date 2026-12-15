# Nigeria Food Price Monitoring

How do food prices differ across items, states and outlet types in Nigeria, and how are they moving?

## Problem
Food prices in Nigeria differ by item, location and type of outlet. Policymakers, traders and consumers need a clear view of where prices vary most and which way they are heading.

## Data
Nigerian food price records by date, state, local government area, outlet type and food item, from **November 2024 to June 2025** (`NFPT Complete Dataset.csv`). The file contained **365,187 duplicate rows**, which were removed.

## Method
1. Removed duplicates and checked for missing values.
2. Created month and year fields.
3. Compared average prices by food item, state and outlet type.
4. Measured price volatility for each item with the coefficient of variation (standard deviation divided by mean).
5. Built a simple price index, with the first month set to 100, to track price movement.

## Findings
- **The average price index fell about 9%** between November 2024 and June 2025.
- **Prices varied most for maize (about 50%) and least for garri (about 14%).** This spread includes differences between places as well as over time.
- Average prices differ across states and outlet types. See the pivot table and charts in the notebook.

## Recommendations
1. Track maize closely, since its price varies the most.
2. Compare states and outlet types before choosing where to buy.
3. Collect a longer series before drawing conclusions about seasons.

## Limits
- Eight months of data cannot show a seasonal pattern.
- The index is a simple average across items. It is not an official inflation measure.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to run
Open `Nigeria Food Price Monitoring.ipynb` in Jupyter and run all cells, with the dataset file in the same folder.
