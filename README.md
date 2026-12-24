
<div align="center">

# 🏠 Ames Housing Price Prediction

### Machine Learning · Regression Analysis · Explainable AI

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-0B4F82?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-087E8B?style=for-the-badge)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=for-the-badge&logo=gradio&logoColor=white)

**An end-to-end machine learning study exploring house price prediction, regression model comparison, and model interpretability.**

<br>

[![View Notebook](https://img.shields.io/badge/GitHub-View_Notebook-0B4F82?style=for-the-badge&logo=github&logoColor=white)](Ames_Housing_Price_Prediction.ipynb)
[![Open in Colab](https://img.shields.io/badge/Google_Colab-Open_Project-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)](https://colab.research.google.com/github/Rima2002/ames-house-price-prediction/blob/main/Ames_Housing_Price_Prediction.ipynb)

</div>

---

## 🔍 Project Overview

Predicting house prices is a regression problem involving numerical and categorical features, nonlinear relationships, and data quality challenges.

This project uses the **Ames Housing dataset** to explore different machine learning approaches for estimating residential sale prices.

The study covers the complete experimental workflow, from exploratory data analysis and preprocessing to model comparison, hyperparameter tuning, interpretability, and an interactive prediction interface.

## Project Report

The complete English project report includes exploratory data
analysis, feature engineering, regression model comparisons,
hyperparameter optimization, SHAP analysis and the Gradio
implementation.

[Read the full project report (PDF)](Ames_Housing_Project_Report_EN.pdf)

### 🎯 Objectives

- Explore relationships between housing characteristics and sale prices
- Prepare numerical and categorical data for regression
- Compare multiple machine learning approaches
- Evaluate prediction errors using regression metrics
- Explore feature contributions using SHAP
- Build a simple interactive demonstration with Gradio

## Methodological Limitations and Future Work

The original implementation serves as an experimental baseline.
A subsequent methodological review identified potential data
leakage during preprocessing and limitations in test-set-based
model selection.

Future work will compare the original workflow against a
leakage-safe implementation using scikit-learn pipelines,
training-fold-specific preprocessing and cross-validation-based
model selection.

The reported results reflect the original experimental workflow
and should be interpreted in light of these limitations.

---

## 🧭 Machine Learning Workflow

```text
               Ames Housing Dataset
                        |
                        v
             Exploratory Data Analysis
                        |
                        v
              Data Preprocessing
              - Missing values
              - Outlier handling
              - Categorical encoding
                        |
                        v
               Feature Engineering
                        |
                        v
              Train / Test Split
                        |
                        v
              Regression Models
                        |
                        v
             Cross-Validation
                        |
                        v
             Hyperparameter Tuning
                        |
                        v
              Model Evaluation
                        |
                 +------+------+
                 |             |
                 v             v
          SHAP Analysis   Gradio Interface
```

---

## 🧹 Data Preprocessing

The notebook explores several preprocessing techniques.

| Step | Approach |
|---|---|
| Missing values | Median and mode imputation |
| Outliers | IQR-based detection and clipping |
| Categorical features | Ordinal and one-hot encoding |
| Feature engineering | Derived area, bathroom, and age features |
| Correlation analysis | Inspection and removal of highly correlated predictors |
| Scaling | StandardScaler and MinMaxScaler |
| Target transformation | Log transformation of sale prices |

### Feature Engineering

Derived features explored in the notebook include:

- `TotalBath` — Combined bathroom count
- `TotalBsmtBath` — Combined basement bathroom count
- `TotalSF` — Combined living and basement area
- `HouseAge` — House age at the time of sale
- `RemodAge` — Time since remodeling

---

## 🤖 Machine Learning Models

The notebook defines **13 baseline model configurations** across several regression families.

| Category | Models |
|---|---|
| Linear Models | Linear Regression, Ridge, Lasso |
| Instance-Based | K-Nearest Neighbors |
| Kernel-Based | Support Vector Regression |
| Ensemble Trees | Random Forest, Gradient Boosting |
| Gradient Boosting Libraries | XGBoost, LightGBM, CatBoost |
| Neural Networks | Three MLP architectures |

The project also explores a voting ensemble based on selected regression models.

### ⚙️ Hyperparameter Optimization

Randomized hyperparameter search is implemented for:

- XGBoost
- LightGBM
- CatBoost

The initial model comparison uses **5-fold cross-validation**.

The tuning stage uses **3-fold cross-validation** with randomized parameter configurations.

---

## 📊 Model Evaluation

The notebook evaluates regression performance using:

| Metric | Purpose |
|---|---|
| R² | Explained variance |
| MAE | Average absolute prediction error |
| RMSE | Error measure that penalizes larger deviations |
| MAPE | Average percentage-based prediction error |

The code includes an 80/20 train/test split and compares model predictions after converting the log-transformed target back into price units.

### Experimental Results

The notebook contains code for generating model-comparison tables and evaluating tuned models.

Numerical results are not embedded in this public repository because the original notebook outputs were removed.

For reproducible comparison values, run the notebook using the original Ames Housing dataset.

---

## 🔎 Explainable AI with SHAP

Model interpretability is an important component of this project.

The notebook uses **SHAP (SHapley Additive exPlanations)** to investigate feature contributions to model predictions.

It includes code for:

- SHAP summary plots
- Global feature-importance visualizations
- Feature-dependence plots
- Individual prediction explanations

These analyses help explore which features influence a fitted model's predictions and how their effects vary.

### Example Visualizations

The notebook generates SHAP plots during execution.

Screenshots of these results can be added to this section after rerunning the analysis.

---

## 🖥️ Interactive Prediction Interface

A Gradio interface provides a demonstration of house-price estimation using selected housing characteristics.

### Input Features

- Total square footage
- Overall quality
- Year built
- Above-ground living area
- Garage capacity
- Lot area
- Kitchen quality

The interface uses the fitted model from the notebook's experimental workflow.

**Important:** This is an educational demonstration, not a production-ready valuation service. Input features not supplied through the interface are currently populated with default zero values, which limits the reliability of individual predictions.

---

## 🛠️ Technology Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-0B4F82?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-087E8B?style=flat-square)
![CatBoost](https://img.shields.io/badge/CatBoost-2563EB?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-374151?style=flat-square)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white)
![Google Colab](https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=black)

</div>

---

## 📁 Repository Structure

```text
ames-house-price-prediction/
│
├── Ames_Housing_Price_Prediction.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

The notebook contains the data exploration, preprocessing, regression experiments, SHAP analysis, and Gradio demonstration.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Rima2002/ames-house-price-prediction.git
cd ames-house-price-prediction
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Obtain the Dataset

Download the Ames Housing dataset separately.

The CSV file is not included in this repository.

### 4. Open the Notebook

Open `Ames_Housing_Price_Prediction.ipynb` in Google Colab.

The notebook currently expects the dataset at:

```text
/content/drive/MyDrive/Dataset/AmesHousing.csv
```

Upload the dataset to that location or adjust the `csv_path` variable.

### 5. Run the Analysis

Execute the notebook cells in sequence.

Some cells install additional packages inside the Colab environment.

### 6. Launch the Gradio Interface

The final notebook section defines and launches the prediction interface.

The launch call currently uses `share=True`, which may generate a public temporary URL.

Set `share=False` when a public link is not needed.

---

## ⚠️ Limitations & Future Improvements

This is an educational machine learning study.

Several improvements would make the evaluation more rigorous:

- Fit all learned preprocessing transformations only on training folds to avoid data leakage
- Reserve an independent test set for final evaluation and model selection
- Save reproducible evaluation tables and visualizations
- Improve Gradio input preprocessing to match the training pipeline
- Validate model performance on independent housing data
- Document software versions and random seeds more comprehensively

These are useful next steps toward a more reproducible and reliable machine learning workflow.

---

## 🎯 What I Learned

This project provided practical experience with:

- Working with mixed-type tabular datasets
- Comparing multiple regression algorithms
- Understanding cross-validation and evaluation metrics
- Experimenting with hyperparameter optimization
- Exploring feature contributions through SHAP
- Creating a simple machine learning user interface

It also strengthened my interest in model evaluation, interpretability, and generalization.

---

<div align="center">

### 👩‍💻 Developed by Rima Farah Eleuch

Computer Engineering Student  
Bursa Technical University, Türkiye

[![GitHub](https://img.shields.io/badge/GitHub-Rima2002-0B4F82?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rima2002)

*Exploring reliable, interpretable, and reproducible machine learning.*

</div>
