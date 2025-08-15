
# 🌸 Iris Flower Classification (Binary Classification)

## 📌 Project Overview

This project demonstrates an end-to-end **machine learning pipeline** using the **Iris dataset**, where we predict whether a flower is **Versicolor (0)** or **Virginica (1)**. The class **Setosa** was excluded for this binary classification task.

## 🧠 Problem Statement

> Build a classification model to accurately identify the species of Iris flowers based on their physical measurements (sepal/petal length and width).

## 📂 Dataset

- **Source:** Scikit-learn built-in Iris dataset
- **Features:**
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width
- **Target Classes:**
  - `0`: Versicolor  
  - `1`: Virginica

## 🛠️ Preprocessing Steps

- ✅ Dropped all rows with `Setosa` species.
- ✅ Handled missing data (if any).
- ✅ **One-hot encoding** not needed (label encoding used for binary target).
- ✅ **Normalization** tested – not used due to drop in model performance.
- ✅ Split dataset into `X` (features) and `y` (target).

## 🚀 Models Applied

| Model               | Accuracy |
|---------------------|----------|
| Logistic Regression | 0.95     |
| KNN                 | 0.90     |
| Decision Tree       | 0.95     |

### ✅ Cross-Validation Results

- **5-Fold CV Scores:** `[0.95, 1.00, 0.90, 0.95, 1.00]`
- **Mean Accuracy:** `0.96`

## 📊 Evaluation Metrics

- **Precision, Recall, F1-score**
- **Classification Report**
- **Confusion Matrix**

> ✔️ All models performed well. Logistic Regression had the best stability across folds.

## 📈 Visualizations

- Confusion Matrix
- Decision Tree Plot (for interpretability)

## 🧪 Hyperparameter Tuning (To-Do)

- Use `GridSearchCV` for:
  - `max_depth`, `min_samples_split` (Decision Tree)
  - `C`, `solver` (Logistic Regression)


## 📌 Future Work

- Expand to multiclass classification (add back Setosa)
- Try ensemble methods: RandomForest, XGBoost
- Deploy via Streamlit or Flask for user interaction

## 👨‍💻 Author

Sana Ullah  
*ML Enthusiast | Practicing Supervised Learning | Exploring Model Optimization*
