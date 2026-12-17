# Project Baseline Audit

**Repository:** bank-customer-churn-analysis  
**Base branch:** main  
**Audit branch:** audit/baseline-review  
**Audit status:** Initial review — not a full validation

## 1. Repository inventory

The current root contains:

- `BankChurners.csv` — source dataset
- `bank_churn_clean.csv` — cleaned dataset
- `exploratory_analysis.sql` — SQL exploration queries
- `transformation_views.sql` — model-facing SQL view
- `bank_churn_model.ipynb` — machine-learning notebook
- `Bank Customer Churn Risk Dashboard.pbix` — Power BI report
- `churn_project_architecture.docx` — architecture document
- `2026-03-06.png` — image asset
- `README.md` — project documentation

The README's documented folder structure does not match the actual repository root. It refers to SQL/, Python/, Data/, and PowerBI/ folders that are not present in the current root listing.

## 2. Confirmed observations

### Documentation and reproducibility

- The README describes an end-to-end SQL, Python, and Power BI workflow.
- The README reports accuracy as approximately 0.83–0.89 and ROC-AUC as 0.90+.
- A saved notebook evaluation output reports Logistic Regression accuracy of 0.8272458, churn-class precision of 0.48, recall of 0.83, F1-score of 0.61, and ROC-AUC of 0.9043834.
- The README's broad accuracy range should be replaced with a single reproducible result only after the evaluation procedure and notebook are rerun and verified.

### SQL

- `exploratory_analysis.sql` contains overall churn, age, income, card category, activity-level, and credit-limit queries.
- The activity and demographic bands are hard-coded in CASE expressions. Their definitions need to be documented and tested for boundary coverage.
- `transformation_views.sql` creates `churn_model_view` and maps Attrition_Flag to a binary churn_flag.
- The view selects a subset of available columns. We need to compare this feature set with the Python model's actual inputs and the fields expected by Power BI.

### Machine learning

- The notebook contains a Logistic Regression workflow using class_weight='balanced'.
- The saved classification report indicates substantially lower precision than recall for the churn class. This creates a meaningful false-positive / retention-capacity trade-off.
- The notebook must be checked for split strategy, preprocessing fit boundaries, target leakage, feature selection, threshold selection, and consistency between training and scoring.
- A notebook cell output references `bank_churn_scored.csv`, but that file was not present in the current root directory listing. Confirm whether it is generated locally, intentionally untracked, or missing from the repository.

### Power BI and data

- The PBIX is present, but its internal model, measures, relationships, filters, and data-source dependencies have not yet been inspected.
- The raw and cleaned CSV files are present. Their row counts, schemas, duplicate handling, null treatment, and target distribution have not yet been independently reconciled.

## 3. Initial issues to investigate

| ID | Priority | Finding | Required verification |
|---|---|---|---|
| AUD-01 | High | README folder/file references do not match repository root | Correct documentation after confirming intended layout |
| AUD-02 | High | Notebook metrics and README metric range are not aligned | Re-run notebook and record one evaluation result |
| AUD-03 | High | Scored CSV referenced by notebook is absent from root listing | Verify generation and dashboard dependency |
| AUD-04 | High | Potential training/scoring and target-leakage risks remain unverified | Trace exact features, split, preprocessing, and scoring cells |
| AUD-05 | Medium | SQL feature view may not match model/dashboard needs | Reconcile schemas and downstream dependencies |
| AUD-06 | Medium | PBIX internals have not been audited | Inspect relationships, measures, visuals, and source paths |
| AUD-07 | Medium | Dataset quality and row-level reconciliation are unverified | Profile raw and cleaned data independently |

## 4. Audit sequence

1. Validate the raw and cleaned datasets: shape, columns, types, nulls, duplicates, target balance, and row reconciliation.
2. Trace the notebook from ingestion through model scoring and independently verify its evaluation.
3. Review SQL queries and views against the actual dataset and model features.
4. Inspect the Power BI model, measures, visuals, and data dependencies.
5. Reconcile README and architecture documentation with the verified implementation.
6. Prioritize fixes; do not refactor or change analytical logic until evidence supports the change.

## 5. Audit principles

- Preserve the existing `main` branch.
- Make changes only on `audit/baseline-review` until reviewed.
- Do not claim metrics, business impact, or model performance that have not been reproduced.
- Distinguish observed facts from hypotheses and pending checks.
- Prefer minimal, testable changes over a broad rewrite.
