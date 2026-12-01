# SurveyLens : Public Survey & Opinion Data Explorer

## Project Overview

SurveyLens is a data exploration project based on the Stack Overflow Developer Survey 2025.

## Dataset Source

- Dataset: Stack Overflow Survey 2025
- Source: https://survey.stackoverflow.co/
- Files: data/results.txt

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Exploratory Data Analysis

- Dataset overview and structure
- Categorical data analysis
- Missing value analysis
- GroupBy Analysis
- Job satisfaction by education level
- Top 10 countries visualization
- Crosstab analysis of Education Level vs Employment Status
- Heatmap visualization of Education Level vs Employment Status
- Key insights

## How to Run

1. Clone or download the repository.
2. Install dependencies using pip install -r requirements.txt.
3. Open the notebook in VS Code or Jupyter Notebook.
4. Run all cells.

## Project Status

Week 1 – Dataset Exploration and Exploratory Data Analysis: Completed.

Week 2 - Data Cleaning & Feature Engineering — Completed

- Standardized inconsistent country categories.
- Handled missing values using appropriate strategies.
- Created experience-level categories using "pd.cut()":
  - Junior (1–5 years)
  - Mid-level (6–10 years)
  - Senior (more than 10 years)
- Applied One-Hot Encoding using "pd.get_dummies()" to Employment, EdLevel, and ExperienceLevel.
- Repeated group comparisons using cleaned data.
- Saved the cleaned dataset as "data/survey_clean.csv".
- Added a Country category validation test — Passed.
