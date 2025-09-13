# 🫀 Heart Attack Risk Prediction

This project aims to **predict the likelihood of a heart attack** using machine learning techniques on a dataset that includes health, lifestyle, and demographic factors. The goal is to identify key risk contributors and build a predictive model that can help in **early detection and prevention strategies**.

---

## 📊 Dataset Overview

The dataset contains a wide range of features related to patient health and lifestyle. Each record corresponds to a patient, with the **target variable** being whether the patient is at risk of a heart attack.

### Features

- **Patient ID:** Unique identifier for each patient  
- **Age:** Age of the patient  
- **Sex:** Gender of the patient (Male/Female)  
- **Cholesterol:** Cholesterol levels of the patient  
- **Blood Pressure:** Blood pressure (systolic/diastolic)  
- **Heart Rate:** Heart rate  
- **Diabetes:** Diabetes status (Yes/No)  
- **Family History:** Family history of heart problems (1: Yes, 0: No)  
- **Smoking:** Smoking status (1: Smoker, 0: Non-smoker)  
- **Obesity:** Obesity status (1: Obese, 0: Not obese)  
- **Alcohol Consumption:** (None/Light/Moderate/Heavy)  
- **Exercise Hours Per Week**  
- **Diet:** (Healthy/Average/Unhealthy)  
- **Previous Heart Problems:** (1: Yes, 0: No)  
- **Medication Use:** (1: Yes, 0: No)  
- **Stress Level:** Scale (1–10)  
- **Sedentary Hours Per Day**  
- **Income:** Patient’s income level  
- **BMI:** Body Mass Index  
- **Triglycerides:** Triglyceride levels  
- **Physical Activity Days Per Week**  
- **Sleep Hours Per Day**  
- **Country / Continent / Hemisphere**  
- **Heart Attack Risk (Outcome):** Target variable (1: Yes, 0: No)  

---

## ⚙️ Project Workflow

The project follows a **complete machine learning pipeline**:

### 1️⃣ Data Collection & Understanding
- Gathered patient health records with multiple attributes.  
- Explored the dataset to understand the distribution of features and detect patterns.  

### 2️⃣ Data Preprocessing
- **Cleaning:** Handled missing values and removed duplicates.  
- **Encoding:** Converted categorical features (e.g., Sex, Diet, Alcohol Consumption) into numerical form.  
- **Scaling:** Standardized/normalized numerical features (e.g., Age, Cholesterol, BMI) for better model performance.  
- **Outlier Detection:** Identified and managed extreme values in continuous variables.  

### 3️⃣ Exploratory Data Analysis (EDA)
- Analyzed feature distributions using histograms, boxplots, and density plots.  
- Visualized correlations between features and heart attack risk using heatmaps.  
- Checked for relationships between lifestyle habits (smoking, diet, exercise) and heart attack likelihood.  

### 4️⃣ Feature Selection
- Applied **correlation analysis** and **statistical tests** to find the most informative features.  
- Used **feature importance techniques** (Random Forest, Mutual Information, etc.) to prioritize key risk factors.  
- Reduced irrelevant or redundant features to improve accuracy.  

### 5️⃣ Model Building
Tested and compared multiple machine learning models:  
- Logistic Regression  
- Decision Trees & Random Forest  
- Gradient Boosting (XGBoost / LightGBM)  
- Support Vector Machines (SVM)  
- Neural Networks (optional)  

### 6️⃣ Model Evaluation
- Used **train-test split** and **cross-validation** to ensure robust evaluation.  
- Metrics considered:  
  - Accuracy  
  - Precision, Recall, F1-score  
  - ROC-AUC Curve  
  - Confusion Matrix  
- Compared models to select the best-performing one.  

### 7️⃣ Model Deployment (Optional)
- Built a simple **Streamlit web app** to allow users to input patient data and get heart attack risk predictions.  

---

## 📌 Key Insights
- Lifestyle factors such as **smoking, diet, physical activity, stress, and sedentary hours** play a critical role in predicting heart attack risk.  
- Medical factors like **cholesterol, blood pressure, triglycerides, BMI, and diabetes** are among the strongest predictors.  
- A combination of **demographics + lifestyle + medical history** leads to the best predictive performance.  

---

## 🚀 Future Work
- Expand dataset with real-world clinical records.  
- Apply **deep learning models** for enhanced accuracy.  
- Integrate wearable device data (heart rate, activity tracking).  
- Deploy as a **mobile health app** for patient self-assessment.  

---

## 🛠️ Tech Stack
- **Programming:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, LightGBM  
- **Visualization:** Matplotlib, Seaborn  
- **Deployment (Optional):** Streamlit / Flask  

---
