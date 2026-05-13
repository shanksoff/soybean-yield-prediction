# Soybean Yield Prediction — Trait-Based ML Analysis

**Course:** IT 540 — Introduction to Data Science · Walsh College · Fall 2025  
**Dataset:** [Forty Soybean Cultivars from Subsequent Harvests](https://archive.ics.uci.edu/dataset/913/forty+soybean+cultivars+from+subsequent+harvests) · UCI ML Repository  
**Scale:** 320 observations · 40 cultivars · 2 sowing seasons

---

## Overview

This project applies Random Forest and XGBoost models to determine which measurable agronomic traits — plant height, pod count, grain count, seed weight — are most predictive of soybean grain yield (kg/ha). Both regression (predicting exact yield) and classification (predicting high vs. low yield) tasks are explored, with GridSearchCV hyperparameter tuning applied to both.

---

## Research Questions

1. Which physical and reproductive plant traits are the strongest predictors of grain yield?
2. Can grain yield (kg/ha) be accurately predicted from agronomic traits alone?
3. Can cultivars be reliably classified as high-yield vs. low-yield based on measurable traits?
4. Does sowing season significantly impact yield distribution?

---

## Methodology

| Technique | Applied To |
|---|---|
| Exploratory Data Analysis | Yield by season, correlation heatmap, trait scatter plots |
| Random Forest Regression | Predicting exact grain yield (GY) |
| XGBoost Regression | Predicting exact grain yield (GY) |
| Random Forest Classification | High-yield vs. low-yield (median split) |
| GridSearchCV (5-fold CV) | Hyperparameter tuning for all models |
| Feature Importance | Identifying top predictors across all models |

---

## Key Findings

- **Thousand Seed Weight (MHG) and Number of Grains per Plant (NGP)** consistently rank as the top two predictors of yield across all models — traits that reflect seed density and reproductive output.
- **Random Forest regression** achieved R² = 0.17, MAE = 349.70 kg/ha. **XGBoost regression** achieved R² = 0.02 — both reflect the fundamental limitation that key environmental drivers of yield (rainfall, temperature, soil composition) are absent from this dataset.
- **Random Forest classification** (high vs. low yield, median cutoff: 3,397 kg/ha) achieved **62.5% accuracy** on a balanced dataset, improving to 67.6% cross-validation accuracy after tuning.
- **Sowing season affects yield distribution** — Season 1 produces more variance; Season 2 tends toward more consistent but lower yields.
- The modest model performance is expected: agronomic trait data captures the plant's biological response but not the environmental inputs that primarily drive yield. The models serve best as a trait importance analysis rather than a production forecasting tool.

---

## Repository Structure

```
soybean yield/
├── data_analysis.ipynb    # EDA, Random Forest regression, XGBoost, RF classification, tuning
└── README.md
```

> **Data files not included.** Download `data.csv` and `data dictionary.xlsx` from the [UCI ML Repository](https://archive.ics.uci.edu/dataset/913/forty+soybean+cultivars+from+subsequent+harvests) and place them in this folder before running the notebook.

---

## Tools & Libraries

`Python` · `pandas` · `numpy` · `scikit-learn` · `XGBoost` · `seaborn` · `matplotlib`
