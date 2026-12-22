# Classifying smokers and non-smokers from biometric data

[Italiano](README.md) | **English**

Project for the **Data Mining** course of the Master's Degree in **Computer Engineering** at the **University of Calabria** (Department of Informatics, Modeling, Electronics and Systems Engineering, DIMES), academic year 2021/2022.

**Authors:** Simone Amirato, Francesco De Luca

> The notebook and the presentation are written in Italian.

## Project goal

The project applies the whole data mining process to a real dataset: exploratory analysis and data visualization, pre-processing, building classification models and evaluating their performance.

The task is the **binary classification of smokers and non-smokers** from the results of a health check-up (personal data, body measurements, and blood, urine and oral exams). Several classifiers are compared, both basic and ensemble, each trained with default parameters and with hyperparameters tuned by grid search.

## Dataset

The dataset is [Body signal of smoking](https://www.kaggle.com/datasets/kukuroo3/body-signal-of-smoking), published on Kaggle. It holds the health check-up results of **55,692 people**, collected and published by the Korean government.

| Group | Attributes |
|---|---|
| Personal data | `gender`, `age` (in 5-year steps) |
| Body measurements | `height(cm)`, `weight(kg)`, `waist(cm)`, `eyesight(left/right)`, `hearing(left/right)` |
| Blood pressure | `systolic`, `relaxation` (diastolic) |
| Blood tests | `fasting blood sugar`, `Cholesterol`, `triglyceride`, `HDL`, `LDL`, `hemoglobin`, `serum creatinine`, `AST`, `ALT`, `Gtp` |
| Other exams | `Urine protein`, `oral`, `dental caries`, `tartar` |
| Class | `smoking` (1 = smoker, 0 = non-smoker) |

There are 27 columns in total, including the `ID` index. There are no missing values and the classes are imbalanced: about 63% of the people do not smoke and 37% do.

### Getting the dataset

The dataset is not included in the repository and must be downloaded from Kaggle (an account is required):

1. Download the `smoking.csv` file from the [Body signal of smoking](https://www.kaggle.com/datasets/kukuroo3/body-signal-of-smoking) page.
2. Rename it to `dataset.csv` and copy it into the project folder, next to `main.ipynb`.

Alternatively, with the [Kaggle CLI](https://github.com/Kaggle/kaggle-api) already set up:

```bash
kaggle datasets download -d kukuroo3/body-signal-of-smoking --unzip
```

then rename `smoking.csv` to `dataset.csv`.

## Repository contents

| File | Description |
|---|---|
| `main.ipynb` | Notebook with the whole project: analysis, pre-processing, models and evaluation (with outputs already run) |
| `PresentazioneSmoking.pdf` | Project presentation |
| `requirements.txt` | Python dependencies needed to run the notebook |

## The notebook, step by step

1. **Exploratory analysis and visualization.** The class distribution, the role of gender and age, blood values (through boxplots and pairplots), oral health and outliers are studied.
2. **Correlation and feature importance.** The Pearson coefficient between each attribute and the class is computed, along with the attribute importance estimated by a Random Forest. The most relevant attributes are gender, height, Gtp, hemoglobin and triglycerides.
3. **Pre-processing.**
   - `oral` (constant), `ID` and `gender` are dropped.
   - `tartar` is encoded as 0/1.
   - The 1,720 rows that are outliers (IQR rule) in at least 4 columns are removed.
4. **Train set and test set.** The 80/20 split is done with `StratifiedShuffleSplit`, stratifying on hemoglobin bins. It is compared with a plain random split.
5. **Class balancing.** Over sampling with **SMOTE** is applied, on the training set only. Class weights and under sampling were also tried and gave worse results.
6. **Scaling.** `StandardScaler` is used, fitted on the training set and then applied to the test set.
7. **Models.** Each model is trained with default parameters and, where indicated, also tuned with `GridSearchCV` (optimized metric: precision):

   | Model | Label | Grid search |
   |---|---|---|
   | Decision Tree | `Decision_tree` | yes |
   | K-Nearest Neighbors | `KNN` | yes |
   | SGD Classifier | `SGD` | yes |
   | Logistic Regression | `LogReg` | yes |
   | MLP | `MLP` | yes |
   | Bernoulli Naive Bayes | `BNB` | yes |
   | Random Forest | `RFC` | yes |
   | Gradient Boosting | `BC` | no |
   | Voting Classifier (hard voting among Decision Tree, KNN and Logistic Regression) | `VC` | no |
   | AdaBoost | `ABC` | no |

   In the results, the tuned versions have the `_CV` suffix.
8. **Evaluation.** Accuracy, balanced accuracy, precision, recall and F1 (plus weighted precision and recall) are computed on the training and test sets, and the models are compared with bar charts.

## Results

Metrics on the **test set**, sorted by F1. The first column shows the accuracy on the training set, to highlight overfitting.

| Model | Accuracy (train) | Accuracy | Balanced accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| RFC | 1.000 | **0.822** | **0.818** | **0.733** | 0.806 | **0.768** |
| RFC_CV | 0.980 | 0.805 | 0.798 | 0.716 | 0.773 | 0.743 |
| VC | 0.896 | 0.760 | 0.771 | 0.633 | **0.814** | 0.712 |
| Decision_tree | 1.000 | 0.777 | 0.762 | 0.692 | 0.704 | 0.698 |
| BC | 0.797 | 0.741 | 0.749 | 0.615 | 0.780 | 0.688 |
| MLP | 0.808 | 0.743 | 0.749 | 0.618 | 0.774 | 0.688 |
| MLP_CV | 0.818 | 0.738 | 0.740 | 0.616 | 0.749 | 0.676 |
| ABC | 0.768 | 0.721 | 0.733 | 0.590 | 0.778 | 0.671 |
| Decision_tree_CV | 0.972 | 0.766 | 0.742 | 0.690 | 0.652 | 0.671 |
| LogReg | 0.740 | 0.718 | 0.731 | 0.586 | 0.780 | 0.669 |
| LogReg_CV | 0.740 | 0.718 | 0.731 | 0.586 | 0.780 | 0.669 |
| SGD_CV | 0.736 | 0.717 | 0.727 | 0.586 | 0.766 | 0.664 |
| SGD | 0.741 | 0.703 | 0.724 | 0.567 | 0.800 | 0.663 |
| KNN | 0.845 | 0.714 | 0.725 | 0.583 | 0.766 | 0.662 |
| BNB | 0.702 | 0.694 | 0.696 | 0.565 | 0.705 | 0.627 |
| BNB_CV | 0.702 | 0.694 | 0.696 | 0.565 | 0.705 | 0.627 |
| KNN_CV | 0.878 | 0.723 | 0.705 | 0.618 | 0.635 | 0.626 |

In short:

- The best model is the **Random Forest** with default parameters: accuracy 0.82 and F1 0.77 on the test set.
- Tree-based models overfit the training set (accuracy of 1), but are still the most accurate on the test set. Grid search reduces overfitting only partly and does not improve test set performance.
- Almost every model has better recall than precision: they catch most smokers, but produce many false positives. One cause is training on data artificially balanced with SMOTE, while only about 37% of the test set are smokers.

## Running the notebook

Python 3.10–3.12 is required (the notebook was verified with Python 3.12).

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
# download the dataset as described in "Getting the dataset"
jupyter notebook main.ipynb
```

The notebook reads `dataset.csv` from its own folder. A full run takes about 13 minutes on a 16-thread CPU, mostly because of the grid searches. All splits, sampling steps and models use `random_state=42`, so the results are reproducible.

The results above were obtained with the numpy shipped by conda (MKL-based). With a `pip` install (OpenBLAS-based numpy) the metrics may differ by a few thousandths, because of tiny numerical differences that propagate through SMOTE; the model ranking stays essentially the same.

GitHub's notebook previews do not show plotly's interactive charts: to see them, run the notebook locally.

## Project revision (December 2026)

The notebook and the presentation were revised after the original submission. The main changes:

- **Correct evaluation on the stratified test set.** Originally the models were evaluated on the test set of the random split, which was meant only for the comparison with the stratified split. Its rows largely overlapped with the training set, so the performance of models that memorize the data was inflated: Decision Tree and Random Forest had an accuracy of about 0.96–0.97, against the real 0.78–0.82. Now every model is evaluated on `strat_test_set`, never seen during training, and the conclusions were rewritten accordingly.
- **Bug fixes:**
  - the AdaBoost section mistakenly evaluated the Voting Classifier;
  - the report of the tuned SGD model showed the default model's report;
  - the colors of the comparison charts did not always match the models;
  - feature importance used a `RandomForestRegressor` (now `RandomForestClassifier`) and included the `ID` column.
- **Compatibility** with recent versions of pandas, matplotlib, seaborn and scikit-learn.
- **Code cleanup:**
  - helper functions for model evaluation and plotting, replacing the code duplicated for each model;
  - `random_state` set everywhere;
  - code comments and texts revised.
- **Presentation:** typos fixed, charts and texts updated with the new results.

### Possible improvements

- Apply SMOTE inside cross-validation, with an imbalanced-learn `Pipeline`, so that performance is not overestimated during grid search.
- Reconsider dropping `gender`, which is the attribute with the highest feature importance.
- Tune hyperparameters on a more balanced metric, such as F1 or balanced accuracy, rather than precision alone.
