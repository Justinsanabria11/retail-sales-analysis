# Retail Sales Analysis — Superstore Dataset

An exploratory data analysis of a retail superstore's sales data covering 2014–2017. The goal was to understand what's driving revenue — which categories, regions, and customer segments perform best, and how sales have trended over time.

## Dataset

[Sample Superstore — Kaggle](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting)

- 9,800 rows of order-level transaction data
- Columns include: Order Date, Region, Category, Sub-Category, Customer Segment, Sales

## Tools Used

- Python 3
- pandas — data cleaning and aggregation
- matplotlib — charts and visualizations
- Jupyter Notebook

## What I Analyzed

- Total sales broken down by category and sub-category
- Regional performance across West, East, Central, and South
- Monthly sales trend over 4 years
- Customer segment breakdown (Consumer, Corporate, Home Office)
- Year-over-year growth by category

## Key Findings

1. **Technology** is the highest-revenue category, ahead of Furniture and Office Supplies.
2. The **West region** generates the most sales. The South is the weakest region.
3. Sales consistently **peak in Q4** — likely driven by end-of-year purchasing cycles.
4. **Phones and Chairs** are the top two sub-categories by total revenue.
5. **Consumer** customers account for roughly half of all sales.
6. All three categories show **year-over-year growth** from 2014 to 2017.

## Charts

| Chart | Description |
|---|---|
| ![Category Sales](data/fig_category_sales.png) | Sales by category |
| ![Region Sales](data/fig_region_sales.png) | Sales by region |
| ![Monthly Trend](data/fig_monthly_trend.png) | Monthly sales over time |
| ![Sub-Category](data/fig_subcategory_sales.png) | Top 10 sub-categories |
| ![Segment](data/fig_segment_sales.png) | Sales by customer segment |
| ![YoY](data/fig_yoy_category.png) | Year-over-year by category |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

---

*Project by Justin Sanabria — [Portfolio](https://justinsanabria.github.io/portfolio)*
