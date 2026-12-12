# Project 5: Swiggy Food Delivery Data Analysis

**Primary Tool:** Python  
**Python Libraries:** Pandas, NumPy, Matplotlib, Seaborn  
**Project Type:** Exploratory Data Analysis (EDA)  
**Dataset:** `Swiggy Food Delivery Data Analysis.csv`  
**Notebook:** `Swiggy_Food_Delivery_Analysis.ipynb`

> **Tool clarification:** Python is the only tool listed for this project. Pandas, NumPy, Matplotlib, and Seaborn are Python libraries used within Python, not separate software tools.

---

## 1. Project Overview

The **Swiggy Food Delivery Data Analysis** project explores food-delivery order data to understand customer ordering patterns, popular food categories and restaurants, city-level performance, order value, payment preferences, order status, delivery efficiency, customer ratings, and time-based demand.

The analysis uses Python for data loading, cleaning, transformation, exploratory analysis, statistical summaries, and visualization. The notebook also generates chart images in an `outputs/` folder.

The supplied project archive contains a CSV dataset with **15,000 rows and 15 columns**, a Jupyter notebook, an HTML report, a PDF report, and 15 chart images.

## 2. Project Objectives

- Understand the structure and quality of the Swiggy order dataset.
- Identify the most frequently ordered food categories and restaurants.
- Compare order volumes across cities.
- Examine payment-method preferences and order-status distribution.
- Understand order-value distribution and compare average/median order values by city.
- Explore delivery time, customer ratings, order value, and delivery distance relationships.
- Compare customer ratings and delivery performance across food categories and cities.
- Identify weekday, hourly, monthly, and day-part ordering patterns.
- Translate observed patterns into practical, testable business recommendations.

## 3. Tool and Libraries Used

| Type | Name | Purpose |
|---|---|---|
| **Primary tool** | **Python** | Main environment used to perform the complete analysis |
| Python library | Pandas | Load CSV data, clean columns, handle data types, group data, and create summary tables |
| Python library | NumPy | Numerical calculations and IQR-based outlier flagging |
| Python library | Matplotlib | Create and save charts |
| Python library | Seaborn | Create statistical and categorical visualizations |

Only **Python** is listed as the project tool. The remaining items are Python libraries used by the Python analysis.

## 4. Dataset Description

The project uses the supplied file `Swiggy Food Delivery Data Analysis.csv`.

- **Rows:** 15,000
- **Columns:** 15
- **Missing values:** No missing values were found in the supplied CSV during the inspected quality check.
- **Order_ID duplicates:** No duplicate `Order_ID` values were found in the inspected dataset.
- **Date range:** To be confirmed from the dataset before publishing a specific period.
- **Dataset publisher/source URL:** Not supplied in the project archive; add the original source attribution if available.

### Dataset columns

| Column | Description |
|---|---|
| `Order_ID` | Unique order reference |
| `Customer_ID` | Customer reference |
| `City` | City associated with the order |
| `Restaurant_Name` | Restaurant associated with the order |
| `Food_Category` | Food category ordered |
| `Order_Date` | Date on which the order was placed |
| `Order_Time` | Time at which the order was placed |
| `Order_Value` | Order/basket value |
| `Delivery_Time` | Delivery duration, in minutes |
| `Rating` | Customer rating |
| `Payment_Method` | Payment method used |
| `Order_Status` | Order status |
| `Distance_km` | Delivery distance in kilometres |
| `Discount` | Discount value |
| `Delivery_Fee` | Delivery fee |

Currency values are displayed in Indian rupees (₹) in the notebook's analysis.

## 5. Data Cleaning and Preparation

The notebook follows a traceable cleaning workflow:

1. Loads the CSV using `pandas.read_csv()`.
2. Preserves the original data in `df_raw` and creates a working copy named `df`.
3. Removes leading/trailing whitespace from column names and text fields.
4. Checks missing values and exact duplicate rows.
5. Checks duplicate `Order_ID` values separately instead of automatically deleting them.
6. Converts `Order_Date` to a datetime data type.
7. Parses `Order_Time` using the `%H:%M` format.
8. Converts `Order_Value`, `Delivery_Time`, `Rating`, `Distance_km`, `Discount`, and `Delivery_Fee` to numeric data types.
9. Reports invalid or unparsed values after conversion.
10. Runs business-rule checks for non-positive order values, negative delivery times, ratings outside 1–5, negative distances, negative discounts, and negative delivery fees.
11. Removes exact duplicate rows from the working dataset; it does not automatically remove duplicate order IDs without investigation.
12. Creates analysis helper fields for weekday, hour, month, and day part.
13. Creates a delivered-orders subset for delivery-time and rating analysis so cancelled/returned orders are not mixed into delivered-order averages.

