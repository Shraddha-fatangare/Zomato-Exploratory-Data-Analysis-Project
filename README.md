# Zomato Exploratory Data Analysis

A Python-based Exploratory Data Analysis (EDA) project on a Zomato restaurant dataset. It explores restaurant categories, customer votes, ratings, approximate cost for two people, table-booking availability, and online-ordering patterns.

> **Note:** The analysis is limited to the 148 records in the supplied dataset.

## Project Overview

The project uses Python libraries to inspect, clean, analyze, and visualize restaurant data. Grouped summaries and charts are used to identify patterns in customer engagement, ratings, categories, and service options.

## Objectives

- Understand the structure and characteristics of the dataset
- Convert restaurant ratings into numeric values
- Standardize column names and rename the cost column
- Check for missing values and duplicate records
- Analyze categories based on votes, ratings, and approximate cost
- Explore table-booking and online-ordering availability
- Visualize patterns using suitable charts

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Description

The dataset contains **148 rows** and **7 columns**. Each row represents a restaurant record.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online-order availability |
| Book_Table | Table-booking availability |
| Rate | Restaurant rating in x/5 format |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## Data Cleaning

- Loaded the CSV file into a Pandas DataFrame
- Converted ratings from text (e.g. `4.1/5`) into numeric values
- Converted column names to lowercase
- Renamed the cost column to `approx_cost`
- Checked for missing values and duplicate records

**Results:**

- Missing values: 0
- Duplicate rows: 0
- Final dataset size: 148 rows × 7 columns

## Exploratory Data Analysis

The project answers these questions:

1. Which category receives the highest total customer votes?
2. How many restaurants offer table booking?
3. Which five restaurant records have the highest votes?
4. What is the relationship between ratings and votes?
5. Which category has the highest average rating?
6. Which category appears most frequently?
7. How are restaurant ratings distributed?
8. Which category has the highest average approximate cost for two?
9. Do ratings differ between restaurants with and without online ordering?
10. Which categories have the most records without online ordering?

## Visualizations Used

- Pie Chart
- Bar Chart
- Scatter Plot
- Count Plot
-
