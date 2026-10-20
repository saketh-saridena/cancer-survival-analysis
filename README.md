<div align="center">

<img src="assets/banner.svg" width="100%" alt="Cancer Survival Analysis: who survives longer, and can clinical data predict it? 988 patients.">

![Python](https://img.shields.io/badge/Python-0b1b33?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-0b1b33?style=flat-square&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0b1b33?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-0b1b33?style=flat-square)
![lifelines](https://img.shields.io/badge/lifelines-0b1b33?style=flat-square)
![Team of 6](https://img.shields.io/badge/team%20project-6%20people-2f81f7?style=flat-square&labelColor=0b1b33)

**[Read the full notebook online](https://sakethsaridena.com/cancer-survival-analysis/)**

</div>

How long do patients live after a cancer diagnosis, and how much of that can routine clinical data explain? This team project follows 988 patients from a clinical registry. It compares survival across tumor stages with Kaplan-Meier curves, then tests whether four machine-learning models can predict each patient's survival time.

## Highlights

- **Stage separates outcomes.** Survival curves split clearly by tumor stage. Stage IIIC, the largest group (470 patients), declines the most steeply.
- **Survival time resists prediction.** The best model, SVR, still misses by 31 months on average, and every model scores a negative R² on held-out patients. Clinical fields alone don't carry enough signal; molecular or genomic data would likely be needed.
- **One honest pipeline.** Cleaning, exploration, survival curves and model comparison all live in one notebook you can rerun.

## Survival by stage

<img src="assets/survival-by-stage.svg" width="100%" alt="Kaplan-Meier survival curves for stages IIIA, IIIB, IIIC and IV over 180 months">

## Can survival time be predicted?

<img src="assets/model-errors.svg" width="100%" alt="Mean absolute error and root mean squared error for SVR, Gradient Boosting, XGBoost and Random Forest">

| Model | MAE (months) | RMSE (months) | R² |
| --- | ---: | ---: | ---: |
| **SVR** | **31.22** | **39.93** | -0.07 |
| Gradient Boosting | 32.18 | 40.09 | -0.08 |
| XGBoost | 35.48 | 44.56 | -0.34 |
| Random Forest | 36.56 | 46.48 | -0.45 |

## Data

`augmented_clinical_data.csv` has **988 patients** and **13 clinical fields**:
- age at diagnosis, vital status, tumor stage and grade, and residual disease;
- primary therapy outcome and cancer status;
- overall and progression-free survival;
- platinum-free interval and platinum status.

Patient IDs follow The Cancer Genome Atlas (TCGA) barcode format.

## Approach

1. **Clean:** impute missing values (median for numbers, mode for categories), encode categories, standardize, and split 80/20 into train and test.
2. **Explore:** distributions, category breakdowns and a correlation heatmap.
3. **Survival curves:** Kaplan-Meier estimates by patient group, using lifelines.
4. **Predict:** Random Forest, Gradient Boosting, SVR and XGBoost regressors on overall survival, scored by MAE, RMSE and R².

## Repository

```
cancer_survival_analysis.ipynb   the full analysis
augmented_clinical_data.csv      the dataset
index.html                       the notebook, rendered for the web
presentation.pptx                the project presentation
assets/                          charts and banner used in this README
```

## Run it

```
pip install -r requirements.txt
jupyter notebook cancer_survival_analysis.ipynb
```

## Team

Built as the final project for the DSAF course by Kaamala Lalith Sai Reddy, Kaushik Mantha, Preeth Nath Manjunath, Vineel Rayapati, Harshitha Konduru and Saketh Saridena.
