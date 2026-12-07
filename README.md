# E-Commerce Sales and Customer Analytics Capstone

**Student:** Daber Yadav (`2601060152`)  
**Course:** Computer Fundamentals & Career Pathways (CSE103)  
**Institution:** K.R. Mangalam University, Gurugram

---

## Overview

This capstone project performs end-to-end exploratory data analysis, statistical correlation testing, category-level aggregation, and interactive dashboard generation on an e-commerce sales dataset using Python.

---

## Tech Stack

* **Data Manipulation & Analysis:** `pandas`, `numpy`
* **Static Visualization:** `matplotlib`
* **Interactive Dashboarding:** `plotly` (`plotly.express`, `plotly.graph_objects`, `plotly.subplots`)
* **Environment:** Jupyter / IPython Notebook

---

## Dataset Summary

The script constructs an 8-record e-commerce transaction dataset (`8 rows × 6 columns`) spanning January 1–18, 2026:

* **`Order_ID`:** Unique transaction identifiers (`101` to `108`)
* **`Sales`:** Order revenue ranging from `2,500` to `8,000` (mean: `4,937.50`)
* **`Quantity`:** Units ordered per transaction (`2` to `8`, mean: `4.75`)
* **`Product_Price`:** Unit price (`1,000` to `1,250`, mean: `1,067.75`)
* **`Category`:** Product categories (`Electronics`, `Clothing`, `Grocery`)
* **`Order_Date`:** Order timestamps (`2026-01-01` to `2026-01-18`)[cite: 39, 42, 43]

---

## Project Workflow & Key Results

1. **Dataset Creation & Inspection:** Builds the `pandas.DataFrame` and inspects shape `(8, 6)`, column data types, memory usage, descriptive statistics (`describe()`), and category frequencies (`Electronics`: 3, `Clothing`: 3, `Grocery`: 2).
2. **Correlation Analysis:** Computes the Pearson correlation matrix across `Sales`, `Quantity`, and `Product_Price` and renders an annotated `coolwarm` Matplotlib heatmap:
   * `Sales` vs. `Quantity`: `1.00` (`0.9953`) — strong positive correlation
   * `Sales` vs. `Product_Price`: `-0.66` (`-0.6645`) — moderate negative correlation
   * `Quantity` vs. `Product_Price`: `-0.73` (`-0.7266`) — strong negative correlation
3. **GroupBy Category Aggregation:** Summarizes performance by product category:
   * **Electronics:** Total Sales `15,500` | Avg Sales `5,166.67` | Total Qty `15` | Avg Price `1,055.67` | Orders `3`
   * **Clothing:** Total Sales `13,500` | Avg Sales `4,500.00` | Total Qty `13` | Avg Price `1,083.33` | Orders `3`
   * **Grocery:** Total Sales `10,500` | Avg Sales `5,250.00` | Total Qty `10` | Avg Price `1,062.50` | Orders `2`
4. **Interactive 2×2 Plotly Dashboard:** Combines four subplots into a unified interactive figure (`1200 × 850`, `plotly_white` template):
   * **Sales and Quantity Relationship:** Scatter plot colored by `Product_Price` (`Viridis` scale) with category labels
   * **Category Wise Total Sales:** Bar chart comparing total revenue per category
   * **Sales Distribution:** 5-bin histogram showing order frequency across sales brackets
   * **Sales Across Order Dates:** Time-series line chart tracking daily sales trends
5. **HTML Export:** Exports the standalone interactive dashboard to `Ecommerce_Sales_Dashboard.html` with embedded Plotly.js (`include_plotlyjs=True`).[cite: 39, 40, 41, 42, 43, 44, 45]

---

## How to Run

1. Install required dependencies:
   ```bash
   pip install pandas numpy matplotlib plotly ipython
