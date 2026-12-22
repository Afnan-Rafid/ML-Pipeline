# Bangladesh Student Performance Prediction

## Overview

This project focuses on predicting students' HSC results using Machine Learning techniques in Python.

The project explores student-related academic and personal information, performs Exploratory Data Analysis (EDA), applies data preprocessing techniques, and builds regression models to predict HSC results.

## Project Objectives

- Explore and understand student performance data.
- Identify missing values and duplicate records.
- Analyze numerical feature distributions and correlations.
- Handle missing values using SimpleImputer.
- Encode categorical features.
- Scale numerical features.
- Build Machine Learning pipelines.
- Train and evaluate regression models.

## Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Workflow

### 1. Exploratory Data Analysis (EDA)
- Dataset inspection and information.
- Statistical summary.
- Missing value analysis.
- Duplicate record detection.
- Numerical feature distribution visualization.
- Correlation analysis using a heatmap.

### 2. Data Preprocessing
- Train-Test Split (80:20).
- Missing value imputation using SimpleImputer.
- Mean imputation for numerical features.
- Most frequent imputation for categorical features.
- One-Hot Encoding for nominal categorical features.
- StandardScaler for numerical features.
- ColumnTransformer for combining preprocessing steps.

### 3. Model Building

Two regression algorithms are implemented:

- Linear Regression
- Stochastic Gradient Descent (SGD) Regressor

Both models are integrated with preprocessing using Scikit-learn Pipeline.

### 4. Model Evaluation

The models are evaluated using the following regression metrics:

- Mean Squared Error (MSE)
- R-squared (R²)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

## Project Structure

```text
Bangladesh-Student-Performance-Prediction/
│
├── ML_Pipeline.ipynb
├── bangladesh_student_performance_updated.csv
├── README.md
└── requirements.txt
```

## Installation & Usage

1. Clone the repository:

```bash
git clone https://github.com/Afnan-Rafid/ML-Pipeline.git
```

2. Navigate to the project directory:

```bash
cd Bangladesh-Student-Performance-Prediction
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `ML_Pipeline.ipynb` and run the cells.

## Requirements

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

## Learning Outcomes

Through this project, I practiced:

- Exploratory Data Analysis.
- Data preprocessing and transformation.
- Feature encoding and scaling.
- Scikit-learn Pipeline and ColumnTransformer.
- Regression model implementation.
- Model performance evaluation.

## Project Status

Completed as a practical Machine Learning learning project.

---

**Author:** Afnan Rafid  
**GitHub:** https://github.com/Afnan-Rafid
