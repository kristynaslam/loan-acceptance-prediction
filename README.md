# Predicting Personal Loan Acceptance

Which bank customers will accept a personal loan offer, and whom should the bank contact to get the most out of a
marketing campaign? This project builds and compares classification models on data for 1,700 bank customers and turns
the best model into a campaign decision.

## Key results

- **A small neural network works, a random forest works better.** A neural network with one hidden layer of two nodes
  reaches about 96% validation accuracy (a "nobody accepts" baseline reaches 72%). A random forest reaches 97.5% and is
  more accurate on 19 of 20 random data splits.
- **The model ranking was tested for robustness.** Repeating the analysis on 20 random train/validation splits shows
  that results on a single split move by about two percentage points, so small differences between models are noise.
- **Income, education and credit-card spending drive acceptance.** Acceptors earn on average about twice as much as
  non-acceptors.
- **Choosing whom to contact by expected profit pays off.** Under illustrative assumptions (10 EUR per contact,
  150 EUR per accepted loan), contacting the 223 customers ranked highest by the random forest reaches 189 of 192
  acceptors and earns about 26,100 EUR, compared with 22,000 EUR for contacting all 680 customers. The top 30% of
  customers contain 96% of all acceptors.
- **The same logic applies to risk detection.** When a missed case is much more costly than a false alarm (as in
  fraud, money-laundering or human-trafficking detection), the decision threshold drops and recall rises at the cost
  of precision. The analysis shows this trade-off explicitly.

![Validation accuracy over 20 random splits](images/robustness_splits.png)

![Cumulative gains chart](images/gains_chart.png)

## What is in this repository

| File | Content |
| --- | --- |
| `Personal_Loan_NN_extended.ipynb` | Full analysis with code, outputs and charts |
| `report.pdf` | Written report with results, interpretation and limitations |
| `images/` | Charts used in this README and the report |
| `requirements.txt` | Python packages needed to run the notebook |

## Methods

- Data preparation: dummy variables, 60/40 train/validation split, scaling fitted on training data only
- Neural networks (`MLPClassifier`) with different architectures and a grid search with 5-fold cross-validation
- Robustness check over 20 random splits
- Comparison with logistic regression, random forest and gradient boosting (accuracy and AUC)
- Permutation importance to explain which variables matter
- Profit-based decision threshold chosen on cross-validated training predictions, gains chart and cost sensitivity analysis

## Data

The dataset (1,700 customers, 11 predictors such as income, education, family size and credit-card spending, and a
0/1 outcome for whether the customer accepted the loan offer) was provided for study purposes and is not included in
this repository. A larger public version of the same "Universal Bank" data is available on Kaggle under the name
*Bank Personal Loan Modelling*; results on it will differ slightly. To run the notebook, place the data file as
`personal_loans.csv` next to the notebook.

## Limitations

The dataset is small and cleaner than real bank data; the cost and profit figures are assumptions; and the data show
who accepted an offer, not who accepted *because of* the campaign, which would require a controlled experiment.

## Authorship

The neural network baseline (notebook sections 1–7) was developed as part of a team project. The extended analysis
(sections 8–12) and the report are my own work.
