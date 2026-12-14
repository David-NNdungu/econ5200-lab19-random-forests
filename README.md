# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective

I compared tree-based models on California Housing and examined how their predictions and feature importance should be interpreted.

## Methodology

- I corrected a comparison that evaluated the random forest on training rows while evaluating the other models on test rows.
- I compared impurity importance with test-set permutation importance and explained why predictive importance does not establish causation.
- I tuned a forest using three-fold cross-validation, then compared Ridge, the default forest, the tuned forest and XGBoost on the same test rows.
- I interpreted XGBoost SHAP summaries and completed three individual-prediction waterfall charts.
- I used ChatGPT to help complete the analysis and prepare a reusable SHAP summary function. I checked the function against the supplied reference calculations for three models. All 48 numbers and all three feature orders matched in round 1.

## Key Findings

The forest’s reported training R² was 0.9735. Its corrected test R² was 0.8046, compared with 0.6228 for a single tree and 0.5759 for Ridge.

| Model | Test RMSE ($100,000 units) | Test R² |
|---|---:|---:|
| Ridge | 0.7455 | 0.5759 |
| Random Forest (default) | 0.5060 | 0.8046 |
| Random Forest (tuned) | 0.4998 | 0.8094 |
| XGBoost | 0.4665 | 0.8339 |

XGBoost performed best, with a test RMSE of approximately $46,650. Latitude had the largest mean absolute SHAP contribution. These importance measures describe the fitted models’ predictions and do not identify causal policy effects.

## Running the Notebook

Open `Lab19_Completed.ipynb` in Google Colab and select **Runtime → Run all**.

The setup cell installs the required packages and downloads California Housing. The notebook includes the analysis, written explanations, verification results and charts.
