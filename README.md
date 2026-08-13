# Task 3 - Retail Sales Data Cleaning & Outlier Analysis

## Project Overview

This project focuses on cleaning and validating a retail sales dataset.
The workflow includes data quality assessment, missing value handling,
duplicate detection, data type validation, outlier analysis, and
exploratory data analysis.

## Dataset

The dataset contains 2,000 retail sales transactions and 11 columns.

### Columns

- transactions_id
- sale_date
- sale_time
- customer_id
- gender
- age
- category
- quantiy
- price_per_unit
- cogs
- total_sale

## Data Cleaning Process

1. Loaded the raw retail sales dataset.
2. Checked dataset shape and column names.
3. Checked data types.
4. Identified missing values.
5. Checked duplicate records.
6. Converted numerical columns to appropriate data types.
7. Handled missing numerical values using median values.
8. Performed IQR-based outlier analysis.
9. Treated identified outliers.
10. Performed final data quality validation.
11. Performed exploratory data analysis.
12. Exported the cleaned dataset.

## Outlier Analysis

The IQR method was used for outlier detection on:

- age
- quantiy
- price_per_unit
- cogs
- total_sale

## Data Quality Validation

After cleaning:

- Missing values: 0
- Duplicate rows: 0
- Final dataset: 2,000 rows
- Final dataset: 11 columns

## EDA

The analysis includes:

- Category-wise sales
- Gender-wise sales
- Monthly sales trends

## Files

- `Retail_Sales.csv` - Raw dataset
- `Retail_Sales_Cleaned.csv` - Cleaned dataset
- `Data_Cleaning_Outlier_Analysis.ipynb` - Complete analysis notebook
- `README.md` - Project documentation

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Outcome

The raw retail sales dataset was cleaned, validated, analyzed for
outliers, and exported as a clean CSV suitable for further analysis
and visualization.