# Data-Cleaning-and-Preprocessing
Data Cleaning and Preprocessing using excel to handle missing values, duplicates, fix data types
## What your data contains:
Rows: 215
Columns: 25
Type: Customer / Employee Data

## Key Columns:
Customer ID
Name, Age, Gender
Country
Salary (raw + cleaned + INR converted)
Department
Rating
Join Date
Email / Phone

## Issues in Raw Data (VERY IMPORTANT)
Your dataset clearly shows:
Extra spaces in column names (customerid , join_date , email)
Missing values (NaN)
Salary in inconsistent formats
Mixed currency formats
Text + numeric combination (salary)

## Data Cleaning Steps (Excel)
Rename Column Headears
Handled missing values in - Age, Salary, Rating 
Remove dupliacated rows  
Standardized salary format
Extracted numeric salary values
Converted salary into INR
Created statistical columns:
Median salary
Quartiles (Q1, Q3)
IQR (Interquartile Range)
Identified outliers using IQR method
Fixed all data into correct Data Types.

## Data Transformation
Created new columns:
salary_number
salary_inr
Calculated:
Average rating
Median age
Standardized date formats
