# 🧠 Stroke Prediction from Clinical Features Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Scikit-Learn](https://img.shields.io/badge/ScikitLearn-ML-orange) ![Accuracy](https://img.shields.io/badge/Accuracy-96%25-brightgreen) ![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)

## 📌 Project Overview
This project predicts the likelihood of a stroke in patients based on clinical and demographic features using Machine Learning. Early stroke detection can significantly improve patient outcomes and save lives.

---

## 🎯 Problem Statement
Stroke is one of the leading causes of death and disability worldwide. The goal of this project is to build a machine learning model that can predict whether a patient is likely to have a stroke based on input features like age, hypertension, heart disease, glucose level, and BMI.

---

## 📊 Dataset
- **Source:** Kaggle – Stroke Prediction Dataset
- **Size:** ~5,000 patient records
- **Features:** 11 clinical features including age, gender, hypertension, heart disease, avg glucose level, BMI, smoking status, etc.
- **Target:** `stroke` (1 = stroke, 0 = no stroke)

---

## ⚙️ Tech Stack
| Tool | Purpose |
|------|---------|
| Python | Programming Language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualization |
| Scikit-Learn | ML model building |
| SMOTE (imbalanced-learn) | Handling class imbalance |
| Jupyter Notebook | Development environment |

---

## 🔄 Project Workflow
1. **Data Collection** – Loaded Kaggle stroke dataset
2. **Data Cleaning / Preprocessing** – Handled missing values, encoded categorical variables
3. **Feature Engineering** – Selected relevant clinical features
4. **Handling Class Imbalance** – Applied SMOTE (Synthetic Minority Oversampling Technique)
5. **Model Training** – Trained Random Forest Classifier
6. **Evaluation** – Measured accuracy, precision, recall, F1-score

---

## 📈 Results
| Metric | Value |
|--------|-------|
| **Accuracy** | ~96% |
| **Model Used** | Random Forest Classifier |
| **Class Imbalance Handling** | SMOTE |

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/HarshiJain/stroke-prediction-ml.git

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open Jupyter Notebook
jupyter notebook stroke_prediction.ipynb
```

---

## 📦 Requirements
```
pandas
numpy
matplotlib
seaborn
scikit-learn
imbalanced-learn
jupyter
```

---

## 🔮 Future Improvements
- [ ] Try additional algorithms (XGBoost, LightGBM)
- [ ] Build a web app for real-time prediction
- [ ] Improve F1-score for minority class
- [ ] Deploy model using Flask or Streamlit

---

## 👩‍💻 Author
**Harshi Jain**
- 📧 harshijain71@gmail.com
- 🎓 B.Tech CSE – COER University (2024–2028)
- 🔗 [LinkedIn](https://www.linkedin.com/in/harshi-jain-85274033a) | [GitHub](https://github.com/Harshi-Jain)
