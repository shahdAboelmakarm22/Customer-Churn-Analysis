# Customer Churn Exploratory Analysis (Python)

Exploratory data analysis of **7,043 telecom customers** to find out who churns and what the business can do about it.

**Tools:** Python · Pandas · NumPy · Matplotlib · Jupyter Notebook

![Churn by contract, tenure and payment](images/churn_contract_tenure_payment.png)

## Data cleaning
- `TotalCharges` was stored as text, with **11 blank values**. All 11 were brand-new customers (tenure = 0), so they were set to 0, not averaged.
- Checked for duplicates (none) and for outliers with the IQR method (none in tenure, monthly or total charges).
- Standardised categories (`SeniorCitizen` 0/1 → Yes/No, "No internet service" → No).
- Added features: tenure groups, number of services, and a numeric churn flag.

## Key insights
| Insight | Recommendation |
|---|---|
| **26.5% of customers churned**, taking **30.5% of monthly revenue** ($139K a month) with them. | Track churn monthly alongside revenue. |
| Month-to-month contracts churn at **42.7%**, against **11.3%** (1-year) and **2.8%** (2-year). | Incentivise longer contracts. |
| **47.4% churn in the first 12 months**, against 9.5% after 4 years. | Strong onboarding in the first 3 to 6 months. |
| Fiber optic (**41.9%**) and electronic-check payers (**45.3%**) churn the most. | Review fiber pricing and quality; push automatic payments. |
| No tech support or online security: about **31%** churn, against about **15%** with them. | Bundle support or security into fiber plans. |
| Month-to-month fiber customers in their first year: **13% of customers, 70.2% churn**. | Target them first with retention offers. |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Customer_Churn_Analysis.ipynb
```

## Data source
IBM Telco Customer Churn dataset: github.com/IBM/telco-customer-churn-on-icp4d
