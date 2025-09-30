# Heart Disease Prediction (Machine Learning Project)

## 📌 Overview
This project predicts the risk of heart disease using machine learning algorithms.  
The dataset is cleaned, preprocessed, and multiple ML models are trained and evaluated.  
The best model (Logistic Regression) is saved and used in a **Streamlit app** for interactive predictions.

---

## ⚙️ Tech Stack
- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Streamlit
- Joblib (for model persistence)

---

## 📊 Workflow
1. Exploratory Data Analysis (EDA)  
2. Data Cleaning & Preprocessing (scaling, encoding, handling missing values)  
3. Model Training & Evaluation (Logistic Regression, KNN, SVM, Naive Bayes, Decision Tree)  
4. Model Persistence (`Logistic.pkl`, `scalar.pkl`, `columns.pkl`)  
5. Interactive Prediction App with Streamlit  

---

## 🚀 Run Locally
Clone this repository and run:

```bash
pip install -r requirements.txt
streamlit run app.py
