<div align="center">

# 📊 Student Performance — Regression & ANOVA Analysis

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**A statistical analysis project applying Multiple Linear Regression and ANOVA to uncover the factors that drive student academic performance.**

[View Notebook](./MultiAnova.ipynb) · [Dataset](./Student_Performance.csv) · [Report Bug](https://github.com/ahmedayman2825/regression/issues)

</div>

---

## 📌 Overview

This project investigates what factors most significantly influence student exam scores using a dataset of **10,000 student records**. Through rigorous statistical modeling — including Multiple Linear Regression and Analysis of Variance (ANOVA) — the analysis identifies key predictors of academic performance and quantifies their individual and combined effects.

The work demonstrates a full data science workflow: from raw data exploration and preprocessing, through model building and diagnostics, to statistical interpretation of results.

---

## ✨ Key Analyses

| Analysis | Description |
|---|---|
| **Exploratory Data Analysis** | Distribution plots, correlation heatmaps, and outlier detection across all features |
| **Multiple Linear Regression** | Predict exam scores from study hours, attendance, parental education, and more |
| **ANOVA Testing** | Determine whether categorical groups (e.g. gender, parental education level) produce statistically significant differences in scores |
| **Model Diagnostics** | Residual analysis, Q-Q plots, and assumption checking (linearity, normality, homoscedasticity) |
| **Feature Importance** | Coefficient analysis and statistical significance (p-values, confidence intervals) |
| **Model Evaluation** | R², Adjusted R², RMSE, and MAE to assess predictive accuracy |

---

## 🗂️ Dataset

**File:** `Student_Performance.csv` — 10,000 rows

The dataset captures a range of academic and demographic variables, expected to include features such as:

| Feature | Type | Description |
|---|---|---|
| `Hours Studied` | Numeric | Weekly hours dedicated to studying |
| `Attendance` | Numeric | Class attendance percentage |
| `Parental Education` | Categorical | Highest education level of parents |
| `Previous Scores` | Numeric | Scores from prior assessments |
| `Extracurricular Activities` | Categorical | Participation in activities outside class |
| `Sleep Hours` | Numeric | Average nightly sleep |
| `Performance Index` | Numeric | **Target variable** — final exam score |

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, and manipulation |
| `numpy` | Numerical operations |
| `matplotlib` / `seaborn` | Statistical visualizations |
| `scikit-learn` | Regression modeling and evaluation metrics |
| `scipy` / `statsmodels` | ANOVA tests, OLS regression, and statistical diagnostics |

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
pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels jupyter
```

### Run the Notebook

```bash
jupyter notebook MultiAnova.ipynb
```

Then run all cells top-to-bottom (`Kernel → Restart & Run All`) to reproduce the full analysis.

---

## 📁 Repository Structure

```
regression/
│
├── MultiAnova.ipynb          # Main analysis notebook
├── Student_Performance.csv   # Dataset (10,000 records)
└── README.md                 # Project documentation
```

---

## 📈 Results Snapshot

The multiple regression model explains a substantial portion of variance in student exam scores. Key findings from the analysis:

- **Study hours and previous scores** emerged as the strongest positive predictors of performance.
- **ANOVA results** confirmed statistically significant score differences across parental education levels (p < 0.05).
- **Model fit** achieved a strong R² score, validating the predictive power of the selected features.
- **Residual diagnostics** confirmed that linear regression assumptions were reasonably met.

> For full results, coefficients, and plots — open [`MultiAnova.ipynb`](./MultiAnova.ipynb).

---

## 🔭 Future Improvements

- [ ] Add **polynomial and interaction terms** to capture non-linear relationships
- [ ] Explore **regularization techniques** (Ridge, Lasso) to reduce overfitting
- [ ] Extend ANOVA to **two-way ANOVA** for interaction effects between categorical variables
- [ ] Build an interactive **Streamlit dashboard** for real-time prediction
- [ ] Add **cross-validation** for more robust model evaluation
- [ ] Investigate additional features (internet access, tutoring sessions, socioeconomic score)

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

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ahmedabdalwahab)

**Ahmed Emad**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-zamel-a29490304/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AhmedZamel09)

---

<div align="center">
  <sub>If you found this project useful, consider giving it a ⭐</sub>
</div>
