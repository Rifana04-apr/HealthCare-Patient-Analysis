# 🏥 Healthcare Patient Analytics

## 📌 Project Overview
This project focuses on analyzing healthcare patient data using **Microsoft Excel and Power BI**. The main objective is to understand patient demographics, treatment costs, hospital visits, recovery scores and readmission risks through data cleaning, analysis and visualization.

## 📂 Dataset Information
- **Dataset Name:** Healthcare Patient Analytics
- **Source:** [Kaggle – Healthcare Patient Analytics Dataset](https://www.kaggle.com/datasets/abbas829/healthcare-patient-analytics-dataset)
- **Total Records:** 5,000
- **Total Columns:** 12
- **Data Format:** CSV

## 🛠️ Tools Used
- Microsoft Excel
- Microsoft Power BI
- Power Query

## 📊 Dataset Features

| Column | Description |
|---|---|
| patient_id | Unique patient identifier |
| visit_date | Date of patient visit |
| age_group | Patient age category |
| region | Geographical region |
| department | Hospital department |
| treatment_type | Type of treatment |
| visit_type | Type of hospital visit |
| length_of_stay_days | Duration of hospital stay |
| treatment_cost | Total treatment cost |
| recovery_score | Patient recovery score |
| readmission_risk | Patient readmission risk |

## 🧹 Data Preprocessing

The following data preprocessing activities are included in this project:

1. Checking missing and null values.
2. Identifying duplicate records.
3. Checking and correcting data types.
4. Checking inconsistent values.
5. Validating numerical values.
6. Identifying potential outliers using the IQR method.
7. Creating new columns for further analysis.

## 📈 Excel Analysis

The following activities are performed using Excel:
1. Missing Value Detection

Used the COUNTBLANK() function to identify missing values.

Checked missing values across all 12 columns.

No missing values were identified.

Formula:

=COUNTBLANK(A2:L5001)

2. Duplicate Detection

Used the Remove Duplicates feature.

Checked for duplicate records.

Checked patient IDs for uniqueness.

3. Data Type Formatting

Formatted date columns into the appropriate date format.

Checked numerical and text columns.

Ensured data types were suitable for analysis.

4. Inconsistent Value Checking

Checked categorical columns for inconsistent spelling and spacing.

Used Excel Find & Replace and text functions where necessary.

5. New Column Creation

Created additional columns to support further analysis.

Treatment Cost Category

Classified treatment costs into High Cost and Low Cost.

Used the MEDIAN() and IF() functions.

Formula:

=IF(J2<MEDIAN($J$2:$J$5001),"Low Cost","High Cost")

6. Pivot Table Analysis

- Patient count by department.
  
- Average treatment cost by department.

- High Cost vs Low Cost patient distribution.


