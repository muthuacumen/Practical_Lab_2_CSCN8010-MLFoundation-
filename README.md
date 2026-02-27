# Practical Lab 2 — CSCN8010

**Student Name:** Muthuraj Jayakumar

## Objective

Build a model that can best predict the risk of diabetes progression, to be used as a screening tool to help physicians identify patients at risk.

## Models Explored

- Univariate Polynomial Regression (Degree 0–5, BMI only)
- Multivariate Polynomial Regression (Degree 2, 3)
- Decision Trees (max_depth=3, 10)
- K-Nearest Neighbors (K=5, 15)
- Logistic Regression (C=0.1, 10.0) — classification adaptation

## Dataset

Scikit-Learn Diabetes Dataset — 442 patients, 10 baseline features, target is disease progression one year after baseline.

## Evaluation Metrics

- R-Squared (R²)
- Mean Absolute Error (MAE)
- Mean Absolute Percentage Error (MAPE)
- Classification metrics (Accuracy, Precision, Recall, F1) for Logistic Regression

## Project Structure

| File | Description |
|------|-------------|
| `Practical_Lab2_CSCN8010_Muthuraj_Jayakumar.ipynb` | Main Jupyter Notebook |
| `requirements.txt` | Python dependencies |
| `README.md` | This file |

## Setup

```bash
pip install -r requirements.txt
python -m ipykernel install --user --name practical-lab2 --display-name "Python (Practical Lab 2)"
jupyter notebook Practical_Lab2_CSCN8010_Muthuraj_Jayakumar.ipynb
```
