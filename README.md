# Student_Mental_Health_PowerBI
Interactive Power BI dashboard analyzing student mental health, featuring an ETL pipeline (Power Query) and Snowflake schema data modeling.

# Student Mental Health Analysis (Power BI & Data Warehousing)

## Project Overview
This Business Intelligence project focuses on analyzing the mental health of university students (based on the *Student Mental Health Dataset - IIUM*). The goal was to build an end-to-end analytical solution—from raw data extraction and transformation to dimensional modeling and interactive executive reporting.

The dashboard enables stakeholders to explore the prevalence of **depression, anxiety, and panic attacks** across different academic majors, genders, study years, and academic performance (CGPA).

## Data Engineering & Architecture
My primary responsibilities in this project included:
1. **ETL Process (Power Query):** 
   * Extracted raw survey data, handled missing/inconsistent entries, and standardized categorical variables (e.g., course names, CGPA ranges).
2. **Data Warehouse Modeling (Snowflake Schema):** 
   * Designed a normalized **Snowflake Schema** architecture to optimize data storage and analytical query performance.
   * Created dedicated **Fact Tables** (mental health indicators) and **Dimension Tables** (demographics, academic profiles, study years).
3. **Methodology & Reporting:** 
   * Defined the analytical framework and built KPI cards alongside comparative visualizations in **Power BI**.

## Key Insights from the Dashboard
* **Overall Prevalence:** Among the surveyed students, **34.7%** reported depression, **33.7%** experienced anxiety, and **32.7%** suffered from panic attacks.
* **Academic Performance (CGPA) Correlation:** Students with lower CGPA ranges (e.g., `2.50 - 2.99` and `3.00 - 3.49`) show significantly higher rates of reported depression compared to high-achieving students (`3.50 - 4.00`).
* **Course & Gender Breakdown:** Anxiety levels peak among students in specific technical and specialized courses (such as *BIT* at 80.0%), while gender distribution shows slightly higher overall depression rates among female students (38.7%).

---

## 🛠️ Tech Stack & Skills
* **BI & Visualization:** Power BI (DAX, Interactive Slicers, KPI Cards)
* **ETL & Data Prep:** Power Query
* **Data Modeling:** Dimensional Modeling, Snowflake Schema, Fact & Dimension Tables
