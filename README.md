# UPI Fraud Statistical Analysis

A Python-based statistical analysis project that explores UPI transactions to identify potential fraud patterns and statistical signals.

## Project Overview

This project analyzes UPI transaction data to understand differences between genuine and fraudulent transactions. It uses descriptive statistics, outlier detection, pattern analysis, and hypothesis testing to explore potential fraud signals.

## Objectives

- Analyze genuine and fraudulent UPI transactions.
- Identify unusual transaction amounts using statistical methods.
- Explore fraud patterns across transaction hours, directions, merchant categories, channels, and account types.
- Perform hypothesis testing to examine possible relationships with fraud.
- Develop business recommendations based on the findings.

## Dataset

**Dataset:** Indian Banking Transactions 2019–2024

| Description | Count |
|---|---:|
| Original records | 94,056 |
| Records after cleaning | 94,055 |
| UPI transactions analyzed | 26,405 |
| Genuine UPI transactions | 26,212 |
| Fraudulent UPI transactions | 193 |

**Overall UPI fraud rate: 0.73%**

The dataset was filtered to include UPI transactions for the main analysis. The dataset file is not included in this repository and must be obtained separately.

## Methodology

1. Data loading and understanding
2. Data cleaning and preprocessing
3. Descriptive statistical analysis
4. Outlier detection using the IQR method
5. Pattern analysis across transaction characteristics
6. Hypothesis testing using Welch's t-test and Chi-square tests
7. Statistical fraud signal identification
8. Business insights and recommendations

## Key Findings

| Factor | Highest observed category | Fraud rate |
|---|---|---:|
| Transaction hour | 13:00 | 1.19% |
| Transaction direction | Debit | 0.80% |
| Merchant category | Education | 1.01% |
| Transaction channel | POS Terminal | 1.10% |
| Account type | NRI | 0.94% |

### Hypothesis Testing Results

All five hypothesis tests returned p-values greater than 0.05. Therefore, the null hypotheses were not rejected at the 5% significance level.

The analysis did not establish statistically significant differences or associations for the factors tested.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## Repository Contents

- `UPI_Fraud_Statistical_Analysis.ipynb` – Complete analysis notebook, code, outputs, visualizations, findings, and recommendations.
- `README.md` – Project documentation.

## How to Run

1. Download the notebook from this repository.
2. Open Google Colab.
3. Obtain the dataset separately and upload it to the Colab environment.
4. Ensure the CSV file is named `indian_banking_transactions.csv`.
5. Run the notebook cells in sequence.

## Limitations

- The analysis is based on the available dataset.
- Only 193 fraudulent UPI transactions were identified.
- Observed patterns do not establish causation.
- Findings require validation using additional data before real-world deployment.
- The dataset's underlying provenance has not been independently verified.

## Conclusion

This project demonstrates how statistical methods can be used to explore potential UPI fraud signals and support data-driven transaction monitoring.

**Project Type:** Internship Project – Task 03
