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
- Merged `demographic_data_v1.csv`, `medical_expenses_data_v1.csv`, and `loan_applications_v1.csv` on `patient_id` (`12,000` rows in `df_full`).
- Handled missing values by imputing numeric columns with the **median** and categorical columns with the **mode** (`0` missing values remaining).
- Engineered `new_bmi = weight / (height / 100) ** 2` (converting `height` from cm to meters).
- Analyzed feature correlations with `total_expense` via a correlation heatmap; dropped sub-cost columns (`medication_costs`, `surgery_costs`, `therapy_costs`, `general_consultation`) before regression modeling to prevent data leakage.

## Model Results
### 1. Linear Regression — Predict `total_expense`
- **RMSE:** `4,945.89`
- **MAE:** `3,358.23`
- **R²:** `0.9130` (explains 91.3% of the variance in total medical expenses)
- **Q1 — Top Contributing Factors:** `smoker_yes` (+$35,395.52), `children` (+$3,051.59 per child), `bmi` (+$397.50 per unit), and `age` (+$211.30 per year).

### 2. Decision Tree Classifier — Medical Loan Approval (`purpose == "medical"`, 2,424 rows)
- **Accuracy:** `70.31%`
- **Note:** The test set is imbalanced (`356 approved` vs. `129 denied`), resulting in high recall for `approved` (`0.94`) and low recall for `denied` (`0.06`).

### 3. Decision Tree Classifier — Above/Below Average Expense (`purpose == "medical"`)
- **Average `total_expense`:** `$22,227.44`
- **Accuracy:** `96.08%`

## Q2 — Predictions on 3 Custom Records
| Record | Predicted Total Expense ($) | Loan Approval Prediction | Above Avg Expense? |
| :--- | ---: | :--- | :--- |
| Patient 1 (Young Non-Smoker) | 1,880.54 | approved | No (Below Avg) |
| Patient 2 (Middle-Aged Smoker) | 52,924.46 | approved | Yes (Above Avg) |
| Patient 3 (Retired Non-Smoker) | 15,139.09 | denied | No (Below Avg) |

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn