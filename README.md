# Superstore Sales: Exploratory Data Analysis

An exploratory data analysis (EDA) of the **Sample - Superstore** retail dataset, done in a single Jupyter notebook (`eda.ipynb`). It cleans the data, profiles every feature, and answers a set of business questions about products, sales trends, regions, discounts, and profitability.

## Dataset

| Item | Details |
|---|---|
| File | `Sample - Superstore.csv` (encoding: `windows-1252`) |
| Size | 9,994 rows × 20 columns (9,993 rows after removing 1 duplicate) |
| Period | Orders from 2014-01-03 to 2017-12-30 |
| Scope | United States only (Country column has a single value) |

**Columns:** Row ID, Order ID, Order Date, Ship Date, Ship Mode, Customer ID, Customer Name, Segment, Country, City, State, Postal Code, Region, Product ID, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit.

> The CSV is not included in this repository. Place `Sample - Superstore.csv` in the same folder as the notebook before running it.

## What the notebook does

1. **Load and inspect:** read the CSV, drop `Row ID`, check shape, head, tail, random sample, `info()` and `describe()`.
2. **Clean:** convert `Order Date` and `Ship Date` to datetime, check missing values (none found), and drop the duplicate row.
3. **Classify features:** split columns into numerical, categorical, datetime, and identifier groups.
4. **Univariate analysis**
   - Numerical: summary statistics, histograms, boxplots, skewness (`Postal Code` excluded).
   - Categorical: value counts and bar plots (top 10 when a column has more than 20 unique values).
   - Time: date ranges, yearly and monthly order counts, and shipping duration (`Ship Date − Order Date`).
5. **Business questions**
   - What are the top-selling products?
   - What is the sales trend over time (monthly and yearly)?
   - Which category generates the highest revenue and profit?
   - Which region generates the most sales?
   - What is the impact of discounts on sales and profit?
   - What is the profit margin of each category?
   - Which sub-category has the highest demand?

## Key findings

- **Products:** the best seller by units is *GBC Premium Transparent Covers* (67 units). The top product by revenue is the *Canon imageCLASS 2200 Advanced Copier* (about 61,600 in sales).
- **Time:** order volume grew every year, from 969 orders in 2014 to 1,687 in 2017. 2017 had the highest sales and 2015 the lowest. Monthly sales fluctuate, with an overall upward trend.
- **Category:** Technology leads in both sales (about 836K) and profit (about 145K).
- **Profit margin:** Technology 17.4%, Office Supplies 17.0%, Furniture only 2.5%. Furniture sells a lot but earns little.
- **Region:** West has the highest sales (about 725K), followed by East, Central, and South.
- **Discounts:** total sales and total profit are highest on orders with no discount.
- **Sub-category:** Binders have the highest demand (5,974 units).

## Requirements

- Python 3.8+
- `pandas`, `numpy`, `matplotlib`, `seaborn`
- Jupyter Notebook or JupyterLab

```bash
pip install pandas numpy matplotlib seaborn notebook
```

## How to run

```bash
# 1. Put the notebook and 'Sample - Superstore.csv' in the same folder
# 2. Start Jupyter
jupyter notebook eda.ipynb
# 3. Run all cells (Kernel → Restart & Run All)
```

## Project structure

```
.
├── eda.ipynb                  # The analysis notebook
├── Sample - Superstore.csv    # Dataset (add this yourself)
└── README.md
```

## Possible next steps

- Analyze profit by region, state, and customer segment.
- Study how discount levels relate to negative-profit orders.
- Add a forecast for monthly sales.
- Segment customers (for example with RFM analysis).
