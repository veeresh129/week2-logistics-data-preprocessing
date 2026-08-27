# Week 2 – Logistics Data Collection, Cleaning & Preprocessing

Python project for the Week 2 Logistics Data Analyst internship task.

## What this project does
- Inspects logistics data quality
- Removes duplicate records
- Handles missing numerical and categorical values
- Converts dates and numeric fields
- Standardizes categorical values
- Detects outliers using IQR
- Creates delivery-time and cost features
- Standardizes numerical variables with StandardScaler

## Dataset
`data/raw/logistics_raw_sample.csv` is a small synthetic sample created for demonstrating preprocessing. It intentionally contains missing values, duplicates, inconsistent categories, and extreme values.

For a real submission, a properly licensed public logistics dataset can replace this sample.

## Run
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
pip install -r requirements.txt
python src/preprocessing.py
```

## Outputs
- `data/processed/logistics_cleaned.csv`
- `outputs/preprocessing_summary.json`

## Structure
```text
week2-logistics-data-preprocessing/
├── data/raw/logistics_raw_sample.csv
├── data/processed/logistics_cleaned.csv
├── src/preprocessing.py
├── outputs/preprocessing_summary.json
├── requirements.txt
├── README.md
├── .gitignore
└── Week_2_Logistics_Data_Preprocessing_Report.docx
```
