# category-assortment-analysis
ABC-XYZ assortment and perishables inventory analysis on Instacart data

A self-initiated project that answers two category management questions:
which products deserve shelf space, and how much stock fresh items need.

## Problem
Quick-commerce stores have limited shelf space. Slow products waste space,
and stock-outs hurt core products. Fresh items also risk wastage.

## Data
Instacart Market Basket Analysis (Kaggle). Random sample of 200,000 orders:
40,174 products across 21 departments.
Dataset link: <paste the Kaggle link here>

Missing in the data: prices, dates, stock levels, shelf life, lead times.
Units sold were used instead of revenue, and assumptions are stated below.

## Methods
1. **ABC analysis**: ranks products by units sold (A = first 80%, B = next 15%, C = last 5%).
2. **XYZ analysis**: demand steadiness from the day-of-week and hour pattern (percentile cut-offs).
3. **Long-tail analysis**: review list of low-selling, erratic products (Tier 1).
4. **Basket analysis**: Apriori on the top 100 products to find bundles (lift).
5. **Perishables model**: safety stock, reorder point, days of cover and wastage-risk flag
   for 1,007 A-class dairy and bakery products. Live formulas in Excel.

## Key results
| Metric | Value |
|---|---|
| A-class products (80% of units) | 4,535 (11.3%) |
| C-class products (last 5% of units) | 25,636 (63.8%) |
| Tier 1 review list | 7,228 products, 18.0% of range, 0.38% of volume |
| Produce + dairy eggs | about 12% of products, about 46% of units |
| Perishables flags | 817 OK, 189 Watch, 1 Wastage risk |

Bundle ideas: limes + cilantro, onion + garlic, berry pack, string cheese + hummus.

## Assumptions
Sample treated as 8 weeks of demand, lead time 1 day, 95% service level (Z = 1.65),
shelf life by aisle. Quantities are relative to the sample, not real store numbers.

## Limitations
- Units used instead of revenue (no prices in the data).
- Tier 1 is a review list, not a final delisting. It comes from a sample.
- XYZ is relative to this dataset and linked to volume.

## Files
- `notebook.ipynb`: full Python analysis
- `perishables_inventory_plan.xlsx`: inventory model with live formulas
- `outputs/`: CSV results
- `images/`: charts

## Tools
Python (Pandas, Matplotlib, Seaborn, mlxtend), Excel, Google Colab
