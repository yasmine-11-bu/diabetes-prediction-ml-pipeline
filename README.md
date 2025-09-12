# diabetes-prediction-ml-pipeline
# 🩺 Diabetes Prediction with Machine Learning

## 📌 Project Overview
This project is part of **GTC ML Project 2**.  
The goal is to build a robust **classification model** that can predict whether a patient has diabetes based on diagnostic measurements.  

The task simulates a real-world healthcare scenario and covers the complete **ML pipeline**:
1. Data Exploration  
2. Data Preprocessing  
3. Model Training & Evaluation  
4. Prediction Engine Deployment  

---

## 🔍 Phase 1: Data Exploration
- Explored dataset distributions and checked for missing values.  
- Investigated relationships between key features (e.g., **Glucose vs Outcome**, **BMI vs Outcome**).  
- Detected and handled anomalies:  
  - Implausible medical values (`0` for Glucose, Blood Pressure, etc.) were replaced with the **median**.  
  - IQR method confirmed no significant statistical outliers remained.  

✅ The dataset was clean and ready for preprocessing.  

---

## ⚙️ Phase 2: Data Preprocessing
- Features (`X`) and target (`y`) were separated.  
- Standardization was applied using **StandardScaler**.  
- The dataset was split into **training (80%)** and **testing (20%)** sets.  
- Class imbalance was addressed using **SMOTE**, resulting in a balanced training set.  
- Visualized class distributions before and after SMOTE to confirm balancing.  

✅ The data was standardized, balanced, and prepared for modeling.  

---

## 🤖 Phase 3: Modeling & Evaluation
Trained multiple models with hyperparameter tuning using **GridSearchCV**:  
- Logistic Regression  
- Support Vector Machine (SVM)  
- Random Forest  
- Decision Tree  
- K-Nearest Neighbors (KNN)  
- Naive Bayes  

📊 **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score  

All models were compared using a performance table and bar chart visualization.  

---

## 🚀 Phase 4: Prediction Engine
- Built a prediction function `predict_patient()` that:  
  - Accepts new patient data as input.  
  - Returns a prediction → **"Diabetic" or "Non-Diabetic"**.  
- Selected the **best-performing model** based on highest **Accuracy**.  

### 🏆 Best Model
- **Random Forest**  
- **Accuracy:** 0.7273  

### 🔮 Sample Prediction
- **Input Patient Data:** [2, 120, 70, 20, 79, 25.5, 0.3, 35]  
- **Prediction:** Non-Diabetic  

---

🩺 Diabetes Prediction Project
✅ Steps Done

Trained multiple models (SVM, Random Forest, ...).

Selected the best model based on Accuracy.

Saved the best model and the Scaler (best_model.pkl, scaler.pkl).

Built a Flask API to receive new patient data and return predictions.

Deployed the API using ngrok inside Google Colab.

Tested the API with the requests library → results were correct.

⚙️ How to Use the API
1. Run the Server (Flask + ngrok)

After running the code, a public URL will appear, for example:

 * Public URL = https://xxxx-xx-xx-xx.ngrok-free.app


This is the API endpoint you will use to send requests.

2. Send a Request to the API

You can test the API using Python’s requests library:

import requests

# Replace this with your ngrok public URL
url = "https://xxxx-xx-xx-xx.ngrok-free.app/predict"

# Example patient data (same feature order as training)
payload = {"data": [2, 120, 70, 20, 79, 25.5, 0.3, 35]}

# Send POST request
resp = requests.post(url, json=payload)

# Print the result
print(resp.json())


Example output:

{"prediction": "Non-Diabetic", "raw": 0}
## ✅ Conclusion
This project demonstrates the **complete ML pipeline** from raw data to a deployable predictive system.  
Such tools can assist in early detection of diabetes, supporting timely medical intervention. 🚀  
