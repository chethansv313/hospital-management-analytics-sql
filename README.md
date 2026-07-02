# Hospital Management Analytics System | PostgreSQL

## Project Overview

This project analyzes hospital operations and healthcare data using PostgreSQL. The objective is to generate meaningful insights related to patient admissions, hospital expenses, department performance, and healthcare resource utilization.

## Dataset Information

The dataset contains information about:

* Hospital Name
* Location
* Department
* Doctors Count
* Patients Count
* Admission Date
* Discharge Date
* Medical Expenses

## Database Design

### Table: HOSPITAL

| Column           | Data Type     |
| ---------------- | ------------- |
| HOSPITAL_NAME    | VARCHAR(100)  |
| LOCATION         | VARCHAR(100)  |
| DEPARTMENT       | VARCHAR(100)  |
| DOCTORS_COUNT    | INT           |
| PATIENTS_COUNT   | INT           |
| ADMISSION_DATE   | DATE          |
| DISCHARGE_DATE   | DATE          |
| MEDICAL_EXPENSES | NUMERIC(12,2) |

## SQL Concepts Used

* Aggregate Functions
* GROUP BY
* ORDER BY
* HAVING
* Date Calculations
* Subqueries
* Common Table Expressions (CTEs)
* Window Functions
* Business Analytics Queries

## Key Business Questions Solved

1. Total number of patients across all hospitals.
2. Average number of doctors per hospital.
3. Top departments with the highest patient count.
4. Hospital with the highest medical expenses.
5. Daily average medical expenses.
6. Longest hospital stay.
7. Total patients treated per city.
8. Average patient stay per department.
9. Department with the lowest number of patients.
10. Monthly medical expense reports.
11. Hospital ranking based on medical expenses.
12. Above-average expense analysis.
13. City-wise expense reporting using CTEs.

## Key Insights

* Identified hospitals with the highest healthcare spending.
* Analyzed patient distribution across departments.
* Evaluated hospital performance using medical expenses.
* Measured average patient stay duration.
* Generated monthly healthcare expenditure reports.

## Technologies Used

* PostgreSQL
* SQL

## Author

Chethan SV
