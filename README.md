# Task 9 – Exploratory Data Analysis (EDA) on House Sales Dataset

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) using Python on the House Sales dataset. The project involves understanding the dataset, inspecting data, handling invalid values, converting data types, performing feature engineering and preparing the dataset for further analysis.

## 2. Dataset Information

- **Dataset Name:** kc_house_data
- **Original Records:** 21,613
- **Original Columns:** 21
- **Final Records:** 21,613
- **Final Columns:** 27

The dataset contains house sales information, including price, bedrooms, bathrooms, living area, lot area, floors, waterfront, view, condition, grade, construction year, renovation year and location details.

## 3. Tools and Libraries Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Project Objectives

- Understand the structure of the dataset.
- Perform initial data inspection.
- Identify missing values.
- Handle invalid zero values.
- Convert the date column into datetime format.
- Perform feature engineering.
- Calculate price per square foot.
- Identify and remove duplicate records.
- Prepare the final dataset for further analysis.

## 5. Data Exploration

The following operations were performed:

1. Imported the required Python libraries.
2. Loaded the House Sales dataset using Pandas.
3. Displayed the first five records using `head()`.
4. Checked dataset information using `info()`.
5. Checked the number of rows and columns using `shape()`.
6. Generated statistical summaries using `describe()`.
7. Identified missing values using `isnull().sum()`.

## 6. Data Cleaning

### 6.1 Missing Value Handling

- Checked missing values in all columns.
- Used median values to fill missing numerical values wherever required.
- Verified the total number of missing values after handling.

**Result:** 0 missing values were reported.

### 6.2 Invalid Zero Value Handling

Identified invalid zero values in the following columns:

| Column | Zero Values |
|---|---:|
| Bedrooms | 13 |
| Bathrooms | 10 |

- Replaced zero values with NaN.
- Filled the replaced values using the median of their respective columns.

### 6.3 Date Conversion

Converted the `date` column from object format into datetime format using Pandas `to_datetime()`.

### 6.4 Duplicate Handling

- Checked duplicate records using `duplicated()`.
- Removed duplicate records using `drop_duplicates()`.

**Result:** 0 duplicate rows were found.

## 7. Feature Engineering

Created six additional columns to improve the dataset for further analysis.

### 7.1 Sale Year

Extracted the year from the date column.

### 7.2 House Age

Calculated the age of the house using the sale year and construction year.

**Formula:**

`House Age = Sale Year - Year Built`

### 7.3 Renovation Age

Calculated the number of years since renovation for renovated houses.

**Formula:**

`Renovation Age = Sale Year - Year Renovated`

For houses that were not renovated, the value is NaN.

### 7.4 Is Renovated

Created a binary column to identify whether a house has been renovated.

- 1 – Renovated
- 0 – Not Renovated

### 7.5 Price Per Square Foot of Living Area

Calculated the price per square foot based on the living area.

**Formula:**

`Price Per Sqft Living = Price / Sqft Living`

### 7.6 Price Per Square Foot of Lot Area

Calculated the price per square foot based on the lot area.

**Formula:**

`Price Per Sqft Lot = Price / Sqft Lot`

## 8. Data Validation Results

| Validation | Result |
|---|---:|
| Original Records | 21,613 |
| Original Columns | 21 |
| Missing Values After Handling | 0 |
| Zero Bedrooms Identified | 13 |
| Zero Bathrooms Identified | 10 |
| Duplicate Rows | 0 |
| Final Records | 21,613 |
| Final Columns | 27 |

## 9. Data Visualizations

All project visualizations are displayed below. The images are stored in the `images` folder of this repository.

### Visualization Gallery

<!-- Add one image entry for every visualization uploaded to the images folder. -->

<img width="644" height="470" alt="download" src="https://github.com/user-attachments/assets/a3cd6a27-eaf1-4d49-a07c-74cba9a2a0e2" />
<img width="658" height="470" alt="download" src="https://github.com/user-attachments/assets/26be2624-bac5-4b1a-925a-c224b606ee3e" />
<img width="644" height="470" alt="download" src="https://github.com/user-attachments/assets/52e15796-bedf-43ae-a3af-e904e11e5e96" />
<img width="644" height="470" alt="download" src="https://github.com/user-attachments/assets/158bb0a6-8753-4596-89c5-7e6118a8fee7" />
<img width="844" height="547" alt="download" src="https://github.com/user-attachments/assets/7ebf91a0-eaa3-43c4-b651-e2ca6fe5378f" />
<img width="988" height="547" alt="download" src="https://github.com/user-attachments/assets/dc921571-7ac1-4196-851f-15879c2246e7" />
<img width="678" height="547" alt="download" src="https://github.com/user-attachments/assets/41b13d03-677e-4b64-84b7-6d08c7ee43dd" />
<img width="939" height="701" alt="download" src="https://github.com/user-attachments/assets/5f151534-fae6-417c-93cd-c9c55a12b3d2" />


<!-- Continue adding image entries for all remaining visualizations using the same format. -->

## 10. Final Results

- Successfully explored the House Sales dataset.
- Identified and handled invalid zero values.
- Checked and handled missing numerical values.
- Converted the date column into datetime format.
- Created six new features.
- Checked and removed duplicate records.
- Prepared the final dataset containing 21,613 rows and 27 columns.

## 11. Conclusion

This project demonstrates the process of Exploratory Data Analysis using Python. Data inspection, cleaning, validation and feature engineering were performed on the House Sales dataset. The final dataset was prepared for further analysis and visualization.

## 12. Repository Structure

```text
EDA_TASK_9/
│
├── EDA_TASK_9.ipynb
├── kc_house_data.csv
├── README.md
│
└── images/
    ├── visualization_01.png
    ├── visualization_02.png
    ├── visualization_03.png
    ├── visualization_04.png
    └── (all remaining visualization images)
```
