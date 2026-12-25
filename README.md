
# Healthcare Dataset Analysis

## Overview
This project explores patient admission records using a synthetic healthcare dataset.

## Objectives
- Analyze billing amounts.
- Explore patient age.
- Examine length of stay.
- Analyze test results (target label).
- Investigate correlations between features and test results.
- Compare hospitals.

## Dataset
**Source:** [Kaggle — Healthcare Dataset](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)

**Analysis period:** all years in the dataset

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Methods
- Data inspection and preparation
- Missing-value analysis
- Removal of duplicate rows (including rows that differ only in age) and negative billing amounts
- Descriptive statistics
- Correlation analysis
- Data visualization
- Hospital comparison

## Project Files
- `Healthcare_Project.ipynb` — Main notebook containing the analysis.
- `Healthcare_Analysis.csv` — Analysis output.
- `Healthcare_Statistics.csv` — Statistical results.

To run the notebook, download `healthcare_dataset.csv` from the source and place it in the same folder.

## Limitations
- The data is synthetic and does not support medical conclusions.
- The first and last years may be partial.
- Hospital rankings are based on very few patients per hospital.
- Correlation does not necessarily imply causation.
