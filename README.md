# Crop Recommendation Using Machine Learning

## Overview

This project uses machine learning to recommend suitable crops based on soil and environmental factors.  
The model predicts **crop type** using features like:

- Nitrogen (N), Phosphorus (P), Potassium (K) levels in soil  
- Temperature  
- Humidity  
- Soil pH  
- Rainfall  

**Dataset:** Agricultural Crop Recommendation Dataset (Kaggle)

---

## Objective

- Build a **Random Forest Classifier** to predict the best crop for given soil and weather conditions.  
- Analyze **feature importance** to understand which factors influence crop selection.  
- Evaluate the model using standard classification metrics and visualizations.

---

## Dataset Description

| Column       | Type      | Description |
|--------------|----------|-------------|
| N            | int      | Nitrogen content in soil |
| P            | int      | Phosphorus content in soil |
| K            | int      | Potassium content in soil |
| temperature  | float    | Temperature in °C |
| humidity     | float    | Humidity percentage |
| ph           | float    | Soil pH |
| rainfall     | float    | Rainfall in mm |
| label        | object   | Crop type (target variable) |

**Dataset Summary:**

- Total entries: 2200  
- All feature columns are numeric  
- No missing values

---

## Workflow / Steps

1. **Load Dataset:**  
   Upload CSV file and explore basic statistics.

2. **Preprocessing:**  
   - Check for missing values (none in this dataset)  
   - Identify numeric and categorical features  
   - Scale numeric features using `StandardScaler`  

3. **Train/Test Split:**  
   - 80% data for training, 20% for testing

4. **Model Training:**  
   - Random Forest Classifier with 100 estimators  
   - Fit on training data and predict on test data

5. **Evaluation:**  
   - Accuracy score  
   - Classification report (Precision, Recall, F1-score per crop)  
   - Confusion matrix (visualization)  

6. **Feature Importance:**  
   - Analyze which factors influence crop choice the most  
   - Visualize using bar plots

---

## Deliverables

1. **Preprocessed Dataset:** Ready-to-train numeric features and target labels  
2. **Model Evaluation Report:**  
   - Accuracy  
   - Classification report  
   - Confusion matrix plot  
3. **Insights on Feature Contributions:**  
   - Feature importance bar chart  
   - Interpretation of which soil or environmental factors matter most

---
# 🌾 Crop Yield Prediction Using Machine Learning

## Overview

This project applies machine learning to **predict crop yield (numerical value)** based on soil and environmental factors.  
The model predicts **expected yield** using features like rainfall, temperature, soil pH, and fertilizer/nutrient levels.  

**Dataset:** Crop Yield Prediction Dataset (Kaggle)

---

## Objective

- Build a **Linear Regression model** (and optionally Random Forest Regressor) to predict crop yield.  
- Apply **data preprocessing & scaling** for numeric features.  
- Evaluate the model using **regression metrics (MAE, RMSE, R²)**.  
- Analyze **feature importance** to understand which factors most influence yield.

---

## Workflow / Steps

1. **Load Dataset** – Upload CSV and explore summary statistics.  
2. **Preprocessing** – Handle missing values (if any), scale features with `StandardScaler`.  
3. **Train/Test Split** – Use 80% training, 20% testing.  
4. **Model Training** – Train **Linear Regression** (optionally compare with Random Forest).  
5. **Evaluation** – Report MAE, RMSE, R² and visualize results (Actual vs Predicted, Residuals).  
6. **Feature Importance** – Analyze coefficients to interpret which factors most impact yield.  

---

## Deliverables

- ✔ **Preprocessed Dataset** (cleaned & scaled)  
- ✔ **Model Evaluation Report** – MAE, RMSE, R² + visualizations  
- ✔ **Insights on Feature Contributions** – feature importance chart + explanation  

---

## How to Run in Both

1. Open the notebook in **Google Colab** or **Jupyter Notebook**.  
2. Upload the dataset CSV when prompted.  
3. Run the notebook cells sequentially: preprocessing → training → evaluation → feature importance.  

---

## Dependencies in Both

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
