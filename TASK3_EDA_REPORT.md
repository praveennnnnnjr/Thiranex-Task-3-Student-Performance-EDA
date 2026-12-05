# Task 3 EDA Report

## Dataset and scope
UCI Student Performance dataset, Portuguese-course file (`student-por.csv`), 649 instances and 33 attributes. The dataset concerns secondary-school student achievement in two Portuguese schools.

## Questions explored
1. What does the final-grade (G3) distribution look like?
2. How do average final grades vary across weekly study-time categories?
3. How are absences and previous class failures associated with final grades?
4. Which numeric variables have the strongest correlations with G3?
5. How do selected categorical groups compare descriptively?

## Method
The notebook downloads the official UCI archive, checks data quality, calculates descriptive statistics, creates histograms/boxplots/scatterplots and a correlation heatmap, and exports summary tables.

## Findings
Run `notebooks/Task_3_Student_Performance_EDA.ipynb` to generate dataset-specific values and figures. The report intentionally does not invent numerical findings before the dataset is downloaded and analyzed in the notebook.

## Limitations
- Observational dataset: associations do not prove causes.
- The Portuguese-course file is analyzed; the Mathematics file is not merged into this project.
- G1 and G2 are prior-period grades and are strongly connected to final grade G3.
