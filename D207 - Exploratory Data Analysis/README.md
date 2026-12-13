# D207 – Exploratory Data Analysis

*Western Governors University, M.S. Data Analytics*

> Exploratory Data Analysis covers statistical principles supporting the data analytics life cycle. Students in this course compute and interpret measures of central tendency, correlations, and variation. The course introduces hypothesis testing, focusing on application for parametric tests, and addresses communication skills and tools to explain an analyst's findings to others within an organization.
>
> *WGU course description*

## Project: Admission Type and Readmission

Tests whether the way a patient was first admitted (emergency, elective or observation) is related to whether they were readmitted.

- **Chi-square test of independence**, chosen because both variables are categorical. Includes the reasoning for this choice over t-tests and ANOVA.
- **Result:** a p-value of 0.143, above the 0.05 threshold, so the test fails to reject the null hypothesis. The data shows no significant relationship between admission type and readmission.
- **Univariate and bivariate exploration** of continuous and categorical variables, with distributions and visualizations.

**Built with:** Python, pandas, SciPy, matplotlib, seaborn, Jupyter.

## Files

| File | Description |
|---|---|
| [Task 1 - EDA, Exploratory Data Analysis/D207PA1.ipynb](Task%201%20-%20EDA,%20Exploratory%20Data%20Analysis/D207PA1.ipynb) | Jupyter notebook with all code and narrative |
| [Task 1 - EDA, Exploratory Data Analysis/D207PA1.pdf](Task%201%20-%20EDA,%20Exploratory%20Data%20Analysis/D207PA1.pdf) | The notebook as a PDF report |
| [Course Materials/](Course%20Materials) | WGU-provided dataset and data dictionary |

## Competencies

- **Data interpretation** (4030.04.01): The graduate interprets central tendency, correlations, and variations to inform organizational decisions.
- **Conducting parametric testing** (4030.04.02): The graduate conducts parametric hypothesis testing.

---

[← All courses](../README.md)
