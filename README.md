# Ames Housing Price Prediction with Machine Learning

A Python/Google Colab project exploring **house sale-price prediction** using the Ames Housing dataset. It includes exploratory data analysis, missing-value handling, feature engineering, a comparison of regression models, hyperparameter tuning, SHAP feature explanations, and a Gradio prediction interface.

## What the project covers

- **Data exploration and cleaning:** inspected numeric and categorical features, visualized missing data, removed high-missingness and identifier columns, and handled remaining missing values.
- **Feature engineering:** created and transformed features, encoded categorical variables, and examined correlations and scaling.
- **Model comparison:** assessed Linear Regression, Ridge, Lasso, KNN, SVR, Random Forest, Gradient Boosting, XGBoost, LightGBM, CatBoost, and a neural-network regressor.
- **Evaluation:** used cross-validation and test-set metrics including R², MAE, RMSE, and MAPE.
- **Tuning and interpretation:** performed randomized hyperparameter search on XGBoost, CatBoost, and LightGBM; used SHAP to explore the best model's predictions.
- **Interactive demonstration:** included a Gradio form for estimating prices from a selection of housing attributes.

## Files

- [`Ames_Housing_Price_Prediction.ipynb`](Ames_Housing_Price_Prediction.ipynb): the main analysis and model-development notebook.
- [`requirements.txt`](requirements.txt): Python packages referenced in the notebook.

## Running the notebook

1. Open the notebook in **Google Colab**.
2. Obtain the `AmesHousing.csv` dataset separately (the CSV is **not included** in this repository).
3. Upload it to Google Drive at `MyDrive/Dataset/AmesHousing.csv`, or change the `csv_path` variable in the notebook to match your dataset location.
4. Run the notebook cells in order. Some cells install packages inside Colab as needed.

**Notes:** This notebook was developed in Google Colab and its cells share in-memory variables. The repository includes the analysis code, but the original runtime outputs were removed for a cleaner and smaller public upload. Reported performance values should be rerun and verified using the dataset. The Gradio cell includes `share=True`, which may create a public demo link; change to `share=False` if you do not intend to expose the interface.

## Data and publication

The project uses the Ames Housing tabular dataset for an **educational regression study**. Do not upload private Google Drive files, credentials, or datasets without checking their licensing terms. This is not a deployed housing valuation service.
