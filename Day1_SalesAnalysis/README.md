# CodeAlpha Internship – Task 1: Exploratory Data Analysis

## Project Overview

This project focuses on analysing a sample sales dataset using Python and Pandas. The objective is to understand sales data, calculate revenue, identify product performance, and perform basic data-quality checks.

## Objectives

- Understand and manipulate data using Pandas.
- Calculate revenue from product quantity and price.
- Identify products with the highest revenue.
- Analyse product sales quantities.
- Calculate total and average transaction revenue.
- Identify missing values and duplicate records.

## Technologies Used

- Python
- Pandas
- Google Colab
- CSV

## Dataset Description

The dataset contains 12 sample sales transactions with the following columns:

| Column | Description |
|---|---|
| Product | Name of the product |
| Category | Product category |
| Quantity | Number of units sold |
| Price | Price per unit |
| Revenue | Total revenue for the transaction |

Revenue was calculated using:

`Revenue = Quantity × Price`

## Analysis Performed

1. Created a Pandas DataFrame from sample sales data.
2. Calculated revenue for each transaction.
3. Identified the product generating the highest revenue.
4. Calculated total sales revenue.
5. Identified the product with the highest total quantity sold.
6. Calculated average transaction revenue.
7. Checked for missing values.
8. Checked for duplicate records.

## Results

| Analysis | Result |
|---|---:|
| Total transactions | 12 |
| Total revenue | ₹58,600 |
| Highest revenue product | Shoes |
| Highest product revenue | ₹25,000 |
| Highest quantity product | Shirt |
| Highest quantity sold | 18 |
| Average transaction revenue | ₹4,883.33 |
| Missing values | 0 |
| Duplicate records | 0 |

## Key Findings

- Shoes generated the highest revenue of ₹25,000.
- Shirts had the highest total quantity sold, with 18 units.
- Total revenue across all transactions was ₹58,600.
- The dataset contained no missing values or duplicate records.

## Project Files

- `code_alpha_day1.ipynb` – Google Colab notebook containing the Python code and analysis.
- `CodeAlpha_Day1_Sales.csv` – Sales dataset exported from the notebook.

## How to Run

1. Open the notebook using Google Colab.
2. Upload the CSV file if required.
3. Run the notebook cells in order.
4. Review the sales analysis and results.

## Internship

CodeAlpha Python Programming Internship – Task 1: Exploratory Data Analysis
