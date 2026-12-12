# Phishing URL Detection — CPCS433 Group 4

We compare Random Forest (RF) and Multilayer Perceptron (MLP) for phishing URL detection, focusing on feature dependency and cross-dataset generalization.

## Datasets and project files

- [PhiUSIIL Phishing URL Dataset (UCI)](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)
- [Hannousse Web Page Phishing Detection (Mendeley Data, version 3)](https://data.mendeley.com/datasets/c2gw7fy2j4/3)
- Google Drive project files: (https://drive.google.com/drive/folders/1K2RCgTbnYirgMY9QzE-ztSMVJ2N5SMbW?usp=drive_link)

## Experimental design

| Experiment | Features | Purpose |
|---|---:|---|
| A | 47 | Baseline |
| B1 | 38 | Remove two similarity scores and the top 25% of remaining webpage features |
| B2 | 32 | Remove two similarity scores and the top 50% |
| B3 | 25 | Remove two similarity scores and the top 75% |
| B4 | 19 | Remove all webpage features |
| C | 25 | Independent URL-only features and cross-dataset evaluation |

We use domain-disjoint internal splits, validation-based hyperparameter selection, and final training seeds 100, 808 and 67. Experiment C uses independent preprocessing.

## Setup and reproduction

Open the notebooks in Google Colab. Run their installation cells and mount Google Drive. The accompanying requirements.txt lists the main dependencies; Colab already provides many of them. The saved A/B preprocessing run used scikit-learn 1.6.1 and tldextract 5.4.0.

Download the original datasets or copy the shared project data into your own Drive. A shared link alone does not mount the folder at the expected path. Use the following structure or adjust the paths in the notebooks:

```text
MyDrive/
└── CPCS433_project/
    ├── PhiUSIIL_Phishing_URL_Dataset.csv
    └── external_datasets/
        └── Hannousse/
            └── Web page phishing detection/
                └── dataset_B_05_2020.csv
```

## Notebook execution order

1. **01 — EDA:** Explore the original dataset without modifying it.
2. **02 — A/B preprocessing:** Generate the shared `preprocessed_AB_v3` artifacts.
3. **03 — RF training:** Train and evaluate Random Forest for A and B1–B4.
4. **03 — MLP training:** Train and evaluate MLP for A and B1–B4.
5. **04 — Experiment C preprocessing:** Independently generate common URL features and `preprocessed_C_v2` artifacts.
6. **05 — Experiment C training:** Train and evaluate both models internally and on Hannousse.

Steps 3 and 4 can run independently after step 2. Steps 5 and 6 are independent of the A/B pipeline. Use a separate working copy and clean output directories for fresh experiments to avoid overwriting saved results or reusing incompatible artifacts. Runtime and exact floating-point results may vary with hardware and library versions.

## Evaluation

We report accuracy, precision, recall, F1-score, ROC-AUC and average precision, with phishing as the positive class. Both models use the same feature subsets and partitions within each protocol. The final paper and saved notebook outputs document the experimental results.

## Team Members — Group 4

- Hanna Yousuf
- Reem Ali Al-zahrani
- Luluah Al-swill
- Khadijah Baaqil

Department of Computer Science  
King Abdulaziz University  
CPCS433 — Ai topics | Fall 2026
