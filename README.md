# Loan Default Prediction

## Overview
This project investigates the relationship between borrower and loan characteristics
and the likelihood of loan default. The objective of my work was to explore,
clean and transform the dataset into a suitable format for machine learning models.

This project was completed as part of a university group assignment.
This repository contains only my individual contributions to the data exploration
and preprocessing stages.

## Technologies Used
- Python
- Apache Spark (PySpark and Spark MLlib)
- NumPy
- Matplotlib
- Jupyter Notebook

## Methodology
- Data quality assessment and missing value analysis.
- Data cleaning and median imputation.
- Feature engineering and text vectorisation.
- Outlier treatment using IQR-based winsorisation.
- Feature selection using Pearson correlation, variance inflation factor (VIF),
Cramer's V and mutual information.
- Categorical encoding, feature vector assembly and standardisation.
- Fitting preprocessing transformations on training data to minimise data leakage.

## Key Findings
- Interest rate had the highest mutual information score and the strongest
individual numeric correlation with loan default.
- Loan sub-grade had the strongest categorical association with loan defaults.
- Removing redundant loan amount variables reduced the VIF of monthly instalment from 48.95 to 1.59.
- The final preprocessing pipeline produced model-ready feature vectors for the training,
validation and test datasets.

## Dataset
The original dataset was provided as part of a university assignment and is not included in this repository.

## Repository Contents
- `Group_proj_Data_Exploration_MyPart.ipynb` - Data exploration, preprocessing, feature engineering and feature selection.
- The notebook represents an individual component of a larger group project and is not intended to be executed independently.
