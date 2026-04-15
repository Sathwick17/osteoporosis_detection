<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,100:a855f7&height=160&section=header&text=Osteoporosis%20Risk%20Prediction&fontSize=32&fontColor=ffffff&fontAlignY=50&desc=Statistical%20Learning%20%7C%20Multi-Model%20Classification%20%7C%20University%20at%20Buffalo&descAlignY=72&descSize=13" width="100%"/>

</div>

<div align="center">

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![RMarkdown](https://img.shields.io/badge/RMarkdown-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

[![Poster Presentation](https://img.shields.io/badge/Watch%20Poster%20Presentation-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/gZa1oastLew?si=Bxwb_6iVdae56Ds5)

</div>

---

## Overview

Osteoporosis is a progressive bone disease that frequently presents no symptoms until a fracture occurs. In the U.S., 12.6% of adults over 50 are affected, with diagnoses projected to rise from 12.3 million (2020) to **13.6 million by 2030**. This project applies statistical learning and machine learning techniques to predict individual osteoporosis risk from patient medical records — enabling earlier, data-driven clinical intervention.

---

## Dataset

| Attribute | Detail |
|-----------|--------|
| Source | Kaggle — Osteoporosis Patient Records |
| Records | 1,958 patients (992 Male, 966 Female) |
| Features | Age, Gender, Hormonal Changes, Body Weight, Calcium Intake, Vitamin D, Physical Activity, Smoking, Alcohol, Medications, Family History, Race |
| Target | Osteoporosis Risk (Binary Classification) |

**Preprocessing:**
- Removed irrelevant columns and encoded categorical variables (gender, race) as numerical factors
- Missing values in sparse columns (e.g., Alcohol Consumption) filled with `"None"` to preserve record integrity
- EDA performed using histograms, count plots, and a correlation heatmap to identify key predictors

---

## Pipeline

```
Raw Patient Records (Kaggle)
          │
          ▼
   Data Cleaning & Encoding
   (Categorical → Numerical, Missing Value Handling)
          │
          ▼
   Exploratory Data Analysis
   (Histograms, Count Plots, Correlation Heatmap)
          │
          ▼
   ┌──────────────────────────────────────┐
   │           Model Training             │
   ├──────────────┬───────────────────────┤
   │  Logistic    │  Random Forest        │
   │  Regression  │  Classifier           │
   ├──────────────┼───────────────────────┤
   │  Decision    │  Support Vector       │
   │  Tree        │  Classifier (SVC)     │
   └──────────────┴───────────────────────┘
          │
          ▼
   Model Evaluation
   (Accuracy, Precision, Recall, F1-Score, Confusion Matrix)
          │
          ▼
   Best Model: Decision Tree Classifier — 90.6% Accuracy
```

---

## Model Results

| Model | Accuracy | Notes |
|-------|----------|-------|
| Logistic Regression | 83.1% | Baseline — interpretable, good generalization |
| Random Forest Classifier | 85.3% | Handles non-linear feature interactions |
| **Decision Tree Classifier** | **90.6%** | **Best performer — interpretable, clinically suitable** |
| Support Vector Classifier | 57.8% | Limited by linear separability constraints on this dataset |

### Decision Tree — Key Findings

The Decision Tree Classifier achieved **~90% accuracy** after hyperparameter tuning, up from ~73% at baseline — demonstrating the significant impact of optimization. Its interpretability makes it particularly well-suited for clinical settings where explainability matters.

**Top risk factors identified:**

| Risk Factor | Insight |
|-------------|---------|
| Age | Strongest predictor — risk increases significantly after 50 |
| Hormonal Changes | Closely tied to menopause; major driver in female patients |
| Calcium & Vitamin D Intake | Low intake strongly correlated with bone density loss |
| Physical Activity | Sedentary lifestyle progressively weakens bone structure |
| Family History | Significant genetic component; correlated with gender |
| Body Weight | Lower body weight associated with higher osteoporosis risk |

---

## EDA Highlights

- **Age and hormonal changes** are the most influential predictors of osteoporosis risk
- Patients aged **20–40** show significantly lower risk profiles
- **Calcium intake, Vitamin D, and physical activity** are tightly co-correlated — patients deficient in one tend to be deficient in others
- **Smoking, alcohol use, and medications** showed weaker correlations in this dataset
- Gender combined with family history suggests certain demographic groups carry elevated baseline risk

---

## Repository Structure

```
osteoporosis_detection/
├── Osteoporosis.R              # Core R analysis script
├── Osteoporosis_final.Rmd      # Full R Markdown report
├── Osteoporosis_final.html     # Rendered HTML report
├── osteoporosis.csv            # Patient dataset
├── poster.pptx                 # Academic poster presentation
└── STATS FINAL PROJECT.Rproj  # RStudio project file
```

---

## Tech Stack

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![RMarkdown](https://img.shields.io/badge/RMarkdown-276DC3?style=flat-square&logo=r&logoColor=white)
![ggplot2](https://img.shields.io/badge/ggplot2-7c3aed?style=flat-square&logoColor=white)
![caret](https://img.shields.io/badge/caret-a855f7?style=flat-square&logoColor=white)
![randomForest](https://img.shields.io/badge/randomForest-059669?style=flat-square&logoColor=white)

---

## References

1. Jun Bo Tu et al. — *Using machine learning techniques to predict the risk of osteoporosis based on nationwide chronic disease data*
2. Bogyeong Suh et al. — *Interpretable Deep-Learning Approaches for Osteoporosis Risk Screening using Large Population-Based Data*
3. Yu Bo et al. — *Detection of Osteoporosis using image processing methods*
4. P Varalakshmi et al. — *Detection of Osteoporosis with DEXA Scan Images using Deep Learning Models*
5. Yu He et al. — *Deep learning in the radiologic diagnosis of osteoporosis*

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a855f7,100:7c3aed&height=80&section=footer" width="100%"/>

</div>
