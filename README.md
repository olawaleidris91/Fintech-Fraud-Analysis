# Fintech Transaction Fraud & Risk Analysis

## Project Overview

This project analyses fraudulent transactions in a synthetic banking dataset to identify patterns in transaction categories, transaction amounts, and merchant activity.

The goal is to understand where fraudulent transactions are concentrated and highlight areas that may require closer monitoring.

## Business Questions

The analysis focuses on three main questions:

1. Which transaction categories have the highest fraud rates?
2. How do transaction amounts differ between fraudulent and legitimate transactions?
3. Which merchants have higher concentrations of fraudulent transactions?

## Tools Used

- **Python:** Data cleaning, exploration, analysis and calculations.
- **Power BI:** Dashboard development and data visualisation.

## Key Findings

- Leisure recorded the highest fraud rate at approximately 94.99%, followed by Travel at 79.40%.
- The average fraudulent transaction amount was approximately 530.93, compared with 31.85 for legitimate transactions.
- Some merchants recorded particularly high fraud rates, highlighting areas that may require further investigation.
- Fraudulent transaction counts varied across customer age groups and gender categories.


## Recommendations

Based on the findings, the following actions are recommended:

- **Prioritise high-risk categories:** Apply closer monitoring to categories with unusually high fraud rates, while considering their transaction volumes.
- **Strengthen merchant monitoring:** Investigate merchants with consistently high fraud rates and large numbers or values of fraudulent transactions.
- **Review high-value transactions:** Consider additional verification for unusually large transactions, as fraudulent transactions had considerably higher average amounts.
- **Improve transaction monitoring:** Use transaction patterns and historical fraud indicators to support early identification of suspicious activity.
- **Monitor customer segments:** Continue reviewing fraud activity across age groups and gender categories without treating transaction counts alone as evidence of higher individual risk.


## Dashboard

The Power BI dashboard presents the key findings through transaction KPIs, category fraud rates, transaction amount comparisons, merchant analysis, and customer demographic breakdowns.

![Fintech Fraud Analysis Dashboard](Images/Fintech-Fraud-Analysis.png)


## Conclusion

The analysis revealed differences in fraud patterns across transaction categories, transaction amounts, and merchants. Although fraudulent transactions represented only 1.21% of the total transaction volume, some categories and merchants recorded considerably higher fraud rates.

The findings provide useful insights into areas that may require closer monitoring and can help a fintech company improve its transaction monitoring and fraud prevention strategies.


## Dataset

The project uses the BankSim synthetic banking transaction dataset.

**Source:** [BankSim1 – Kaggle](https://www.kaggle.com/datasets/ealaxi/banksim1)

The dataset is not included in this repository. Download it from Kaggle before running the notebook.

## How to Run the Project

1. Download the dataset from the Kaggle link above.
2. Open `Python/Fintech_Fraud_Analysis.ipynb` in Jupyter Notebook.
3. Run the notebook and provide the location of the downloaded CSV file when prompted.
4. Follow the notebook to perform the data cleaning and analysis.
5. Open the Power BI report in the `PowerBI` folder. If prompted, update the data source to your locally generated cleaned dataset.


## Notes

- BankSim is a synthetic dataset, not a record of actual live banking transactions.
- The original dataset does not confirm a currency. USD is used as an assumed presentation currency for the dashboard.
- Merchant IDs are used instead of actual merchant names.


## Author

Olawale Idris  
Data Analyst | Business Intelligence
