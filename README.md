# 🏦 Bank Loan Approval Prediction  
A complete Machine Learning project that predicts whether a bank loan application will be approved based on applicant and financial information.  
This repository includes full data preprocessing, EDA, model building, result comparison, and final evaluation.

---

## 📌 Overview  
The goal of this project is to build an automated system that predicts **Loan Status (Approved / Not Approved)** using machine learning techniques.

Dataset Size: **614 records × 13 features**

The notebook performs:

- Data Cleaning & Imputation  
- Exploratory Data Analysis (EDA)  
- Feature Engineering  
- Model Training & Hyperparameter Tuning  
- Model Evaluation  
- Accuracy Comparison  

---

## 🧾 Dataset Description  

Key columns used:

- **Gender**  
- **Married**  
- **Dependents**  
- **Education**  
- **Self_Employed**  
- **ApplicantIncome / CoapplicantIncome**  
- **LoanAmount / Loan_Amount_Term**  
- **Credit_History**  
- **Property_Area**  
- **Loan_Status** (Target)

---

## 🧹 Data Preprocessing  

✔ Removed/handled missing values  
✔ Encoded categorical variables  
✔ Normalized / scaled numerical features  
✔ Verified dataset shape: **(614, 13)**  
✔ Extracted numerical & categorical features separately  

Sample preprocessing output:

```

<class 'pandas.core.frame.DataFrame'>
Index: 614 entries ...
Columns: 13

```

---

## 📊 Exploratory Data Analysis (EDA)

The notebook includes:

- Income distribution plots  
- Loan amount outlier inspection  
- Credit history vs loan approval  
- Property area-wise approval rate  

---

## 🤖 Machine Learning Models Used  

| Model | Accuracy |
|-------|----------|
| Logistic Regression | **82.22%** |
| KNN Classifier | **88.89%** |
| SVC (SVM) | **88.89%** |
| Categorical Naive Bayes | **82.22%** |
| Gaussian Naive Bayes | **80.00%** |
| Decision Tree | **82.22%** |
| **Random Forest** | **91.11% (Best Model)** |

### 🏆 **Best Model: Random Forest Classifier**
- Final Accuracy: **91.11%**
- Confusion matrix indicates strong classification performance
- Best balance of bias–variance tradeoff

---

## 📁 Project Structure  

```

├── Bank_Loan.ipynb        # Full machine learning workflow
├── loan_prediction.csv    # Dataset
├── requirements.txt       # Dependencies
├── README.md              # Project documentation

````

---

## 🚀 Running the Project

Install required libraries:

```bash
pip install -r requirements.txt
````

Launch Jupyter Notebook:

```bash
jupyter notebook Bank_Loan.ipynb
```

---

## 📌 Results Summary

* Random Forest gives the **highest accuracy (91.11%)**
* Credit history was found to be the **strongest predictor**
* Income and loan amount also significantly influenced results
* Ensemble methods outperformed linear & basic classifiers

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 🤝 Contributing

Pull requests are welcome! Feel free to improve the model, add hyperparameter tuning, or include additional analysis.

---

