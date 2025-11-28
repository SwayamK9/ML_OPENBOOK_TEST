# Loan Default Prediction Pipeline  
### Machine Learning Project – End-to-End Implementation

## 📌 Project Title  
**Loan Default Prediction using Machine Learning**

## 👨‍💻 Developed By  
**Swayam Subham Mishra**  
SIC: **24BCSL18**  
Roll: **1 (D2)**  

---

## 📌 Project Summary  
Financial institutions need to determine whether a borrower may default on a loan. This project automates the complete machine learning workflow:

- Ingesting raw loan application data  
- Cleaning and transforming the dataset  
- Building ML models  
- Selecting the best model based on ROC AUC  
- Plotting ROC curve  
- Performing subgroup fairness analysis  

This project focuses on building an **industry-style ML pipeline**, not just a model.

---

## ⭐ Objective  
Predict whether a loan will be paid back or defaulted based on customer demographic and financial features.

---

## 🧠 Machine Learning Approach

### 1. **Data Preprocessing**
- Removed unnecessary columns (e.g., `id`)
- Missing value handling  
- Category encoding using **OneHotEncoder**  
- Feature scaling using **StandardScaler**

### 2. **Feature Engineering**

#### Categorical Features:
- gender  
- marital_status  
- education_level  
- employment_status  
- loan_purpose  
- grade_subgrade  

#### Numerical Features:
- annual_income  
- credit_score  
- loan_amount  
- interest_rate  
- debt_to_income_ratio  

### 3. **Models Used**
Two models were developed and evaluated:

| Model | Purpose |
|-------|---------|
| Logistic Regression | Baseline classifier |
| Gradient Boosting | Advanced model for better prediction |

### 4. **Evaluation Metric**
We used:

- **ROC AUC Score**

because it performs well on imbalanced datasets.

---

## 🔍 Model Selection  

The model performance was compared on the test set.  
The model with higher ROC AUC was selected as the final model.

---

## 📈 Visualizations and Analysis

### ✔ ROC Curve
Displays:

- True Positive Rate  
- False Positive Rate  
- AUC score  

### ✔ Subgroup AUC Analysis
Fairness analysis was conducted for:

- Education level  
- Loan purpose  

Subgroup performance tables were created.

---

## 🧱 ML Pipeline Workflow


---

## 🛠 Tools Used

| Category | Library |
|----------|---------|
| Data Processing | Pandas, NumPy |
| Modeling | Scikit-learn |
| Visualization | Matplotlib |
| Saving Models | joblib |

---

## 🗂 Final Output

- Preprocessing pipeline  
- Trained ML model  
- ROC Curve plot  
- Subgroup AUC tables  
- Model comparison metrics  
- Saved best model (`.pkl` file)

---

## ✔ Project Achievements

- End-to-end ML pipeline built  
- Cleaner and professional preprocessing  
- Standard ML evaluation method  
- Fairness & subgroup analysis  
- Clean visualizations

---

## 📌 Files Included


---

## 💡 Future Improvements

- Hyperparameter tuning (Grid Search / Randomized Search)
- SHAP explainability
- Hyperparameter tuning
- API deployment using Flask/FastAPI

---

## 🏁 Conclusion  
This project demonstrates a complete ML workflow from start to finish including:

- Data preparation  
- Feature selection  
- Training and comparing models  
- Fairness analysis  
- Visualization and evaluation  

The resulting pipeline can efficiently predict loan defaults for real financial datasets.

---