**Observed data-quality result:** The supplied CSV has 15,000 rows and no missing values. No duplicate `Order_ID` values were found. The notebook flags unusual values for review rather than assuming every flagged value is an error.

## 6. Exploratory Data Analysis

### A. Order and customer patterns

- Most ordered food categories.
- Top 10 restaurants by order count.
- Order volume by city.
- Payment-method distribution.
- Order-status distribution.

### B. Order value and city comparisons

- Order-value histogram with median reference line.
- Average and median order value by city.
- City-level order count, average delivery time, and average rating.
- NumPy IQR method to flag potential high-value orders for review.

### C. Delivery performance and customer satisfaction

- Order value versus delivery time for delivered orders.
- Delivery time versus customer rating for delivered orders.
- Correlation calculations for the selected numeric relationships.
- Average rating, delivery time, and order value by food category.
- City performance comparison using average order value, delivery time, rating, and order count.

### D. City and food-category comparisons

- City-by-category average order-value pivot table.
- City-by-category order-count table to provide context for sparse groups.
- Restaurant and city summary with order count, average rating, and average order value.

### E. Time-based ordering trends

- Orders by weekday.
- Orders by hour of day.
- Monthly orders split by order status.
- Food-category mix by day part: late night, morning, lunch, afternoon, dinner, and late evening.

## 7. Visualizations Generated

The notebook saves the following 15 chart images in the `outputs/` folder:

| No. | Output image | Visualization |
|---:|---|---|
| 1 | `01_categories.png` | Most ordered food categories |
| 2 | `02_restaurants.png` | Top 10 restaurants by order count |
| 3 | `03_cities.png` | Orders by city |
| 4 | `04_payments.png` | Payment-method preference |
| 5 | `05_status.png` | Order-status distribution |
| 6 | `06_order_value_distribution.png` | Order-value distribution |
| 7 | `07_city_avg_order_value.png` | Average order value by city |
| 8 | `08_delivery_relationships.png` | Order value/delivery time and delivery time/rating relationships |
| 9 | `09_category_ratings.png` | Average delivered-order rating by food category |
| 10 | `10_city_performance.png` | City performance comparison |
| 11 | `11_city_category_heatmap.png` | Average order value by city and food category |
| 12 | `12_weekday_orders.png` | Orders by weekday |
| 13 | `13_hourly_orders.png` | Orders by hour |
| 14 | `14_monthly_status.png` | Monthly orders by status |
| 15 | `15_daypart_category.png` | Food-category mix by day part |

## 8. Key Findings from the Supplied Dataset

The following values are documented in the supplied notebook and are based on its analysis of 15,000 orders:

### Order volume

- **Highest-order city:** Hyderabad — 1,574 orders.
- **Most popular food category:** North Indian — 2,402 orders.
- **Restaurant with the highest order count:** Punjabi Tadka — 634 orders.

### Spending patterns

- **Average order value:** ₹611.92.
- **Median order value:** ₹558.46.
- **Highest city average order value:** Chennai — ₹618.70.
- **Lowest city average order value:** Mumbai — ₹598.79.

### Delivery and ratings

- **Average delivery time for delivered orders:** 43.21 minutes.
- **Average rating for delivered orders:** 3.99 out of 5.
- **Correlation between delivery time and rating:** -0.389.
- **Correlation between order value and delivery time:** approximately 0.

The negative correlation indicates that longer delivery times tend to be associated with lower ratings in this dataset. It does not establish that delivery time alone causes a lower rating.

### Order status

- **Delivered:** 93.89%.
- **Cancelled:** 4.65%.
- **Returned:** 1.47%.

The dataset does not provide cancellation or return reasons, so root causes cannot be established from this file alone.

### Demand timing

- **Busiest weekday:** Tuesday — 2,207 orders.
- **Busiest hour:** 8 PM — 1,886 orders.
- **Next busiest hour:** 9 PM — 1,693 orders.

### City-level delivery experience

- **Lucknow:** lowest delivered-order average rating (3.96) and longest average delivery time (43.77 minutes).
- **Jaipur:** highest delivered-order average rating (4.01) and shortest average delivery time (42.71 minutes).

The differences in city averages are relatively small. Further order-level analysis is recommended before drawing operational conclusions.

### Data quality and outlier review

