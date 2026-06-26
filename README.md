# Telecom Customer Churn Analysis 📊

Customers leaving (churning) is one of the biggest problems for any telecom company — it's
far cheaper to keep an existing customer than to win a new one. In this project I dug into
data from a fictional California telecom (7,043 customers) to figure out *who* is leaving,
*why*, and what the company can actually do about it.

## What I did

- **Explored the data** to spot patterns behind churn (contracts, tenure, charges, services).
- **Cleaned it up** — fixed the `Total Charges` column, handled missing values, and dropped
  ID/location columns plus leakage columns that would have let the model "cheat."
- **Built a churn prediction model** using a Random Forest, then tuned it and handled the
  class imbalance (only ~27% of customers churn).
- **Segmented customers** with K-Means into three groups so retention efforts can be targeted.

## What the data told me

- **Contract type matters most.** Month-to-month customers churn far more than people on
  1- or 2-year contracts.
- **The first few months are the danger zone.** Most churn happens early in a customer's life.
- **Fiber optic and electronic-check customers** leave more often than others.
- **No tech support = higher churn.**

## The model

A tuned Random Forest (with balanced class weights) reaches about **77% accuracy** and,
more importantly, **~74% recall on churners** with an **AUC of 0.85** — meaning it actually
catches most of the customers who are about to leave, which is the whole point.

The top churn drivers it found: tenure, total/monthly charges, contract type, fiber optic
service, and electronic-check payments.

## Customer segments

K-Means grouped customers into three practical buckets:

- **Budget Loyal** — low spend, been around a while, low risk.
- **High Risk New** — newer customers with high churn probability (focus retention here).
- **Loyal Premium** — long-tenure, high-value customers worth protecting.

## Recommendations

- Nudge month-to-month customers toward 1-year contracts with small incentives.
- Invest in onboarding and early-life rewards during months 1–6.
- Keep a close eye on the "High Risk New" segment.

## Tech stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn (Random Forest, K-Means)

## Files

- `telco_customer_churn_analysis.ipynb` — full analysis, visualizations, and modeling.
- `Telco_customer_churn.xlsx` — the dataset.

## Dataset

Telco customer churn: IBM dataset — https://www.kaggle.com/datasets/yeanzc/telco-customer-churn-ibm-dataset
