# Ames Housing Price Prediction Using Linear Regression

## Project Overview

This project focuses on predicting residential house sale prices using machine learning regression techniques.

The Ames Housing dataset is used to explore how property characteristics such as living area, overall quality, neighbourhood, construction year and garage capacity influence house prices.

## Objective

To develop and evaluate a Linear Regression model and compare its performance with Ridge and Lasso Regression.

## Technology Stack

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## Project Structure

```text
DataAnalytics-L1-Task2-AmesHousing/
├── data/
│   └── AmesHousing.csv
├── Ames_House_Price_Prediction.ipynb
├── screenshots/
├── README.md

```

## Workflow

1. Dataset loading and exploratory data analysis.
2. Missing-value analysis and descriptive statistics.
3. Feature selection and correlation analysis.
4. Missing-value imputation and One-Hot Encoding.
5. 80/20 training and testing split.
6. Linear Regression model training.
7. Model evaluation using MAE, MSE, RMSE and R².
8. Actual vs Predicted and residual visualization.
9. Coefficient analysis.
10. Ridge and Lasso Regression comparison.

## Model Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 17,619.71 | 30,172.74 | 0.8864 |
| Ridge Regression | 16,504.30 | 29,017.45 | 0.8950 |
| Lasso Regression | 16,173.44 | 28,688.82 | 0.8973 |

Lasso Regression achieved the best performance among the three evaluated models on the reported test split, with an R² score of approximately 89.73%.

## Key Findings

- Ground living area was the strongest predictor according to permutation importance.
- Overall quality and neighbourhood were also important predictors.
- Regularized regression improved test performance over the baseline Linear Regression model.

## Dataset

Ames Housing Dataset. Include the original dataset source and attribution here.

## How to Run

1. Clone this repository.
2. Open the project folder.
3. Install dependencies using:

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Run `Ames_House_Price_Prediction.ipynb`.
