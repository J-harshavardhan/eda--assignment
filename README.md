# Exploratory Data Analysis (EDA) using the Tips Dataset

## Overview

This project demonstrates **Exploratory Data Analysis (EDA)** techniques applied to the **Tips dataset** using Python.
EDA is an essential step in the data analysis process that helps analysts understand data distributions, detect anomalies, and identify relationships between variables before applying statistical or machine learning methods.

The objective of this assignment is to analyze restaurant transaction data and interpret insights obtained from visualizations.

---

## Dataset Information

Dataset: **Tips Dataset**
Source: Seaborn Public Dataset Repository

Dataset Link:
https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv

The dataset contains **244 restaurant bills** recorded by a waiter over several months.
Each row represents a single dining transaction.

---

## Dataset Features

| Column     | Description                             |
| ---------- | --------------------------------------- |
| total_bill | Total bill amount in USD                |
| tip        | Tip amount given by the customer        |
| sex        | Gender of the bill payer                |
| smoker     | Indicates whether the table had smokers |
| day        | Day of the week                         |
| time       | Meal time (Lunch or Dinner)             |
| size       | Number of people at the table           |

---

## Objectives

The main objectives of this analysis are:

* Understand the distribution of bill amounts
* Detect potential outliers in restaurant transactions
* Compare bill distributions across different days
* Analyze the relationship between total bill and tip
* Examine differences between lunch and dinner tipping behavior

---

## Tasks Performed

### 1. Distribution Analysis

Histograms were created for the **total_bill** variable using two different bin sizes (5 bins and 20 bins) to analyze how bill amounts are distributed.

### 2. Outlier Detection

Box plots were used to compare the **distribution of total bill across different days**.
The **Interquartile Range (IQR) method** was applied to identify potential outliers.

### 3. Multi-Variable Analysis

An **interactive scatter plot using Plotly** was created to explore the relationship between:

* Total bill
* Tip amount
* Meal time (Lunch / Dinner)

Hover labels provide additional information such as **day and table size**.

---

## Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn
* Plotly
* Jupyter Notebook

---

## Project Structure

```
eda-assignment
│
├── EDA_Assignment_Harshavardhan.ipynb
└── README.md
```

---

## Key Insights

* The **total bill distribution is right-skewed**, meaning most bills fall within lower ranges with a few higher-value transactions.
* **Saturday shows the highest median total bill** compared to other days.
* Some days contain **outliers**, indicating unusually high restaurant bills.
* There is a **positive relationship between total bill and tip amount**.
* Dinner transactions generally involve **higher bills and tips compared to lunch transactions**.

---

## How to Run the Notebook

1. Clone this repository

```
git clone https://github.com/<yourusername>/eda-assignment
```

2. Open the notebook in **Jupyter Notebook or Google Colab**

3. Run all cells to reproduce the analysis and visualizations.

---

## Author

**Harshavardhan J**

---

## License

This project is created for **educational purposes and academic submission**.
