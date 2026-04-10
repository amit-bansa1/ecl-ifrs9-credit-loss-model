# IFRS 9 Expected Credit Loss (ECL) Model

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Python](https://img.shields.io/badge/Python-3.13-blue)
![Framework](https://img.shields.io/badge/Framework-IFRS%209-purple)

## Overview
End-to-end Expected Credit Loss (ECL) model following IFRS 9 / IndAS 109 
regulatory framework. Models all three components of ECL on LendingClub 
loan data (2007–2018).

```
ECL = PD × LGD × EAD
```

## Components

| Component | Description | Method |
|---|---|---|
| PD | Probability of Default | Logistic Regression with Platt scaling |
| LGD | Loss Given Default | Beta Regression on recovery rates |
| EAD | Exposure at Default | Credit Conversion Factor (CCF) |

## IFRS 9 Features
- Stage 1 / 2 / 3 classification based on credit deterioration
- 12-month ECL (Stage 1) vs Lifetime ECL (Stage 2/3)
- Forward-looking macro-economic overlay (GDP, unemployment)
- Point-in-time PD calibration

## Dataset
LendingClub accepted loans 2007–2018 (Kaggle)
- Link: https://www.kaggle.com/datasets/wordsforthewise/lending-club
- File: `accepted_2007_to_2018Q4.csv` (~2GB, excluded from repo)

## Project Structure
```
ecl-ifrs9-credit-loss-model/
├── data/                        # Download from Kaggle
├── notebooks/
│   ├── 01_eda.ipynb             # EDA and data cleaning
│   ├── 02_pd_model.ipynb        # PD modelling + calibration
│   ├── 03_lgd_ead.ipynb         # LGD and EAD modelling
│   └── 04_ecl_staging.ipynb    # IFRS 9 staging + ECL calculation
├── reports/
│   └── model_documentation.md  # IFRS 9 model document
└── src/                        # Helper functions
```

## Related Projects
- [Credit Risk PD Scorecard](https://github.com/amit-bansa1/credit-risk-pd-scorecard) 
  — KS 49.2%, Gini 63.2%
- [Fraud Detection Model](https://github.com/amit-bansa1/fraud-detection-credit-card) 
  — AUC-ROC 0.976, Precision 94.96%

## Author
**Amit Bansal** — Manager, Decision Science at HSBC  
[GitHub](https://github.com/amit-bansa1) |
[LinkedIn](https://www.linkedin.com/in/theamitbansal)