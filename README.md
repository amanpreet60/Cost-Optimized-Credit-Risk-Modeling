# Finance & Risk Analytics AI Project

This project develops AI-powered financial risk models and analytics dashboards using Kaggle datasets.
It covers data cleaning, feature engineering, model training, and deployment on Azure ML.

## Phases
1. Data Acquisition & Cleaning
2. Feature Engineering
3. Model Training & Evaluation
4. MLflow Experiment Tracking
5. Azure ML Deployment
6. Streamlit / Power BI Visualization

## Tech Stack
- Python (pandas, scikit-learn, xgboost)
- MLflow + Databricks
- Azure ML
- Streamlit / Power BI
- Git + VS Code

## Author
Aman

Given your background (ML/AI, scientific computing, wanting to challenge yourself, dealing with large datasets, etc), I’d suggest:

Start with FinBench because it gives you a benchmark structured dataset for multiple risk types, allowing you to test models and maybe extend features.

Then move to a richer setting (e.g., combine firm‐level distress dataset + external macro indicators) to build a more advanced model (e.g., time-series forecasting, multi-modal).

If you’re interested in text + numeric modalities (since you’ve done NLP projects), incorporate the synthetic text dataset (gretel) to explore risk‐factor extraction from documents (e.g., 10-K filings) and blend with numeric predictors.

For a big challenge project, pick a corporate risk dataset, collect additional features (balance sheet & cash flow items), do feature engineering (you like that), and build a pipeline (maybe your own feature-engineering class with fit/transform) and deploy a model for prediction of distress.


ID: Unique ID
Asst_Reg: Value of all the assets registered under the borrowers name
GGGrade: Grant Group Grade
Experience: Total year of work experience of the borrower
Validation: Validation status of the borrower
Yearly Income : Total yearly income of the borrower
Home Status: Borrower living status
Unpaid 2 years : No. of times the Borrower has defaulted in last two years
"Already
Defaulted : Number of other loans the borrower was default"
Designation : Designation of Borrower
Debt to Income : Debt to Income ratio
Postal Code : Postal code of borrower
Lend Amount : Total funded amount to borrower
"Deprecatory
Records: An entry that may be considered negative by lenders because it indicates risk and
hurts your ability to qualify for credit or other services"
Interest Charged : Interest charged on total amount
Usage Rate: Processing Charges on the Loan Amount
Inquiries: Inquiries in Last 6 Months
Present Balance: Current balance in the borrower account
Gross Collection: The gross amount payable by way of Settlement or judgment in respect of the Claims, excluding any costs
Sub GGGrade: Sub Grant Group Grade
File Status: Status of the loan file
State: State to which borrower belong
Account Open: Total number of open accounts in the name of Borrower
Total Unpaid CL: Unpaid dues on all the other loans
Duration: Duration for the amount is funded to borrower
Unpaid Amount: Unpaid balance on the credit card
Reason: Reason for loan application
Claim Type: Amongst all Application type what is the borrower Claim Type
I - Individual Account , J - Joint Account"
Due Fee: Charges incurred if the payment on loan amount is delayed
Loan/No Loan: Target Variable