Bumble Data Analysis Project 🐝📊


OVERVIEW

This project performs an exploratory data analysis (EDA) on a Bumble dating app dataset using Python.
The goal is to understand how zodiac signs, gender, and relationship status are associated with user engagement metrics.
The analysis is implemented in a Jupyter Notebook and follows a clear, step-by-step data analytics workflow.



PROJECT OBJECTIVES

Analyze engagement patterns across zodiac signs

Compare engagement levels by gender

Examine differences based on relationship status

Identify trends and anomalies in the dataset



DATASET INFORMATION

The dataset (bumble.csv) contains aggregated Bumble user data with the following key fields:

sign_clean – Cleaned zodiac sign values

gender – User gender (Male / Female)

status – Relationship status (Available / Married)

Engagement-related numerical values (averages per group)



Note: The dataset is anonymized and used strictly for educational and analytical purposes.

TOOLS AND LIBRARIES USED

Python

Pandas – Data manipulation and aggregation

NumPy – Numerical operations

Matplotlib & Seaborn – Data visualization

Jupyter Notebook



ANALYSIS WORKFLOW

Data Loading

Import dataset

Inspect structure and columns

Data Cleaning

Standardize zodiac sign values

Handle missing or unknown categories

Exploratory Data Analysis

Group-wise aggregation by zodiac sign

Gender-based comparisons

Relationship status comparisons

VISUALIZATION :

Comparative plots

Pattern identification across categories

Insights Generation

Identify high and low engagement groups

Interpret observable behavioral patterns

KEY FINDINGS

Engagement levels vary noticeably across zodiac signs

Female users show slightly higher average engagement compared to male users

Users marked as available generally have higher engagement than married users

The “Unknown” zodiac category shows unusually high values, indicating potential data quality bias

PROJECT STRUCTURE

Bumble-Data-Analysis

│── Bumble_Dataset.ipynb
│── bumble.csv
│── README.md


LIMITATIONS

The dataset is aggregated, not individual user-level data

No time-based (temporal) analysis is included

Results indicate associations, not causal relationships

Future Scope

Perform statistical hypothesis testing

Add time-series or cohort analysis

Build an interactive dashboard (Streamlit or Tableau)

Include additional features such as age or location (if available)



AUTHOR

Ashutosh Chandra


License

This project is intended for academic and learning purposes only.
