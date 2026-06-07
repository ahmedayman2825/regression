<div align="center">

# 📊 Student Performance — Regression & ANOVA Analysis

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org)
[![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)](https://scipy.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**A from-scratch implementation of Multiple Linear Regression with full ANOVA table, F-test hypothesis testing, confidence interval estimation, and 3D visualization — applied to student academic performance data.**

[📓 View Notebook](./MultiAnova.ipynb) · [📂 Dataset](./Student_Performance.csv) · [🐛 Report Bug](https://github.com/ahmedayman2825/regression/issues)

</div>

---

## 📌 Overview

This project implements **Multiple Linear Regression from the ground up** using only NumPy and SciPy — no scikit-learn. A custom `MultipleLinearRegression` class is built with the full statistical machinery that libraries usually hide: closed-form OLS via the Normal Equation, ANOVA decomposition, F-test hypothesis testing, and confidence interval estimation for each coefficient.

The model is applied to a dataset of **10,000 student records** to understand which academic habits (study hours, sleep, practice papers, prior scores) best predict a student's Performance Index.

Two separate models are trained and compared:

- **Model 1** — 4 predictors: `Hours Studied`, `Previous Scores`, `Sleep Hours`, `Sample Question Papers Practiced`
- **Model 2** — 2 predictors: `Hours Studied`, `Previous Scores` (with 3D scatter visualization)

---

## 🖼️ Sample Outputs

### 📊 Dataset Overview — `df.describe()`
<img width="774" height="272" alt="image" src="https://github.com/user-attachments/assets/b9c1ef7c-64ca-4f78-bec4-8ee3acfc28c5" />

> _Summary statistics for all 6 columns in Student_Performance.csv_

---

### 🔢 Model 1 — Coefficient Predictions
<img width="544" height="110" alt="image" src="https://github.com/user-attachments/assets/aa939646-ea35-4ddf-a0b4-93bcf2799d98" />

> _Console output of `model.predict(X)` with 4 predictors_

---

### 📋 ANOVA Table — Model 1
<img width="472" height="146" alt="image" src="https://github.com/user-attachments/assets/23cebc75-073c-4c13-a594-0f6a8ae2b665" />

> _SSR, SSE, SST, degrees of freedom, MSR, MSE, F-statistic, and R²_

---

### 🧪 Hypothesis Test Results — Model 1
<img width="422" height="246" alt="image" src="https://github.com/user-attachments/assets/6af56cde-6c8f-4be5-a3dc-a000c5157518" />

> _F₀ vs critical value F_c — reject or fail to reject H₀_

---

### 📏 Confidence Intervals — Model 1
<img width="444" height="149" alt="image" src="https://github.com/user-attachments/assets/d1d1a380-6862-4991-aea8-14f762a84225" />

> _95% confidence intervals for each coefficient (Intercept, Hours Studied, Previous Scores, Sleep Hours, Sample Papers)_

---

### 📋 ANOVA Table — Model 2
<img width="462" height="163" alt="image" src="https://github.com/user-attachments/assets/bdb20c24-e078-4f6f-8cc1-b79391a72fc2" />

> _ANOVA output for the 2-predictor model (Hours Studied + Previous Scores)_

---

### 📏 Confidence Intervals — Model 2
<img width="288" height="109" alt="image" src="https://github.com/user-attachments/assets/0eff933d-f8db-44c4-858d-050fbccb33d7" />

> _95% confidence intervals for the 2-predictor model coefficients_

---

### 🗺️ 3D Scatter Plot — Model 2
<img width="411" height="391" alt="image" src="https://github.com/user-attachments/assets/957152a4-15df-482e-863c-93e72cb49876" />

> _3D visualization of actual (blue) vs predicted (red) Performance Index across Hours Studied and Previous Scores_

---

## ✨ Features

| Feature | Description |
|---|---|
| **From-Scratch OLS** | Coefficients computed via Normal Equation: `β = (XᵀX)⁻¹ Xᵀy` — no sklearn |
| **ANOVA Table** | Full decomposition into SSR, SSE, SST with degrees of freedom, MSR, MSE, F-statistic, and R² |
| **F-Test Hypothesis Testing** | Tests H₀: all βᵢ = 0 vs Hₐ: at least one βᵢ ≠ 0, with critical value and conclusion |
| **Confidence Intervals** | 95% t-distribution confidence intervals for every coefficient |
| **Prediction** | `predict()` method for new observations |
| **3D Visualization** | 3D scatter of actual vs predicted values for any 2-feature model |
| **Dual Model Comparison** | 4-predictor vs 2-predictor model side-by-side |

---

## 🗂️ Dataset

**`Student_Performance.csv`** — 10,000 rows × 6 columns

| Feature | Type | Description |
|---|---|---|
| `Hours Studied` | int | Weekly hours dedicated to studying |
| `Previous Scores` | int | Scores from prior assessments |
| `Extracurricular Activities` | str | Yes / No participation flag |
| `Sleep Hours` | int | Average nightly sleep hours |
| `Sample Question Papers Practiced` | int | Number of practice papers completed |
| `Performance Index` | float | **Target variable** — final exam performance score |

> **Note:** `Extracurricular Activities` is a categorical column and is excluded from both models in favor of numerical predictors.

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data loading and exploration (`read_csv`, `info`, `describe`) |
| `numpy` | Matrix operations — Normal Equation, SSR/SSE/SST computation |
| `scipy.stats` | F-distribution critical values (`f.ppf`), t-distribution for CIs (`t.ppf`) |
| `matplotlib` | 3D scatter plot visualization (`Axes3D`) |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/ahmedayman2825/regression.git
cd regression

# 2. (Recommended) Create a virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install pandas numpy scipy matplotlib jupyter
```

### Run the Notebook

```bash
jupyter notebook MultiAnova.ipynb
```

Run all cells top-to-bottom (`Kernel → Restart & Run All`) to reproduce the full analysis.

---

## 📁 Repository Structure

```
regression/
│
├── MultiAnova.ipynb          # Main notebook — custom MLR class + full analysis
├── Student_Performance.csv   # Dataset (10,000 records, 6 features)
└── README.md                 # Project documentation
```

---

## 📈 Analysis Walkthrough

```
Load Student_Performance.csv (10,000 rows)
    → df.info() + df.describe()                    # Data overview
    → Define MultipleLinearRegression class
          ├── fit()              → Normal Equation OLS
          ├── predict()          → ŷ = Xβ
          ├── anova()            → SSR, SSE, SST, F-stat, R²
          ├── hypothesis_test()  → F-test vs critical value
          ├── interval_estimation() → 95% CIs per coefficient
          └── plot()             → 3D scatter (2-feature models only)
    → Model 1: 4 predictors
          ├── anova()
          ├── hypothesis_test()
          └── interval_estimation()
    → Model 2: 2 predictors (Hours Studied + Previous Scores)
          ├── anova()
          ├── interval_estimation()
          └── plot()  → 3D visualization
```

---

## 🔭 Future Improvements

- [ ] Add **residual diagnostic plots** (residuals vs fitted, Q-Q plot) to verify regression assumptions
- [ ] Encode `Extracurricular Activities` and include it as a predictor
- [ ] Implement **adjusted R²** and **AIC/BIC** for model selection between Model 1 and Model 2
- [ ] Add **individual t-tests** for each coefficient alongside the overall F-test
- [ ] Extend to **Ridge / Lasso regression** to demonstrate regularization effects
- [ ] Build a **Streamlit app** for interactive coefficient exploration and prediction

---

## 👤 Author

 **Ahmed Ayman**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eng-ahmed-ayman/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ahmedayman2825)

**Ahmed Tawfik**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ah-mo-tawfik/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/tAwFiK2005)

**Ashraf Khamis**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashraf-k-eesa-b8b8802b4)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ashrafeesa)

**Ahmed Abdelwahab**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-abdalwahab/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ahmedabdalwahab)

**Ahmed Emad**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-zamel09/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedZamel09)

---

<div align="center">
  <sub>If you found this project useful, consider giving it a ⭐</sub>
</div>
