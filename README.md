# Business Analytics Final Project — Medical Expenses & Loan Analysis

## Overview
This repository contains the predictive analytics notebook and datasets for the Business Analytics Final Project analyzing patient demographics, medical expenses, and medical loan applications (2010–2020).

- **Data Visualization (8%):** Power BI / Tableau report (2+ dashboard pages) — *In progress*
- **Predictive Analytics (17%):** Jupyter Notebook (`final_project.ipynb`) — *Completed*
- **Presentation (5%):** 5–10 minute Q&A defense

## Project Files
- `final_project.ipynb` — Data preprocessing, EDA, regression & decision tree models, evaluation, and business question answers.
- `demographic_data_v1.csv` — Patient demographics (15,000 rows, 16 columns).
- `medical_expenses_data_v1.csv` — Patient medical expenses (15,000 rows, 9 columns).
- `loan_applications_v1.csv` — Loan application records (12,000 rows, 13 columns).
- `Final Project Requirements.pdf` — Course project requirements *(add to folder if not yet copied)*.

## Data Preprocessing & EDA
- Dropped the irrelevant `version` column from all three datasets.
- Built two merged tables on `patient_id`:
  - `df_patients` = demographics + expenses (one row per patient, `15,000` rows), used for the expense regression.
  - `df_full` = `df_patients` + loans (one row per loan, `12,000` rows, `8,233` unique patients), used for the loan models.
  The regression uses `df_patients` so the same patient can't appear in both the train and test sets (some patients have several loans).
- Handled missing values by imputing numeric columns with the **median** and categorical columns with the **mode** (`0` missing values remaining).
- Engineered `new_bmi = weight / (height / 100) ** 2`. **Note:** it does not match the provided `bmi` column (correlation ≈ 0); the provided `bmi` is the one related to cost, so the models use `bmi`.
- Analyzed feature correlations with `total_expense`; dropped the sub-cost columns (`medication_costs`, `surgery_costs`, `therapy_costs`, `general_consultation`) before modeling to prevent data leakage (they add up to the total).

## Model Results
### 1. Linear Regression — Predict `total_expense` (80/20 split, `df_patients`)
| Model | RMSE | MAE | R² |
| :--- | ---: | ---: | ---: |
| Linear Regression | 4,938.87 | 3,359.02 | 0.9061 |
| Linear Regression on `log(total_expense)` | 2,690.81 | 1,882.92 | 0.9721 |

The log version fits better because smoking **multiplies** cost (~3.4×) rather than adding a fixed amount.

- **Q1 — Top Contributing Factors:** `smoker_yes` (+$35,449, ≈3.4× cost), `children` (+$3,003 per child), `age` (+$211 per year), `bmi` (+$398 per unit). All other features have negligible effects.

### 2. Decision Tree Classifier — Medical Loan Approval (`purpose == "medical"`, 2,424 rows)
- **Accuracy:** `68.45%` vs. **baseline** (always "approved") `70.52%`; **ROC-AUC:** `0.53`
- **Finding:** approval cannot be predicted from this data. Approval is ~70% in every group (credit score, income, home ownership, etc.) and no feature correlates with it (all |r| < 0.05). The model is reported honestly as no better than guessing.

### 3. Decision Tree Classifier — Above/Below Average Expense (`purpose == "medical"`)
- **Average `total_expense`:** `$22,227.44`
- **Accuracy:** `96.08%` vs. baseline `73.81%`. Main features: smoker, age, children, bmi (consistent with Q1).

## Q2 — Predictions on 3 Custom Records
| Record | Linear Reg. Expense ($) | Log Model Expense ($) | Above Avg Expense? | Loan Approval* |
| :--- | ---: | ---: | :--- | :--- |
| Patient 1 (Young Non-Smoker) | 2,253.65 | 7,554.32 | No (Below Avg) | approved |
| Patient 2 (Middle-Aged Smoker) | 52,331.94 | 53,800.96 | Yes (Above Avg) | approved |
| Patient 3 (Retired Non-Smoker) | 15,415.35 | 14,351.63 | No (Below Avg) | approved |

\* Not reliable: Model 2 has no predictive power on this data. The plain linear model's Patient 1 value is below the cheapest patient in the data ($2,942), which is why the log model is preferred.

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
2. Open and run all cells in `final_project.ipynb` (CSV files must be in the same folder).
