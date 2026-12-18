# OOT-Streaming-Viewership-Analysis
# OTT User Engagement & Subscription Analysis

## Overview
This project performs exploratory data analysis (EDA), data cleaning, and visualisation on a dataset of 2,000 OTT streaming platform user records (`Marissa_Joanna_Hylton.xlsx`). The notebook explores user demographics, subscription tiers, monthly fees, viewing habits, and genre preferences.[cite: 1]

## Dataset Summary
* **Rows & Columns:** 2,000 records across 9 columns (1,900 unique rows after removing duplicates)
* **Key Features:** `User_ID`, `Month`, `Subscription`, `Language`, `Device`, `Genre`, `Episodes_Watched`, `Monthly_Fee`, and `User_Age`[cite: 1]

## What This Notebook Does

### 1. Data Loading & Inspection
* Imports core Python libraries (`numpy`, `pandas`, `matplotlib`, `seaborn`).
* Loads the Excel dataset and inspects its structure, data types, and missing values using `df.info()` and `df.isnull().sum()`.[cite: 1]

### 2. Data Cleaning
* **Numerical Columns:** Imputes missing values in `Episodes_Watched`, `Monthly_Fee`, and `User_Age` with their respective medians.
* **Categorical Columns:** Replaces missing entries in `Language` and `Device` with `"Unknown"`.
* **Duplicates:** Checks for and removes duplicate records using `df.drop_duplicates()`, reducing the row count from 2,000 to 1,900.[cite: 1]

### 3. Feature Engineering & Analysis
* **High Engagement Filtering:** Isolates 462 power users who watched more than 150 episodes.
* **Annual Revenue Estimation:** Creates a new `Estimated_Annual_Fee` column (`Monthly_Fee * 12`).
* **Genre-Wise Pricing:** Groups records by `Genre` to calculate the average `Monthly_Fee` (ranging from ~₹366.51 for Documentary to ~₹400.57 for Comedy).[cite: 1]

### 4. Data Visualisation
* **Line Plot:** Median User Age across different months.
* **Box Plot:** Distribution and spread of `Monthly_Fee` across content genres (`Action`, `Comedy`, `Documentary`, `Sci-Fi`, `Thriller`).
* **Scatter Plot:** Relationship between `Monthly_Fee` and `Episodes_Watched`.[cite: 1]

## Tech Stack
* **Python 3**
* **Pandas & NumPy** for data manipulation and cleaning
* **Matplotlib & Seaborn** for data visualisation[cite: 1]

## How to Run
1. Upload the Excel file (`Marissa_Joanna_Hylton.xlsx`) to your Google Colab environment or local working directory.
2. Open the notebook and run all cells sequentially to reproduce the cleaning steps, summary tables, and charts.[cite: 1]
