# 🎗️ A Biostatistical Approach to Breast Cancer: Survival Analysis & Predictive Modeling

![Python](https://img.shields.io/badge/python-pandas%20%7C%20scikit--learn%20%7C%20XGBoost-blue)
![R](https://img.shields.io/badge/R-survival%20%7C%20survminer-276DC3)
![Stats](https://img.shields.io/badge/methods-Kaplan--Meier%20%7C%20Cox%20%7C%20Chi--squared-green)

**[📝 Medium case study](https://medium.com/ai-in-plain-english/a-biostatistical-approach-to-breast-cancer-with-advanced-analytics-modeling-15b69864abee)** · **[🌐 Portfolio](https://alijrizvi.github.io)**

Survival analysis in **R** and predictive modeling in **Python** on the **Rotterdam breast cancer cohort (2,982 patients)**: how long patients survive, which factors raise risk, and what the data can (and can't) say about treatments.

> Educational analysis of a public research dataset. **Not medical advice.**

---

## 1. The Business (Clinical) Problem

Oncology teams and health systems need to understand:

1. **Survival over time:** what share of patients are alive at 5 or 10 years?
2. **Risk factors:** how much do tumour size, nodes, grade and age change the risk of death?
3. **Treatments:** do patients who received chemotherapy or hormonal therapy have different outcomes?
4. **Prediction:** can we estimate survival time from a patient's profile?

## 2. What It Does (30 seconds)

1. **Draws survival curves** (Kaplan-Meier) and compares groups with **log-rank tests**.
2. **Quantifies risk** with **Cox proportional-hazards regression** and checks its key assumption with **Schoenfeld residuals**.
3. **Tests associations** between treatments and outcomes with **chi-squared tests**.
4. **Predicts survival time** with four regression models, led by **XGBoost**.

Think of it as a **weather forecast for patients**: Kaplan-Meier is the historical record, Cox regression says which "fronts" (risk factors) bring storms, and the ML model gives a forecast for one specific day.

---

## 3. Methodology: Stats & Modeling Toolkit

| Technique | Where it's used | Why it matters |
|---|---|---|
| **Censoring + survival object** | `R/survival_analysis.Rmd` (`survival`) | Patients still alive at last follow-up still count, correctly. |
| **Kaplan-Meier curves** | `survival_analysis.Rmd` (`survminer`, `ggsurvfit`) | Survival probability over time, overall and by group. |
| **Log-rank test** | `survival_analysis.Rmd` → `datasets/logrank_*.csv` | Are two survival curves really different? |
| **Cox proportional-hazards regression** | `survival_analysis.Rmd` → `datasets/cox_regression.csv` | Hazard ratios: how much each factor multiplies risk. |
| **Schoenfeld residuals (`cox.zph`)** | `survival_analysis.Rmd` | Checks the proportional-hazards assumption over time. |
| **EDA + visualization** | `Python/biostats+healthcare_datascience_advancededa_vis.ipynb` | Distributions by stage, age and therapy. |
| **Chi-squared test of independence** | `Python/biostats_cancer_stattesting.ipynb` | Is treatment associated with outcome? |
| **Linear, Decision Tree, Random Forest, XGBoost regression** | `Python/biostats_mlmodeling.ipynb` | Predict time to death (`dtime`) from patient features; compare models. |

## 4. Key Findings

- **Hormonal therapy is significantly associated with survival outcome** (χ² = 85.2, p < 0.001). Chemotherapy is not (χ² = 2.05, p = 0.56).
- **Association isn't efficacy.** This is observational data: treatments were given to patients with different risk profiles, so outcome differences can reflect *who* was treated rather than *what the treatment did*. Cox regression adjusts for some of these factors.
- **XGBoost explains ~73% of the variance** in survival time (R² ≈ 0.73, MAE ≈ 482 days) on the test set, the best of the four models.

---

## 5. Workflow

```text
Rotterdam cohort (R survival package)
        │
        ├──▶ R/survival_analysis.Rmd
        │       censoring ▶ Kaplan-Meier ▶ log-rank (chemo, hormonal) ▶ Cox PH ▶ Schoenfeld residuals
        │       └──▶ exports to datasets/*.csv (curves, log-rank, hazard ratios)
        │
        └──▶ Python/
                advancededa_vis      ▶ distributions, survival by stage/age/therapy
                cancer_stattesting   ▶ chi-squared tests (treatment × outcome)
                mlmodeling           ▶ Linear / DT / RF / XGBoost regression on dtime
```

---

## 6. Repository Structure

```text
cancer_biostats_analyticalmodeling/
├── R/
│   └── survival_analysis.Rmd                       # KM curves, log-rank, Cox PH, Schoenfeld residuals
├── Python/
│   ├── biostats+healthcare_datascience_advancededa_vis.ipynb   # EDA + visuals
│   ├── biostats_cancer_stattesting.ipynb           # chi-squared tests
│   └── biostats_mlmodeling.ipynb                   # 4 regression models, XGBoost focus
├── datasets/
│   ├── df.csv · df_final.csv                       # patient-level data (raw → cleaned)
│   ├── survival_curve.csv · df_survivalcurve_comb.csv   # KM curve exports
│   ├── logrank_chemo.csv · logrank_hormonaltreatment.csv · logrank_curve.csv
│   └── cox_regression.csv · hazard_ratios.csv      # Cox model outputs
├── *.png                                           # chi-squared results, survival by stage
└── LICENSE
```

**Study tip:** R does the survival statistics (its ecosystem is the gold standard there), Python does the ML, and `datasets/` is the hand-off between them. Use each language for what it does best.

---

## 7. Quick Start

```bash
git clone https://github.com/alijrizvi/cancer_biostats_analyticalmodeling.git
cd cancer_biostats_analyticalmodeling

# Python notebooks
pip install pandas numpy matplotlib seaborn scipy scikit-learn xgboost jupyter
jupyter notebook Python/

# R analysis (in R / RStudio)
# install.packages(c("survival", "survminer", "ggsurvfit", "tidyverse", "broom"))
# then knit R/survival_analysis.Rmd
```

## 8. Limitations

- Observational data: no causal claims about treatment effectiveness.
- The ML models ignore censoring (they predict `dtime` directly). A survival-aware model (e.g. random survival forest) is the natural next step.
- `hazard_ratios.csv` is currently empty; hazard ratios are in `cox_regression.csv`.

## 9. Credits

Guidance: [Biostatsquid](https://www.youtube.com/@biostatsquid). ML comparison pattern inspired by [xbeat/Machine-Learning](https://github.com/xbeat). Data: Rotterdam tumour bank (R `survival` package).

---

*Built by [Ali Jazib Rizvi](https://alijrizvi.github.io) · [LinkedIn](https://www.linkedin.com/in/ali-jazib-rizvi) · [Medium](https://medium.com/@alijrizvi). Questions and critiques welcome.*
