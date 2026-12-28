# Wine-Quality-Estimation
A Machine Learning project to estimate wine quality using physicochemical properties of red and white wines.

# Wine Quality Estimation Using Machine Learning

## 1. Project Overview

This project aims to estimate the quality of red and white wines using their physicochemical properties through Machine Learning techniques.

The model uses chemical characteristics of wine samples to predict their quality score.

## 2. Dataset Description

The project uses the Wine Quality dataset from the UCI Machine Learning Repository.

Two datasets are used:
- Red wine dataset
- White wine dataset

The datasets are combined, and a wine type feature is added to distinguish between red and white wines.

The dataset contains 11 physicochemical input features and one target variable, `quality`.

### Input Features
- Fixed acidity
- Volatile acidity
- Citric acid
- Residual sugar
- Chlorides
- Free sulfur dioxide
- Total sulfur dioxide
- Density
- pH
- Sulphates
- Alcohol
- Wine type

**Target variable:** Wine quality score.

## 3. Project Workflow

1. Dataset loading and combination.
2. Initial dataset inspection.
3. Data cleaning and duplicate removal.
4. Outlier detection using the IQR method.
5. Exploratory Data Analysis (EDA).
6. Feature preparation and preprocessing.
7. Model training and comparison.
8. Hyperparameter tuning.
9. Model evaluation and prediction.
10. Feature importance and interpretation.
11. Model saving and future predictions.

## 4. Machine Learning Algorithms Used

The following regression algorithms were implemented:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regression
- Random Forest Regression

Random Forest was further optimized using GridSearchCV.

## 5. Model Evaluation

The models were evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Tuned Random Forest Performance

| Metric | Score |
|---|---:|
| MAE | 0.5083 |
| RMSE | 0.6629 |
| R² Score | 0.4155 |

The tuned Random Forest achieved the highest R² score and lowest RMSE among the evaluated models.

## 6. Feature Importance

The feature importance analysis showed that:

- Alcohol was the most influential feature.
- Volatile acidity was the second most influential feature.
- Free sulfur dioxide and sulphates also contributed to predictions.
- Wine type had relatively low predictive importance.

These results represent the model's predictive feature importance and do not establish causation.

## 7. Future Predictions

The trained model was saved as `wine_quality_model.pkl` using Joblib.

A new wine sample was provided to the saved model, which produced a predicted quality score of **5.93**.

## 8. Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 9. Project Files

- `Wine_Quality_Estimation.ipynb` – Complete project notebook.
- `wine_quality_model.pkl` – Saved trained machine learning model.
- `winequality-red.csv` – Red wine dataset.
- `winequality-white.csv` – White wine dataset.
- `winequality.names` – Dataset documentation.

## 10. How to Run the Project

1. Download or clone this repository.
2. Open `Wine_Quality_Estimation.ipynb` in Google Colab or Jupyter Notebook.
3. Upload the two CSV datasets into the notebook environment.
4. Run the notebook cells in order to reproduce the analysis and train the models.
5. Use the saved model file for future predictions.

## 11. Dataset Source

UCI Machine Learning Repository – Wine Quality Dataset:

https://archive.ics.uci.edu/dataset/186/wine+quality

## 12. Conclusion

This project demonstrates how Machine Learning regression techniques can be used to estimate wine quality from physicochemical properties.

The tuned Random Forest model provided better predictive performance than the baseline model and helped identify important features associated with wine quality estimation.

The trained model was successfully saved and used to predict the quality of a new wine sample.
