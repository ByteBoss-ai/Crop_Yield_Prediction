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

## How to Run

1. Open the notebook in **Google Colab** or **Jupyter Notebook**.  
2. Upload the dataset CSV when prompted.  
3. Run the notebook cells sequentially: preprocessing → training → evaluation → feature importance.  

---



## Dependencies

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
