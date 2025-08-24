# iris_model_classification

# Iris Flower Classification Project

## Overview
This project demonstrates the classification of Iris flowers using machine learning algorithms:
- Support Vector Machine (SVM)
- Logistic Regression
- Decision Tree Classifier

The dataset used is the classic **Iris dataset** with features like sepal length, sepal width, petal length, and petal width.

---

## 1️⃣ Data Loading
- The dataset is loaded from `iris.data.csv`.
- Columns are named: `sepal_length`, `sepal_width`, `petal_length`, `petal_width`, `species`.
- Initial data exploration is done using `head()` and `describe()`.

---

## 2️⃣ Exploratory Data Analysis (EDA)

### 2a. Pairplot
- Visualizes relationships between all features.
- Color-coded by species for better understanding.

### 2b. Boxplots
- Shows distribution of each feature across species.
- Helps identify patterns and outliers.

### 2c. Correlation Heatmap
- Displays correlation between numeric features.
- Useful for identifying feature relationships.

---

## 3️⃣ Data Preparation
- Data converted into NumPy arrays: features (`X`) and target (`Y`).
- Features: `sepal_length`, `sepal_width`, `petal_length`, `petal_width`.
- Target: `species`.

---

## 4️⃣ Train-Test Split
- Dataset is split into training (80%) and testing (20%) sets.
- Training set is used to fit models, testing set to evaluate performance.

---

## 5️⃣ Model Training & Evaluation

### 5a. Support Vector Machine (SVM)
- Linear kernel SVM is trained on the training set.
- Accuracy and classification report are calculated.

### 5b. Logistic Regression
- Logistic Regression model is trained.
- Predictions and evaluation metrics are displayed.

### 5c. Decision Tree Classifier
- Decision Tree model is trained.
- Accuracy and detailed classification report are provided.

---

## 6️⃣ Predicting New Samples
- New flower measurements are tested using the trained SVM model.
- Species predictions for new data points are displayed.

---

## Requirements
- Python 3.x  
- Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

Install libraries using:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
