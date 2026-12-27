# FUTURE_DS_02
Customer Retention and Churn Analysis using Python and Tableau
# Customer Retention & Churn Analysis

## Future Interns – Data Science & Analytics Internship
**Task 2 | 2026**

## Project Overview

This project analyses customer retention and churn patterns using the Telco Customer Churn dataset.

The objective is to understand which customer characteristics and subscription patterns are associated with customer churn and identify opportunities for improving customer retention.

## Project Objectives

- Calculate the overall customer churn rate.
- Analyse customer retention patterns.
- Identify factors associated with higher churn.
- Investigate customer tenure, contract types and payment methods.
- Identify high-risk customer segments.
- Develop actionable business recommendations.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Tableau Public

## Dataset

**Telco Customer Churn Dataset**

Source: [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The dataset contains 7,043 customer records and subscription-related information.

## Key Findings

- Overall customer churn rate: **26.54%**.
- New customers (0–12 months) had the highest churn rate at **47.44%**.
- Month-to-month customers had a churn rate of **42.71%**.
- Customers paying through electronic checks had a churn rate of **45.29%**.
- Fiber optic customers had a churn rate of **41.89%**.
- Customers without technical support had a churn rate of **41.64%**.
- Long-term customers (37–72 months) had a lower churn rate of **11.93%**.

## Business Recommendations

1. Improve onboarding and engagement for new customers.
2. Investigate incentives for customers to choose longer contracts.
3. Review the payment experience for electronic check users.
4. Investigate service quality and customer satisfaction among fiber optic users.
5. Improve access to technical support.
6. Review pricing and perceived value for customers with higher monthly charges.

## Tableau Dashboard

[View the Customer Retention & Churn Analysis Dashboard](https://public.tableau.com/views/CustomerRetentionChurnAnalysis_17984017727700/CustomerRetentionChurnAnalysis?:language=en-US&publish=yes)

## Limitations

- The dataset does not contain customer signup dates, so traditional signup-month cohort analysis was not possible.
- Eleven records had missing `TotalCharges` values and were excluded only from analyses requiring that field.
- The analysis identifies associations, not proven causes of churn.
- Customer segments may overlap.
- The project uses descriptive analysis and does not include a predictive machine learning model.

## Conclusion

The analysis highlights early customer tenure, contract type, payment method, internet service and technical support as important areas for investigating customer churn.

The findings can help businesses develop targeted retention strategies and improve customer experiences.

---

**Project completed as part of the Future Interns Data Science & Analytics Internship – Task 2.**
