# Hospital Operations and Billing Analysis

Healthcare analytics portfolio project exploring hospital billing, utilization, and patient demographic patterns using Python, DuckDB SQL, and Tableau.

## Project Overview

This project analyzes a synthetic hospital admissions dataset to identify patterns in billing amounts, insurance provider contributions, hospital length of stay, and admission characteristics.

The goal was to simulate the type of exploratory analysis and dashboard development commonly performed in healthcare analytics, revenue cycle, and hospital operations roles.

## Tools Used

- Python (pandas)
- DuckDB SQL
- Tableau Public
- Visual Studio Code

## Business Questions Answered

1. Which medical conditions have the highest average billing amounts?
2. Which insurance providers account for the highest total billed amounts?
3. How does average length of stay vary by admission type?
4. How does billing amount vary by age group?
5. Are there differences in admission types by gender?

## Data Preparation

- Standardized patient names to title case
- Converted admission and discharge dates to datetime format
- Created a `Length of Stay` variable
- Created age group categories for demographic analysis
- Exported a cleaned analytic dataset for Tableau

## Dashboard

Interactive Tableau dashboard available here: https://public.tableau.com/app/profile/caroline.lamb2500/viz/HospitalOperationsandBillingAnalysis/HospitalOperationsandBillingAnalysis

## Key Insights

- Average billing amounts were relatively consistent across medical conditions.
- Total billed amounts were similar across major insurance providers.
- Average hospital stays were approximately 15.5 days across admission types.
- Billing amounts were broadly consistent across age groups.
- Admission type distributions were nearly identical between genders.

## Repository Structure

- `input/` – Raw data
- `program/` – Python notebook and analysis code
- `output/` – Cleaned data and summary tables
- `README.md` – Project documentation

## Skills Demonstrated

- Data cleaning and preprocessing
- SQL querying and aggregation
- Window functions
- Healthcare business analysis
- Dashboard design and visualization

## Reproducibility

The analysis was performed in a Python virtual environment using pandas and DuckDB. The Tableau dashboard was created from the cleaned dataset exported to the `output/` folder.