# SaiKet-Business-Analysis-Internship
task is to explore and understand the Telco Customer Churn dataset before performing data cleaning and exploratory data analysis.
# Task 1: Understanding the Dataset

**Project**: Customer Segmentation Visualization & Advanced Analysis  
**Organization:** SaiKet Systems  
**Domain:** Business Analysis  
**Tools:** Python, Pandas, NumPy, Jupyter Notebook

## Objective
The objective of this task is to explore and understand the Telco Customer Churn dataset before performing data cleaning and exploratory data analysis.

## Dataset Description
The dataset contains 7,043 customer records and 21 columns, including customer demographics, subscribed services, contract details, payment methods, monthly charges, total charges, and churn status.

## Tasks Performed
1. Loaded the dataset using Pandas.
2. Displayed the first 10 records using `head(10)`.
3. Checked dataset dimensions using `shape`.
4. Identified column data types using `dtypes`.
5. Checked missing values using `isnull().sum()`.
6. Identified duplicate records using `duplicated()`.

## Key Findings
- Total Records: 7,043
- Total Columns: 21
- Numerical Columns: 3
- Object Columns: 18
- Pandas-detected Missing Values: 0
- Duplicate Records: 0

**Data Observation:** The TotalCharges column contains 11 blank string entries that require further investigation during data cleaning.

## Skills Gained
- Data Loading
- Dataset Exploration
- Data Type Identification
- Missing Value Detection
- Duplicate Detection
- Data Understanding

## Conclusion
Successfully explored the customer churn dataset and identified its structure, attributes, and potential data quality issues. This initial exploration provides a foundation for the next stage of the project: Data Cleaning.

## Repository Structure
```text
Task-1-Understanding-the-Dataset/
│
├── dataset.csv
├── task1_dataset_understanding.ipynb
└── README.md
```

**Internship:** SaiKet Systems Business Analysis Internship
