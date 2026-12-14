<div align="center">

<h1>HRV Cross-Dataset Stress Detection</h1>

**Can heart rate variability tell us when someone is stressed, across different settings?**

Implementation of an undergraduate thesis on cross-dataset stress detection using Heart Rate Variability (HRV) features and machine learning.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

</div>

---

## Overview

Most stress detection studies train and test on a single dataset, which can make results look better than they would be in real life. This project takes a stricter approach by combining **three datasets** with different stress conditions and evaluating models on **unseen subjects**.

The study investigates the **consistency and contribution of HRV features** for classifying three conditions:

- Normal
- Academic stress
- Driving stress

## Evaluation Protocol

The three datasets are combined into a single dataset covering all three conditions. Models are evaluated with **Stratified Group K-Fold Cross Validation**, grouped by `subject_id`.

- **Stratified:** class proportions are preserved across folds.
- **Grouped by subject:** recordings from the same subject never appear in both the training and test sets, which prevents the model from memorizing individual subjects.

## Models Evaluated

- Multi-Layer Perceptron (MLP)
- AdaBoost
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

## Results

Performance of each model under cross-dataset evaluation with Stratified Group K-Fold Cross Validation:

| Model | Accuracy (%) | F1-score (%) |
| :---- | -----------: | -----------: |
| MLP | 80.99 | 79.11 |
| AdaBoost | 79.67 | 77.99 |
| KNN | 78.91 | 76.03 |
| **SVM** | **83.12** | **83.05** |

### Key Findings

- **All four algorithms classified the three conditions well** (normal, academic stress, and driving stress) in the cross-dataset setting.
- **No model clearly outperformed the others.** SVM achieved the highest F1-score, but statistical tests showed that the performance differences between models are not significant, so the four algorithms can be considered comparable.
- **Academic stress is the easiest condition to separate.** The dominant misclassifications occurred between normal and driving stress, while AUC was consistently higher for academic stress.
- **No single HRV feature was consistently the most important or the most stable** across all models, stressor types, and datasets. Feature contribution and consistency depend on the combination of classifier, stressor type, and dataset.
- **Engineered features often mattered more than conventional HRV features.** In particular, features based on pNN50 and RMSSD tended to play an important role more frequently.

### Takeaway

Successful HRV-based stress detection in a cross-dataset setting depends on the interaction between the model, the type of stressor, and the data source. No single combination of features and model performs best universally, so feature and algorithm selection should be adapted to the characteristics of the data.

## Features

| Feature | Description |
| :------ | :---------- |
| HRV time-domain features | Standard time-domain measures computed from RR intervals |
| Temporal features | Extracted with the TSFEL library |
| Feature engineering | Additional HRV-based features built on top of the base set |
| Cross-dataset evaluation | Models tested on unseen subjects from three datasets and conditions |
| Permutation importance | Identifies which features contribute most to classification |
| Statistical testing | Checks whether differences between models are significant |

## Workflow

```text
Raw RR data -> Preprocessing -> Feature extraction -> Training and evaluation -> Feature importance -> Statistical tests
```

| Notebook | Purpose |
| :------- | :------ |
| `01_preprocessing.ipynb` | Clean and prepare the raw datasets |
| `02_feature_extraction.ipynb` | Extract HRV and temporal features |
| `03_training_evaluation.ipynb` | Train and evaluate MLP, AdaBoost, KNN, and SVM |
| `04_permutation_importance.ipynb` | Analyze feature importance |
| `05_statistical_tests.ipynb` | Run statistical significance tests |

## Datasets

The datasets are **not included** in this repository. This project uses three publicly available datasets from PhysioNet:

| Dataset | Condition |
| :------ | :-------- |
| Wearable Exam Stress Dataset | Academic stress |
| Driving Stress Database | Driving stress |
| Normal Sinus Rhythm RR Interval Database | Normal |

Please download them from the official PhysioNet website: [https://physionet.org/](https://physionet.org/)

After downloading, place the files in the appropriate project directory before running the notebooks.

## Project Structure

```text
hrv-cross-dataset-stress-detection/
├── notebooks/
│   ├── 01_preprocessing.ipynb
│   ├── 02_feature_extraction.ipynb
│   ├── 03_training_evaluation.ipynb
│   ├── 04_permutation_importance.ipynb
│   ├── 05_statistical_tests.ipynb
│   └── README.md
├── LICENSE
└── README.md
```

## How to Run

**Step 1: Get the data.** Download the three datasets from PhysioNet and place them in the project directory.

**Step 2: Install the requirements.**

```bash
pip install numpy pandas scikit-learn tsfel scipy matplotlib
```

**Step 3: Run the notebooks in order.** Open the notebooks in Jupyter or Google Colab and run them from `01` to `05`. Each notebook builds on the output of the previous one.

## Limitations

- **Source and condition are linked.** Each condition comes from a different source dataset, so differences in devices, recording protocols, and populations may contribute to classification performance in addition to the stress state itself.
- **Limited scope of conditions.** Only academic and driving stress are covered, so the findings may not generalize to other stressors or settings.
- **Statistical comparability.** The absence of significant differences between models does not prove they are equivalent, only that this evaluation could not separate them.

## Tools

Python · Jupyter Notebook · scikit-learn · TSFEL

## Citation

If you use this code or build on this work, please credit this repository and the original PhysioNet datasets.

```text
Aurelia Ardhanisa Putri. HRV Cross-Dataset Stress Detection.
Undergraduate thesis.
https://github.com/sweepyrel/hrv-cross-dataset-stress-detection
```

## Author

**Aurelia Ardhanisa Putri**

[LinkedIn](https://www.linkedin.com/in/aurelia-ardhanisa-putri-490029256/) · [GitHub](https://github.com/sweepyrel) · [aureliaardhanisap@gmail.com](mailto:aureliaardhanisap@gmail.com)

## License

Copyright (c) 2026 Aurelia Ardhanisa Putri. All rights reserved.

This repository is shared for viewing and academic reference only. If you would like to use, adapt, or build on this work, please contact me first at [aureliaardhanisap@gmail.com](mailto:aureliaardhanisap@gmail.com).
