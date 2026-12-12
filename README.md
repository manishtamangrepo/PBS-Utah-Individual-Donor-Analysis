# PBS Utah Donor Analytics & Predictive Modeling

**IS 6813-001 | Fall 2026 Capstone Project | Master of Science in Business Analytics**

**Project:** PBS Utah – Donor Prediction and Fundraising Prioritization  
**Individual Portfolio:** Manish Tamang  
**Tools:** R, RStudio, R Markdown, Tidyverse, dplyr, ggplot2, Ranger, XGBoost

---

## 1. Project Overview

This project focuses on using data analytics and predictive modeling to help PBS Utah improve donor identification and fundraising prioritization.

PBS Utah faces an estimated annual funding gap of approximately **$2 million**. Its Major Gifts team has limited time and resources to research every constituent and identify individuals with the potential to increase their contributions.

PBS Utah maintains extensive constituent, donation, campaign, membership, and audience-engagement information across multiple systems. However, these data sources are not fully utilized to prioritize potential donors.

The objective of this project was to explore historical donor behavior, identify patterns associated with higher-value giving, and develop a predictive approach that could help the Development team prioritize donor outreach.

The project combines exploratory data analysis (EDA), data integration, feature engineering, predictive modeling, and donor ranking to support more informed fundraising decisions.

## 2. Business Problem and Objectives

The central business question:

**How can PBS Utah use historical donor and engagement data to identify and prioritize individuals with the potential to increase their future contributions?**

Key objectives:

- Integrate and analyze donor information from multiple data sources.
- Identify patterns in historical donations, donor demographics, and engagement.
- Understand donation recency, frequency, and monetary contribution patterns.
- Identify characteristics associated with higher-value historical donors.
- Develop predictive models to identify potential donor upgrades.
- Generate ranked donor prospects to support fundraising prioritization.

The intended outcome is a decision-support tool that helps fundraising staff focus their attention on promising prospects. The model does not automatically contact donors or replace the Development team's final decisions.

## 3. Data Sources – Nine Datasets

The EDA used **nine source data files provided for the PBS Utah project**. These datasets cover constituent information, payment transactions, campaign participation, PBS Passport viewing, and fundraising operations.

| # | Data File | Description |
|---|---|---|
| 1 | `constituents_w_memberships.csv` | Constituent profiles, demographic information, classifications, and membership attributes. |
| 2 | `campaign_codes.csv` | Campaign code reference information and communication classifications. |
| 3 | `unite_payments.txt` | Historical payment transactions from the UNITE system. |
| 4 | `team_approach_legacy_payments.txt` | Historical payment transactions from the Team Approach system. |
| 5 | `campaign_members.txt` | Campaign participation, exposure, and response information. |
| 6 | `passport_viewing.txt` | PBS Passport viewing activity, including viewing years and genres. |
| 7 | `cultivation.csv` | Donor prospect cultivation activity and status information. |
| 8 | `officer_portfolios.csv` | Fundraising officer portfolio information. |
| 9 | `soft_credits.csv` | Soft-credit records associated with constituent giving relationships. |

**Data scope:** The EDA integrated these nine datasets into an analytical dataset containing approximately **196,167 unique constituent records and 41 variables**.

The two primary payment systems provided approximately 2.92 million transaction records:

- UNITE: 1,722,698 payment records.
- Team Approach: 1,202,857 historical payment records.

The Team Approach data primarily covers historical giving through June 2020, while UNITE contains payment records beginning in July 2020.

The predictive modeling notebook directly loads the UNITE payment and constituent membership files to construct donor-level historical features and prediction targets.

## 4. Individual Contributions and Analytical Work

My individual portfolio focuses on exploratory data analysis and predictive modeling within the broader PBS Utah capstone project.

### A. Exploratory Data Analysis (EDA)

The EDA focused on understanding donor characteristics, historical giving behavior, data quality, and constituent engagement.

Key analytical activities included:

