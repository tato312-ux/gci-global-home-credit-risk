# Home Credit Default Risk — GCI Global 2026

Machine-learning competition project for predicting loan-payment difficulties from tabular customer data. Developed as part of GCI Global 2026 at the University of Tokyo (Matsuo-Iwasawa Lab).

## Result

- **80th place on the provisional public leaderboard**, as reported by the project author. This is not the final private-leaderboard ranking.
- The final ranking and official result link have not been added to this repository.

## Approach

The project compares gradient-boosted tree models and blends their predictions:

- **Models:** XGBoost, CatBoost, and LightGBM.
- **Feature engineering:** financial ratios, log-transformed monetary amounts, missing-value indicators, and age-related features.
- **Validation:** five-fold stratified cross-validation with a fixed seed; out-of-fold predictions are used to compare models.
- **Ensembling:** candidate blends are evaluated with meta cross-validation to reduce reliance on an optimistic score measured on the same out-of-fold predictions.
- **Metric:** ROC-AUC.

The experiment reports a best individual-model OOF ROC-AUC of **0.7626** and a best meta-CV blend ROC-AUC of **0.7632**. These are local validation results, not competition leaderboard scores.

## Notebook

[`tutorial.ipynb`](./tutorial.ipynb) contains the V4 diversity and ensemble-search workflow. It was designed for Google Colab with a GPU runtime.

### Running the notebook

1. Open the notebook in Google Colab and select a GPU runtime.
2. Obtain the competition data through its official platform; the data is intentionally not included here.
3. Place `train.csv` and `test.csv` in `MyDrive/Competition/input/`.
4. Run the notebook from top to bottom. It installs its Python dependencies and writes generated submissions and reports under `MyDrive/Competition/input/output/ensemble_v4_diversity/`.

The notebook can run without the earlier V3 prediction files. To include the V3 models as baselines, also place their OOF and test-prediction files in `MyDrive/Competition/input/output/ensemble_v3_gpu/`.

## Data and attribution

The data, course handout, and generated prediction files are not included. They may be subject to competition, course, and dataset terms; obtain them from their official sources and check those terms before use. The original Home Credit Default Risk competition was hosted on [Kaggle](https://www.kaggle.com/c/home-credit-default-risk/overview).

This is an independent student project. Mention of GCI Global and the University of Tokyo provides educational context and does not imply endorsement. No software license is declared yet; review the provenance of the notebook and any referenced code before adding one.

## Credits

- **Author:** Hector Rene Conde Chuquimia, Informatics student at Universidad Mayor de San Andrés (UMSA), Bolivia.
- **Academic context:** GCI Global 2026, University of Tokyo — Matsuo-Iwasawa Laboratory.
- **Achievement:** 80th place on the provisional public leaderboard, as reported by the author. This is not the final private-leaderboard ranking.
