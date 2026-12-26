# Cost-Optimized Credit Risk Modelling

Predicts loan defaults and picks the decision threshold that loses the least money, rather than the one with the best accuracy. Course project for STATS 780 at McMaster University.

## The idea

Missing a borrower who defaults costs far more than turning away one who would have repaid. This project gives each mistake a dollar cost:

| Mistake | Assumed cost |
|---|---|
| Approving a loan that defaults | 60% of the loan amount + $200 collection cost |
| Rejecting a loan that would be repaid | 8% of the loan amount (lost profit) + $50 |

It then tries thresholds from 0.01 to 0.99 on the validation set and looks for the lowest total cost.

## Data

87,490 loans after cleaning, about 19% of them defaults, from the Loan Default Prediction dataset on Kaggle. The split is 40% train, 30% validation and 30% test, stratified by outcome.

## Results on the test set

| Model | Threshold | Recall on defaults | Precision on defaults | Accuracy |
|---|---|---|---|---|
| LightGBM | 0.32 | 0.86 | 0.34 | 0.66 |
| Logistic regression | 0.32 | 0.89 | 0.33 | 0.64 |

Both models catch most defaults but also flag many good loans. That is the trade the cost assumptions ask for. Logistic regression does about as well as LightGBM here.

## Files

- `Code.ipynb`: cleaning, models, threshold search and test results
- `Report.ipynb`, `Final_report.pdf`: the written report
- `presentation.pdf`: slides

To run `Code.ipynb`, download the dataset from Kaggle and save it as `Data_Train.csv` next to the notebook.

## Limitations

- The costs are assumptions, not figures from a lender.
- There is no comparison yet with the default 0.5 threshold, so the money saved is not measured.
- LightGBM was tested at 0.32, although validation picked 0.29.
- The report calls the logistic regression L1-regularized, but the code uses L2.
