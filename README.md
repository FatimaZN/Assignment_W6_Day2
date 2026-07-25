# Assignment_W6_Day2

Clean the Diamonds Dataset


# 💎 Diamonds Dataset Cleaning

A Python data cleaning project completed as part of the **Code to AI - Week 6 Day 2 Assignment**. The goal of this project was to repair a deliberately messy version of the Seaborn Diamonds dataset by cleaning text values, handling duplicates, converting data types, fixing dates, and standardizing column names.

---

# 📌 Project Overview

The original Diamonds dataset was intentionally modified to include common real-world data quality issues such as:

- 📝 Inconsistent capitalization
- ✂️ Extra whitespace
- 🔢 Numeric columns stored as text
- 📅 Dates stored as strings
- 📄 Duplicate rows
- 🏷️ Untidy column names
- ❌ Invalid price values

The objective was to clean the dataset step by step using **Python** and **Pandas** while documenting every stage of the cleaning process.

---

# 🛠️ Technologies Used

- 🐍 Python
- 🐼 Pandas
- 🌊 Seaborn
- 📓 Jupyter Notebook

---

# 📂 Dataset

The project uses a sampled version of the **Seaborn Diamonds Dataset** with artificial errors added for cleaning practice.

Dataset contained:

- 215 rows
- 7 columns

---

# ✅ Tasks Completed

### 🔍 Task 1 – Inspect the Dataset

- Printed dataset shape
- Displayed column names
- Checked data types
- Displayed the first five rows

---

### 📝 Task 2 – Identify Problems

Found several data quality issues including:

- Inconsistent capitalization
- Extra spaces
- Numeric values stored as strings
- Untidy column names
- Duplicate rows

---

### 📋 Task 3 – Create a Working Copy

- Created a copy of the original dataset
- Preserved the original data before cleaning

---

### ✨ Task 4 – Clean Text Columns

Cleaned:

- Diamond Cut
- Color Grade
- Clarity Level

Performed:

- Removed leading/trailing spaces
- Standardized capitalization
- Reduced unnecessary duplicate text categories

---

### 🗂️ Task 5 – Remove Duplicates

- Counted duplicate rows
- Removed duplicates
- Compared row counts before and after cleaning

---

### 🔢 Task 6 – Fix Numeric Columns

Converted:

- Carat Weight
- Price USD

Performed:

- Converted text to numeric values
- Handled invalid entries using `errors='coerce'`
- Filled missing prices with the median
- Calculated average price and average carat weight

---

### 📅 Task 7 – Clean Dates

- Converted Purchase Date into datetime format
- Extracted purchase month
- Counted purchases by month

---

### 🏷️ Task 8 – Tidy Column Names

Converted all column names into:

- lowercase
- underscore format

Example:

```
Diamond Cut
```

became

```
diamond_cut
```

---

### 📊 Task 9 – Row Count Report

Reported:

| Stage                     | Rows |
| ------------------------- | ---: |
| Original Dataset          |  215 |
| After Removing Duplicates |  200 |
| Final Clean Dataset       |  200 |

Remaining Missing Values:

```
0
```

---

### 💭 Task 10 – Reflection

Answered questions about:

- Why cleaning should happen before removing duplicates
- When filling missing values is appropriate
- Situations where missing prices should remain missing

---

# 📈 Findings

### 📌 Finding 1

Cleaning the text columns reduced **Diamond Cut** from **15 unique values to only 5**, showing how inconsistent capitalization and extra spaces create unnecessary categories.

### 📌 Finding 2

Removing duplicate rows reduced the dataset from **215 rows to 200 rows**, eliminating **15 duplicate records**.

### 📌 Finding 3

After converting numeric columns, the cleaned dataset contained **0 missing values**, making it suitable for further analysis.

---

# 📊 Final Dataset Summary

- ✅ 200 rows
- ✅ 7 cleaned columns
- ✅ No duplicate rows
- ✅ No missing values
- ✅ Numeric columns properly converted
- ✅ Dates converted to datetime
- ✅ Standardized column names

---

# 🚀 What I Learned

Through this project I learned how to:

- Inspect messy datasets
- Clean inconsistent text data
- Handle duplicate records
- Convert data types correctly
- Deal with missing values
- Standardize column names
- Prepare datasets for analysis

---

# 📁 Repository Structure

```
diamonds-dataset-cleaning/
│
├── README.md
├── diamonds_cleaning.ipynb
└── .gitignore
```

---

# 👨‍💻 Author

Fatima Zahra Narejo
