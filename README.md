# logistic-regression-
# Logistic Regression on Breast Cancer Prediction

This project applies **Logistic Regression**, a fundamental statistical and machine learning model, to predict whether a tumor is **malignant** or **benign** based on various features of breast cancer cell data.  
It’s designed as a beginner-friendly project that demonstrates how statistical modeling and data analysis can be combined to solve real-world healthcare problems.

---

## 📘 Project Overview

Breast cancer is one of the most common cancers in women worldwide. Early detection and diagnosis play a crucial role in improving survival rates.  
In this project, I use the **Breast Cancer Wisconsin Dataset** and apply **Logistic Regression** to build a classification model that can predict the likelihood of a tumor being cancerous.

The project demonstrates:
- Data cleaning and preprocessing  
- Exploratory Data Analysis (EDA)  
- Model training and evaluation using Logistic Regression  
- Understanding key statistical metrics like accuracy, precision, recall, and ROC-AUC  

---

## 📊 Dataset Description

**Dataset Source:** `sklearn.datasets.load_breast_cancer`

This dataset contains:
- **569 observations** (patients)  
- **30 numeric features** (such as mean radius, texture, smoothness, symmetry, etc.)  
- **Target variable:**  
  - `0` → Malignant  
  - `1` → Benign  

Each feature represents characteristics computed from a digitized image of a fine needle aspirate (FNA) of a breast mass.

---

## ⚙️ Methodology

1. **Data Import and Exploration**  
   - Loaded the dataset using `scikit-learn`  
   - Checked for missing values and explored feature distributions  

2. **Data Preprocessing**  
   - Standardized the features using `StandardScaler`  
   - Split the data into **training (80%)** and **testing (20%)** sets  

3. **Model Building**  
   - Used **Logistic Regression** from `sklearn.linear_model`  
   - Trained the model on the training data  

4. **Model Evaluation**  
   - Evaluated model performance using metrics like:
     - Accuracy Score  
     - Confusion Matrix  
     - Precision, Recall, F1-Score  
     - ROC Curve and AUC  

---

## 📈 Results & Insights

- The Logistic Regression model achieved **high accuracy (around 95–98%)** on the test dataset.  
- The model correctly identified most malignant and benign cases, demonstrating strong classification performance.  
- The **ROC-AUC score** close to **1.0** indicates excellent separability between the two classes.  

This suggests that Logistic Regression is a simple yet powerful algorithm for binary classification problems like breast cancer detection.

---

## 🧩 Dependencies

Install the required Python libraries before running the notebook:

```bash
pip install -r requirements.txt
