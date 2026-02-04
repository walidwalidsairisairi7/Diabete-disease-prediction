
# 🩺 Diabetes Prediction Analysis

This project utilizes the **Pima Indians Diabetes Dataset** 
to build a machine learning pipeline that predicts whether a patient has 
diabetes based on diagnostic measurements. 
The goal was to move beyond simple accuracy by handling missing data and comparing 
various algorithmic approaches.

## 📊 Project Overview

Predicting diabetes early can significantly improve patient outcomes. This project focuses on:

* **Data Cleaning:** Handling biologically impossible "0" values in fields like Glucose and Insulin.
* **EDA:** Visualizing the strong correlation between Glucose/BMI and the Diabetic outcome.
* **Modeling:** Comparing Logistic Regression, Random Forest, and XGBoost.

## 🛠️ Tech Stack

* **Language:** Python 3.10+
* **Libraries:** `Pandas`, `NumPy`, `Seaborn`, `Matplotlib`, `Scikit-Learn`, `XGBoost`

## 📈 Key Findings & Performance

Through Exploratory Data Analysis, we identified **Glucose** as the primary predictor (), followed by **BMI**.

| Model | Accuracy |
| --- | --- |
| Logistic Regression | 69.48% |
| **Random Forest (Best)** | **77.92%** |
| XGBoost | 74.68% |


> **Note:** Due to the small dataset size (768 rows), simpler ensemble models like Random Forest outperformed more complex boosting algorithms which tended to overfit.

## 🚀 How to Run

1. **Clone the repository:**
```bash
git clone https://github.com/your-username/diabetes-prediction.git

```


2. **Install dependencies:**
```bash
pip install -r requirements.txt

```


3. **Run the Notebook:**
Open `diabetes_analysis.ipynb` and execute the cells sequentially.

