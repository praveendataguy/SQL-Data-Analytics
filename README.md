# SQL Data Analytics Projects

A comprehensive suite of SQL scripts executing end-to-end exploratory data analysis (EDA), analytical aggregations, advanced windowing logic, customer profiling, and analytical reporting views.

---

## 📌 Repository Overview

This repository demonstrates structured SQL queries for analytical workflows, progressing from database initialization to business reporting views:

* **Database & Dimension Exploration:** Schema structural checks, range validation, and dimensional inspection.
* **Analytical Transformations:** Magnitude analysis, rankings, time-series changes, and cumulative metrics.
* **Advanced Analytics:** Data segmentation, performance evaluation, and part-to-whole calculations.
* **Reporting Views:** End-to-end analytical views for customer behavior and product performance.

---

## 📁 Script Execution Breakdown

| Order | Script File | Functional Description |
| :--- | :--- | :--- |
| **00** | `00_init_database.sql` | Database setup, schema instantiation, and table definitions. |
| **01** | `01_database_exploration.sql` | High-level data structure discovery and table metadata inspection. |
| **02** | `02_dimensions_exploration.sql` | Categorical and dimensional breakdown analysis. |
| **03** | `03_date_range_exploration.sql` | Temporal range bounds and date completeness checks. |
| **04** | `04_measures_exploration.sql` | Statistical summary metrics (AVG, SUM, MIN, MAX). |
| **05** | `05_magnitude_analysis.sql` | Measuring and comparing volume across entities. |
| **06** | `06_ranking_analysis.sql` | Window functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`) for top-N ranking. |
| **07** | `07_change_over_time_analysis.sql` | Trend analysis and period-over-period (PoP) comparison. |
| **08** | `08_cumulative_analysis.sql` | Running totals and cumulative aggregations over time windows. |
| **09** | `09_performance_analysis.sql` | Target vs. actual metric evaluations and performance variance. |
| **10** | `10_data_segmentation.sql` | Binning, bucket categorization, and customer/product grouping. |
| **11** | `11_part_to_whole_analysis.sql` | Percentage contribution and ratio analytics (`RATIO_TO_REPORT` style). |
| **12** | `12_report_customers.sql` | Customer-centric analytical reporting view script. |
| **13** | `13_report_products.sql` | Product performance and metrics reporting view script. |

---

