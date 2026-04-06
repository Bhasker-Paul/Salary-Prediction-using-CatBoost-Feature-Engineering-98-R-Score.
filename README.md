# 💼 Salary Prediction using CatBoost

## 📌 Overview
This project focuses on predicting employee salaries using machine learning techniques.  
A CatBoost Regressor is used to handle both numerical and categorical features efficiently.

---

## 📊 Dataset
- Total records: 250,000
- Features include:
  - job_title
  - experience_years
  - education_level
  - skills_count
  - industry
  - company_size
  - location
  - remote_work
  - certifications
  - salary (target)

---

## ⚙️ Feature Engineering
To improve model performance, the following features were created:

- **exp_skill_ratio** = experience_years / (skills_count + 1)  
- **cert_exp_ratio** = certifications / (experience_years + 1)  


---

## 🤖 Model
- CatBoost Regressor
- Handles categorical features without manual encoding
- Early stopping used to prevent overfitting

---

## 📈 Model Performance
- RMSE: ~5009  
- R² Score: ~0.98  

### Interpretation:
- Model explains approximately 98% of the variance in salary
- Prediction error is relatively low compared to salary scale

---

## 📊 Feature Importance
Top contributing features:
- experience_years
- skills_count
- job_title
- industry

---

## 🧠 Key Insights
- Experience and skills strongly influence salary
- Job role and industry significantly impact earnings
- Feature engineering improved model performance

---

## 🚀 Future Improvements
- Hyperparameter tuning using Optuna
- Cross-validation for more robust evaluation
- Model comparison with LightGBM and XGBoost

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Seaborn, Matplotlib
- Scikit-learn
- CatBoost

---

## ▶️ How to Run
1. Clone the repository  
2. Install required libraries  
3. Run the notebook or Python script  

---

## 👨‍💻 Author
Bhasker Paul  
Aspiring Data Analyst / Data Scientist
