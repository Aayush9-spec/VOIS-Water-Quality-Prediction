# Water Quality Prediction and Analysis

VOIS AICTE Batch 2 (2026–2027) major project.

## Files
- `Water_Quality_Prediction_Analysis.ipynb` — complete notebook workflow.
- `water_potability.csv` — supplied dataset.
- `artifacts/` — trained model pipelines, metadata and evaluation CSVs.
- `figures/` — generated result charts.
- `VOIS_Water_Quality_Project_Submission.pptx` — completed presentation template.

## Run locally
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
jupyter notebook
```
Open the notebook and run all cells. Keep `water_potability.csv` in the same directory as the notebook.

## Reproducibility
- Stratified 80/20 train-test split, random state 42.
- Median imputation is fitted inside pipelines using training data only.
- Logistic Regression, Decision Tree and Random Forest are compared.
- Metrics: accuracy, precision, recall and F1-score.

## Safety disclaimer
This is an educational screening project. Model predictions are not proof of drinking-water safety and cannot replace accredited laboratory testing.
