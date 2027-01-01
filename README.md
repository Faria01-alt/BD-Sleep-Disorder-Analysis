# Beyond Sleep Hours: analysis code (Paper 2979, ICEEICT 2027)

Code for "Beyond Sleep Hours: Testing the Limits of Lifestyle-Based Prediction of Sleep-Disorder Indicators in Bangladeshi University Students".

## Key figures

The dataset has 619 students: 113 None (18%), 265 Insomnia (43%), 241 Sleep Apnea (39%).

### Dataset overview
![Overview](figures/fig1_overview.png)

### Odds ratios
![Odds ratios](figures/fig2_forest_odds_ratios.png)

### Prevalence by lifestyle profile
![Lifestyle profiles](figures/fig3_lifestyle_paradox.png)

### Permutation test
![Permutation test](figures/fig4_permutation_test.png)

### Permutation test over ten partitions
![Partitions](figures/fig8_permutation_partitions.png)

### Permutation importance
![Permutation importance](figures/fig5_permutation_importance.png)

### Attribution vs predictive contribution
![Attribution vs contribution](figures/fig9_attribution_vs_contribution.png)

### Lifestyle clusters
![Clusters](figures/fig7_clusters.png)

## Run it in Google Colab

1. Open `BD_Sleep_Disorder_Analysis.ipynb` in Colab (File > Upload notebook).
2. Choose **Runtime > Run all**. Do not run single cells first; later cells need the earlier ones.
3. When asked, upload the BD-Uni dataset `.xlsx` (Mendeley Data, https://doi.org/10.17632/9djgjvtj8d.1).
4. Leave the tab open. At the end, `sleep_paper_outputs.zip` downloads by itself.

To check that everything works first, set `QUICK_TEST = True` in the Settings cell. Set it back to `False` for the real run.

## Run it on your own computer

    pip install -r requirements.txt
    jupyter notebook BD_Sleep_Disorder_Analysis.ipynb

Put the dataset `.xlsx` in the same folder. It should be the only `.xlsx` there.

## Where to look afterwards

- `outputs/reviewer_results.txt`: the result for each reviewer comment
- `outputs/tables/table18_consistency_check.csv`: whether this run reproduces the numbers in the paper and response letter
- `outputs/tables/` and `outputs/figs/`: all tables and figures

The table at the top of the notebook shows which section answers which reviewer comment.

The dataset is not included. It is published under CC BY 4.0 by Lopa et al.
