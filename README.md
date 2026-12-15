# Nigeria Food Price Monitoring

How do food prices differ across items, states and outlet types in Nigeria, and how are they moving?

## Problem
Food prices in Nigeria differ by item, location and type of outlet. Policymakers, traders and consumers need a clear view of where prices vary most and which way they are heading.

## Data
Nigerian food price records by date, state, local government area, outlet type and food item, from **26 November 2024 to 26 June 2025** (`NFPT Complete Dataset.csv`). The file had 1,267,380 rows, of which **365,187 were duplicates** and were removed, leaving **902,193 rows** covering 37 states, 10 food items and 9 outlet types. 87% of the remaining rows are retail prices, with the rest wholesale or farmgate.

## Method
1. Removed duplicates and checked for missing values.
2. Created month and year fields.
3. Compared average prices by food item, state and outlet type.
4. Measured price volatility for each item with the coefficient of variation (standard deviation divided by mean).
5. Built a simple price index, with the first month set to 100, to track price movement.

## Findings
- **The average price index fell about 9%** between November 2024 and June 2025 (from 100 to 91.2), after a small rise in December. Using retail prices only gives the same result (100 to 90.9).
- **Prices varied most for maize (yellow and white, about 50% each) and least for garri (about 14%).** Sorghum (about 35%) and yam (about 30%) came next. This spread includes differences between places as well as over time.
- **Prices differ widely by state.** The average white maize price was about 3.3 times higher in Imo (about 2,051) than in Gombe (about 621). Imported rice ranged from about 1,683 in Ogun to about 3,208 in Akwa Ibom, and garri varied least, from about 726 in Rivers to about 996 in Anambra.
- Outlet types also differ. See the charts in the notebook.

## Recommendations
1. Track maize and sorghum closely, since their prices vary the most.
2. Compare states and outlet types before choosing where to buy.
3. Collect a longer series before drawing conclusions about seasons.

## Limits
- Eight months of data cannot show a seasonal pattern.
- November 2024 holds only about 17,000 rows (from 26 November), against 95,000 to 149,000 in other months, so the base month is a partial month.
- Retail, wholesale and farmgate prices are averaged together, and prices for different items are in different units. Treat the index as a rough guide.
- The index is a simple average of raw prices across items. It is not an official inflation measure, and it can move if the mix of items, states or outlets surveyed changes from month to month.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to run
Open `Nigeria Food Price Monitoring.ipynb` in Jupyter and run all cells, with the dataset file in the same folder.
