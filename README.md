# Exploratory Data Analysis of E-Commerce Data (Online Retail II)

An exploratory analysis of two years of transactions from a UK-based online gift retailer, focusing on **product returns**, **seasonality** and **best-selling products**.

The idea comes from my own experience running a small dropshipping store: we sold around 1,500 products in about 200 categories but had no way to keep track of returns compared with sales. This project asks the same questions using real retail data.

![Top 10 products by net quantity](images/top10_net_quantity.png)

## Questions

1. Do customers who return products buy more or less than customers who never return anything?
2. Which products sell the most in winter compared with summer?
3. Which products are returned most often, and on how many separate invoices?
4. Which customers return the largest share of what they buy?
5. What are the top 10 products by net quantity and by net revenue?
6. *(Data-quality check)* Are there duplicated rows, irregular stock codes or non-product entries?

## Key findings

- **Data cleaning:** 34,335 duplicated rows (caused by two overlapping Excel sheets) and 5,519 administrative rows (postage, bank charges, manual adjustments) were removed. Real products with letter suffixes (e.g. `15056BL`) were kept.
- **Returns and spending:** Customers who returned something spent £5,617 on average, compared with £995 for customers who never returned anything. This is mostly selection bias: frequent buyers have more chances to return items.
- **Most returned product:** REGENCY CAKESTAND 3 TIER was returned on 341 separate invoices and is also the top revenue product (£261,111). The count is not yet normalised by units sold.
- **Seasonality:** Three of the top five products are best sellers in both winter and summer.
- **Volume vs. revenue:** WORLD WAR 2 GLIDERS leads in units sold but is not in the revenue top 10.
- **Data quality:** The same product appears under two descriptions ("RETRO SPOT" vs. "RETROSPOT"), which shows why grouping by stock code is more reliable than grouping by description.

See the notebook for the full analysis, limitations and next steps.

## Data

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), UCI Machine Learning Repository (Chen, 2019). The dataset is not included in this repository because of its size. Download `online_retail_II.xlsx` and place it next to the notebook.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook online_retail_eda.ipynb
```

## Tools

Python, pandas, NumPy, Matplotlib, seaborn