- Loading and examining all nine datasets.
- Assessing missing values, duplicate records, and data consistency.
- Exploring constituent demographics, age, geography, and classifications.
- Analyzing historical payment transactions from UNITE and Team Approach.
- Examining donation recency, frequency, and monetary contributions (RFM).
- Analyzing sustainer membership and recurring giving patterns.
- Exploring campaign participation and response activity.
- Examining PBS Passport viewing behavior.
- Evaluating constituent ID matching and integrating data into a constituent-level analytical dataset.
- Identifying potential predictive features for future donor prioritization.

### B. High-Value Donor Identification

One important part of the EDA was determining a meaningful threshold for identifying higher-value donors.

Initially, we explored a **$1,200 annual giving threshold**. However, only a very small number of donors met that threshold, making it difficult to conduct meaningful comparisons between donor groups.

We therefore used **$1,000 in cumulative historical UNITE giving** as an exploratory threshold for identifying higher-value historical donors.

Among 71,642 constituents with matched UNITE payment records:

- 2,821 donors (3.94%) had contributed at least $1,000 cumulatively.
- These donors accounted for approximately 28.9% of recorded giving.
- The top 10% of donors accounted for approximately 46.5% of cumulative recorded contributions.

This threshold was used for descriptive donor segmentation, not as an official PBS Utah major-donor classification.

### C. Key EDA Findings

The analysis identified several meaningful differences between higher-value historical donors and other donors.

| Finding | Higher-Value Donors ($1,000+) | Other Donors |
|---|---:|---:|
| Sustainer membership | 78.2% | 36.5% |
| Campaign engagement coverage | 86.8% | 56.4% |
| PBS Passport viewing coverage | 95.4% | 80.5% |

Additional findings:

- Average age among higher-value donors was approximately 66.8 years, compared with 64.4 years among other donors.
- Approximately 82.49% of constituents were located in Utah.
- Historical giving was highly concentrated among a relatively small proportion of donors.
- Donation recency, frequency, cumulative giving, sustainer membership, campaign engagement, and Passport viewing emerged as potentially useful indicators for further modeling.

These findings represent observed associations and do not establish that engagement activities cause higher donations.

## 5. Predictive Modeling

Following the EDA, predictive modeling was developed to identify donors with the potential to increase their annual contributions.

The modeling process included:

1. Loading and validating constituent and UNITE payment data.
2. Establishing payment eligibility criteria.
3. Engineering donor-level historical giving features.
4. Calculating donation recency, frequency, historical contribution amounts, and donor tenure.
5. Creating historical donor snapshots.
6. Developing chronological training, validation, and testing datasets.
7. Comparing multiple predictive approaches.
8. Evaluating model performance using classification and donor-ranking metrics.
9. Generating a ranked list of potential donor upgrades.

### Modeling Target Clarification

The modeling notebook initially explored predicting individual donors making a single gift of at least $1,000.

However, the final modeling analysis focused on a different and broader objective: identifying donors whose previous annual giving was below $250 but who could contribute at least $250 during the following 12 months.

Therefore, the final predictive model measures potential donor upgrades to the $250 annual-giving level. It should not be interpreted as a validated model for predicting $1,000+ major gifts.

### Models Compared

Four approaches were evaluated:

- Historical Giving Baseline
- Logistic Regression
- Random Forest
- XGBoost

**XGBoost achieved the strongest validation performance** and was selected for final testing.

### Final Model Performance

On the independent test dataset representing July 2024 through June 2025, XGBoost achieved:

| Evaluation Metric | XGBoost |
|---|---:|
| Precision@500 | 12.8% |
| Recall@500 | 8.48% |
| Lift@500 | 8.82 |
| ROC-AUC | 0.7248 |
| PR-AUC | 0.0535 |

For comparison, validation Precision@500 was:

| Model | Precision@500 |
|---|---:|
| XGBoost | 17.6% |
| Random Forest | 16.8% |
| Logistic Regression | 12.6% |
| Historical Giving Baseline | 4.4% |

Among the 500 highest-ranked donors in the final test, XGBoost identified 64 donors who reached the $250 annual-giving threshold, compared with 23 using the historical-giving baseline.

This represents **41 additional qualifying donors**, or approximately 2.8 times the number identified by the baseline.

### Important Predictive Features

Feature-importance analysis identified the following leading predictors:

