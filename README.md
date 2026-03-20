# 🧠 Mental Health & Screen Time Analysis

> **How do Demographic Factors, Psychophysiological Factors, and Duration of Screen Exposure Influence Mental Health Status Among Individuals?**

A data science and machine learning project that investigates the relationship between screen time, sleep, stress, and mental health outcomes using a dataset of 10,000 participants.

---

## 📌 Overview

Mental health challenges are increasingly linked to digital lifestyle habits. This project analyzes how demographic factors (age, gender), psychophysiological factors (sleep quality, stress levels), and screen exposure duration (social media, gaming, technology usage) relate to mental health status. Statistical tests and multiple machine learning classifiers were applied to identify patterns and build predictive models.

**Key Finding:** Statistical analysis supported the null hypothesis — no significant associations were found between the examined factors and mental health status — highlighting the complexity of mental health determinants and the need for more nuanced approaches.

---

## 🎯 Hypothesis

- **Null Hypothesis (H₀):** There is no statistically significant association between demographic factors, psychophysiological factors, duration of screen exposure, and mental health.
- **Alternative Hypothesis (H₁):** There is a statistically significant association between these factors and mental health.

---

## 📂 Dataset

- **Source:** [Kaggle — Mental Health and Technology Usage Dataset](https://www.kaggle.com/datasets/waqi786/mental-health-and-technology-usage-dataset/data)
- **Size:** 10,000 rows × 14 columns
- **Storage:** Data was stored in a **MySQL** database (managed via phpMyAdmin) and extracted into a Pandas DataFrame for analysis.

### Dataset Attributes

| Type | Variables |
|------|-----------|
| **Numerical** | Age, Technology Usage Hours, Gaming Hours, Screen Time Hours, Sleep Hours, Physical Activity Hours |
| **Categorical** | User ID, Gender, Mental Health Status, Stress Levels, Support System Access, Work Environment Impact, Online Support Usage |

---

## 🛠️ Methodology

### Pipeline

1. Data Collection
2. Data Description
3. Data Cleaning
4. Data Visualization
5. Exploratory Data Analysis (EDA)
6. Normality Testing
7. Statistical Tests
8. Correlation Analysis
9. Data Preprocessing
10. Machine Learning Models
11. Model Comparison

### Tools & Technologies

| Category | Tools |
|----------|-------|
| Language | Python |
| Environment | Jupyter Notebook |
| Database | MySQL / phpMyAdmin |
| Key Libraries | pandas, numpy, scikit-learn, xgboost, lightgbm, scipy, seaborn, matplotlib, statsmodels |

---

## 🔬 Analysis

### Data Cleaning
- Verified dataset for inconsistent entries, null values, and outliers (IQR method)
- No null values or outliers were identified — dataset was clean and ready for analysis

### Statistical Tests
- **Normality Testing:** Shapiro-Wilk / Kolmogorov-Smirnov — data was not normally distributed (p ≤ 0.05)
- **Chi-Square Test:** Support System Access showed a statistically significant association with mental health status (p = 0.040)
- **Ordinal Logistic Regression:** Tested associations between individual predictors and the ordinal outcome variable
- **Spearman's Rank Correlation:** All correlation coefficients were close to zero — no meaningful monotonic relationships found

---

## 🤖 Machine Learning Models

Four classification models were trained and evaluated:

| Model | Accuracy |
|-------|----------|
| LightGBM | ~25.0% |
| SVM (Linear Kernel) | ~24.7% |
| Random Forest | ~24.3% |
| XGBoost | ~23.1% |

> All models achieved 23–25% accuracy with AUC values near 0.5, indicating the independent variables do not provide strong predictive signal for mental health status in this dataset.

### Why Classification Models?
Ordinal Logistic Regression initially identified as the appropriate approach struggled to capture relationships in this dataset. Random Forest, SVM, XGBoost, and LightGBM were explored as alternatives and showed comparatively better performance.

---

## 📊 Key Findings

- None of the independent variables showed a statistically significant association with mental health status (p-values > 0.05 for most tests)
- Spearman correlation coefficients were negligible across all variables
- Machine learning models performed near random chance (~25% for a 4-class problem), reinforcing the null hypothesis
- These findings underscore the **complexity of mental health determinants** and suggest that screen time and demographic data alone are insufficient predictors

---

## 🗂️ Repository Structure

```
├── mental-health-screen-time.ipynb   # Main analysis notebook
├── Project_Report_Group_3.docx       # Full project report
├── README.md                         # Project overview (this file)
└── data/                             # Dataset (or link to Kaggle source)
```

---

## ⚙️ Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm scipy statsmodels
```

### Run the Notebook

```bash
jupyter notebook mental-health-screen-time.ipynb
```

> **Note:** The dataset was originally stored in MySQL. You can either set up the database using phpMyAdmin or download the dataset directly from [Kaggle](https://www.kaggle.com/datasets/waqi786/mental-health-and-technology-usage-dataset/data) and load it with pandas.

---

## 📚 References

1. Apostolopoulos et al. (2021). Influences on physical activity and screen time amongst postpartum women. *BMC Pregnancy and Childbirth*, 21, 376.
2. Kvillemo et al. (2023). Mental health problems among elite soccer players. *Frontiers in Public Health*, 10.
3. Nakshine et al. (2022). Increased screen time as a cause of declining health. *Cureus*, 14.
4. Santos et al. (2023). Screen time and mental health in adolescents: A systematic review. *BMC Psychology*, 11.
5. Waqas, A. (2021). Mental health and technology usage dataset. *Kaggle*.

---

## 👩‍💻 Authors

**Group 3** — Indiana University, Indianapolis (IUPUI)

- Bhavana Devi Korlagunta

---

## 📝 License

This project is for academic purposes. Dataset sourced from Kaggle under its respective license.
