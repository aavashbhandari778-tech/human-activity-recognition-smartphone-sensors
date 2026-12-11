# Human Activity Recognition from Smartphone Inertial Signals Using Random Forest and Comparative Classifiers

This project compares five classifiers for human activity recognition on the UCI HAR dataset and implements a live smartphone pipeline that records, trains and predicts activities from the phone's accelerometer and gyroscope.

![Python](https://img.shields.io/badge/python-3.13-blue)

## Abstract

Human activity recognition (HAR) infers a person's physical activity from wearable or smartphone sensor signals. This project uses the UCI Human Activity Recognition Using Smartphones dataset (7,352 training and 2,947 test windows, 561 engineered features, six activities) with a subject-wise train/test split, so no person appears in both sets. A Random Forest (300 trees) is compared with a support vector machine (SVM), logistic regression, Extra Trees and k-nearest neighbours (k-NN). The SVM with a radial basis function kernel achieved the highest test accuracy (0.9620, macro F1 0.9615), and the Random Forest reached 0.9264. The largest single confusion for the Random Forest was between sitting and standing (97 of 217 errors). A second part of the project collects new labelled recordings on a smartphone and trains a live Random Forest on 61 window features. The self-collected data currently comes from one participant and does not yet cover every activity, so no fair test score is reported for the live model.

## Problem statement

The task is multi-class classification: given a 2.56-second window [1] of smartphone inertial signals, predict one of six activities (laying, sitting, standing, walking, walking upstairs, walking downstairs). Reliable activity recognition supports health monitoring, fitness tracking and context-aware applications. The target variable is `Activity`.

## Dataset

**UCI HAR (benchmark).** A CSV export of the UCI Human Activity Recognition Using Smartphones dataset (`train.csv`, `test.csv`). Each file has 561 feature columns plus `subject` and `Activity` (563 columns). The notebook prints 7,352 training rows and 2,947 test rows, no missing values, 21 training subjects and 9 test subjects with no overlap. Training class counts: laying 1,407; standing 1,374; sitting 1,286; walking 1,226; walking upstairs 1,073; walking downstairs 986. Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data is not redistributed in this repository; see [`data/README.md`](data/README.md).

**Self-collected recordings (live pipeline).** Recorded with the phone page built in the notebook: accelerometer including gravity (`ax, ay, az`, m/s²) and rotation rate (`gx, gy, gz`, deg/s) sampled at 20 Hz. Single participant, not redistributed.

## Methodology

**Benchmark.** The `subject` column is removed before training. All five models use the 561 provided features; the Random Forest and Extra Trees use 300 trees each.

Table 1. Benchmark models.

| Model | Settings |
|---|---|
| Random Forest | 300 trees, `random_state=42` |
| SVM | RBF kernel, C = 10, `gamma='scale'` |
| Logistic regression | `max_iter=3000` |
| Extra Trees | 300 trees, `random_state=42` |
| k-NN | k = 7 |

**Live pipeline.** Signals are cut into windows of 50 samples (2.5 s at 20 Hz) with a step of 25 samples (50 % overlap). Each window is summarised by 61 statistical features. The same feature function is used for training and for live prediction, which prevents a mismatch between the two. A Flask server receives windows from the phone page and returns the predicted activity and its probability.

## Evaluation protocol

- **Benchmark:** the official subject-wise split of the dataset; the test set was used once for each model. Metrics are accuracy and macro F1. Macro F1 weights every activity equally, which matters because sitting and standing are hard to separate.
- **Live pipeline:** `StratifiedGroupKFold` grouped by recording, so windows from one recording never appear in both training and validation folds. The notebook skips this test until every activity has at least two recordings.

## Results

Cell numbers count from 1.

Table 2. Test-set performance on UCI HAR (n = 2,947 windows, notebook cell 8).

| Model | Accuracy | Macro F1 |
|---|---|---|
| SVM (RBF) | 0.9620 | 0.9615 |
| Logistic regression | 0.9610 | 0.9609 |
| Extra Trees | 0.9416 | 0.9392 |
| Random Forest | 0.9264 | 0.9246 |
| k-NN (k = 7) | 0.9023 | 0.8992 |

![Confusion matrix](figures/confusion_matrix_uci_har_test_random_forest.png)

Figure 1. Confusion matrix of the Random Forest on the UCI HAR test set (notebook cell 6). 54 sitting windows were predicted as standing and 43 standing windows as sitting.

![Feature importance](figures/feature_importance_random_forest_top15.png)

Figure 2. Fifteen most important features of the Random Forest (notebook cell 10). Gravity-related acceleration features dominate.

**Live pipeline.** At the time of the saved run the self-collected data held 6 recordings (224 windows) covering standing, sitting and walking only. No fair grouped test score is reported.

## Discussion and limitations

- The benchmark results show that the engineered UCI HAR features separate dynamic activities well. For the Random Forest, the largest single confusion is between sitting and standing (97 of 217 errors); confusion matrices for the other models were not produced.
- The comparison uses default or lightly tuned settings; no hyperparameter search was run, so the ranking may change with tuning.
- The live pipeline is a working prototype. Its data comes from one participant and one phone, so results would not generalise to other people or devices without more recordings.
- This is a course project and not a validated health or medical tool.

## How to reproduce

1. Clone the repository and create an environment with Python 3.13.
2. `pip install -r requirements.txt`
3. Obtain the UCI HAR CSV files as described in [`data/README.md`](data/README.md).
4. Open `notebooks/01_uci_har_benchmark_and_live_phone_pipeline.ipynb` and run the benchmark cells. The first cell asks you to upload `train.csv` and `test.csv` in Google Colab. A run takes a few minutes on a laptop CPU.
5. The live pipeline runs only in Google Colab: store your own ngrok authentication token in Colab Secrets as `NGROK_AUTHTOKEN`, run the setup and server cells, and open the printed link on a phone. Recordings are written to `HAR_data/` in your own Google Drive.

## Project structure

```
human-activity-recognition-smartphone-sensors/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── notebooks/
│   └── 01_uci_har_benchmark_and_live_phone_pipeline.ipynb
├── data/
│   └── README.md
├── figures/
│   ├── confusion_matrix_uci_har_test_random_forest.png
│   └── feature_importance_random_forest_top15.png
└── results/
    └── metrics.md
```

## References

1. Reyes-Ortiz, J., Anguita, D., Ghio, A., Oneto, L., & Parra, X. (2013). *Human Activity Recognition Using Smartphones* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C54S4K
2. Anguita, D., Ghio, A., Oneto, L., Parra, X., & Reyes-Ortiz, J. L. (2013). A public domain dataset for human activity recognition using smartphones. In *Proceedings of the European Symposium on Artificial Neural Networks, Computational Intelligence and Machine Learning (ESANN 2013)* (pp. 437–442). Bruges, Belgium. ISBN 978-2-87419-081-0.
3. Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.

## Author and acknowledgements

Aavash Bhandari, AI & Big Data, College of Global AI Convergence, Seoul Christian University.
Supervised by Prof. Kishor Kumar Adhikari.

## Licence

The code is released under the [MIT License](LICENSE). The UCI HAR dataset keeps its own licence (CC BY 4.0) and is not included here.
