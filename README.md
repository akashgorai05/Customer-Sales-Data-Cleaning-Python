# End-to-End Customer Data Cleaning & EDA in Python

## 📌 Project Overview
Raw data collected from multiple sources often contains missing values, duplicate records, inconsistent text formatting, wrong data types, and extreme outliers. This project demonstrates a structured **6-step Data Cleaning and Exploratory Data Analysis (EDA) workflow** using **Python** on a messy customer dataset (`10,200 rows × 12 columns`), transforming it into a clean, reliable dataset (`8,989 rows`) ready for downstream analysis and BI reporting.

---

## 🛠️ Tools & Libraries Used
* **Language:** Python 3.13
* **Data Manipulation & Cleaning:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** VS Code (Jupyter Notebook Extension)

---

## 🧹 6-Step Data Cleaning Workflow

### 1. Data Inspection & Anomaly Detection
* Inspected dataset dimensions, column data types, and summary statistics using `.shape`, `.info()`, and `.describe()`.
* Identified key issues: `~10%` missing `customer_id` records, text strings inside `age` (e.g., `"54 years"`), inconsistent casing/whitespace in `gender`, `city`, and `country`, wrong `object` data types for date columns, and invalid values (e.g., `age = -10`, `age = 250`, negative `purchase_amount`).

### 2. Handling Missing Values (Imputation vs. Deletion)
* **Primary Key Filtering:** Dropped rows where `customer_id` was missing (`.dropna(subset=['customer_id'])`) to preserve entity integrity without losing `60%` of the dataset.
* **Numeric Extraction & Median Imputation:** Cleaned text suffixes from `age` entries and imputed missing values with the column **Median**.
* **Mode & Forward Fill Imputation:** Imputed missing values in `purchase_amount` with **Median**, categorical columns (`gender`, `city`, `country`, `feedback_score`) with **Mode**, and `last_purchase_date` using **Forward Fill (`ffill`)**.

### 3. Fixing Inconsistent Formatting
* Standardized `gender` by trimming whitespace (`.str.strip()`), converting to lowercase (`.str.lower()`), and mapping `'m'`/`'f'` to `'male'`/`'female'`.
* Cleaned extra spaces and unified text casing across `city` and `country` (standardizing variations like `'IND'` to `'india'`).

### 4. Handling Duplicates & Near-Duplicates
* Removed exact duplicate rows (`.drop_duplicates()`), which increased from `15` to `163` after standardizing text formatting.
* Resolved primary key near-duplicates on `customer_id` using `.drop_duplicates(subset=['customer_id'], keep='first')`, reducing the dataset to `9,000` unique customers.

### 5. Correcting Data Types
* Converted `age` to integer (`int64`) using `.astype('int64')`.
* Converted `signup_date` and `last_purchase_date` from string (`object`) to proper `datetime64` format using `pd.to_datetime()`.

### 6. Outlier Detection & Removal (Visual + Statistical Filtering)
* Visualized numerical distributions using **Boxplots** (`Matplotlib` & `Seaborn`) to detect extreme anomalies in `age` and `purchase_amount`.
* Filtered out extreme outliers beyond `±3 standard deviations` (`Z-score > 3` using Pandas/NumPy calculations), resulting in a final clean dataset of **`8,989` records**.

---

## 📊 Exploratory Data Analysis (Visualizations with Seaborn & Matplotlib)
Created visual charts on the cleaned dataset to inspect distributions, customer segments, and spending behavior:
* **Outlier & Distribution Checks:** Boxplots and Histograms comparing pre-cleaning vs. post-cleaning distributions of `age` and `purchase_amount`.
* **Category & Demographic Breakdown:** Countplots and Barplots analyzing customer distribution and total purchase amounts across `city`, `gender`, and `feedback_score`.

---

## 📂 Repository Structure
```text
├── messy_customer_sales_data.csv        # Raw dataset (10,200 rows)
├── cleaned_customer_data.csv            # Final analysis-ready dataset (8,989 rows)
├── Customer_Data_Cleaning_Python.ipynb  # Complete Python notebook with cleaning & Seaborn EDA charts
└── README.md                            # Project documentation
