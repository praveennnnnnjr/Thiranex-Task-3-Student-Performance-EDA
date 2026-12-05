# Task 3: Exploratory Data Analysis - Student Performance

An end-to-end EDA project using the UCI Student Performance dataset.

## Objective
Explore student final-grade patterns and relationships with selected school and study-related attributes using statistical summaries, visualizations and correlation analysis.

## Dataset
- Source: UCI Machine Learning Repository, Student Performance (dataset 320).
- Course file used: Portuguese language course, `student-por.csv`.
- Official dataset page: https://archive.ics.uci.edu/dataset/320/student-performance
- The UCI dataset describes 649 students and 33 attributes in the Portuguese-course file.
- The notebook downloads the official archive at runtime. The source dataset is not committed to this repository.

## Analysis
- Data types, missing values, duplicates and descriptive statistics.
- Final grade (G3) distribution.
- Study-time categories compared with final grades.
- Absences and previous failures compared with grades.
- Correlation analysis for numeric attributes.
- Group summaries for selected categorical variables.

## Run
```bash
pip install -r requirements.txt
jupyter notebook
``
Open `notebooks/Task_3_Student_Performance_EDA.ipynb` and run all cells. Internet is needed for the first dataset download.

## Outputs
Charts are saved under `visualizations/`; summary CSVs are saved under `reports/`.

## Interpretation note
This is descriptive EDA. Correlation and group differences do not establish causation. G1 and G2 are earlier-period grades and are closely related to G3 by dataset design.
