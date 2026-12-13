# D206 – Data Cleaning

*Western Governors University, M.S. Data Analytics*

> Data Cleaning continues building proficiency in the data analytics life cycle with data preparation skills. This course addresses exploring, transforming, and imputing data as well as handling outliers. Learners write code to manipulate, structure, and clean data as well as to reduce features in data sets.
>
> *WGU course description*

## Project: Cleaning a Hospital Patient Dataset

Prepares a raw dataset of 10,000 hospital patients for later analysis, framed around the question: *which factors predict readmission within a month of discharge?*

- **Data quality assessment:** checks for duplicates, missing values (visualized with `missingno`), outliers and inconsistent formatting.
- **Cleaning:** imputes missing values, treats outliers, and re-expresses categorical variables, with each decision explained and its limitations discussed.
- **Principal component analysis (PCA)** on the continuous variables to see which ones carry the most variation. Initial days and total charge weighed most heavily on the first component.

**Built with:** Python, pandas, NumPy, SciPy, scikit-learn, matplotlib, seaborn, missingno, Jupyter.

## Files

| File | Description |
|---|---|
| [Task 1 - Data Cleaning/D206PA1.ipynb](Task%201%20-%20Data%20Cleaning/D206PA1.ipynb) | Jupyter notebook with all code and narrative |
| [Task 1 - Data Cleaning/D206PA1.pdf](Task%201%20-%20Data%20Cleaning/D206PA1.pdf) | The notebook as a PDF report |
| [Task 1 - Data Cleaning/medical_raw_data_clean.csv](Task%201%20-%20Data%20Cleaning/medical_raw_data_clean.csv) | The cleaned dataset |
| [Course Materials/](Course%20Materials) | WGU-provided raw dataset and data dictionary |

## Competencies

- **4030.3.1:** The graduate predicts potential obstacles in data analytics based on the quality of data provided.
- **4030.3.2:** The graduate prepares data for analysis to address organizational needs.
- **4030.3.3:** The graduate writes reusable code to manipulate and clean data in preparation for analysis.

---

[← All courses](../README.md)