- No missing values were found in the supplied 15,000-row CSV.
- No duplicate `Order_ID` values were found.
- The IQR rule flagged **392 potentially high-value orders** for review. These records should not be automatically deleted; an IQR flag is not proof of an error.

## 9. Business Recommendations

Based on the observed patterns, the notebook suggests the following testable actions:

1. **Peak-hour readiness:** Test additional restaurant and delivery-partner readiness around 7–10 PM, especially around the 8 PM demand peak.
2. **City-level delivery review:** Inspect preparation time, distance, and order-level delays in Lucknow before running a controlled operational improvement pilot.
3. **Cancellation and return tracking:** Capture structured cancellation and return reasons in future data so the business can investigate root causes.
4. **Category and city growth experiments:** Consider controlled promotions or restaurant partnerships for the high-volume North Indian category and the relatively high average basket value observed in Chennai.
5. **Outlier validation:** Review the 392 IQR-flagged high-value orders against source records rather than deleting them automatically.

Recommendations are hypotheses for operational experiments. Their impact should be evaluated using a controlled comparison or A/B test where practical.

## 10. How to Run the Project

### Requirements

Python must be installed. The notebook uses the following Python libraries:

```bash
python -m pip install pandas numpy matplotlib seaborn jupyter
```

### Project files

Keep the CSV and notebook in the same project folder:

```text
Swiggy_Food_Delivery_Analysis/
│
├── README.md
├── Swiggy Food Delivery Data Analysis.csv
├── Swiggy_Food_Delivery_Analysis.ipynb
├── Swiggy_Food_Delivery_Analysis_Report.html
├── Sapphire IQ Swiggy Food Delivery Data Analysis.pdf
└── outputs/
    ├── 01_categories.png
    ├── 02_restaurants.png
    ├── ...
    └── 15_daypart_category.png
```

### Execution steps

1. Download or extract the project folder.
2. Open a terminal in the project folder.
3. Install the required libraries using the command above.
4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Swiggy_Food_Delivery_Analysis.ipynb`.
6. Run the notebook cells from top to bottom, or use **Kernel → Restart Kernel and Run All Cells**.
7. Review the printed summaries and charts.
8. Confirm the chart images are saved in `outputs/`.

## 11. Limitations and Responsible Interpretation

- The supplied archive does not identify the original dataset publisher or source URL. Add attribution if that information is available.
- The notebook's numerical findings describe this dataset; they should not be generalized to all Swiggy customers or all operating periods.
- Correlation does not prove causation.
- Cancellation and return reasons are not included in the supplied columns.
- IQR outlier flags require contextual review; they are not automatically data errors.
- The dataset's date coverage and collection methodology should be documented from the original source before making time-period or population-wide claims.

## 12. Future Improvements

- Add original dataset source attribution and a data dictionary.
- Add customer-level repeat-order and retention analysis if the data supports it.
- Investigate cancellation and return reasons after collecting those fields.
- Add more detailed delivery-distance and restaurant-preparation analysis if relevant data becomes available.
- Validate the observed delivery-time/rating relationship with additional variables and a suitable statistical approach.
- Add a reproducible environment file such as `requirements.txt`.
- Add a short project walkthrough and selected chart screenshots to the repository.

## 13. Portfolio Summary

**Swiggy Food Delivery Data Analysis | Python**

Analyzed 15,000 food-delivery orders using Python, Pandas, NumPy, Matplotlib, and Seaborn. Performed data-quality checks, data-type conversion, exploratory data analysis, group comparisons, correlation analysis, IQR-based outlier flagging, and visualization. Examined popular food categories and restaurants, city-wise order and spending patterns, payment methods, order statuses, delivery efficiency, customer ratings, and time-based demand. Generated 15 visualizations and developed data-backed recommendations for peak-hour readiness, delivery performance review, and customer experience improvement.

## 14. Suggested Resume Entry

**Swiggy Food Delivery Data Analysis | Python**

- Analyzed a 15,000-row food-delivery dataset using Python, Pandas, NumPy, Matplotlib, and Seaborn.
- Performed data cleaning, validation checks, exploratory data analysis, city/category comparisons, correlation analysis, and IQR-based outlier review.
- Created 15 visualizations to study order trends, restaurant/category performance, order value, delivery time, customer ratings, and peak ordering periods.
- Summarized key findings and proposed data-driven recommendations for delivery operations and customer satisfaction.

---

**Project status:** The supplied archive includes the dataset, analysis notebook, HTML report, PDF report, and generated chart images. The README documents the project contents and the findings recorded in the notebook. Verify the notebook by running all cells in your own Python environment before publishing updated results.
