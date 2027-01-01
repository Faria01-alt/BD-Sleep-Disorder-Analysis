# Beyond Sleep Hours

**Testing the Limits of Lifestyle-Based Prediction of Sleep-Disorder Indicators in Bangladeshi University Students**

Analysis code for Paper 2979, ICEEICT 2027.

## Project Overview

This project asks whether lifestyle and health information can predict sleep-disorder labels (None, Insomnia, Sleep Apnea) among university students in Bangladesh.

## Dataset

- **Name:** BD-Uni, Version 1, by Lopa et al.
- **Source:** [Mendeley Data](https://doi.org/10.17632/9djgjvtj8d.1) (CC BY 4.0)
- **Students:** 619

| Label | Students | Share |
|---|---|---|
| None | 113 | 18% |
| Insomnia | 265 | 43% |
| Sleep Apnea | 241 | 39% |

The dataset is not included in this repository.

## Methods

- Association tests, effect sizes and Holm correction
- Logistic regression with odds ratios, adjusted for age
- Prediction with baseline models, including logistic regression, random forest and gradient boosting
- Nested cross-validation and a univariate feature-selection baseline
- Permutation tests over several data partitions
- Label-leakage audit
- Permutation importance and drop-column contribution
- Lifestyle clustering (labels not used)

## Key Findings

- Balanced accuracy in the permutation test was 0.376, against a chance level of 0.333. Prediction is only slightly better than chance.
- The result was significant (p < 0.05) in 8 of 10 five-fold partitions.
- Higher sleep quality and higher age were linked to lower odds of having any disorder label, after Holm correction.
- Sleep duration showed no clear association with the labels.
- Disorder-label prevalence stayed high (about 80 to 85%) across all lifestyle-risk quartiles.
- A feature ranked high by the random forest did not necessarily improve held-out prediction.

## Figures

### Dataset overview
![Dataset overview](figures/fig1_overview.png)

### Odds ratios
![Odds ratios](figures/fig2_forest_odds_ratios.png)

### Prevalence by lifestyle
![Prevalence by lifestyle](figures/fig3_lifestyle_paradox.png)

### Permutation test
![Permutation test](figures/fig4_permutation_test.png)

### Permutation test over ten partitions
![Ten partitions](figures/fig8_permutation_partitions.png)

### Permutation importance
![Permutation importance](figures/fig5_permutation_importance.png)

### Attribution vs predictive contribution
![Attribution vs contribution](figures/fig9_attribution_vs_contribution.png)

### Lifestyle clusters
![Lifestyle clusters](figures/fig7_clusters.png)

## Repository Structure

    ├── BD_Sleep_Disorder_Analysis.ipynb
    ├── README.md
    ├── requirements.txt
    ├── .gitignore
    └── figures/

## How to Run

### Google Colab
1. Open `BD_Sleep_Disorder_Analysis.ipynb` in Colab (File > Upload notebook).
2. Choose **Runtime > Run all**.
3. When asked, upload the dataset `.xlsx` file.
4. At the end, `sleep_paper_outputs.zip` downloads automatically.

For a quick test, set `QUICK_TEST = True` in the Settings cell. Set it back to `False` for the real run.

### Local computer

    pip install -r requirements.txt
    jupyter notebook BD_Sleep_Disorder_Analysis.ipynb

Put the dataset `.xlsx` in the same folder. It should be the only `.xlsx` file there.

## Outputs

- `outputs/reviewer_results.txt`: results for each reviewer comment
- `outputs/tables/table18_consistency_check.csv`: checks the run against the numbers in the paper
- `outputs/tables/` and `outputs/figs/`: all tables and figures

## Limitations

- The dataset source does not document how the labels were assigned, so label leakage cannot be fully ruled out.
- The results show associations, not causes.
- These models are not suitable for medical diagnosis.

---

## 📩 Contact & Connect

**Faria Afrose Chowdhury**

🐙 **GitHub:** [Faria01-alt](https://github.com/Faria01-alt)  
🔗 **LinkedIn:** [Faria Afrose Chowdhury](# Beyond Sleep Hours

**Testing the Limits of Lifestyle-Based Prediction of Sleep-Disorder Indicators in Bangladeshi University Students**

Analysis code for Paper 2979, ICEEICT 2027.

## Project Overview

This project asks whether lifestyle and health information can predict sleep-disorder labels (None, Insomnia, Sleep Apnea) among university students in Bangladesh.

## Dataset

- **Name:** BD-Uni, Version 1, by Lopa et al.
- **Source:** [Mendeley Data](https://doi.org/10.17632/9djgjvtj8d.1) (CC BY 4.0)
- **Students:** 619

| Label | Students | Share |
|---|---|---|
| None | 113 | 18% |
| Insomnia | 265 | 43% |
| Sleep Apnea | 241 | 39% |

The dataset is not included in this repository.

## Methods

- Association tests, effect sizes and Holm correction
- Logistic regression with odds ratios, adjusted for age
- Prediction with baseline models, including logistic regression, random forest and gradient boosting
- Nested cross-validation and a univariate feature-selection baseline
- Permutation tests over several data partitions
- Label-leakage audit
- Permutation importance and drop-column contribution
- Lifestyle clustering (labels not used)

## Key Findings

- Balanced accuracy in the permutation test was 0.376, against a chance level of 0.333. Prediction is only slightly better than chance.
- The result was significant (p < 0.05) in 8 of 10 five-fold partitions.
- Higher sleep quality and higher age were linked to lower odds of having any disorder label, after Holm correction.
- Sleep duration showed no clear association with the labels.
- Disorder-label prevalence stayed high (about 80 to 85%) across all lifestyle-risk quartiles.
- A feature ranked high by the random forest did not necessarily improve held-out prediction.

## Figures

### Dataset overview
![Dataset overview](figures/fig1_overview.png)

### Odds ratios
![Odds ratios](figures/fig2_forest_odds_ratios.png)

### Prevalence by lifestyle
![Prevalence by lifestyle](figures/fig3_lifestyle_paradox.png)

### Permutation test
![Permutation test](figures/fig4_permutation_test.png)

### Permutation test over ten partitions
![Ten partitions](figures/fig8_permutation_partitions.png)

### Permutation importance
![Permutation importance](figures/fig5_permutation_importance.png)

### Attribution vs predictive contribution
![Attribution vs contribution](figures/fig9_attribution_vs_contribution.png)

### Lifestyle clusters
![Lifestyle clusters](figures/fig7_clusters.png)

## Repository Structure

    ├── BD_Sleep_Disorder_Analysis.ipynb
    ├── README.md
    ├── requirements.txt
    ├── .gitignore
    └── figures/

## How to Run

### Google Colab
1. Open `BD_Sleep_Disorder_Analysis.ipynb` in Colab (File > Upload notebook).
2. Choose **Runtime > Run all**.
3. When asked, upload the dataset `.xlsx` file.
4. At the end, `sleep_paper_outputs.zip` downloads automatically.

For a quick test, set `QUICK_TEST = True` in the Settings cell. Set it back to `False` for the real run.

### Local computer

    pip install -r requirements.txt
    jupyter notebook BD_Sleep_Disorder_Analysis.ipynb

Put the dataset `.xlsx` in the same folder. It should be the only `.xlsx` file there.

## Outputs

- `outputs/reviewer_results.txt`: results for each reviewer comment
- `outputs/tables/table18_consistency_check.csv`: checks the run against the numbers in the paper
- `outputs/tables/` and `outputs/figs/`: all tables and figures

## Limitations

- The dataset source does not document how the labels were assigned, so label leakage cannot be fully ruled out.
- The results show associations, not causes.
- These models are not suitable for medical diagnosis.

---

## 📩 Contact & Connect

**Faria Afrose Chowdhury**

🐙 **GitHub:** [Faria01-alt](https://github.com/Faria01-alt)  
🔗 **LinkedIn:** [Faria Afrose Chowdhury](https://www.linkedin.com/in/faria-afrose-ete/)  
📧 **Email:** your-email@example.com

*If you find this project useful, ⭐ star this repository and share your feedback! 🚀*

---

`#SleepDisorder` `#SleepHealth` `#MachineLearning` `#DataScience` `#Python` `#Statistics` `#LogisticRegression` `#RandomForest` `#StudentHealth` `#Bangladesh`)  
📧 **Email:** your-email@example.com

*If you find this project useful, ⭐ star this repository and share your feedback! 🚀*

---

`#SleepDisorder` `#SleepHealth` `#MachineLearning` `#DataScience` `#Python` `#Statistics` `#LogisticRegression` `#RandomForest` `#StudentHealth` `#Bangladesh`
