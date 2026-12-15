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


## Exploratory Data Analysis Using Excel

After preprocessing, Excel was used to summarize the dataset and explore patterns using formulas and Pivot Tables.

1. Pivot Table: Patient Records by Department

Purpose: Identify the distribution of patient records across hospital departments.

Pivot Table configuration:

Pivot Table Area

Field

Rows

department

Values

patient_id (Count)

Expected analysis:

- Compare patient counts across departments.

- Identify departments with higher patient volume.

- Understand department-wise service utilization.

2. Pivot Table: Average Treatment Cost by Department

Purpose: Compare average treatment expenses across departments.

Pivot Table configuration:

Pivot Table Area

Field

Rows

department

Values

treatment_cost (Average)

Expected analysis:

Identify departments with higher average treatment costs.

Compare healthcare expenses across departments.

Understand cost differences between services.

3 Pivot Table: High Cost vs Low Cost

Purpose: Understand the distribution of treatment cost categories.

Pivot Table configuration:

Pivot Table Area

Field

Rows

Treatment_Cost_Category

Values

patient_id (Count)

Expected analysis:

Count of High Cost records.

Count of Low Cost records.

Compare the distribution of treatment expenses.

## Power BI Data Transformation

After completing the initial Excel preprocessing, the dataset is prepared for importing into Power BI.

Power Query can be used for additional data transformation and validation.

Data Preparation Steps

- Import the cleaned Excel or CSV dataset into Power BI.
- Open Power Query Editor.
- Verify column names and data types.
- Check for missing values.
- Check for duplicate records.
- Validate numerical columns.
- Review date/time formatting.
- Create additional date-related columns if needed.
- Apply and close transformations.

 ## DAX Measures

The following DAX measures are planned for calculating key performance indicators in Power BI.

Replace Healthcare with the actual table name used in the Power BI model if necessary.

1. Total Patient Records

Total Patients =
DISTINCTCOUNT(Healthcare[patient_id])

2. Average Treatment Cost

Average Treatment Cost =
AVERAGE(Healthcare[treatment_cost])

3. Average Recovery Score

Average Recovery Score =
AVERAGE(Healthcare[recovery_score])

4. Average Length of Stay

Average Length of Stay =
AVERAGE(Healthcare[length_of_stay_days])

5. Average Readmission Risk

Average Readmission Risk =
AVERAGE(Healthcare[readmission_risk])

Format the readmission risk measure as a percentage.

 ## Power BI Dashboard Development

The main objective of the Power BI dashboard is to present the results of the analysis through interactive charts, KPI cards and filters.

1. Key Performance Indicators (KPI Cards)

The dashboard includes the following KPI measures:

KPI
Total Patient Records
Average Treatment Cost
Average Recovery Score
Average Length of Stay
Average Readmission Risk

## KPI Interpretation

Total Patient Records – 5K

The dataset contains 5,000 patient records. This KPI provides an overview of the total number of records included in the analysis.

Average Treatment Cost – 54.92K

The average treatment cost is approximately 54,920 units of the dataset's currency. This provides an overall understanding of treatment expenses.

Average Recovery Score – 74.72

The average recovery score is 74.72, representing the overall average recovery score recorded in the dataset.

Average Readmission Risk – 28%

The average readmission risk is 0.28, equivalent to 28%. This represents the average of the readmission risk values.

Average Length of Stay – 4.06 Days

Patients have an average recorded hospital stay of approximately 4.06 days.

 ## Data Visualizations

- Chart 1: Patient Records by Department

Visualization: Clustered Bar Chart

Y-axis: department

X-axis: Count of patient_id

Objective: Identify departments with higher patient volumes.

- Chart 2: Gender Distribution

Visualization: Donut Chart

Legend: gender

Values: Count of patient_id

Objective: Understand the gender distribution of patient records.

- Chart 3: Average Treatment Cost by Department

Visualization: Clustered Column Chart

X-axis: department

Y-axis: Average treatment_cost

Objective: Compare average treatment expenses across departments.

- Chart 4: Average Recovery Score by Treatment Type

Visualization: Clustered Bar Chart

Y-axis: treatment_type

X-axis: Average recovery_score

Objective: Compare average recovery scores among treatment types.

## Data Analysis and Insights

The dashboard is designed to provide insights into the following areas:

## Department Analysis

Patient volume comparison across departments.

Identification of departments with higher patient records.

Comparison of treatment expenses across departments.

## Patient Demographic Analysis

Gender distribution.

Age group distribution.

Regional patient distribution.

## Treatment Analysis

Treatment type frequency.

Average treatment costs.

Comparison of department-wise expenses.

## Healthcare Performance Indicators

Average recovery score.

Average readmission risk.

Average length of hospital stay.

## Dashboard Design
The dashboard was designed with a healthcare-inspired visual theme.

Design Elements:
- Teal and blue colour palette.
- Healthcare-themed background.
- KPI cards for important metrics.
- Bar, column, line and donut charts.
- Interactive slicers.
- One-page dashboard layout.
- The objective was to create a visually appealing and easy-to-understand dashboard.

  ## Conclusion

The Healthcare Patient Analytics Dashboard demonstrates the use of Microsoft Power BI to transform raw healthcare data into meaningful visual insights.
Through KPI cards, interactive slicers and multiple visualizations, the dashboard provides an overview of patient demographics, department-wise treatment expenses, treatment utilization, recovery scores, readmission risk and hospital stay duration.
This project helped develop practical knowledge of data visualization, DAX measures, data aggregation, interactive dashboard development and analytical thinking.

  
