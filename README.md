# Loan Prediction – Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on a Loan Prediction Dataset to understand applicant characteristics, financial information and factors associated with loan approval.

The analysis uses Python libraries to clean, explore, visualise and interpret the dataset.

## Objectives

- Understand the dataset structure.
- Handle missing values and duplicate records.
- Perform statistical analysis.
- Visualise numerical and categorical features.
- Analyse relationships between variables.
- Identify correlations and important factors associated with loan approval.

## Dataset Information

- **Dataset:** Loan Prediction Dataset
- **Records:** 614
- **Features:** 13
- **Target Variable:** Loan_Status

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Project Workflow

1. Dataset Selection and Loading
2. Understanding Dataset Structure
3. Missing Value and Duplicate Handling
4. Statistical Analysis
5. Univariate Analysis
6. Bivariate Analysis
7. Correlation Analysis
8. Identification of Important Insights
9. Final EDA Report

## Data Cleaning

Missing values were handled using:

- Mode imputation for categorical features.
- Median imputation for LoanAmount and Loan_Amount_Term.
- Mode imputation for Credit_History.

**Final dataset status:**
- Missing values: 0
- Duplicate records: 0
- Records retained: 614

## Key Findings

| Analysis | Result |
|---|---:|
| Total applicants | 614 |
| Approved applications | 422 |
| Rejected applications | 192 |
| Loan approval rate | 68.73% |
| Average applicant income | 5403.46 |
| Average loan amount | 145.75 |
| Male applicants | 502 |
| Female applicants | 112 |

## Visualizations
## Visualizations

The project includes the following visualizations:

1. **Applicant Income Distribution** – `results/applicant income.png`
2. **Loan Amount Distribution** – `results/loan amount.png`
3. **Loan Status Distribution** – `results/loan status.png`
4. **Gender Distribution**
5. **Marital Status Distribution**
6. **Education Distribution**
7. **Correlation Heatmap** – `results/correlation heatmap.png`

### Visualization Results

![Applicant Income Distribution](results/applicant%20income.png)

![Loan Amount Distribution](results/loan%20amount.png)

![Loan Status Distribution](results/loan%20status.png)

![Correlation Heatmap](results/correlation%20heatmap.png)

## Correlation Analysis

Important correlation values:

| Feature Relationship | Correlation |
|---|---:|
| ApplicantIncome – LoanAmount | 0.57 |
| Credit_History – Loan_Status | 0.54 |
| CoapplicantIncome – LoanAmount | 0.19 |

Credit history shows the strongest positive numerical correlation with loan approval among the numerical features.

## Conclusion

The EDA helped identify patterns and relationships in the Loan Prediction Dataset.

The analysis indicates that credit history is an important factor associated with loan approval. Applicant income and loan amount also show a moderate positive relationship.

This project provided practical experience in data cleaning, statistical analysis, data visualisation and exploratory data analysis.

## Author

**Deeksha**

GitHub: [deeksha19-rgb](https://github.com/deeksha19-rgb)
