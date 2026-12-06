# UPI Fraud Statistical Signals Report

**Internship Project – Task 03**

## 1. Project Overview

This project uses statistical analysis to explore potential fraud patterns in UPI transactions from the Indian Banking Transactions 2019–2024 dataset.

The analysis includes descriptive statistics, outlier detection, pattern analysis, hypothesis testing, and business recommendations.

## 2. Project Objectives

- Compare genuine and fraudulent UPI transactions.
- Identify unusual transaction amounts using the IQR method.
- Explore fraud patterns across transaction characteristics.
- Apply statistical tests to examine possible associations with fraud.
- Suggest data-driven fraud monitoring recommendations.

## 3. Dataset Description

| Description | Records |
|---|---:|
| Original dataset | 94,056 |
| Records after cleaning | 94,055 |
| UPI transactions analyzed | 26,405 |
| Genuine UPI transactions | 26,212 |
| Fraudulent UPI transactions | 193 |

**Overall UPI fraud rate: 0.73%**

One record with a missing fraud label was removed. Missing loan-type values were handled using the categories `Not Applicable` and `Unknown`. The cleaned dataset was then filtered to include UPI transactions.

## 4. Statistical Methods

The following methods were applied:

1. Descriptive statistics
2. Interquartile Range (IQR) outlier detection
3. Group-based fraud pattern analysis
4. Welch's independent t-test
5. Chi-square tests of independence

## 5. Analysis and Findings

### 5.1 Transaction Amount Analysis

| Statistic | Genuine | Fraudulent |
|---|---:|---:|
| Mean | 1,346.68 | 1,273.42 |
| Median | 648.58 | 719.79 |
| Maximum | 97,084.96 | 16,480.89 |

The average amount was slightly lower for fraudulent transactions, while the median was higher. Transaction amount alone does not reliably distinguish fraudulent activity.

### 5.2 Outlier Detection

The IQR method identified:

| Transaction Type | Outliers | Percentage |
|---|---:|---:|
| Genuine | 2,422 | 9.24% |
| Fraudulent | 11 | 5.70% |

Outliers occurred in both transaction groups. An outlier should not automatically be considered fraudulent.

### 5.3 Fraud Pattern Analysis

The highest observed fraud rates in each analyzed category were:

| Factor | Category | Fraud Rate |
|---|---|---:|
| Transaction Hour | 13:00 | 1.19% |
| Transaction Direction | Debit | 0.80% |
| Merchant Category | Education | 1.01% |
| Transaction Channel | POS Terminal | 1.10% |
| Account Type | NRI | 0.94% |

These are descriptive observations and do not establish that these categories cause fraud.

## 6. Hypothesis Testing

A significance level of 0.05 was used.

| Factor | Statistical Test | P-value | Result |
|---|---|---:|---|
| Transaction Amount | Welch's t-test | 0.600868 | Not significant |
| Transaction Direction | Chi-square | 0.188376 | Not significant |
| Transaction Channel | Chi-square | 0.080102 | Not significant |
| Merchant Category | Chi-square | 0.941798 | Not significant |
| Account Type | Chi-square | 0.610573 | Not significant |

All p-values were greater than 0.05. Therefore, the null hypotheses were not rejected.

The expected-frequency checks for the four chi-square tests also passed: no expected cell frequency was below 5.

These results indicate insufficient statistical evidence of significant differences or associations in the tested factors. They do not prove that no relationship exists.

## 7. Business Recommendations

1. Monitor transaction patterns around 13:00, which had the highest observed fraud rate.
2. Review unusual activity involving POS terminal transactions.
3. Examine unusual patterns in education-related transactions.
4. Include debit transactions in routine monitoring.
5. Review unusual transaction patterns involving NRI accounts.
6. Continuously analyze new transaction data and update monitoring rules.
7. Use multiple transaction characteristics rather than relying on transaction amount alone.

These recommendations are intended to support further investigation, not automatic transaction blocking.

## 8. Conclusion

This project analyzed 26,405 UPI transactions and identified 193 fraudulent transactions, representing an overall fraud rate of 0.73%.

Descriptive analysis revealed several categories with relatively higher observed fraud rates. Outlier detection identified unusual transaction amounts in both genuine and fraudulent transactions.

However, hypothesis testing did not establish statistically significant differences or associations for the tested factors at the 5% significance level.

The project demonstrates how statistical methods can help explore potential fraud signals and support data-driven transaction monitoring.

## 9. Limitations

- The analysis is limited to the available dataset.
- Only 193 fraudulent UPI transactions were identified.
- Observed patterns do not establish causation.
- The findings require validation with additional data before real-world deployment.
- The dataset's underlying provenance has not been independently verified.

## 10. Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

**Project Type:** Internship Project – Task 03
