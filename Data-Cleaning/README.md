📊 Employee Data Cleaning Project (Beginner)
📌 Project Overview

This project focuses on data cleaning, which is one of the most important steps in any data science or machine learning workflow.
The goal of this project is not to build a model, but to understand, apply, and document core data cleaning concepts using a realistic but simple employee dataset.

This project is designed as a hands-on learning exercise and follows a clear milestone-based approach.

📂 Dataset Description

The dataset contains employee records with the following columns:

Column Name	Description
EmployeeID	Unique employee identifier
Name	Employee name
Gender	Gender (inconsistent formats)
Age	Employee age
Department	Department name
Salary	Annual salary
ExperienceYears	Years of experience
JoiningDate	Date when employee joined

The raw dataset intentionally includes:

Missing values

Invalid entries

Duplicate records

Inconsistent categorical values

Date parsing issues

Extreme values

🎯 Learning Objectives

Through this project, I practiced:

Understanding missing data patterns

Cleaning numerical and categorical data

Identifying duplicates correctly

Handling invalid and inconsistent values

Parsing and validating dates

Detecting outliers using IQR

Performing final dataset validation

This project helped me learn the “why” behind each data cleaning step, not just the syntax.

🧩 Milestones Followed
✅ Milestone 1: Data Loading & Structural Inspection

Loaded dataset using pandas

Checked shape, columns, and data types

✅ Milestone 2: Missing Data Analysis (No Fixing)

Identified missing values per column

Calculated missing value percentages

✅ Milestone 3: Handling Missing Numerical Data

Cleaned invalid numerical values

Used median imputation for skewed data

Applied SimpleImputer for consistency

✅ Milestone 4: Handling Missing Categorical Data

Filled missing gender values using mode

Filled missing department values with a constant ("Unknown")

✅ Milestone 5: Duplicate Records

Identified duplicate rows

Understood why unique IDs prevent pandas from detecting duplicates automatically

✅ Milestone 6: Invalid & Inconsistent Values

Detected logically invalid ages

Converted them to missing values before imputation

✅ Milestone 7: Date Parsing & Logical Validation

Converted date columns using pd.to_datetime

Used errors='coerce' to handle invalid date formats

Analyzed NaT values after parsing

✅ Milestone 8: Outliers

Used the IQR method to detect outliers

Understood why certain columns did not produce outliers

✅ Milestone 9: Final Validation & Export

Re-checked missing values

Dropped irrelevant columns

Exported cleaned dataset for future use