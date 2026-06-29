# 🚢 Titanic Survival Prediction

## Intern Details
| Field | Details |
|---|---|
| **Intern ID** | CITS4715 |
| **Full Name** | Sanskruti Vijay Gulghane |
| **Organization** | Codtech IT Solutions Pvt. Ltd. |
| **Domain** | Artificial Intelligence |
| **No. of Weeks** | 4 Weeks |
| **Internship Period** | 14 June 2026 – 12 July 2026 |

---

## 📌 Project Name
**Titanic Survival Prediction**

## 📋 Project Scope
Predict whether a passenger survived the Titanic disaster based on features like passenger class, age, gender, and fare using a **Random Forest Classifier**. Includes full data preprocessing, EDA, and feature importance analysis.

---

## 🛠️ Technologies Used
- Python 3.x
- NumPy & Pandas
- Matplotlib & Seaborn
- Scikit-learn (Random Forest)

---

## 📂 Project Structure
```
titanic/
├── titanic_prediction.py          # Main Python script
├── titanic_survival_count.png     # EDA output
├── titanic_gender_survival.png    # Gender vs survival plot
├── titanic_confusion_matrix.png   # Evaluation output
├── titanic_feature_importance.png # Feature importance chart
└── README.md
```

---

## ▶️ How to Run
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
python titanic_prediction.py
```

---

## 📊 Output
- Survival count and gender-based survival plots
- Model Accuracy (~82% on test set)
- Confusion Matrix
- Feature importance chart
- Prediction for a custom sample passenger

---

## 🔍 Algorithm
**Random Forest Classifier** with 100 estimators. Data cleaned by filling missing age/embarked values. Categorical variables encoded using LabelEncoder.
