# Amazon Product Data Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA) on an Amazon product dataset using Python. The aim is to understand product information, clean the dataset, explore individual variables, and identify relationships between product prices, discounts, ratings, and review counts.

## Dataset

The notebook uses a dataset named `amazon.csv`.

The expected columns include:

- `product_id`
- `product_name`
- `category`
- `discounted_price`
- `actual_price`
- `discount_percentage`
- `rating`
- `rating_count`

**Note:** The dataset file is not included in this repository by the notebook itself. Add `amazon.csv` separately if you want others to run the analysis.

## Tools and Libraries

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

### Stage 1: Data Understanding

- Loaded the Amazon dataset.
- Viewed the first and last 10 records.
- Checked the number of rows and columns.
- Examined column names and data types.
- Generated statistical summaries.
- Identified unique product categories and products.
- Classified numerical and categorical columns.

### Stage 2: Data Cleaning

- Checked missing values.
- Identified duplicate records and repeated product IDs.
- Removed exact duplicate rows.
- Kept one listing per product ID for product-level analysis.
- Removed currency symbols, commas, and percentage symbols.
- Converted price, discount, rating, and rating-count columns into numeric values.
- Checked missing values again after conversion.

### Stage 3: Univariate Analysis

- Identified the most common product category.
- Calculated the average product rating.
- Identified the highest-rated and lowest-priced products.
- Calculated the average discounted price.
- Found the highest discount percentage.
- Visualized rating and price distributions.
- Identified the most frequent rating.
- Listed the top 10 products by rating count.

### Stage 5: Multivariate Analysis

- Analyzed discounted price, discount percentage, and rating together.
- Compared product categories based on average prices and ratings.
- Identified categories with high discounts and low ratings.
- Calculated correlations between numerical variables.
- Visualized correlations using a heatmap.
- Identified strongly correlated numerical feature pairs.

**Note:** The uploaded notebook contains Stages 1, 2, 3, and 5. Stage 4 is not present in the notebook.

## Key Observations

Based on the observations documented in the notebook:

- Product ratings are generally positive, with ratings clustered around 4.1.
- Most products have ratings of 4.0 or above.
- Product prices are right-skewed, meaning a small number of expensive products increase the average price.
- Price, discount percentage, and rating do not show strong relationships.
- Discounted price and actual price have a strong positive correlation (approximately 0.96).
- Other numerical variable pairs show comparatively weak correlations.

## How to Run the Project

1. Download or clone this repository.
2. Open `Product_Data_Analysis_shubhashree_(1).ipynb` in Google Colab or Jupyter Notebook.
3. Upload the `amazon.csv` dataset to the Colab Files section.
4. Make sure the dataset filename matches the filename used in the notebook.
5. Run the notebook cells in order, from top to bottom.
6. Review the tables, charts, and analysis results.

## Project Structure

```text
Amazon-Product-Data-Analysis/
│
├── Product_Data_Analysis_shubhashree_(1).ipynb
├── amazon.csv
└── README.md
```

## Project Objective

To apply Python-based data analysis techniques to an Amazon product dataset and gain insights into product pricing, discounts, ratings, categories, and customer review counts.

---

**Project:** Amazon Product Data Analysis  
**Domain:** Data Analytics  
**Language:** Python
