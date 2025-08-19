# 🎓 University Rankings Prediction Model

## 📌 Project Overview  
This project develops a **machine learning model** to forecast future **global university rankings** using institutional performance metrics. By analyzing the **Times World University Rankings 2023 & 2024 datasets**, the model identifies key factors such as teaching quality, research output, citation impact, and industry collaboration that influence a university’s global standing.  

Universities and policymakers can use this tool to understand **which metrics drive rankings most**, and how focusing on specific factors can boost their position.  

---

## 📊 Dataset  
- **Primary Dataset:** Times World University Rankings 2024  
- **Supplementary Dataset:** Times World University Rankings 2023  
- **Key Features:**  
  - `Scores_Teaching` – student–faculty ratio, resources, and learning environment  
  - `Scores_Research` – research volume, income, and reputation  
  - `Scores_Citations` – research impact via citation frequency  
  - `Scores_Industry_Income` – funding & collaboration between industry and academia  

---

## 🔎 Exploratory Data Analysis (EDA)  
- Teaching & research scores show right-skewed distributions (most universities score low, few score high).  
- Strong correlation (0.87) between **teaching** and **research** scores.  
- Industry income also correlates strongly with research.  
- Minimal outliers → reliable dataset for modeling.  

---

## 🤖 Model Development  
Tested multiple algorithms:  

| Model | Performance (R²) | Error (MSE) | Notes |  
|-------|------------------|-------------|-------|  
| Linear Regression | Low | High | Poor predictions |  
| Random Forest Regressor | ~0.999 | Low | Strong results |  
| **Gradient Boosting Regressor** | **~1.0** | **1,032,789** | **Best performance** |  

✅ Final model: **Gradient Boosting Regressor** – produced highly accurate forecasts with minimal error.  

---

## 🔑 Key Insights  
- Rankings are **dominated by a few metrics** (research, teaching, industry income).  
- Removing research score → teaching became dominant.  
- Removing teaching score → industry income became dominant.  
- Suggests rankings depend on **key features rather than balanced weighting**.  

---

## ⚠️ Error Analysis & Future Improvements  
- Most predictions were close to actual values; a few outliers caused larger deviations.  
- Potential improvements:  
  - Add more features (faculty-student ratio, international student ratio).  
  - Apply **regularization (Lasso/Ridge)** to balance feature dominance.  
  - Experiment with **neural networks** for nonlinear relationships.  
  - Incorporate external socio-economic factors (funding policies, student satisfaction).  

---

## 🚀 Conclusion  
- **Gradient Boosting Regressor** achieved near-perfect accuracy in predicting university rankings.  
- Universities aiming to improve their position should **focus on strengthening research output, teaching quality, and industry partnerships**.  
- Future work: explore **deep learning**, additional features, and methods to prevent dominance by single metrics.  

---

## 🛠️ Tech Stack  
- **Python**  
- **Pandas, NumPy** (data processing)  
- **Matplotlib, Seaborn** (visualization)  
- **Scikit-learn** (machine learning models)  

---

## 📌 Author  
👤 **Seifeldin Elnozahy**  
- Computer Engineering Graduate | AI & Embedded Systems Enthusiast  
- Published Researcher in IoT (MDPI Journal)  
- [LinkedIn](https://www.linkedin.com/in/seif-elnozahy) | [GitHub](https://github.com/Seif19022)  
