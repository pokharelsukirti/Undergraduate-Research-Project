# Investigation of Thyroid Disorder in Relation to Age

This repository contains the undergraduate research project report titled **"Investigation of Thyroid Disorder in Relation to Age"** submitted by Sukirti Pokharel to the Department of Statistics, Tri-Chandra Multiple Campus, Institute of Science and Technology, Tribhuvan University, Nepal, in partial fulfillment of the requirements for the Degree of Bachelor of Science (B.Sc.) in Statistics.

## Project Overview

Thyroid dysfunction is a critical public health concern globally and within Nepalese society. This hospital-based, cross-sectional study investigates the statistical association between age and the prevalence of thyroid disorders (TD)—specifically hypothyroidism and hyperthyroidism—among women aged 20–60 years. It evaluates key physiological indicators such as Thyroid Stimulating Hormone (TSH) levels and medication dosage across different age groups.

## Key Findings

- **Significant Association:** A Pearson’s Chi-Squared test revealed a statistically significant association ($\chi^{2}(1) = 4.317, p = 0.037$) between age brackets (20–40 vs. 40–60) and the presence of thyroid disorders, though the overall strength of association is weak (Cramer's V = 0.139).
- **Predictive Modeling:** Logistic regression demonstrated that age is a statistically significant predictor of thyroid dysfunction. The odds of developing a thyroid disorder increase by 3.38% per year, effectively doubling over a 20-year span (Odds Ratio $Approx 1.94$).
- **TSH and Severity:** Although aging is naturally associated with metabolic changes, no statistically significant differences in TSH levels or prescribed medication dosages were observed between the 20–40 and 40–60 age cohorts. This suggests that while age influences the *risk* of onset, it does not heavily impact *severity* or necessitate age-adjusted treatment thresholds within this demographic.
- **Iodine Context:** The study notes a potential environmental link regarding excessive dietary iodine intake in Nepal through the Universal Salt Iodization program, establishing a baseline context for the high prevalence of autoimmune-driven thyroid abnormalities in the region.

## Statistical Methodology

The analytical workflow was managed via Microsoft Excel and executed inside **R Studio** using the following methods:
1. **Descriptive Statistics:** Baseline sample profiling (Ethnicity, Educational Background, and Mean/Median TSH parameters).
2. **Chi-Square Test of Independence:** To assess baseline categorical associations.
3. **Logistic Regression Classifier:** Built on a 70:30 train-test data split to model binary disorder status based on continuous age values.
4. **Model Metrics:** Evaluation via Confusion Matrix, ROC Curve analysis (AUC = 0.635), and the Likelihood Ratio Test for goodness of fit ($p = 0.035$).
5. **Non-Parametric Tests:** Kolmogorov-Smirnov (K-S) test to differentiate underlying TSH distributions, and Wilcoxon Rank-Sum tests to compare sample medians across age brackets.

## Repository Contents

- `Research.pdf` - Full-text academic research project report.
- `README.md` - Project summary and repository documentation.

---
*Note: This paper was prepared in accordance with the academic guidelines and research standards of Tri-Chandra Multiple Campus, Tribhuvan University.* 

Merged
