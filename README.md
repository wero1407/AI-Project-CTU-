# AI Project - CTU

Binary human fall-detection project using accelerometer-window data. The
`0_data_processing.ipynb` notebook imports the MATLAB source files, cleans the
samples, extracts statistical features, and creates `dataset/features.csv`.
The `1_model.ipynb` notebook compares subject-independent validation strategies
and evaluates the final Random Forest model.

## Author

Weronika Kozlowska

## Project structure

- `0_data_processing.ipynb` - the complete data-processing pipeline:
  loading, duplicate removal, feature extraction, exploratory plots,
  correlation analysis, and CSV export.
- `1_model.ipynb` - subject-independent model selection, final test-set
  evaluation, learning-curve analysis, and comparison of classifier types.
- `dataset/two_classes_labels.mat` - source labels and grouping information.
- `dataset/two_classes_data.mat` - raw accelerometer signal windows.
- `dataset/two_classes_names.mat` - MATLAB variable names describing the
  original dataset structure.
- `dataset/features.csv` - final 10,831-row processed dataset used by the
  model notebook.
- `requirements.txt` - pinned Python dependencies.

## Input files

### `two_classes_labels.mat`

This file contains a table with 11,771 rows and the following information:

- `label`: original binary label, where `1` means ADL and `2` means fall.
- `person ID`: subject identifier from 1 to 30.
- `trial number`: trial identifier for the corresponding subject.

The labels are converted to a binary target in the processing notebook:
ADL is `0` and fall is `1`.

### `two_classes_data.mat`

This file contains acceleration-window data reshaped into:

- 151 time samples for each window.
- three acceleration axes.
- a magnitude signal computed by taking the Euclidean norm across the three
  axes at every time sample.

Each axis and the magnitude signal are summarized using nine statistical
features.

## Statistical features

For each of `axis_1`, `axis_2`, `axis_3`, and `magnitude`, the processing
notebook calculates:

- `mean`: arithmetic mean.
- `std`: standard deviation.
- `variance`: variance.
- `min`: minimum value.
- `max`: maximum value.
- `median`: median value.
- `percentile_25`: 25th percentile (first quartile).
- `percentile_75`: 75th percentile (third quartile).
- `RMS`: root mean square.

The resulting 36 feature columns are:

- `axis_1_mean`, `axis_1_std`, `axis_1_variance`, `axis_1_min`,
  `axis_1_max`, `axis_1_median`, `axis_1_percentile_25`,
  `axis_1_percentile_75`, `axis_1_RMS`
- `axis_2_mean`, `axis_2_std`, `axis_2_variance`, `axis_2_min`,
  `axis_2_max`, `axis_2_median`, `axis_2_percentile_25`,
  `axis_2_percentile_75`, `axis_2_RMS`
- `axis_3_mean`, `axis_3_std`, `axis_3_variance`, `axis_3_min`,
  `axis_3_max`, `axis_3_median`, `axis_3_percentile_25`,
  `axis_3_percentile_75`, `axis_3_RMS`
- `magnitude_mean`, `magnitude_std`, `magnitude_variance`,
  `magnitude_min`, `magnitude_max`, `magnitude_median`,
  `magnitude_percentile_25`, `magnitude_percentile_75`, `magnitude_RMS`

The correlation section identifies pairs with absolute correlation above
`0.95` and lists redundant candidates. In the current notebook, the
`df_features.drop(...)` operation is done `, so all 28 features are retained in `dataset/features.csv`.

## Processed dataset

Before cleaning, the source contains 11,771 samples:

- 7,579 ADL samples (`0`) - 64.4%.
- 4,192 fall samples (`1`) - 35.6%.
- 30 subjects.

The processing notebook removes 940 duplicate rows. No missing values are
present. The cleaned dataset contains 10,831 rows:

- 7,579 ADL samples - 69.98%.
- 3,252 fall samples - 30.02%.
- 30 subjects.

`dataset/features.csv` contains the 36 feature columns, plus:

- `label`: target value (`0` for ADL or `1` for fall).
- `person`: subject identifier used to prevent subject leakage.

## Feature analysis

The data-processing notebook also:

- checks duplicate and missing values;
- compares ADL and fall class means;
- calculates standardized mean differences between the two classes;
- identifies outliers using the 1.5 IQR rule;
- computes the feature correlation matrix and highly correlated feature pairs;
- compares feature variability between subjects;
- visualizes acceleration signals and average magnitude over time;
- exports the cleaned feature table to `dataset/features.csv`.

## Model methodology

The `1_model.ipynb` notebook uses subject-independent splits so that every
record from a subject belongs to only one of the train, validation, or test
sets. This prevents the model from being evaluated on the same person used
during training.

The seed is fixed at `142`. The Random Forest model is tested with:

- 10 estimators
- 25 estimators
- 50 estimators
- 100 estimators
- 200 estimators
- 300 estimators
- 500 estimators

Each forest uses balanced class weights, `random_state=142`, and all available
CPU jobs.

Three subject-independent splitting approaches are compared:

1. **Single 60/20/20 split**  
   `GroupShuffleSplit` assigns 60% of the rows to training, 20% to validation,
   and 20% to testing.
2. **Group 5-fold cross-validation**  
   `GroupKFold` creates five folds while keeping subjects separate.
3. **Stratified Group 5-fold cross-validation**  
   `StratifiedGroupKFold` creates five folds, keeping subjects separate while
   preserving class proportions as evenly as possible.

Predictions from all validation folds are pooled before the metrics are
calculated.

## Model evaluation

The main selection criterion is fall recall: the model should miss as few falls
as possible. Balanced accuracy is used to break ties, followed by the smallest
number of estimators for a faster model.

The selected configuration is a Random Forest with 100 estimators and
`StratifiedGroupKFold`. The final test set contains 2,483 rows from six subjects
and 739 falls.

The held-out test results are:

| Metric | Random Forest | Dummy baseline |
|---|---:|---:|
| Balanced accuracy | 0.987 | 0.500 |
| Fall precision | 0.954 | 0.000 |
| Fall recall | 0.993 | 0.000 |
| Fall F1-score | 0.973 | 0.000 |

The final predictions are produced by soft voting across five
`StratifiedGroupKFold` models. Their average fall probability is compared with
a threshold of 0.5.

The model notebook also compares Logistic Regression, MLP, and Random Forest
with the same stratified group folds. Logistic Regression and MLP use
`StandardScaler`; Logistic Regression uses balanced class weights, and MLP uses
a maximum of 500 iterations. It also plots a subject-independent recall learning
curve and final confusion matrices.

## Requirements

- Python 3.14 or compatible
- Jupyter

Create a virtual environment and install the dependencies:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Then run Jupyter from the project directory:

```powershell
jupyter notebook
```

Open `0_data_processing.ipynb` first. Run it completely to generate
`dataset/features.csv`, then open and run `1_model.ipynb`.