- Donation recency: 26.32%
- Largest historical gift: 24.32%
- Total historical giving: 13.68%
- Giving during the previous 12 months: 10.42%

These results highlight the importance of historical giving behavior when identifying potential donor upgrades.

## 6. Business Value and Recommendations

The project demonstrates how historical fundraising information can be transformed into actionable donor insights.

Potential business benefits include:

- More systematic identification of potential donor upgrades.
- Better prioritization of fundraising outreach.
- More efficient use of the Development team's time.
- Improved understanding of donor giving patterns.
- A data-driven starting point for donor segmentation and prospect evaluation.

The modeling analysis generated a ranked list of **68,797 prospective donors** based on available donor records as of June 30, 2026.

The recommended approach is to initially review the highest-ranked prospects, particularly the top 500, and combine model rankings with existing donor relationships and fundraising staff expertise.

A controlled pilot would help PBS Utah evaluate whether model-guided outreach improves donor upgrade rates, contributions, and fundraising return on investment.

## 7. Limitations and Considerations

Several limitations should be considered before operational implementation:

- The $1,000 cumulative EDA threshold is exploratory and is not an official major-donor classification.
- The final predictive model targets $250 annual giving, not major gifts.
- Organizational contributions can substantially influence historical giving totals and should be evaluated separately from individual giving.
- Missing values and inconsistent coverage exist across campaign, Passport, and soft-credit datasets.
- Duplicate records and constituent matching require careful validation.
- Predictive probabilities require further calibration.
- Model performance may change over time, as demonstrated by the difference between validation and final testing performance.
- Predictive rankings do not guarantee future donations or prove that outreach will cause increased contributions.

The final fundraising decisions and donor outreach strategies remain the responsibility of PBS Utah.

## 8. Technical Skills Demonstrated

This project demonstrates practical experience in:

- **Data Analytics:** Exploratory data analysis, descriptive statistics, and donor segmentation.
- **Data Preparation:** Data cleaning, transformation, integration, and validation.
- **R Programming:** R, RStudio, R Markdown, Tidyverse, dplyr, and ggplot2.
- **Feature Engineering:** RFM analysis, historical giving patterns, and donor-level aggregation.
- **Machine Learning:** Logistic Regression, Random Forest, and XGBoost.
- **Model Evaluation:** ROC-AUC, PR-AUC, Precision@K, Recall@K, and Lift@K.
- **Business Analysis:** Translating analytical results into practical fundraising recommendations.
- **Decision Support:** Developing prioritized donor lists to support business decisions.

## 9. Repository Contents

The repository is intended to document my individual analytical work and provide reproducible project documentation.

```text
PBS-Utah-Donor-Prediction/
│
├── README.md
│
├── EDA.Rmd
├── EDA.html
│
├── Modeling.Rmd
├── Modeling.html
│
├── figures/
│
└── data/
    └── Private source datasets (not committed to public GitHub)
```

The R Markdown files contain the analytical code, while the rendered HTML reports present the analysis, visualizations, and findings.

**Data privacy:** The original PBS Utah datasets contain constituent and potentially sensitive donor information. Raw donor records, personal information, addresses, contact details, and identifiable transaction data should not be uploaded to a public GitHub repository without explicit authorization. Only approved documentation, code, aggregate findings, and appropriately anonymized outputs should be shared.

## 10. Conclusion

The PBS Utah capstone demonstrates how business analytics and predictive modeling can help organizations make better use of existing donor information.

Through the integration and exploration of nine datasets, the project identified meaningful relationships between historical giving, recurring donations, campaign engagement, and audience viewing activity.

The predictive modeling analysis further demonstrated that XGBoost outperformed the historical-giving baseline in identifying donors who reached the $250 annual-giving target during the subsequent year.

Most importantly, the project illustrates how raw organizational data can be transformed into meaningful insights and prioritized prospect lists that support more informed fundraising decisions.

This work strengthened my practical experience in data integration, exploratory analysis, feature engineering, machine learning, model evaluation, and translating analytical findings into business recommendations.

---

## Project Team

- **Manish Tamang**

**Course:** IS 6813-001 – Fall 2026 Capstone  
**Project Sponsor:** PBS Utah
