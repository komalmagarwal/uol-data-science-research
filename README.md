# Data Science Research — GCSE Attainment and Deprivation

Final project for DSM020 (University of London Data Science & AI 
programme).

## Project

Investigates whether socioeconomic deprivation and school absence 
rates are significant predictors of GCSE attainment across English 
local authorities.

## Data

Three datasets merged on Local Authority Codes:
- GCSE attainment (% achieving 5 A*-C including English and Maths)
- School absence rates (2014)
- Index of Multiple Deprivation (IMD 2015)

Final dataset: 122 English local authority observations, fully clean.

## Approach

- Data loading with validation and error handling
- Cleaning pipeline with documented functions and docstrings
- Regression analysis of deprivation and absence as predictors
- Reproducible structure: data_raw / data_clean / outputs folders
- requirements.txt included for full reproducibility

## Key question

Do deprivation and absence rates reliably predict educational 
outcomes at local authority level in England?

## Stack

Python · pandas · NumPy · Matplotlib · seaborn · scikit-learn · 
Jupyter
