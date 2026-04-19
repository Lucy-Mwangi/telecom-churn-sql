# Telecom Customer Churn Analysis (MySQL)

A SQL analysis project built around a real-world telecom dataset 
from Kaggle, focused on understanding why customers leave and 
which profiles are most at risk.

---

## Background

I picked this dataset because customer churn analysis is one of 
the most requested skills in data analyst job postings. I wanted 
to work with real, messy data and practice the full workflow of cleaning, analysing, and drawing 
conclusions that actually mean something to a business.

The dataset contains 7,043 telecom customers with 21 columns 
covering demographics, services subscribed, contract type, 
monthly charges, and whether they churned.

Source: Kaggle — Telco Customer Churn by BlastChar

---

## What I Cleaned

The most interesting data issue was in the TotalCharges column. 
I had to import it as text because 11 rows contained blank values 
that would have broken a numeric import. Before fixing anything, 
I investigated why those blanks existed and found all 11 
customers had zero tenure, meaning they had just signed up and 
hadn't been billed yet. 

I fixed it in two steps: set the blanks to NULL first, then 
converted the column to DECIMAL. Deleting those rows would 
have been wrong 

I also converted the SeniorCitizen column from 0/1 integers 
to a readable Yes/No label, and trimmed whitespace across 
all key columns.

---

## What I Analysed

- Churn rate by contract type
- Churn rate by internet service type
- Average monthly charges and tenure — churned vs stayed
- High-paying customers who churned (subquery)
- Customer risk segmentation using CASE WHEN bucketing
- Full churn risk profile combining contract, internet 
  service and senior citizen status

---

## Key Findings

The highest-risk customer profile is a non-senior on a 
month-to-month fiber optic contract, churning at 53.2% — 
more than 1 in every 2 customers. The same fiber optic 
customer on a one-year contract churns at only 19.5%. 
Contract conversion, not product improvement, is the 
single highest-impact retention strategy available 
to this business.

What surprised me most was the risk segmentation result: 
67.7% of customers flagged as High Risk had already churned. 
The model identified the right people  the remaining 315 
still-active High Risk customers represent the most urgent 
retention opportunity, paying an average of 81.36 per month.

Churned customers also paid more than loyal ones — 74.44 
vs 61.27 average monthly charge. This is not a price 
problem. Customers paying premium prices left because 
they did not feel they were getting premium value.

---

## How to Run It

1. Install MySQL 8.0 and MySQL Workbench
2. Connect to your local instance
3. Go to Server > Data Import
4. Select telecom_churn_analysis.sql
5. Click Start Import
6. Run USE telecom_churn; and explore
7. Run SELECT * FROM vw_churn_risk_profile
---

## Tools Used

MySQL 8.0, MySQL Workbench
Dataset: Kaggle — Telco Customer Churn by BlastChar
