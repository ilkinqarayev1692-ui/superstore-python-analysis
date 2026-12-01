# Superstore sales analysis (Python)

Exploratory analysis of retail sales data (2015-2018) with pandas and matplotlib. See also the [Power BI dashboard](https://github.com/ilkinqarayev1692-ui/superstore-powerbi-dashboard) built on the same data.

## Dataset
Superstore Sales dataset from Kaggle: 9,800 order lines, 4,922 orders and 793 customers.

## Tools
Python, pandas, matplotlib, Jupyter Notebook (VS Code)

## What I did
- Checked data quality: missing values, duplicates, data types.
- Parsed day/month/year dates and created year and month columns.
- Answered five business questions: sales by year, sales by month, top sub-categories, sales by region and segment, top customers.

## Key findings
- Sales fell in 2016 (459K), then grew to 600K in 2017 and 722K in 2018.
- November (350K) and December (321K) are the strongest months.
- Phones (328K) and Chairs (323K) are the top sub-categories.
- West is the largest region (710K), South the smallest (389K).
- The Consumer segment makes up about half of all sales (1.15M of 2.26M).

## Files
- `superstore_analysis.ipynb`: analysis notebook
- `train.csv`: dataset
